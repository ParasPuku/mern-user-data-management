# 50 Spring MVC & RESTful Web Services Interview Questions & Answers
### For Developers with 10+ Years of Experience

Skips "what is `@RequestMapping`" 101 material and focuses on request-lifecycle internals, REST design trade-offs, and real production decisions senior candidates are expected to reason through.

---

## Section 1: DispatcherServlet & Request Lifecycle Internals

### 1. Walk through what happens end-to-end when a request hits a Spring MVC application, from the servlet container to the response.
The container routes the request to `DispatcherServlet` (registered as the front controller for a URL pattern, typically `/`). `DispatcherServlet` consults a `HandlerMapping` to find the matching controller method (`HandlerMethod`), wraps it with any applicable `HandlerInterceptor`s, invokes it via a `HandlerAdapter`, receives back either a `ModelAndView` or (for `@RestController`) a domain object that gets run through `HttpMessageConverter`s to serialize as JSON/XML, and finally the response is committed. Understanding this pipeline — rather than treating `@GetMapping` as magic — is what lets you debug things like "why is my interceptor not firing" or "why is content negotiation picking the wrong format."

---

### 2. What's the actual difference between `@Controller` and `@RestController`?
`@RestController` is `@Controller` + `@ResponseBody` applied to every handler method by default — meaning return values are passed through `HttpMessageConverter`s (typically Jackson for JSON) and written directly to the response body, rather than being resolved as a view name looked up by a `ViewResolver`. `@Controller` alone assumes you're returning a logical view name (for server-rendered HTML via Thymeleaf/JSP) unless you explicitly annotate an individual method with `@ResponseBody`.

---

### 3. How does `HandlerMapping` decide which controller method handles a given request when multiple methods have overlapping path patterns?
Spring uses `RequestMappingHandlerMapping`, which scores matches by specificity — an exact path match (`/orders/123`) beats a pattern with a path variable (`/orders/{id}`), which beats a wildcard (`/orders/**`). Beyond path specificity, HTTP method, `consumes`, `produces`, and header/param conditions on `@RequestMapping` further narrow candidates. If two mappings are truly ambiguous (identical specificity and conditions), Spring throws an `IllegalStateException` at startup rather than silently picking one — a good fail-fast behavior worth mentioning.

---

### 4. What's the role of `HandlerAdapter`, and why does this indirection exist instead of `DispatcherServlet` invoking controller methods directly?
`HandlerAdapter` abstracts *how* to invoke a resolved handler — different handler types (annotated `@Controller` methods, the older `Controller` interface, `HttpRequestHandler`) each need different invocation mechanics (argument resolution, return value handling). This indirection is what let Spring MVC evolve from XML/interface-based controllers to annotation-based ones over the years without breaking the core `DispatcherServlet` dispatch loop — new handler styles just need a new `HandlerAdapter` implementation, not a rewrite of the front controller.

---

