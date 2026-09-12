# 50 Spring Security Interview Questions & Answers
### For Developers with 10+ Years of Experience

Skips "what is authentication vs authorization" 101 material and focuses on filter chain internals, real production security decisions, and trade-offs senior candidates are expected to reason through.

---

## Section 1: Filter Chain & Core Architecture

### 1. Walk through what actually happens when a request hits a Spring Security-secured endpoint.
The request passes through a chain of `SecurityFilterChain` filters registered as a single servlet `Filter` (`FilterChainProxy`) before reaching `DispatcherServlet`. Key filters, roughly in order: `SecurityContextPersistenceFilter`/`SecurityContextHolderFilter` (restores context from session), authentication filters (`UsernamePasswordAuthenticationFilter`, `BearerTokenAuthenticationFilter`, etc.), `ExceptionTranslationFilter` (catches auth/access exceptions and triggers entry points), and finally `FilterSecurityInterceptor`/`AuthorizationFilter` (makes the actual allow/deny decision). Understanding this order is why you can debug "why is my custom filter not seeing the authenticated user" — it's almost always a filter-ordering problem.

---

### 2. What's the difference between `FilterChainProxy` and a regular servlet filter, and why does Spring Security use this indirection?
`FilterChainProxy` is registered once with the servlet container (via `DelegatingFilterProxy`) but internally delegates to one or more ordered `SecurityFilterChain`s, each matched against a `RequestMatcher`. This indirection lets you define multiple independent security configurations for different URL patterns in the same app (e.g., stateless JWT auth for `/api/**`, form login for `/admin/**`) without conflicting filter registrations in the container itself.

---

### 3. How do you configure two separate `SecurityFilterChain`s for different parts of the same application?
```java
@Bean
@Order(1)
public SecurityFilterChain apiFilterChain(HttpSecurity http) throws Exception {
    http.securityMatcher("/api/**")
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
        .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
        .csrf(AbstractHttpConfigurer::disable);
    return http.build();
}

@Bean
@Order(2)
public SecurityFilterChain webFilterChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
        .formLogin(Customizer.withDefaults());
    return http.build();
}
```
`@Order` matters — chains are evaluated in order, and the first one whose `securityMatcher` matches the request wins. A common bug: forgetting `@Order` and having chains evaluated in undefined order, causing intermittent wrong-auth-mechanism behavior.

---

### 4. What's `SecurityContextHolder`, and how does its default `ThreadLocal` strategy cause problems with `@Async` or reactive code?
`SecurityContextHolder` stores the current `Authentication` in a `ThreadLocal` by default — meaning it's only visible on the thread that processed the original request. When work is handed off to a different thread (`@Async` methods, `CompletableFuture.supplyAsync`, manually spawned threads), the new thread has no security context, so `SecurityContextHolder.getContext().getAuthentication()` returns `null` there.

**Fix:** use `DelegatingSecurityContextExecutor`/`DelegatingSecurityContextRunnable` to explicitly propagate context to the new thread, or switch strategy to `MODE_INHERITABLETHREADLOCAL` (works for child threads, not thread-pool-reused threads). For WebFlux, the context lives in the reactive `Context` instead, propagated automatically through the reactive chain.

---

### 5. How does Spring Security decide whether to use session-based or stateless authentication?
Controlled explicitly via `SessionCreationPolicy`:
```java
http.sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
```
- `ALWAYS`/`IF_REQUIRED` (default) — creates an `HttpSession` and stores the `SecurityContext` there, restored via `SecurityContextPersistenceFilter` on subsequent requests (traditional session-cookie-based auth).
- `STATELESS` — no session created; every request must carry its own credentials (typically a JWT), re-validated from scratch each time — standard for REST APIs serving non-browser clients or horizontally-scaled services where session replication is undesirable.

---

### 6. What's `ExceptionTranslationFilter`'s job, and why is it positioned where it is in the chain?
It catches two specific exceptions bubbling up from downstream filters/authorization checks: `AuthenticationException` (not logged in — triggers the configured `AuthenticationEntryPoint`, e.g., redirect to login or return 401) and `AccessDeniedException` (logged in, but not authorized — triggers `AccessDeniedHandler`, typically a 403). It sits *before* `FilterSecurityInterceptor` (the actual authorization decision-maker) specifically so it can catch exceptions thrown by that interceptor and translate them into proper HTTP responses instead of generic 500 errors.

---

### 7. How would you customize what happens when an unauthenticated user hits a protected REST endpoint, returning JSON instead of a login redirect?
```java
http.exceptionHandling(ex -> ex
    .authenticationEntryPoint((request, response, authException) -> {
        response.setStatus(401);
        response.setContentType("application/json");
        response.getWriter().write("{\"error\":\"unauthorized\"}");
    }));
```
This is essential for REST APIs — the default `AuthenticationEntryPoint` (form-login-oriented) redirects to `/login`, which is meaningless/broken for a JSON API client and is a very common early misconfiguration bug for teams building APIs on top of default Spring Security setup.

