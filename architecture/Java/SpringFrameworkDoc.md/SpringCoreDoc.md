# 50 Spring Core Interview Questions & Answers
### For Developers with 10+ Years of Experience

This skips "what is IoC?" 101-level material and focuses on the internals, trade-offs, and production-relevant nuances a senior candidate is expected to reason about.

---

## Section 1: IoC Container & Bean Lifecycle

### 1. What's the actual difference between `BeanFactory` and `ApplicationContext`?
`BeanFactory` is the root interface — lazy, minimal, bean instantiation only. `ApplicationContext` extends it and adds eager singleton pre-instantiation, event publishing (`ApplicationEventPublisher`), internationalization (`MessageSource`), AOP integration, and environment abstraction. In practice, nobody uses raw `BeanFactory` directly anymore — but interviewers ask this to check you understand the container hierarchy, not just that "ApplicationContext is what Spring Boot uses."

---

### 2. Walk through the full bean lifecycle, in order.
1. Instantiate (constructor call)
2. Populate properties (dependency injection)
3. `Aware` interfaces called (`BeanNameAware`, `ApplicationContextAware`, etc.)
4. `BeanPostProcessor.postProcessBeforeInitialization()`
5. `@PostConstruct` / `InitializingBean.afterPropertiesSet()` / custom `init-method`
6. `BeanPostProcessor.postProcessAfterInitialization()` — **this is where AOP proxies get created**
7. Bean is ready for use
8. On shutdown: `@PreDestroy` / `DisposableBean.destroy()` / custom `destroy-method`

**Why step 6 matters in interviews:** it explains why a `@Transactional` or `@Async` bean you get injected elsewhere is actually a proxy, not the raw object — the proxy is created *after* initialization, wrapping the real bean.

---

### 3. What's a `BeanPostProcessor` and give a real example of when you'd write one.
It's an extension point that intercepts every bean right after instantiation, before and after initialization callbacks — letting you modify or wrap beans globally without touching their source code.

**Example:** a custom `BeanPostProcessor` that scans for a custom `@Auditable` annotation and wraps matching beans in a proxy that logs every method call — this is roughly how Spring's own `@Transactional`/`@Async` AOP support is implemented under the hood.

---

### 4. What's a `BeanFactoryPostProcessor`, and how is it different from a `BeanPostProcessor`?
`BeanFactoryPostProcessor` runs *before* any beans are instantiated — it operates on `BeanDefinition` metadata (e.g., modifying property values, bean class, scope) rather than actual bean instances. `PropertySourcesPlaceholderConfigurer` (resolves `${...}` placeholders) is a classic built-in example. `BeanPostProcessor`, by contrast, works on live bean instances during initialization.

**Rule of thumb interviewers want:** "Factory" post-processor = metadata/definitions, before instantiation. "Bean" post-processor = actual objects, during instantiation.

---

### 5. Explain the difference between singleton scope in Spring vs. the classic GoF Singleton pattern.
GoF Singleton = one instance per JVM (enforced via private constructor + static instance). Spring singleton = one instance **per `ApplicationContext`**, not per JVM. If you spin up two contexts in the same JVM (common in tests, or multi-module apps), you get two separate "singleton" instances of the same class. This distinction trips people up in test isolation issues.

---

### 6. What bean scopes exist beyond singleton and prototype, and when would you use them?
- `request` — one instance per HTTP request (web-aware contexts only)
- `session` — one instance per HTTP session
- `application` — one per `ServletContext`
- `websocket` — one per WebSocket session

**Real example:** a `ShoppingCart` bean scoped to `session` so each user gets their own cart instance without manually managing a map keyed by session ID.

---

### 7. Why does injecting a `prototype`-scoped bean into a `singleton`-scoped bean not behave the way people expect?
The singleton is only instantiated once, so its dependencies are injected once — meaning the "prototype" bean effectively becomes a singleton *from that injection point's perspective*, since Spring doesn't re-resolve it on every method call.

**Fix:** use a `ObjectFactory<T>`, `Provider<T>` (JSR-330), or a lookup-method injection (`@Lookup`) so a fresh prototype instance is fetched each time it's actually needed:
```java
@Lookup
public abstract PrototypeBean getPrototypeBean();
```

