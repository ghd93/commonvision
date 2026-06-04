# Coding Style Rules for Spring Boot Applications

Claude Code must apply these rules when generating, modifying, or reviewing code in this Spring Boot project. Prefer existing project conventions when they differ from these defaults.

## 1. Core Principles
- Prefer clarity over cleverness.
- Keep code simple, explicit, readable, and testable.
- Make the smallest safe change that satisfies the request.
- Preserve existing architecture unless refactoring is explicitly requested.
- Avoid unnecessary abstractions and dependencies.
- Favor composition over inheritance.
- Keep business logic out of controllers and configuration classes.
- Keep framework-specific code away from the domain model when practical.
- Add comments only to explain why something is done, not what the code says.
- Do not reformat unrelated files or perform broad rewrites without need.

## 2. Java Style
- Use modern Java features when they improve readability.
- Use meaningful names; avoid unclear abbreviations.
- Keep classes and methods focused on one responsibility.
- Avoid deeply nested code; use guard clauses where appropriate.
- Prefer immutable objects where practical.
- Avoid returning `null`; use `Optional` for possibly missing return values.
- Do not use `Optional` for fields, DTO properties, or method parameters.
- Prefer enhanced `switch` expressions when they improve clarity.
- Avoid wildcard imports, unused imports, and dead code.
- Use `final` where it improves clarity, but do not apply it mechanically.

## 3. Package Structure
Prefer package-by-feature/business-capability organization:
```text
com.example.application
├── customer
│   ├── api
│   ├── application
│   ├── domain
│   └── infrastructure
└── shared
```
- `api`: REST controllers, request/response DTOs, API mappers.
- `application`: use cases, application services, orchestration, transactions.
- `domain`: entities, value objects, domain services, domain exceptions.
- `infrastructure`: persistence, external clients, messaging, technical adapters.
- `shared`: common utilities, shared exceptions, shared configuration.
- Avoid grouping the entire application only by technical type, except for very small prototypes.

## 4. Spring Boot Conventions
- Use constructor injection; never use field injection.
- Do not add `@Autowired` on constructors unless the project already does so.
- Use `@Service`, `@Component`, `@Repository`, and `@Configuration` only when they add value.
- Keep configuration classes focused and free of business logic.
- Use `@ConfigurationProperties` for structured settings.
- Validate configuration properties with Jakarta Bean Validation where useful.
- Avoid direct use of `Environment` for application settings unless necessary.
- Prefer explicit bean names only when ambiguity exists.

## 5. REST API Rules
- Keep controllers thin; delegate to application services or use cases.
- Use request/response DTOs; never expose JPA entities directly.
- Validate request DTOs with `@Valid`.
- Return appropriate HTTP status codes.
- Use `ResponseEntity` when status codes or headers must be explicit.
- Keep paths consistent, plural, and resource-oriented.
- Avoid verbs in paths unless modeling an action is unavoidable.
- Support pagination for collection endpoints that may grow.
- Do not return unbounded collections from endpoints.
- Use consistent JSON naming and ISO-8601 date/time formats.
- Prefer `Instant` for machine timestamps and `LocalDate` for dates without time zones.
- Avoid `Date` and `Calendar` in new code.

## 6. DTOs, Mapping, and Validation
- Use DTOs at application boundaries.
- Prefer Java records for immutable request and response DTOs.
- Keep DTOs close to the API package unless reuse is intentional.
- Use explicit mapper classes for non-trivial mapping.
- Do not put mapping logic inside entities.
- Avoid large generic mappers that hide business meaning.
- Validate external input at the boundary.
- Use domain validation for business invariants.
- Do not rely only on database constraints for business validation.
- Return clear validation error responses.
- Prefer custom validators only when built-in annotations are insufficient.

## 7. Services, Use Cases, and Transactions
- Application services should orchestrate use cases.
- Keep transaction boundaries in the application layer.
- Use `@Transactional` on public service methods that modify state.
- Use `@Transactional(readOnly = true)` for read-only methods.
- Do not place transaction annotations on controllers.
- Keep transactional methods small and focused.
- Do not perform slow external API calls inside database transactions unless required.
- Avoid large service classes; split by capability or use case.
- Remember that Spring proxies do not apply transactions to internal self-invocation.