---

### 8. What does `.anyRequest().authenticated()` vs `.anyRequest().permitAll()` actually control, and what's the danger of ordering these rules incorrectly?
`authorizeHttpRequests` rules are evaluated **in the order declared**, and the first matching rule wins. A classic, dangerous misconfiguration:
```java
http.authorizeHttpRequests(auth -> auth
    .anyRequest().authenticated()      // WRONG ORDER - matches everything first
    .requestMatchers("/public/**").permitAll()); // never reached
```
Because `anyRequest()` matches *everything*, any rule declared after it is dead code. The `/public/**` permit rule must come **before** the catch-all `anyRequest()` rule — this ordering mistake is one of the most common real-world Spring Security misconfigurations, sometimes accidentally locking out public endpoints or, worse, accidentally exposing something meant to be protected.

---

## Section 2: Authentication Mechanisms

### 9. Explain `AuthenticationManager`, `AuthenticationProvider`, and how they relate.
`AuthenticationManager` is the entry point that receives an unauthenticated `Authentication` object (e.g., username/password) and returns a fully authenticated one (or throws). In practice it's usually a `ProviderManager` that delegates to a list of `AuthenticationProvider`s, trying each until one supports the given `Authentication` type and successfully authenticates it. This is how Spring Security supports multiple simultaneous auth mechanisms (form login + LDAP + custom API key) in one app — each is its own `AuthenticationProvider`.

---

### 10. How would you write a custom `AuthenticationProvider` — for example, to validate an API key header instead of username/password?
```java
public class ApiKeyAuthProvider implements AuthenticationProvider {
    public Authentication authenticate(Authentication auth) {
        String apiKey = (String) auth.getCredentials();
        if (!apiKeyService.isValid(apiKey)) {
            throw new BadCredentialsException("Invalid API key");
        }
        return new ApiKeyAuthenticationToken(apiKeyService.getOwner(apiKey), apiKey, List.of());
    }
    public boolean supports(Class<?> authType) {
        return ApiKeyAuthenticationToken.class.isAssignableFrom(authType);
    }
}
```
Registered via `http.authenticationProvider(new ApiKeyAuthProvider())`. This pattern generalizes to any non-standard auth scheme (mTLS client cert validation, HMAC-signed requests, legacy SSO tokens) that doesn't fit the built-in providers.

---

### 11. What's `UserDetailsService`, and why does the default `InMemoryUserDetailsManager` never belong in production?
`UserDetailsService` is the single-method contract (`loadUserByUsername`) Spring Security uses to fetch user data during authentication. `InMemoryUserDetailsManager` is Boot's auto-configured default (a single generated password logged at startup) purely for quick demos — it has no persistence, no real user management, and is a red flag if seen in a real codebase. Production implementations back it with a real datastore:
```java
@Bean
public UserDetailsService userDetailsService(UserRepository repo) {
    return username -> repo.findByUsername(username)
        .map(u -> User.withUsername(u.getUsername())
            .password(u.getPasswordHash())
            .authorities(u.getRoles().toArray(new String[0]))
            .build())
        .orElseThrow(() -> new UsernameNotFoundException(username));
}
```

---

### 12. Why does Spring Security recommend `BCryptPasswordEncoder` (or similar) instead of plain hashing (SHA-256, MD5)?
Plain fast hashes are designed for speed, which is exactly the wrong property for password storage — it makes brute-force/rainbow-table attacks cheap at scale (billions of hashes/sec on GPUs). BCrypt (and Argon2, PBKDF2) are deliberately slow and include a built-in random salt per password, and BCrypt specifically has a configurable "work factor" that can be increased over time as hardware gets faster, without changing the algorithm.
```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder(12); // strength/work factor
}
```
**Senior nuance:** in 2026, Argon2 (winner of the Password Hashing Competition) is increasingly preferred over BCrypt for new systems due to better resistance to GPU/ASIC-based attacks, though BCrypt remains widely deployed and still considered acceptable.

---

### 13. How would you support multiple password encoding schemes simultaneously — e.g., migrating legacy MD5 hashes to BCrypt without forcing a mass password reset?
```java
@Bean
public PasswordEncoder passwordEncoder() {
    Map<String, PasswordEncoder> encoders = Map.of(
        "bcrypt", new BCryptPasswordEncoder(),
        "legacy-md5", new LegacyMd5Encoder()
    );
    DelegatingPasswordEncoder delegating = new DelegatingPasswordEncoder("bcrypt", encoders);
    delegating.setDefaultPasswordEncoderForMatches(encoders.get("legacy-md5"));
    return delegating;
}
```
Stored hashes are prefixed like `{bcrypt}$2a$...` or `{legacy-md5}...`, and `DelegatingPasswordEncoder` picks the right encoder to *verify* against based on that prefix, while all *new* passwords are encoded with the modern default — enabling gradual, transparent migration as users log in and their password gets re-hashed with the modern scheme.