---

### 8. What's the difference between constructor injection and field injection, and why do senior teams almost always mandate constructor injection?
Field injection (`@Autowired` on a field) hides dependencies, allows partially-constructed objects (nothing stops you from instantiating the class manually without DI and getting NPEs), and makes unit testing without a Spring context painful. Constructor injection makes dependencies explicit, enables `final` fields (immutability), fails fast at construction time if a dependency is missing, and plays well with plain `new MyClass(dep1, dep2)` in unit tests without any mocking framework magic.

```java
@Service
public class OrderService {
    private final PaymentClient paymentClient;
    public OrderService(PaymentClient paymentClient) { this.paymentClient = paymentClient; }
}
```

---

### 9. How does Spring resolve circular dependencies between beans, and when does it fail?
For singleton beans with setter/field injection, Spring resolves circular references using a three-level cache of early bean references — exposing a not-fully-initialized bean reference before its own initialization completes. **Constructor injection circular dependencies cannot be resolved** — Spring throws `BeanCurrentlyInCreationException`, because there's no way to hand back a partially-constructed object through a constructor argument.

**Senior-level takeaway:** if you hit a circular dependency error, the fix isn't "switch to field injection to make the error disappear" — it's almost always a sign of poor separation of concerns; refactor by extracting a shared interface or introducing an event-based decoupling instead.

---

### 10. What's the purpose of `@Lazy`, and what's a real scenario where you'd use it?
`@Lazy` defers bean instantiation until first use instead of at context startup. Real scenario: a bean that establishes an expensive/optional external connection (e.g., a legacy SOAP client used by only 1% of code paths) — marking it `@Lazy` avoids slowing down every application startup and avoids failing fast if that dependency is temporarily unavailable but unused in most requests.

---

## Section 2: Dependency Injection Nuances

### 11. If you have three implementations of an interface, how do you inject a specific one — and how do you inject *all* of them?
Specific one: `@Qualifier("specificBeanName")` at the injection point, or `@Primary` on the preferred implementation.
All of them:
```java
@Autowired
private List<NotificationSender> senders; // injects all beans implementing the interface, ordered by @Order
```
**Real use case:** a `CompositeNotificationService` that loops through all `NotificationSender` implementations (Email, SMS, Push) and calls each — new channels get picked up automatically just by adding a new `@Component` implementing the interface, no wiring changes needed.

---

### 12. What does `@Order` actually control, and where does it *not* apply?
`@Order` (or `Ordered` interface) controls the sequence in which beans appear in an injected `List<T>` or `Ordered`-aware collections, and the order `BeanPostProcessor`s / AOP advice chains execute. It does **not** control bean instantiation order in the container generally — that's driven by dependency graph resolution, not `@Order`. A common interview trap: assuming `@Order` controls "which bean initializes first," which it doesn't.

---

### 13. Explain `@Primary` vs `@Qualifier` — when would using both together actually make sense?
`@Primary` sets a *default* winner when multiple candidates exist and no qualifier is specified. `@Qualifier` is explicit, at the injection site. You'd use both when you have one "default" implementation most consumers should get automatically (`@Primary`), while a handful of specific consumers need to override it explicitly (`@Qualifier`) — e.g., a `PrimaryDataSource` marked `@Primary` for most repositories, with a reporting module explicitly qualifying a `ReplicaDataSource`.

---

### 14. What's the difference between `@Resource` and `@Autowired`?
`@Autowired` (Spring-specific) resolves **by type** first, falling back to name for disambiguation. `@Resource` (JSR-250, jakarta.annotation) resolves **by name** first, falling back to type. This matters when you have multiple beans of the same type with different names — `@Resource(name="specificBean")` is more predictable/explicit in that scenario, and it's also the more "portable" (non-Spring-specific) annotation for code that might migrate to a different DI container.

---

### 15. How do you conditionally wire different bean implementations based on environment/profile?
```java
@Service
@Profile("prod")
public class RealPaymentGateway implements PaymentGateway { ... }

@Service
@Profile("!prod")
public class MockPaymentGateway implements PaymentGateway { ... }
```
Activated via `spring.profiles.active=prod`. Common real scenario: swapping real third-party integrations (payment gateways, SMS providers) for stub implementations in dev/test environments without touching business logic code.