### 5. Explain `HandlerInterceptor` and give a real production use case beyond logging.
`HandlerInterceptor` has three hooks — `preHandle` (before the controller runs, can short-circuit the request), `postHandle` (after the controller runs, before the view renders — rarely used with REST APIs since there's no view), and `afterCompletion` (after the full response is sent, for cleanup, guaranteed to run even on exceptions). **Real use case:** a `preHandle` that extracts a correlation/trace ID from an incoming header (or generates one) and puts it into the logging MDC context for the duration of the request, then clears it in `afterCompletion` — critical for tracing requests across microservices in centralized logging.

---

### 6. What's the difference between a `HandlerInterceptor` and a servlet `Filter`, and when would you choose one over the other?
`Filter` operates at the raw servlet level, before Spring's `DispatcherServlet` even resolves a handler — it has no knowledge of which controller/method will eventually handle the request. `HandlerInterceptor` operates *inside* Spring MVC's dispatch process, after the handler has been resolved, giving it access to the actual `HandlerMethod` (letting you check annotations on the target method, for example). **Rule of thumb:** use a `Filter` for concerns that should apply uniformly regardless of Spring MVC internals (CORS, compression, raw request/response wrapping for logging bodies), and `HandlerInterceptor` when you need Spring-aware context (e.g., "only run this check if the target method has a custom `@RateLimited` annotation").

---

### 7. How does Spring MVC resolve method arguments like `@PathVariable`, `@RequestParam`, and `@RequestBody` — what's the underlying mechanism?
Each parameter type is resolved by a chain of `HandlerMethodArgumentResolver` implementations, each declaring whether it `supportsParameter()` for a given annotation/type, and if so, how to `resolveArgument()` from the current `NativeWebRequest`. This is genuinely extensible — you can write a **custom** `HandlerMethodArgumentResolver` to, say, automatically resolve a custom `@CurrentUser` annotation on a controller parameter directly into the authenticated user's domain object, rather than manually pulling it from `SecurityContextHolder` in every method.

---

### 8. Write a custom argument resolver that lets you inject the authenticated user directly as `@CurrentUser User user` in any controller method.
```java
public class CurrentUserArgumentResolver implements HandlerMethodArgumentResolver {
    public boolean supportsParameter(MethodParameter param) {
        return param.hasParameterAnnotation(CurrentUser.class);
    }
    public Object resolveArgument(MethodParameter param, ModelAndViewContainer mavContainer,
                                   NativeWebRequest webRequest, WebDataBinderFactory binderFactory) {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        return userRepository.findByUsername(auth.getName()).orElseThrow();
    }
}
// registered via WebMvcConfigurer.addArgumentResolvers(...)
```
This eliminates repetitive `SecurityContextHolder` lookups scattered across controllers, keeping controller methods focused on business logic with clean, self-documenting signatures.

---

### 9. What's `HttpMessageConverter`, and how does Spring decide which one to use for a given request/response?
`HttpMessageConverter<T>` handles the actual serialization/deserialization between Java objects and the HTTP body — `MappingJackson2HttpMessageConverter` for JSON, `Jaxb2RootElementHttpMessageConverter` for XML, `StringHttpMessageConverter` for plain text, etc. Selection happens via **content negotiation**: for responses, Spring inspects the request's `Accept` header (and the method's `produces` attribute) to pick a converter that can write that media type; for requests, it inspects `Content-Type` to pick a converter that can read it. If no converter supports the requested type, you get a `406 Not Acceptable` (response) or `415 Unsupported Media Type` (request).

---

### 10. How would you write a custom `HttpMessageConverter` — for example, to support a proprietary CSV request/response format?
```java
public class CsvHttpMessageConverter extends AbstractHttpMessageConverter<List<?>> {
    public CsvHttpMessageConverter() { super(MediaType.valueOf("text/csv")); }
    protected boolean supports(Class<?> clazz) { return List.class.isAssignableFrom(clazz); }
    protected void writeInternal(List<?> list, HttpOutputMessage output) throws IOException {
        // write list as CSV to output.getBody()
    }
    protected List<?> readInternal(Class<?> clazz, HttpInputMessage input) throws IOException {
        // parse CSV from input.getBody()
    }
}
// registered via WebMvcConfigurer.extendMessageConverters(...)
```
Once registered, controllers just declare `produces = "text/csv"` / `consumes = "text/csv"` and return normal Java objects — the conversion complexity is fully centralized rather than manually building CSV strings in every controller that needs it.

---

## Section 2: REST API Design Principles

### 11. What actually makes an API "RESTful," beyond just "it uses HTTP and JSON"?
Roy Fielding's original constraints: statelessness (each request contains all context needed, no server-side session state), a uniform interface (resources identified by URIs, manipulated through standard representations), client-server separation, cacheability (responses explicitly indicate if/how they can be cached), a layered system, and — the constraint almost everyone skips — HATEOAS (responses include hypermedia links describing available next actions). **Honest senior answer:** the vast majority of "REST APIs" in production are more accurately "HTTP+JSON APIs" that violate strict REST constraints (especially HATEOAS) — and that's usually a pragmatic, correct trade-off, not a failure, as long as you can articulate *why* you diverged rather than not knowing you did.