---

### 14. Explain the OAuth2 Authorization Code flow in the context of a Spring Boot app acting as a client, and where PKCE fits in.
1. App redirects the user's browser to the authorization server's `/authorize` endpoint with client ID, redirect URI, scopes, and (for PKCE) a `code_challenge`.
2. User authenticates at the authorization server; it redirects back with a one-time `authorization code`.
3. The app's backend exchanges that code (plus the PKCE `code_verifier`) for tokens at the `/token` endpoint — this exchange happens server-to-server, so the code alone (even if intercepted in the browser redirect) is useless without the verifier.
4. App receives access token (and optionally refresh token/ID token for OIDC).

**PKCE's purpose:** originally designed for public clients (mobile/SPA apps that can't safely store a client secret), it's now recommended for *all* OAuth2 clients including confidential server-side apps, since it closes an authorization-code-interception attack vector regardless of client type. Spring Security's `spring-boot-starter-oauth2-client` handles this whole flow via `ClientRegistration` configuration.

---

### 15. What's the difference between Spring Security's OAuth2 **Client** support and OAuth2 **Resource Server** support — and can one app be both?
- `spring-boot-starter-oauth2-client` — for an app that *initiates* OAuth2 login/flows, redirecting users to an authorization server (think: "Login with Google" on a web app).
- `spring-boot-starter-oauth2-resource-server` — for an app that *receives* and validates already-issued tokens (typically JWTs) on incoming API requests, without ever redirecting anyone anywhere.

**Yes, one app can be both** — e.g., a BFF (Backend-for-Frontend) that logs users in via OAuth2 Client against an identity provider, then acts as a Resource Server validating tokens on its own downstream API calls from a separate mobile client.

---

### 16. How does Spring Security validate a JWT as a Resource Server, and what specifically gets checked?
```java
http.oauth2ResourceServer(oauth2 -> oauth2.jwt(jwt -> jwt
    .decoder(jwtDecoder())));

@Bean
public JwtDecoder jwtDecoder() {
    return NimbusJwtDecoder.withJwkSetUri("https://issuer.example.com/.well-known/jwks.json").build();
}
```
The decoder fetches the issuer's public signing keys (JWKS endpoint, cached), verifies the JWT's signature against them, and by default validates the `exp` (expiry) and `nbf` (not-before) claims. **Critical thing many implementations miss:** `aud` (audience) and `iss` (issuer) claims are **not** validated by default and must be added explicitly via a custom `OAuth2TokenValidator` — without this, a token issued for a *completely different application* by the same identity provider could be accepted by your API, since it has a valid signature but was never intended for your service.

---

### 17. How would you implement token refresh handling for expired access tokens in a Spring Boot OAuth2 client app?
Spring Security's `OAuth2AuthorizedClientManager` handles refresh automatically for the standard authorization_code flow when a `refresh_token` is present — it's invoked transparently when a downstream call detects an expired token via `OAuth2AuthorizedClientProvider` chains including `refreshTokenAuthorizedClientProvider()`. For manual/custom token handling (e.g., a mobile client managing its own tokens), you'd implement explicit refresh logic that calls the `/token` endpoint with `grant_type=refresh_token` before the access token's `exp` and updates client-side storage — critical thing to get right: handle concurrent refresh attempts (multiple requests hitting an expired token simultaneously) with a lock/mutex to avoid a refresh-token race condition invalidating tokens mid-flight.

---

### 18. What's the practical difference between a JWT access token and an opaque token, and when would you choose opaque tokens despite the extra network call?
JWTs are self-contained and can be validated locally (signature check) without a call back to the authorization server — fast, but revocation is hard (the token is valid until it expires, full stop, unless you build a separate blocklist). Opaque tokens are random strings requiring an introspection call (`/introspect`) to the authorization server on every validation — slower, adds a network hop and load on the auth server, but revocation is instant and centrally controlled. **When to choose opaque:** high-security contexts (banking, healthcare) where instant revocation on logout/compromise matters more than the introspection call's latency cost.

---

## Section 3: Authorization & Access Control