---

### 16. What's the risk of using `@Autowired(required = false)`, and what's the better alternative in modern Spring?
It silently allows `null` dependencies, pushing NPE risk deep into business logic instead of failing fast at startup — making bugs harder to trace. The better modern approach: use `Optional<T>` in the constructor parameter, which is self-documenting about optionality and forces the consumer to explicitly handle the empty case:
```java
public MyService(Optional<FeatureFlagClient> flagClient) {
    this.flagClient = flagClient.orElse(new NoOpFlagClient());
}
```

---

### 17. Explain how `ObjectProvider<T>` differs from directly injecting `T`, and when it's genuinely useful.
`ObjectProvider<T>` (Spring's enhanced version of JSR-330's `Provider<T>`) defers bean lookup — you get a handle, not the bean itself, and can call `.getIfAvailable()`, `.getIfUnique()`, or `.orderedStream()`. Useful when: the dependency might not exist yet at wiring time (avoiding circular dependency issues), when you want to gracefully handle "zero or one" bean scenarios without throwing, or you need to iterate multiple candidates lazily.

---

### 18. How does Spring decide which constructor to use for dependency injection if a class has multiple constructors?
If there's a single constructor, Spring uses it automatically (implicit autowiring, no annotation needed since Spring 4.3+ for single-constructor classes). With multiple constructors, you must explicitly mark exactly one with `@Autowired`. Omitting this with multiple constructors throws an ambiguous-constructor exception at startup — a good, fail-fast behavior for catching misconfiguration early.

---

### 19. What's the difference between XML-based configuration, Java-based `@Configuration`, and component scanning — and is XML config actually dead?
XML config is largely legacy — verbose, no compile-time safety, but still occasionally seen in old enterprise codebases with hundreds of bean definitions not worth migrating. Java `@Configuration` gives compile-time type safety and refactoring support. Component scanning (`@Component` + `@ComponentScan`) is the most concise but implicit — harder to see the full wiring picture in one place. **Honest senior answer:** most modern codebases mix component scanning for application beans with explicit `@Configuration`/`@Bean` for third-party library beans you don't own/can't annotate.

---

### 20. How would you inject a value from `application.yml` directly without `@ConfigurationProperties`?
```java
@Value("${app.retry.max-attempts:3}")
private int maxAttempts;
```
The `:3` provides a default if the property is missing. **Senior-level caveat to raise:** `@Value` doesn't fail fast if the property is genuinely required and missing (silently uses the default, or in some cases throws only at first access) — for required config, `@ConfigurationProperties` with validation annotations (`@NotNull`) is more robust since it fails at startup, not at first use.

---

## Section 3: AOP (Aspect-Oriented Programming)

### 21. What's the fundamental difference between Spring AOP and full AspectJ?
Spring AOP is **proxy-based** — it only works for method calls that go through a Spring-managed bean proxy (public methods, called externally through the container). It can't intercept private methods, constructor calls, or field access, and self-invocation bypasses it entirely (see Q23 in the Boot set). Full AspectJ uses compile-time or load-time bytecode weaving — it intercepts anything, anywhere, at the cost of a more complex build setup. **Rule of thumb given in interviews:** Spring AOP covers 95% of real use cases (logging, transactions, security, caching); reach for full AspectJ only when you truly need to intercept non-Spring-managed code or private methods.

---