---

### 12. What's the correct HTTP status code for each of these scenarios, and why do people commonly get them wrong: successful DELETE, successful resource creation, validation failure, and "resource exists but user lacks permission"?
- Successful DELETE → `204 No Content` (no body needed) — commonly mistaken as `200 OK` with an empty body, which is technically valid but less precise.
- Successful creation (POST) → `201 Created`, with a `Location` header pointing to the new resource — very commonly just returns `200 OK`, losing the discoverability benefit of the `Location` header.
- Validation failure → `400 Bad Request` — sometimes wrongly returned as `422 Unprocessable Entity`; the actual distinction (per spec) is `400` for malformed/unparseable request syntax, `422` for syntactically valid but semantically invalid data (e.g., valid JSON but a business rule violation) — many teams don't consistently distinguish these.
- Resource exists but unauthorized → debated between `403 Forbidden` (reveals existence) and `404 Not Found` (hides existence) — see the Security guide's Q40 on this exact trade-off; there's no universally "correct" answer, it's a deliberate information-disclosure decision.

---

### 13. How would you design pagination for a REST API returning potentially millions of records, and what's wrong with naive offset-based pagination at scale?
Naive `?page=50&size=20` (offset-based) requires the database to scan and discard all preceding rows to reach the offset — this gets progressively slower as the offset grows, and is unstable if rows are inserted/deleted between page requests (causing skipped or duplicated results). **Cursor-based (keyset) pagination** is the scalable alternative:
```
GET /orders?limit=20&cursor=eyJpZCI6MTIzNDV9
```
where the cursor encodes the last seen sort key (e.g., an ID or timestamp), and the query becomes `WHERE id > :lastId ORDER BY id LIMIT 20` — constant-time regardless of how deep into the dataset you are, and stable against concurrent inserts, at the cost of not supporting "jump to page 50" random access.

---

### 14. What's the difference between PUT and PATCH, and what's a common real-world bug caused by confusing them?
`PUT` is defined as a full resource **replacement** — the request body should represent the complete desired state of the resource, and any fields omitted are implicitly meant to be cleared/reset to default. `PATCH` is a **partial update** — only the fields present in the request body are modified, everything else is left untouched. **Common real bug:** a client sends a `PUT` with only a subset of fields (intending a partial update), and the naive server-side handler that does `orderRepository.save(request.toEntity())` ends up nulling out every field the client didn't include, silently corrupting data — this is a classic case where the HTTP verb semantics matter functionally, not just stylistically.

---

### 15. Should DELETE and PUT be idempotent, and how do you actually guarantee idempotency for a payment/order-creation POST endpoint (which is inherently non-idempotent by the HTTP spec)?
Per spec, `GET`, `PUT`, `DELETE`, `HEAD` should be idempotent (repeating the same request multiple times has the same effect as once); `POST` is explicitly *not* required to be idempotent. For operations like payments where a client retry (due to a timeout, not knowing if the first request actually succeeded) must not double-charge, the standard pattern is an **idempotency key**:
```
POST /payments
Idempotency-Key: 7d8f3a2e-...
```
The server stores the key alongside the result of the first successful processing; if the same key arrives again, it returns the cached original result instead of reprocessing — this is how Stripe and most payment APIs handle safe retries of an inherently non-idempotent operation.

---