### 19. What's the difference between role-based (`hasRole`) and authority-based (`hasAuthority`) access control?
`hasRole("ADMIN")` is sugar that checks for the authority `ROLE_ADMIN` — Spring Security silently prepends the `ROLE_` prefix. `hasAuthority("ADMIN")` checks for the literal string `ADMIN` with no prefix magic. This mismatch — expecting `hasRole` behavior but the authority in the DB/JWT doesn't actually have the `ROLE_` prefix — is one of the most common "why is my authorization always failing" bugs reported by developers new to the framework.

---

### 20. How do you implement fine-grained method-level security beyond simple role checks — e.g., "a user can only edit their own order"?
```java
@PreAuthorize("#order.customerId == authentication.principal.id")
public void updateOrder(Order order) { ... }

// or delegating to a bean for complex logic:
@PreAuthorize("@orderSecurity.canEdit(#orderId, authentication)")
public void updateOrder(Long orderId) { ... }
```
`@PreAuthorize` supports full SpEL expressions, including calling out to a Spring bean (`@orderSecurity`) for arbitrarily complex authorization logic that doesn't fit cleanly into a role check — this is the standard pattern for object-level/resource-ownership authorization that role-based checks alone can't express.

---

### 21. What's the difference between `@PreAuthorize` and `@PostAuthorize`, and give a real scenario for each.
`@PreAuthorize` evaluates *before* the method runs — blocks execution entirely if the check fails, ideal when you can determine authorization from method arguments alone (e.g., `#orderId` passed in). `@PostAuthorize` evaluates *after* the method returns, checking the actual returned object — necessary when you can't know if the user is authorized until you've already fetched the data:
```java
@PostAuthorize("returnObject.ownerId == authentication.principal.id")
public Document getDocument(Long id) { return repository.findById(id); }
```
**Trade-off to mention:** `@PostAuthorize` means the (possibly expensive/sensitive) fetch already happened before the authorization check — for high-security data, filtering the query itself (so unauthorized rows are never fetched at all) is usually safer than relying purely on a post-fetch check.

---

### 22. How do you enable method security, and what's the difference between the old `@EnableGlobalMethodSecurity` and the modern `@EnableMethodSecurity`?
```java
@EnableMethodSecurity(prePostEnabled = true, jsr250Enabled = true, securedEnabled = true)
```
`@EnableGlobalMethodSecurity` (pre-Spring Security 5.6) is deprecated — it relied on older, less consistent proxy configuration and defaulted `prePostEnabled` differently. `@EnableMethodSecurity` is the modern replacement with cleaner defaults (`@PreAuthorize`/`@PostAuthorize` enabled by default) and better support for reactive method security via `@EnableReactiveMethodSecurity` in WebFlux apps.

---

### 23. What's the danger of relying solely on `@PreAuthorize` at the service layer without also restricting URLs at the `SecurityFilterChain` level?
Method security only protects methods actually invoked through the Spring proxy — if a controller method forgets to call the protected service method correctly, or if there's a different code path (a scheduled job, an internal event listener) reaching sensitive logic without going through expected checks, you get inconsistent protection. **Defense-in-depth answer expected:** combine both — coarse-grained URL-level restrictions in `SecurityFilterChain` as a first line of defense, and fine-grained method-level `@PreAuthorize` for object-level checks — neither alone is a complete authorization strategy.

---

### 24. How would you implement multi-tenancy data isolation so one tenant can never accidentally see another tenant's data, even with a bug in query code?
Beyond application-level `WHERE tenant_id = ?` filtering (which a bug can bypass), layer on: Hibernate `@Filter`/`@Where` enabling automatic tenant-scoping on every query at the ORM level, or PostgreSQL Row-Level Security (RLS) policies enforced at the database itself regardless of what the application code does — the RLS approach is the strongest guarantee since it holds even if application code has a bug, making it the answer senior interviewers are often fishing for when they ask "what if there's a bug in the WHERE clause."

---

### 25. Explain Spring Security's `PermissionEvaluator` / ACL module, and when it's actually worth the complexity versus simpler `@PreAuthorize` bean-delegation.
`PermissionEvaluator` (used via `hasPermission()` in SpEL) plus the Spring Security ACL module provides fine-grained, per-object, per-user/role permission storage (an actual ACL table: who can read/write/delete which specific object instances) — appropriate for systems with genuinely complex, dynamically-granted, per-resource permissions (e.g., a document-sharing platform where any user can grant any other specific user access to a specific file). **Honest trade-off:** for the vast majority of apps where authorization rules are a fixed, small set of business rules (owner-only edit, admin-can-view-all), a simple `@PreAuthorize` calling a custom security bean is far simpler to build/maintain/debug than standing up the full ACL infrastructure — reach for ACL only when authorization truly needs to be data-driven and per-instance at scale.

---

## Section 4: CSRF, CORS & Web-Specific Concerns