## 8. Persistence and JPA
- Keep JPA entities focused on persistence and domain behavior.
- Do not expose entities through REST APIs.
- Prefer `Long` or `UUID` identifiers according to project requirements.
- Avoid bidirectional relationships unless required.
- Prefer lazy loading by default; be careful with `FetchType.EAGER`.
- Do not rely on Open Session in View as a design strategy.
- Use query methods for simple queries.
- Use `@Query`, specifications, QueryDSL, or criteria queries for complex queries.
- Keep complex business logic out of repositories.
- Repositories should not return API DTOs unless query projections are an explicit project pattern.

## 9. Error Handling and Logging
- Use centralized API error handling with `@RestControllerAdvice`.
- Return consistent error response bodies.
- Map domain-specific exceptions to appropriate HTTP status codes.
- Do not leak internal exception details or stack traces to clients.
- Log unexpected exceptions.
- Avoid catching exceptions only to rethrow them unchanged.
- Use SLF4J through Lombok `@Slf4j` or explicit loggers, following project style.
- Do not use `System.out.println` or `printStackTrace`.
- Log at appropriate levels and use structured messages with placeholders.
- Never log secrets, passwords, tokens, personal data, or sensitive health data.

## 10. Security
- Never hardcode secrets, passwords, tokens, API keys, or private certificates.
- Use environment variables, secret managers, or secure configuration mechanisms.
- Treat all external input and external-system data as untrusted.
- Validate and sanitize external input.
- Apply method-level security where appropriate.
- Do not disable CSRF, CORS, authentication, or authorization without a clear reason.
- Use least privilege for database and external service credentials.
- Avoid exposing implementation details in API responses.

## 11. External Clients
- Encapsulate external system calls in infrastructure adapters.
- Do not call external services directly from controllers.
- Use timeouts for all external calls.
- Retry carefully, only when safe and preferably for idempotent operations.
- Use circuit breakers where appropriate.
- Map external DTOs to internal models at the boundary.
- Do not leak external service models throughout the application.

## 12. Testing
- Add or update tests when behavior changes.
- Write tests for business logic and important integration flows.
- Prefer fast unit tests for pure business logic.
- Use Spring Boot integration tests only when the Spring context is needed.
- Use `@WebMvcTest` for controller slice tests.
- Use `@DataJpaTest` for persistence tests.
- Use Testcontainers when database behavior depends on the real engine.
- Avoid excessive mocking of value objects or domain entities.
- Use clear behavior-focused test names.
- Follow Arrange-Act-Assert structure.

## 13. Dependencies and Build
- Keep dependencies minimal.
- Do not add dependencies for trivial functionality.
- Prefer Spring Boot managed dependency versions.
- Avoid overriding dependency versions unless necessary.
- Remove unused dependencies.
- Keep test dependencies scoped as `test`.
- Use Maven Wrapper or Gradle Wrapper consistently with the project.

## 14. Lombok
- Use Lombok only if already used or explicitly allowed.
- Prefer explicit constructors for important classes.
- Avoid `@Data` on JPA entities.
- Avoid `@EqualsAndHashCode` on entities unless carefully implemented.
- `@Getter`, `@Builder`, `@RequiredArgsConstructor`, and `@Slf4j` are acceptable when consistent with project style.
- Do not use Lombok to hide complex construction logic.

## 15. Formatting and Naming
- Use the formatter already configured in the project.
- If no formatter exists, use standard Java formatting: 4 spaces, one public top-level class per file, same-line opening braces, readable lines under about 120 characters.
- Do not mix tabs and spaces.
- Keep imports organized and remove unused imports.
- Use names like `CustomerController`, `CustomerService`, `CreateCustomerUseCase`, `CustomerRepository`, `SecurityConfiguration`, `CreateCustomerRequest`, `CustomerResponse`, `CustomerMapper`, `CustomerNotFoundException`, and `CustomerServiceTest`.

## 16. Claude Code Workflow
- Inspect existing code before introducing new patterns.
- Follow these rules unless the existing project clearly uses another convention.
- Prefer incremental, reviewable changes.
- Explain any new dependency before adding it.
- Do not rename public APIs unless explicitly requested.
- Mention assumptions made while changing code.
- Highlight security, migration, compatibility, or data-loss concerns.
- Update documentation when public behavior changes.
- Do not commit secrets, generated files, or local machine paths unless required.

## 17. Forbidden Practices
Avoid these unless explicitly justified:
- Field injection.
- Business logic in controllers.
- Exposing JPA entities through REST APIs.
- Hardcoded secrets.
- Silent exception swallowing.
- `System.out.println` for logging.
- Large god services.
- Unbounded REST collection responses.
- Global mutable state.
- Static utility classes for business logic.
- Disabling security features without explanation.