### 22. JDK dynamic proxies vs. CGLIB proxies — how does Spring choose, and why does it matter?
If the target class implements at least one interface, Spring defaults to a JDK dynamic proxy (implements the same interfaces). If it doesn't, Spring falls back to CGLIB (subclasses the concrete class at runtime). **Why it matters practically:** CGLIB can't proxy `final` classes or `final` methods (the subclass can't override them, so the aspect silently never applies) — this is a classic silent-bug source when someone marks a `@Service` class `final` for "best practice" and their `@Transactional` methods stop working with no error.

---

### 23. Write a simple `@Around` advice that measures method execution time.
```java
@Aspect
@Component
public class PerformanceAspect {
    @Around("@annotation(Timed)")
    public Object measure(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.nanoTime();
        try {
            return pjp.proceed();
        } finally {
            long elapsed = (System.nanoTime() - start) / 1_000_000;
            log.info("{} took {}ms", pjp.getSignature(), elapsed);
        }
    }
}
```
`ProceedingJoinPoint` is unique to `@Around` — it's the only advice type that lets you control *whether and when* the underlying method actually runs (skip it, retry it, modify args/return value).

---

### 24. What's the execution order when multiple aspects apply to the same method?
Controlled by `@Order` on the aspect classes (lower value = higher precedence, runs "outer" — first in, last out, like a call stack). Without explicit ordering, the order is undefined/non-deterministic in older Spring versions, which is a real production bug source when, say, a security-check aspect and a logging aspect both apply and their relative order actually matters (you want security to reject *before* logging captures sensitive request data).

---

### 25. Explain pointcut expressions — write one that matches all public methods in any class under `com.company.service` annotated with `@Loggable`.
```java
@Pointcut("execution(public * com.company.service..*(..)) && @annotation(com.company.annotation.Loggable)")
public void loggableServiceMethods() {}
```
`execution(...)` matches by method signature pattern; `..` after the package means "package and all sub-packages"; `@annotation(...)` adds an additional filter requiring the method to carry that annotation. Combining pointcuts (`&&`, `||`, `!`) lets you compose precise, reusable matching rules instead of one giant regex-like expression.

---

## Section 4: Context, Events & Environment

### 26. How would you implement decoupled communication between two unrelated services using Spring's built-in mechanisms — without a message broker?
Application events:
```java
public record OrderPlacedEvent(Long orderId) {}

@Service
public class OrderService {
    private final ApplicationEventPublisher publisher;
    public void placeOrder(Order order) {
        // ... save order
        publisher.publishEvent(new OrderPlacedEvent(order.getId()));
    }
}

@Component
public class InventoryListener {
    @EventListener
    public void onOrderPlaced(OrderPlacedEvent event) { reserveStock(event.orderId()); }
}
```
This decouples `OrderService` from needing any direct reference to inventory logic — new listeners can be added without touching the publisher at all.

---

### 27. What's the difference between `@EventListener` and `@TransactionalEventListener`, and why does that distinction matter in practice?
`@EventListener` fires synchronously, immediately, within the same transaction as the publishing code — meaning if the transaction later rolls back, any side effects the listener already triggered (e.g., sending an email) can't be undone. `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` defers execution until the enclosing transaction successfully commits — critical for anything with an external, non-transactional side effect (emails, webhooks, cache invalidation) to avoid acting on data that ultimately never got persisted.

---

### 28. Are Spring application events synchronous or asynchronous by default, and how would you make a specific listener async?
Synchronous by default — the publisher blocks until every listener finishes. To make a specific listener asynchronous:
```java
@Async
@EventListener
public void handle(OrderPlacedEvent event) { ... }
```
requires `@EnableAsync` on a configuration class and a properly configured `TaskExecutor` bean. **Caveat worth raising in interview:** async listeners lose the calling thread's context (e.g., `SecurityContext`, MDC/logging correlation IDs) unless you explicitly propagate it via a custom `TaskDecorator`.

---

### 29. What's `ApplicationContextAware`, and why is it generally considered an anti-pattern to use directly in business code?
It's a callback interface giving a bean direct access to the entire `ApplicationContext`, letting it fetch arbitrary other beans manually (`context.getBean(...)`). It's considered an anti-pattern in ordinary business code because it bypasses declarative DI entirely — hiding real dependencies, making the class hard to test in isolation, and coupling it directly to the Spring framework itself rather than to well-defined interfaces. Legitimate uses are narrow: framework/infrastructure code (custom `BeanPostProcessor`s, generic factory beans) that genuinely needs dynamic, type-unknown-at-compile-time bean lookup.

---

### 30. How does the `Environment` abstraction handle active vs. default profiles, and what happens if neither is set?
`spring.profiles.active` lists profiles explicitly turned on; `spring.profiles.default` is the fallback used *only* if no active profile is set at all. If neither is configured, Spring runs with the implicit `default` profile — meaning any bean explicitly marked `@Profile("default")` activates, while beans marked for other named profiles (`@Profile("prod")`) do not load. A common misconception is that "no profile set" means no profile-gated beans load at all — that's incorrect; the `default` profile is still active by name.

---

## Section 5: Advanced Container Behavior

### 31. What's the difference between `FactoryBean<T>` and a regular `@Bean` method, and when would you actually need one?
A `FactoryBean<T>` is itself a bean whose job is to produce *another* bean via `getObject()` — used when bean creation logic is genuinely complex/reusable enough to warrant its own class rather than an inline `@Bean` method (e.g., Spring's own `ProxyFactoryBean`, or building a bean requiring multi-step, conditional construction logic that would clutter a `@Configuration` class). For 95% of everyday cases, a plain `@Bean` factory method is simpler and preferred — `FactoryBean` is mostly a mechanism library authors use, not typical application code.

---

### 32. What does `getBean(Class)` throw if there are two matching beans, and how would you handle that programmatically (not via annotations)?
Throws `NoUniqueBeanDefinitionException`. Programmatic resolution: use `context.getBean(String, Class)` with the specific bean name, or `context.getBeansOfType(Class)` to get a `Map<String, T>` of all matches and pick programmatically. This comes up in dynamic/plugin-style architectures where the bean to use is decided at runtime based on data, not fixed at compile time via `@Qualifier`.

---

### 33. Explain the difference between `refresh()`-time singleton pre-instantiation and truly lazy singleton behavior, and how `@Lazy` interacts with it.
By default, `ApplicationContext.refresh()` eagerly instantiates *all* singleton beans during context startup (not on first use) — this is intentional, to fail fast on misconfiguration before the app starts accepting traffic, rather than discovering a broken bean mid-request in production. `@Lazy` on a specific bean opts it out of this eager instantiation, deferring creation to first actual use — trading "fail fast at startup" for "faster startup, but errors surface later, possibly in production traffic."

---

### 34. How would you programmatically register a bean at runtime, without an annotation or XML definition known in advance?
```java
@Component
public class DynamicRegistrar implements BeanDefinitionRegistryPostProcessor {
    public void postProcessBeanDefinitionRegistry(BeanDefinitionRegistry registry) {
        registry.registerBeanDefinition("dynamicBean",
            BeanDefinitionBuilder.genericBeanDefinition(MyDynamicBean.class).getBeanDefinition());
    }
    public void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory) {}
}
```
**Real-world use case:** frameworks/plugins that discover bean definitions from external metadata (a config file, a database, a plugin JAR) at startup and need to register them before the context finishes initializing — this is roughly how Spring's own `@ComponentScan` and Spring Data repository proxies register themselves internally.

---

### 35. What's the difference between `refresh()` and `close()` on an `ApplicationContext`, and can you call `refresh()` again after `close()`?
`refresh()` bootstraps (or re-bootstraps) the entire context — loading bean definitions, instantiating singletons, publishing the `ContextRefreshedEvent`. `close()` triggers full shutdown — destroys singleton beans (invoking `@PreDestroy`), publishes `ContextClosedEvent`, and releases resources. **No**, you generally cannot call `refresh()` again after `close()` — a closed context is meant to be terminal; the common misconception that you can "restart" a context this way is wrong for most standard context implementations, and Boot's `DevTools` restart actually creates a *brand new* context rather than reusing/refreshing the old one.

---

## Section 6: Testing & Real-World Design

### 36. How do you unit test a class that uses constructor injection, without starting a Spring context at all?
```java
@Test
void shouldChargeCustomer() {
    PaymentClient mockClient = mock(PaymentClient.class);
    OrderService service = new OrderService(mockClient); // plain 'new', no Spring involved
    service.placeOrder(order);
    verify(mockClient).charge(any());
}
```
This is the biggest practical payoff of constructor injection over field injection (Q8) — the class is a plain POJO from a testing perspective, no `@ExtendWith(SpringExtension.class)`, no reflection-based mocking (`@MockBean`) required, and tests run in milliseconds instead of seconds.

---

### 37. When would you actually need `@ContextConfiguration`/`@SpringJUnitConfig` for a test instead of plain unit testing?
When you're testing genuine integration behavior that depends on the container itself — AOP proxies actually applying (`@Transactional` rollback behavior), multiple beans wiring together correctly, or `@ConfigurationProperties` binding correctly from YAML. **Senior-level nuance to state clearly:** loading a full/partial context should be reserved for integration tests specifically validating wiring/configuration — not used as a substitute for proper unit tests of business logic, which should run without any container at all.

---

### 38. What's a "test slice" in the Spring context, and why does it matter for build performance at scale?
A test slice loads only the subset of auto-configuration/beans relevant to one architectural layer (e.g., `@WebMvcTest` for controllers, `@DataJpaTest` for repositories) instead of the entire application context. At scale (hundreds of tests, large monorepo), full-context tests (`@SpringBootTest`) dominate CI pipeline time because each unique context configuration Spring hasn't cached yet triggers a fresh, slow bootstrap — minimizing distinct context configurations and preferring slices is a real, measurable lever for CI speed.

---

### 39. How does Spring's `TestContext` framework cache application contexts across test classes, and how can you accidentally defeat that caching?
Spring caches a context by a composite key derived from its configuration (config classes, active profiles, property sources, context initializers). Tests sharing an identical configuration reuse the same cached context instance instead of rebuilding it. You accidentally defeat this — and slow the whole suite down — by using `@DirtiesContext` unnecessarily, or by having slightly different `@ActiveProfiles`/`@MockBean` combinations across test classes that *should* be sharing a context but aren't due to trivial configuration differences.

---

### 40. Why is overusing `@MockBean` across many test classes considered a code smell at scale, and what's the more scalable alternative?
Every unique combination of `@MockBean`s creates a distinct cache key (see Q39), meaning widespread, inconsistent `@MockBean` usage across a test suite defeats context caching broadly, ballooning CI time. The more scalable pattern: prefer genuine unit tests with plain Mockito (`new ClassUnderTest(mock(Dep.class))`) wherever a Spring context isn't truly needed, and reserve `@MockBean`-based slice/integration tests for a smaller, deliberately-curated set of true integration scenarios.

---

## Section 7: Design & Architecture Judgment

### 41. What's the real trade-off senior engineers weigh when deciding between XML/annotation-based wiring and fully programmatic bean registration?
Declarative (annotations/`@Configuration`) wiring is discoverable, IDE-navigable, and consistent across a codebase — the default choice for 99% of application code. Programmatic registration trades that discoverability for dynamic flexibility (bean definitions decided by runtime data/plugins) — appropriate only when you have a genuine dynamic-discovery requirement, not as a general-purpose wiring style, since it makes the codebase harder for new engineers to trace "where does this bean come from."

---

### 42. Explain the Dependency Inversion Principle and how Spring's DI container operationalizes it — with a concrete example of getting it wrong.
DIP says high-level modules shouldn't depend on low-level modules; both should depend on abstractions. Spring's container operationalizes this by letting you code against interfaces and wire concrete implementations externally. **Getting it wrong, concretely:** a `OrderService` that directly instantiates `new SmtpEmailSender()` internally instead of depending on an injected `EmailSender` interface — this couples business logic directly to an implementation detail, makes swapping providers (or mocking in tests) require code changes rather than configuration changes, defeating the entire purpose of using a DI container in the first place.

---

### 43. When is it appropriate to use `@Component`/stereotype annotations vs. keeping a class as a plain POJO instantiated manually?
Stereotype annotations are appropriate for classes genuinely managed by the container's lifecycle — needing DI, AOP, or lifecycle callbacks. Plain value objects, DTOs, domain entities, and simple data-holding classes should generally **not** be Spring beans — making everything a `@Component` regardless of whether it needs container services is a common anti-pattern that bloats the context, slows startup, and blurs the distinction between "infrastructure/service objects" and "data."

---

### 44. What's your strategy for structuring a large multi-module Spring application's `@ComponentScan` boundaries to avoid unintended coupling?
Use explicit, scoped `@ComponentScan(basePackages = ...)` per module rather than one broad scan from the root package — this prevents module A from accidentally picking up and wiring beans from module B just because they happen to share a build classpath. Pair this with `@Configuration` classes per module that explicitly import only what's needed (`@Import`), making cross-module dependencies visible and intentional rather than implicit side effects of package scanning.

---

### 45. How would you explain the difference between "Inversion of Control" broadly and "Dependency Injection" specifically, in a way that shows you understand it's not just Spring jargon?
IoC is the general principle — control over object creation/flow is inverted from the object itself to an external framework/container (also seen in template method patterns, callback-driven frameworks, event loops). Dependency Injection is *one specific technique* for achieving IoC, focused narrowly on how a class receives its collaborators, rather than constructing them itself. Spring is a DI-centric IoC container, but IoC as a concept predates and extends beyond Spring/DI specifically — this distinction matters because interviewers use it to check you understand the underlying concept, not just "Spring does `@Autowired`."

---

### 46. What's a realistic scenario where injecting the Spring `ApplicationContext` directly (rather than specific beans) is actually the right call, not an anti-pattern?
Building generic infrastructure that needs to dynamically discover beans by a runtime-determined type/name it can't know at compile time — e.g., a plugin-loading framework that scans for all beans implementing a `Plugin` interface registered by external, dynamically-loaded JARs, or a generic health-check aggregator that needs to find all `HealthIndicator` beans without each one being individually wired. The key distinguishing factor from the anti-pattern (Q29): this is infrastructure code with a genuine dynamic-discovery need, not application/business logic that could just use normal DI.

---

### 47. How do you handle a scenario where a third-party library's class needs to become a Spring-managed bean, but you can't modify its source to add `@Component`?
Declare it explicitly in a `@Configuration` class via a `@Bean` factory method:
```java
@Configuration
public class ThirdPartyConfig {
    @Bean
    public ThirdPartyClient thirdPartyClient(@Value("${thirdparty.api-key}") String apiKey) {
        return new ThirdPartyClient(apiKey);
    }
}
```
This is the standard, expected pattern — annotating your own code is only possible for code you own; everything external goes through explicit `@Bean` declarations, which also gives you a clean seam for constructor arguments Spring needs to resolve (config values, other beans) that the third-party class's constructor requires.

---

### 48. What's the danger of injecting too many dependencies into a single constructor (e.g., 10+), and what does that usually signal architecturally?
Beyond the obvious readability/testability pain (mocking 10 dependencies in every test), it's almost always a Single Responsibility Principle violation — the class is doing too much and should likely be split into multiple, more focused services. **Interview-worthy answer:** rather than reaching for setter injection or `@Autowired(required=false)` to "work around" a bloated constructor, the correct fix is usually decomposing the class itself, since Spring's constructor injection is deliberately making the design smell visible rather than hiding it.

---

### 49. How would you design a Spring application to support pluggable strategies selected at runtime based on business data (not static config)?
Combine the Strategy pattern with Spring's `List<T>`/`Map<String, T>` bean collection injection:
```java
@Service
public class DiscountEngine {
    private final Map<String, DiscountStrategy> strategies; // keyed by bean name
    public Discount apply(String customerTier, Order order) {
        return strategies.get(customerTier + "Discount").calculate(order);
    }
}
```
Each strategy implementation is its own `@Component` with a bean name matching a business key — adding a new tier/strategy means adding a new class, with zero changes to `DiscountEngine` itself. This is a common senior-level system design question because it tests whether you can combine Spring's DI mechanics with actual OOP design patterns, not just recite annotations.

---

### 50. If asked to justify "why Spring" over manually wiring dependencies by hand (plain `new` calls, factory classes) in a large enterprise codebase, what's the strongest technical argument?
Manual wiring works fine at small scale but doesn't scale organizationally — it forces every consumer of a class to know its full dependency graph explicitly, makes swapping implementations (real vs. mock, per-environment) require code changes rather than configuration, and lacks centralized cross-cutting capability (AOP-based transactions, security, caching) without significant custom infrastructure. The honest, nuanced answer expected at senior level isn't "Spring is always better" — it's recognizing Spring's container earns its complexity cost specifically in codebases large/dynamic enough to need runtime composition, environment-specific wiring, and declarative cross-cutting concerns; a small, single-purpose service might genuinely be simpler without it.

---

## How to Use This Guide
The Spring Core questions are where interviewers separate "knows the annotations" from "understands the container." For each answer, try to trace *why* Spring behaves that way internally rather than memorizing the behavior — that's what actually holds up under follow-up questions like "okay, but what if you used field injection instead?"