### 26. Why does Spring Security enable CSRF protection by default, and when is it actually correct to disable it?
CSRF (Cross-Site Request Forgery) exploits the browser's automatic cookie-attachment on every request to a domain — a malicious site can trigger a state-changing request (e.g., a form POST) against your app using the victim's already-authenticated session cookie. Spring Security defends against this by requiring a CSRF token on state-changing requests, matched against a value stored server-side (or in a cookie, for the double-submit pattern). **Correct to disable when:** the API is genuinely stateless and uses token-based auth (JWT in an `Authorization` header, not a cookie) — since there's no ambient browser-managed credential (cookie) being automatically attached, CSRF's specific attack vector doesn't apply. Disabling CSRF for a cookie-based session auth API, however, is a real vulnerability, not a simplification.

---

### 27. What's the difference between CSRF and CORS, and why do people frequently confuse fixing one for fixing the other?
CSRF is about preventing *unwanted* cross-origin requests from executing state changes using ambient credentials. CORS is a browser mechanism that controls whether *JavaScript running on a different origin* is allowed to *read the response* of a cross-origin request — it doesn't prevent the request from being sent at all (a CSRF attack's HTTP request still fires even with restrictive CORS; CORS only blocks the attacker's own script from reading the response, which is often irrelevant to a CSRF attack since the attacker doesn't need to read the response, just needs the side-effect to happen). This confusion is why "I set CORS headers so I'm secure" is a common, incorrect assumption.

---

### 28. How do you configure CORS properly in Spring Security for a SPA calling your API from a different origin?
```java
@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("https://app.example.com"));
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
    config.setAllowCredentials(true);
    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/**", config);
    return source;
}
// and: http.cors(Customizer.withDefaults())
```
**Common security mistake to call out:** using `setAllowedOrigins(List.of("*"))` combined with `setAllowCredentials(true)` — this combination is actually rejected by browsers/the spec (wildcard origin + credentials is disallowed) precisely because it would defeat the entire purpose of CORS' origin restriction, but developers often don't understand *why* it breaks until they hit it.

---

### 29. What security headers does Spring Security add by default, and why does each one matter?
By default: `X-Content-Type-Options: nosniff` (prevents MIME-sniffing attacks), `X-Frame-Options: DENY` (prevents clickjacking via iframe embedding), `Cache-Control` headers on sensitive responses, and `Strict-Transport-Security` when HTTPS is used (forces browsers to only use HTTPS for future requests, mitigating downgrade attacks). Modern apps often also explicitly add `Content-Security-Policy` (mitigates XSS by restricting script sources) which isn't enabled by default and must be configured per-app since it's highly content-specific.

---

### 30. Why is `X-Frame-Options: DENY` sometimes a problem, and what's the modern replacement?
It unconditionally blocks the page from being embedded in *any* iframe, including legitimate same-origin embedding scenarios (e.g., an internal admin dashboard embedding one of your own pages). The modern, more flexible replacement is the `Content-Security-Policy: frame-ancestors` directive, which supports fine-grained origin allowlisting (`frame-ancestors 'self' https://trusted-partner.com`) rather than the binary allow/deny of `X-Frame-Options`.

---

## Section 5: Advanced Scenarios & Production Concerns

### 31. How would you design "remember me" functionality securely, and what's wrong with a naive implementation?
Naive/insecure: storing a long-lived plaintext token in a cookie mapped directly to a user ID — if intercepted, it's a permanent, non-revocable credential. Spring Security's persistent token approach (`PersistentTokenBasedRememberMeServices`) stores a series/token pair in a database table, rotating the token value on each use while keeping the series identifier constant — if a stolen token is later reused after the legitimate user has already used a rotated one, the mismatch is detectable (indicating theft) and the whole series gets invalidated, limiting the blast radius of a compromised cookie compared to a single static long-lived secret.

---

### 32. How do you implement account lockout after repeated failed login attempts, and what trade-off does this introduce?
Track failed attempts (in DB or a fast store like Redis) keyed by username, and implement `UserDetails.isAccountNonLocked()` to return `false` once a threshold is hit, alongside logic to reset the counter after a cooldown or successful login. **Trade-off to raise unprompted:** naive lockout-by-username is itself a denial-of-service vector — an attacker can deliberately lock out a known victim's account by repeatedly submitting wrong passwords. Better approaches combine lockout with progressive delays, CAPTCHA after N attempts, or IP/device-based rate limiting rather than a hard username-based lock alone.

---

### 33. What's a session fixation attack, and how does Spring Security protect against it by default?
An attacker tricks a victim into using a session ID the attacker already knows (e.g., via a crafted link with a session ID param), then waits for the victim to authenticate — since the session ID doesn't change on login, the attacker's pre-known session ID becomes a valid, authenticated session they can then use. Spring Security defends against this by default via `sessionFixation().migrateSession()` (or `newSession()`/`changeSessionId()`), which invalidates the old session ID and issues a brand new one immediately upon successful authentication, so any pre-authentication session ID an attacker might have planted becomes useless.