### 16. How do you design REST APIs to support optimistic concurrency control (preventing lost updates when two clients edit the same resource)?
Use the `ETag` / `If-Match` header pair (an HTTP-native mechanism, versus the JPA-specific `@Version` field discussed in the Boot guide, though they're often implemented together):
```
GET /orders/123 → response includes ETag: "v3"
PUT /orders/123
If-Match: "v3"
```
If the resource has since changed (ETag no longer matches), the server returns `412 Precondition Failed` instead of silently overwriting a newer version — this pushes conflict detection to the HTTP layer itself, making it visible and standard across any client, not just ones aware of an internal `version` field in the JSON body.

---

### 17. What's content negotiation, and how would you support both JSON and XML responses for the same endpoint based on client preference?
```java
@GetMapping(value = "/orders/{id}", produces = { MediaType.APPLICATION_JSON_VALUE, MediaType.APPLICATION_XML_VALUE })
public Order getOrder(@PathVariable Long id) { ... }
```
Spring inspects the request's `Accept` header and picks the matching `HttpMessageConverter` (Jackson for JSON, JAXB for XML) automatically — no branching logic needed in the controller itself. **Senior nuance:** by default Spring MVC also supports a `format` query parameter or URL suffix (`.json`/`.xml`) fallback for content negotiation, which is often disabled deliberately in modern APIs since it conflicts with clean URI design and can create ambiguity/security surface (URL-suffix-based negotiation was linked to some historical vulnerabilities).

---

### 18. How would you version a public REST API in a way that doesn't break existing clients when introducing a breaking change?
Beyond the URI-vs-header trade-off already covered (see Boot guide Q36), the deeper senior-level answer: version at the *resource representation* level, not the whole API — most changes aren't actually breaking for most endpoints, so versioning the entire API (`/v1` → `/v2` for everything) forces unnecessary client migration work. A more surgical approach uses per-resource media type versioning (`Accept: application/vnd.company.order.v2+json`) so only clients actually consuming the changed resource need to opt into the new version, while everything else keeps working against v1 indefinitely.

---

### 19. What's the difference between a "thin" DTO-per-endpoint approach and directly exposing JPA entities as REST response bodies — and why is exposing entities directly considered risky?
Directly returning `@Entity` objects couples your public API contract to your internal database schema — a column rename/refactor for internal reasons becomes an accidental breaking API change for external consumers. It also risks accidentally serializing lazy-loaded associations (triggering N+1 queries during JSON serialization, or `LazyInitializationException` if the session's already closed) and can leak sensitive fields (password hashes, internal audit columns) that happen to be entity fields but were never meant to be public. **Standard practice:** always map entities to explicit DTOs/records at the controller boundary (via MapStruct, manual mapping, or projections), keeping the API contract and the persistence model independently evolvable.

---

### 20. How do you design REST error responses consistently across an API, and what's the RFC 7807 `ProblemDetail` standard Spring Boot 3+ supports natively?
```java
@ExceptionHandler(OrderNotFoundException.class)
public ProblemDetail handleNotFound(OrderNotFoundException ex) {
    ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.NOT_FOUND);
    problem.setTitle("Order Not Found");
    problem.setDetail(ex.getMessage());
    problem.setProperty("orderId", ex.getOrderId());
    return problem;
}
```
This produces a standardized `application/problem+json` body (`type`, `title`, `status`, `detail`, `instance`, plus custom extension properties) instead of every team inventing their own ad-hoc error JSON shape — valuable specifically because it lets API consumers write one generic error-parsing routine that works consistently across every endpoint and, ideally, across every service in an organization that adopts the same standard.

---

## Section 3: Validation, Error Handling & Exception Management

### 21. How does `@Valid` combined with Bean Validation actually integrate into the Spring MVC pipeline — what happens step by step when validation fails?
`@Valid` on a `@RequestBody` parameter tells the `RequestResponseBodyMethodProcessor` (a `HandlerMethodArgumentResolver`) to run the deserialized object through a `Validator` (backed by Hibernate Validator, the default JSR-380 implementation) immediately after deserialization but before the controller method body executes. If validation fails, it throws `MethodArgumentNotValidException` *before* your controller method ever runs — meaning your business logic never even sees invalid data, and the exception must be caught centrally (typically in a `@RestControllerAdvice`) to shape the actual error response.

---

### 22. How would you implement custom, cross-field validation — for example, "endDate must be after startDate" — that a single-field `@NotNull`/`@Min` annotation can't express?
```java
@Target(TYPE) @Retention(RUNTIME) @Constraint(validatedBy = DateRangeValidator.class)
public @interface ValidDateRange { String message() default "endDate must be after startDate"; ... }

public class DateRangeValidator implements ConstraintValidator<ValidDateRange, BookingRequest> {
    public boolean isValid(BookingRequest req, ConstraintValidatorContext ctx) {
        return req.endDate().isAfter(req.startDate());
    }
}

@ValidDateRange
public record BookingRequest(LocalDate startDate, LocalDate endDate) {}
```
Class-level custom constraints like this are the standard JSR-380 pattern for validation logic spanning multiple fields, keeping the rule declarative and reusable rather than manually checking it inside every controller method that accepts a `BookingRequest`.

---

### 23. What's the difference between `@Validated` and `@Valid`, and why does it matter for validating `@RequestParam`/`@PathVariable` (not just request bodies)?
`@Valid` (JSR-380 standard) works on request bodies and nested object graphs. `@Validated` (Spring-specific) additionally supports **method-level** validation of simple parameters like `@RequestParam`/`@PathVariable`, and supports validation groups. To validate a plain query parameter:
```java
@Validated
@RestController
public class OrderController {
    @GetMapping("/orders")
    public List<Order> search(@RequestParam @Min(1) int page) { ... }
}
```
Requires `@Validated` at the **class** level (not the method) — a common gotcha is putting `@Validated` on the method instead, which silently doesn't trigger the parameter-level constraint checking at all.

---

### 24. How do you shape a validation error response to return field-level details (which field failed, and why) rather than a generic 400 message?
```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<Map<String, String>> handleValidation(MethodArgumentNotValidException ex) {
    Map<String, String> errors = new HashMap<>();
    ex.getBindingResult().getFieldErrors()
        .forEach(err -> errors.put(err.getField(), err.getDefaultMessage()));
    return ResponseEntity.badRequest().body(errors);
}
```
`BindingResult` (accessible via the exception) holds every individual field violation, not just the first one — returning all of them in one response lets a frontend highlight every invalid field at once, rather than the poor UX of a user fixing one error only to discover another on the next submission.

---

### 25. What's the risk of a single, giant `@RestControllerAdvice` catching every exception type in a large codebase, and how would you structure it better at scale?
A single monolithic advice class becomes a merge-conflict hotspot and a place where unrelated teams' exception-handling logic gets tangled together, and it's easy to accidentally make handlers too broad (catching `Exception.class` generically) masking bugs that should actually surface as 500s during development. **Better structure at scale:** split `@RestControllerAdvice` classes by domain/bounded-context (each owned by the team responsible for that domain's exceptions), and use `@RestControllerAdvice(basePackages = "com.company.orders")` to scope which controllers each advice actually applies to, rather than one advice class implicitly governing the entire application.

---

### 26. How would you avoid leaking internal implementation details (stack traces, SQL exceptions, internal class names) in error responses while still logging full details server-side?
```java
@ExceptionHandler(Exception.class)
public ProblemDetail handleUnexpected(Exception ex) {
    String errorId = UUID.randomUUID().toString();
    log.error("Unexpected error [{}]", errorId, ex); // full stack trace logged internally
    ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.INTERNAL_SERVER_ERROR);
    problem.setDetail("An unexpected error occurred. Reference: " + errorId);
    return problem; // no stack trace, no internal exception message exposed
}
```
The correlation/error ID pattern lets support/engineering trace a specific user-reported incident back to the exact log entry with full detail, without ever exposing internals (which could aid an attacker probing for stack-trace-revealed library versions, or simply confuse/alarm end users) in the actual HTTP response.

---

## Section 4: Async, Reactive & Performance

### 27. What's the difference between a traditional blocking `@Controller` and returning `Callable`/`DeferredResult`/`CompletableFuture` from a controller method — and when does this actually matter for throughput?
A normal controller method holds a servlet container thread for the entire duration of request processing, including any slow I/O (external API calls, slow DB queries) — under load, this exhausts the thread pool (typically ~200 threads in Tomcat by default), causing new requests to queue even though the CPU itself is mostly idle waiting on I/O. Returning `CompletableFuture<Order>` (or `Callable`/`DeferredResult`) releases the container thread back to the pool while the async work completes elsewhere, only re-acquiring a thread to write the response once the result is ready — this matters specifically under high concurrency with I/O-bound (not CPU-bound) workloads; for CPU-bound work or low-traffic internal services, the added complexity usually isn't worth it.

---

### 28. When would you reach for Spring WebFlux (reactive) instead of traditional Spring MVC, and what's the honest trade-off?
WebFlux uses a small, fixed number of event-loop threads (Netty by default) handling many concurrent requests non-blockingly, versus MVC's thread-per-request model — genuinely beneficial when you have very high concurrency with I/O-bound workloads (many slow downstream calls per request) where thread-per-request would need an impractically large thread pool. **Honest trade-off senior candidates should raise unprompted:** reactive programming has a steep learning curve, makes debugging/stack traces harder to read, and the benefit *evaporates* if any part of your call chain uses a blocking library (a JDBC driver without R2DBC support, for example) — mixing blocking calls into a reactive pipeline can silently starve the small event-loop thread pool, making performance *worse* than plain MVC. Don't adopt WebFlux "because reactive is modern" without a genuine end-to-end non-blocking stack and a real concurrency problem it solves.

---

### 29. How would you implement server-sent events (SSE) for real-time updates (e.g., order status) from a Spring MVC controller?
```java
@GetMapping(value = "/orders/{id}/status-stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public SseEmitter streamStatus(@PathVariable Long id) {
    SseEmitter emitter = new SseEmitter(Duration.ofMinutes(10).toMillis());
    orderStatusPublisher.subscribe(id, status -> {
        try { emitter.send(status); } catch (IOException e) { emitter.completeWithError(e); }
    });
    return emitter;
}
```
`SseEmitter` keeps the HTTP connection open and pushes events as they occur, without the client needing to poll — appropriate for simple one-directional server-to-client streaming; for bidirectional real-time communication (chat, collaborative editing), WebSocket (via `spring-boot-starter-websocket`) is the better fit since SSE is inherently one-way.

---

### 30. What's the danger of returning large result sets directly from a REST endpoint (e.g., exporting 500,000 rows as JSON), and how would you handle it properly?
Loading the entire result set into memory as a `List<T>` before serializing risks `OutOfMemoryError` under load and creates a long-held, memory-heavy request that degrades overall service health. **Proper approach:** stream the response using `StreamingResponseBody` (writes chunks directly to the output stream as data becomes available, never holding the full result in memory) combined with a streaming database cursor/`Stream<T>` from the repository layer, rather than `findAll()` materializing everything into a `List` first:
```java
@GetMapping("/orders/export")
public ResponseEntity<StreamingResponseBody> export() {
    StreamingResponseBody body = out -> {
        try (Stream<Order> orders = orderRepository.streamAll()) {
            orders.forEach(order -> writeJsonLine(out, order));
        }
    };
    return ResponseEntity.ok().body(body);
}
```

---

## Section 5: Testing REST APIs

### 31. What's the difference between `MockMvc` and `TestRestTemplate`/`WebTestClient` for testing a Spring MVC application, and when would you use each?
`MockMvc` (used with `@WebMvcTest` or `@SpringBootTest(webEnvironment = MOCK)`) simulates the servlet request/response cycle **without** starting a real HTTP server — faster, and lets you assert directly against `HandlerMethod` internals if needed. `TestRestTemplate`/`WebTestClient` (used with `@SpringBootTest(webEnvironment = RANDOM_PORT)`) start an actual embedded server and make real HTTP calls over the network — slower, but genuinely exercises the full stack including filters, actual serialization over the wire, and any servlet-container-specific behavior that `MockMvc`'s simulation might not perfectly replicate. **Practical rule:** default to `MockMvc` for most controller tests (fast feedback), reserve real-HTTP tests for scenarios where you specifically need to validate true end-to-end behavior (e.g., testing actual HTTP client library interop, or container-level filter behavior).

---

### 32. How would you test that a controller correctly returns `201 Created` with a proper `Location` header for a POST endpoint?
```java
@Test
void shouldReturn201WithLocationHeader() throws Exception {
    mockMvc.perform(post("/orders")
            .contentType(MediaType.APPLICATION_JSON)
            .content("{\"item\":\"Widget\",\"qty\":2}"))
        .andExpect(status().isCreated())
        .andExpect(header().string("Location", matchesPattern("/orders/\\d+")));
}
```
This kind of assertion catches a very common real bug: developers who correctly return the created object but forget the `Location` header entirely (or hardcode a stale/wrong URI pattern), which quietly breaks any client relying on that header to fetch the newly created resource.

---

### 33. How would you write a contract test to ensure your REST API doesn't accidentally break a consuming client's expectations, without both teams' full codebases running together?
Consumer-Driven Contract testing (typically via **Spring Cloud Contract** or **Pact**): the consumer team defines expectations of the API's response shape as a contract file; the provider's build pipeline runs those contract tests against the actual API implementation on every change, failing the build immediately if a change would break an existing consumer's expectations — without either team needing to spin up the other's full service for a true end-to-end integration test. This is the standard senior-level answer to "how do you prevent breaking changes across microservice boundaries" without resorting to slow, brittle full-system integration tests for every API change.

---

### 34. How do you test content negotiation — e.g., that the same endpoint correctly returns JSON when `Accept: application/json` is sent and XML when `Accept: application/xml` is sent?
```java
@Test
void shouldReturnXmlWhenRequested() throws Exception {
    mockMvc.perform(get("/orders/1").accept(MediaType.APPLICATION_XML))
        .andExpect(status().isOk())
        .andExpect(content().contentType(MediaType.APPLICATION_XML));
}
```
Explicitly testing both accepted media types (rather than just the default JSON path) catches misconfiguration where a new `HttpMessageConverter` or a change to `produces` accidentally breaks a less-frequently-tested content type that a legacy client still depends on.

---

### 35. How would you test error handling — specifically, that your `@RestControllerAdvice` correctly translates a domain exception into the right HTTP status and body shape?
```java
@Test
void shouldReturn404WithProblemDetailForMissingOrder() throws Exception {
    when(orderService.findById(999L)).thenThrow(new OrderNotFoundException(999L));
    mockMvc.perform(get("/orders/999"))
        .andExpect(status().isNotFound())
        .andExpect(jsonPath("$.title").value("Order Not Found"))
        .andExpect(jsonPath("$.detail").value(containsString("999")));
}
```
Testing the exception-handling path explicitly (not just the happy path) is frequently skipped in real codebases, yet it's exactly the path most likely to have subtle bugs — wrong status codes, leaked internal messages, or inconsistent error shapes across different exception types — that only surface once real users start hitting error conditions in production.

---

## Section 6: Real-World Architecture & Design Judgment

### 36. How would you design an API gateway layer's relationship to individual Spring Boot microservices — what belongs at the gateway vs. in each service?
Gateway-level concerns (via Spring Cloud Gateway or similar): coarse-grained routing, rate limiting, TLS termination, request/response logging, and often authentication token validation as a first line of defense. Service-level concerns: business-logic authorization (object/resource-level checks the gateway can't know about), input validation specific to that service's domain, and detailed business error handling. **Common design mistake to call out:** putting so much logic in the gateway that it becomes a distributed monolith bottleneck, or conversely putting zero cross-cutting concerns at the gateway and duplicating rate-limiting/auth logic identically across every microservice — the right balance is coarse/uniform concerns at the gateway, fine-grained/domain-specific concerns in each service.

---

### 37. How would you handle backward-compatible API evolution when you need to rename a field in a JSON response that existing mobile app clients (which you can't force-update) depend on?
Never rename in place — add the new field alongside the old one, populate both with the same value, and deprecate the old field with a sunset timeline communicated to consumers (often via a `Deprecation`/`Sunset` HTTP header per the emerging IETF draft standard). Only remove the old field once you have telemetry showing zero/negligible traffic still using it (e.g., checked via API gateway access logs analyzing actual field usage, or version-based client analytics), which for mobile apps with slow update adoption can mean supporting the old field for months to years — a purely technical "just rename it" answer misses the real-world client-update-lag constraint that makes this a genuinely hard problem in practice.

---

### 38. What's the trade-off between designing a REST API around resources ("nouns," e.g., `/orders/{id}/cancel` as `POST`) versus actions ("verbs," e.g., `POST /cancelOrder`)?
Pure REST favors resource-oriented URIs even for actions that don't map cleanly to CRUD — modeling "cancel" as a sub-resource state transition (`POST /orders/{id}/cancellations` creating a new "cancellation" resource, or `PATCH /orders/{id}` changing `status` to `CANCELLED`) rather than an RPC-style verb endpoint. **Honest, pragmatic senior take:** strict resource modeling for every action can become awkward and unintuitive for genuinely action-oriented operations (sending an email, triggering a batch job) — many well-designed production APIs pragmatically mix resource-oriented CRUD for actual data resources with a small number of clearly-named action endpoints for genuine commands, rather than forcing every operation into artificial noun-based modeling for ideological purity.

---

### 39. How would you design idempotent, safe bulk operations (e.g., "update the status of 10,000 orders") in a REST API without a single request timing out or partially failing silently?
Model it as an asynchronous job resource rather than a single synchronous request: `POST /bulk-operations` returns `202 Accepted` immediately with a `Location` header pointing to a job-status resource (`/bulk-operations/{jobId}`), which the client polls (or receives a webhook callback for) to check progress/completion and see a per-item success/failure breakdown. This avoids client-side timeouts on a request that might legitimately take minutes, and — critically — makes partial failure explicit and inspectable (which of the 10,000 orders succeeded vs. failed and why) rather than an all-or-nothing synchronous response that either fully succeeds or leaves the client unsure what actually happened.

---

### 40. If asked to review a colleague's REST API design in an interview and it uses `GET` requests with a request body to pass complex search filters, what would you flag, and what would you suggest instead?
Flag it because `GET` request bodies are explicitly discouraged by the HTTP spec — many HTTP clients, proxies, caching layers, and load balancers silently strip or ignore `GET` bodies entirely, making this pattern unreliable across the real infrastructure a request actually travels through, not just a stylistic REST purity concern. **Better alternatives:** either encode filters as query parameters (fine for simple/shallow filter sets), or — for genuinely complex search criteria that don't fit cleanly in a query string — model search as a `POST` to a dedicated `/orders/search` endpoint (a "search resource" rather than abusing `GET` semantics), accepting that this technically isn't idempotent-cacheable in the strict REST sense but is far more interoperable in practice.

---

## How to Use This Guide
The pattern across all four guides in this series (Boot, Core, Security, MVC/REST) is the same: senior interviews reward understanding *why* a mechanism exists and what breaks when you use it incorrectly, not reciting what an annotation does. For each answer here, try to connect it to a real bug or design decision you've actually made — that's what holds up under a "okay, but what if..." follow-up.