---

### 34. How would you implement "logout everywhere" (invalidating all of a user's sessions/tokens across devices), especially with stateless JWT auth where tokens can't normally be revoked?
For session-based auth: Spring Session backed by a shared store (Redis) lets you enumerate and invalidate all of a user's active `HttpSession`s directly. For stateless JWTs (the harder case, since JWTs are valid until expiry by design): maintain a server-side "token version" or "invalidated-before" timestamp per user, checked on every request against the JWT's `iat` claim — bumping that version/timestamp on a "logout everywhere" action instantly invalidates all previously issued tokens without needing a full blocklist of every individual token, at the cost of one extra fast lookup (Redis) per request.

---

### 35. What's the actual security risk of storing JWTs in `localStorage` vs. an httpOnly cookie, and what's the honest trade-off of each?
`localStorage` is fully accessible to any JavaScript running on the page — meaning a single XSS vulnerability anywhere in your frontend (including a compromised third-party script/dependency) can exfiltrate the token entirely. httpOnly cookies are inaccessible to JavaScript, closing that specific exfiltration vector — but cookies are automatically attached to every request to the domain, reopening CSRF exposure (see Q26), requiring CSRF token protection to be added back. **Honest senior-level answer:** neither option is risk-free; httpOnly cookie + CSRF token + `SameSite=Strict/Lax` is generally considered the more defensible combination for browser-based apps today, while `localStorage` is more often seen (and more risky) in SPA-only architectures that skip CSRF handling because "there's no cookie" without recognizing the XSS trade-off they've accepted instead.

---

### 36. How would you secure service-to-service (machine-to-machine) communication between internal microservices, without a human user in the loop?
OAuth2 Client Credentials grant — each service authenticates as itself (not on behalf of a user) using a client ID/secret against the authorization server, receiving a service-scoped access token:
```java
@Bean
public OAuth2AuthorizedClientManager authorizedClientManager(...) {
    return new AuthorizedClientServiceOAuth2AuthorizedClientManager(clientRegistrationRepository, ...);
}
```
Alternative/complementary approach at the network layer: mutual TLS (mTLS) via a service mesh (Istio/Linkerd), where each service's identity is cryptographically verified at the transport layer regardless of application-level tokens — many production systems layer both (mTLS for transport-level service identity, OAuth2 tokens for fine-grained scope/permission checks) rather than relying on either alone.

---

### 37. What's the risk of trusting `X-Forwarded-For`/`X-Forwarded-Proto` headers for security decisions, and how does Spring Boot/Security handle this safely?
These headers are client-controllable in principle — if your app trusts them blindly (e.g., for IP-based access control, or determining if the original request was HTTPS for redirect logic) and it's directly internet-facing without a trusted reverse proxy stripping/overwriting them, an attacker can spoof them to bypass IP allowlists or trick HTTPS-enforcement logic. Spring Boot's `server.forward-headers-strategy=framework` (or `native`, depending on the embedded server) should only be enabled when you have a **trusted** reverse proxy/load balancer in front that's configured to strip any client-supplied forwarded headers before setting its own — never trust these headers on a directly-exposed server.

---

### 38. How would you implement audit logging of authentication/authorization events (successful logins, failed attempts, access-denied events) in a way that's tamper-evident?
Hook into Spring Security's `ApplicationEventPublisher`-based events (`AuthenticationSuccessEvent`, `AbstractAuthenticationFailureEvent`, `AuthorizationDeniedEvent`) with a listener that writes structured audit records:
```java
@EventListener
public void onAuthFailure(AbstractAuthenticationFailureEvent event) {
    auditLogger.log(AuditEvent.authFailure(event.getAuthentication().getName(), Instant.now()));
}
```
**For tamper-evidence specifically:** write audit logs to an append-only store the application itself has no delete/update permission on (a separate audit database role, or a write-once log aggregation system like an immutable S3 bucket with object lock) — an audit trail an attacker with application-level access could edit isn't a meaningful audit trail.

---

### 39. How do you test Spring Security configuration itself — e.g., verifying an endpoint truly requires the `ADMIN` role — without standing up a full integration environment?
```java
@WebMvcTest(OrderController.class)
class OrderControllerSecurityTest {
    @Autowired MockMvc mockMvc;

    @Test
    @WithMockUser(roles = "USER")
    void shouldReturn403ForNonAdmin() throws Exception {
        mockMvc.perform(delete("/api/orders/1")).andExpect(status().isForbidden());
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void shouldAllowAdmin() throws Exception {
        mockMvc.perform(delete("/api/orders/1")).andExpect(status().isOk());
    }
}
```
`@WithMockUser` populates the `SecurityContext` with a fake authenticated principal for the test without needing real credential validation — this is the standard, fast way to test authorization rules as a genuine slice test (see Spring Core Q38 on test slices) rather than a full end-to-end integration test.

---

### 40. What's the difference between `AccessDeniedException` and `AuthenticationException`, and why does confusing the two lead to information-leakage bugs?
`AuthenticationException` means "I don't know who you are" (should generally return 401). `AccessDeniedException` means "I know who you are, but you're not allowed" (403). A common information-leakage mistake: returning 404 ("resource not found") for an authorization failure on a resource that does exist but the user can't access, versus genuinely not existing — this can leak the existence of resources to unauthorized users through response-code differences alone, so the choice between 403 and 404 for "exists but you can't see it" is itself a deliberate security design decision, not just an HTTP status technicality.

---

### 41. How would you handle secure password reset flows, and what's wrong with common naive implementations?
Naive/wrong: emailing the user's actual current password (implies plaintext storage — an immediate red flag), or using a predictable/short reset token. Correct approach: generate a cryptographically random, single-use, time-limited token (typically 15-30 min expiry), store only its *hash* server-side (so a DB leak doesn't directly yield usable tokens), email the raw token as a link, and invalidate the token immediately upon use (or upon issuing a new reset request) to prevent replay. Also critical: don't reveal via response timing/content whether a given email address exists in the system (return the same "if this email exists, we've sent a link" message regardless) to prevent user enumeration.

---

### 42. What's a realistic scenario where you'd need a custom `AuthorizationManager` instead of the built-in `hasRole`/`hasAuthority`/`@PreAuthorize` expressions?
When authorization depends on context that's expensive or awkward to express in SpEL — e.g., checking a feature flag service, evaluating time-of-day/business-hour restrictions, or combining multiple external service calls into one authorization decision with custom caching:
```java
public class BusinessHoursAuthorizationManager implements AuthorizationManager<RequestAuthorizationContext> {
    public AuthorizationDecision check(Supplier<Authentication> auth, RequestAuthorizationContext ctx) {
        boolean allowed = businessHoursService.isWithinHours() && auth.get().isAuthenticated();
        return new AuthorizationDecision(allowed);
    }
}
```
Registered via `.access(new BusinessHoursAuthorizationManager())` on a matcher — the modern (Spring Security 6+) replacement for the older `AccessDecisionVoter`/`AccessDecisionManager` model, offering a cleaner, more composable API for genuinely custom authorization logic.

---

### 43. How would you protect against brute-force credential stuffing attacks at scale (millions of login attempts using leaked credential lists), beyond basic account lockout?
Layer multiple defenses: rate-limiting login attempts per IP/device fingerprint (not just per-username, to catch distributed attempts), integrating a "have I been pwned"-style breached-password check at signup/password-change time to reject known-compromised passwords proactively, requiring CAPTCHA/proof-of-work after suspicious velocity, and — the strongest structural defense — pushing users toward MFA so a correct password alone is insufficient. **Senior-level framing:** this is rarely a Spring Security configuration question alone; it typically requires a WAF/edge-layer solution (Cloudflare, AWS WAF) in front of the app for the volumetric/IP-reputation part, with the app itself handling MFA and password policy enforcement.

---

### 44. How do you implement Multi-Factor Authentication (MFA/2FA) on top of Spring Security's standard authentication flow?
Typically implemented as a two-step `AuthenticationProvider` chain or a custom filter: after primary credential validation succeeds, issue a *partially authenticated* state/token (not fully trusted yet) and redirect/prompt for the second factor (TOTP code, SMS, push approval); only upon successful second-factor verification does the `SecurityContext` get populated with a fully-authenticated `Authentication` object carrying the real authorities. A common implementation pattern uses a custom `GrantedAuthority` like `ROLE_PRE_AUTH` for the intermediate state, with `@PreAuthorize` rules ensuring pre-auth users can only access the MFA verification endpoint itself and nothing else.

---

### 45. What's the difference between authentication delegation (SSO via SAML/OIDC) and Spring Security's own credential validation — and what's the security trade-off of each?
Delegated auth (SAML/OIDC via an external Identity Provider) means your application never sees or stores the user's actual password at all — reducing your own breach liability and centralizing security policy (MFA enforcement, password rotation) with a dedicated IdP that specializes in it. The trade-off: your app now depends entirely on the IdP's availability/correctness, and misconfiguring the trust relationship (e.g., not validating a SAML assertion's signature properly, or accepting tokens from an unintended issuer) can be catastrophic since a single compromised or misconfigured trust boundary grants access broadly. **Honest senior take:** for most enterprise apps, delegating to a mature IdP (Okta, Azure AD, Keycloak) is safer than building/maintaining custom credential storage and validation logic in-house.

---

## Section 6: Real-World Design Judgment

### 46. You inherit a Spring Boot app where all business logic is wrapped in try-catch blocks manually checking `SecurityContextHolder.getContext().getAuthentication().getAuthorities()`. What's wrong with this, and how would you refactor it?
This scatters authorization logic throughout business code, makes it untestable without mocking `SecurityContextHolder` everywhere, and is easy to forget/get subtly wrong in new code paths. Refactor toward declarative `@PreAuthorize`/`@PostAuthorize` expressions (or custom `AuthorizationManager`s for complex cases) at the method boundary, letting Spring's AOP-based interception handle the cross-cutting concern uniformly — this is the textbook demonstration of why declarative security exists at all, and interviewers ask this to see if you'd actually push back on bad existing code rather than just extending the anti-pattern.

---

### 47. How would you design a Spring Security setup for an app that needs to support both a public marketing site and an authenticated dashboard under the same domain, without either config leaking into the other?
Two `SecurityFilterChain`s with distinct `securityMatcher()` patterns (see Q3) — e.g., `/app/**` for the authenticated dashboard requiring full auth + method security, and a catch-all lower-priority chain for the marketing site with `permitAll()` and minimal filter overhead (no session management needed for static/public content). This keeps the two concerns cleanly separated rather than trying to cram exceptions into a single monolithic rule set, which becomes unmaintainable as both areas grow independently.

---

### 48. A security audit flags that your app's `@PreAuthorize` checks rely on role names as hardcoded strings scattered across dozens of classes. What's the maintainability risk, and how would you fix it?
Hardcoded string roles (`@PreAuthorize("hasRole('ADMIN')")`) scattered everywhere means renaming a role, or auditing "what exactly requires ADMIN," requires a codebase-wide search with no compile-time safety against typos (`hasRole('Admni')` fails silently at runtime, denying everyone, or worse, matching nothing and passing unexpectedly depending on the expression). Fix: centralize role/authority constants in a single class/enum referenced everywhere, and for genuinely complex authorization logic, move it into named custom `@PreAuthorize("@orderSecurity.canEdit(...)")` beans (Q20) where the actual rule lives in one testable place rather than being re-expressed as a SpEL string in every annotated method.

---

### 49. How would you approach rotating a compromised signing key used to issue JWTs, for a system with millions of currently-valid, unexpired tokens in the wild?
You can't retroactively re-sign already-issued tokens, so the practical approach is: immediately add the new key to the JWKS endpoint's key set (marked as the active signing key going forward) while keeping the old (compromised) key temporarily listed *only* for verification (not new signing) so already-issued, still-valid tokens continue to validate during a transition window — then explicitly decide, based on the severity of the compromise, whether to accept that risk window or force-invalidate all existing tokens via a global "issued-before" cutoff timestamp check (see Q34's "logout everywhere" pattern), accepting that every currently logged-in user will be forced to re-authenticate. This is fundamentally a business risk decision (user friction vs. security exposure window), not purely a technical one — a good answer acknowledges that trade-off explicitly rather than presenting only one "correct" technical fix.

---

### 50. If asked in an interview "how would you secure a brand-new Spring Boot API from scratch," what's the structured way to answer instead of listing features randomly?
Walk through it in layers, showing you think in terms of defense-in-depth rather than a checklist: **(1) Transport** — enforce HTTPS/TLS everywhere, HSTS. **(2) Authentication** — pick the right mechanism for the client type (OAuth2/OIDC for user-facing, client credentials/mTLS for service-to-service), strong password hashing if credentials are self-managed. **(3) Authorization** — coarse URL-level rules plus fine-grained method/object-level checks, defense-in-depth rather than relying on one layer. **(4) Session/token handling** — stateless JWT vs. session trade-offs, secure storage, revocation strategy. **(5) Input/output hardening** — CSRF/CORS configured correctly for the actual client architecture, security headers, validation. **(6) Observability** — audit logging of security-relevant events, alerting on anomalous auth patterns. **(7) Operational hygiene** — dependency scanning for known CVEs, secret management, key rotation plans. Structuring the answer this way — rather than jumping straight to "add `@PreAuthorize` everywhere" — is what signals genuine senior-level security thinking rather than framework-feature recall.

---

## How to Use This Guide
Security questions at the senior level are rarely "does this annotation exist" — they're "what happens when this goes wrong in production, and did you actually think through the trade-off, or did you just enable the default." For every answer here, be ready to explain the *attack* it prevents, not just the *configuration* that prevents it — that's the difference interviewers are listening for.