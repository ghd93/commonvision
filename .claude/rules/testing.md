# Testing Rules for Spring Boot Applications

These rules define the testing standards for this Spring Boot application. Claude Code should apply them when creating, modifying, or reviewing tests.

## 1. Testing Principles

- Write tests for behavior, not implementation details.
- Prefer small, focused tests over large tests that verify many things at once.
- Keep tests readable and deterministic.
- Use the fastest test type that gives sufficient confidence.
- Add or update tests whenever behavior changes.
- Do not remove failing tests unless the tested behavior is intentionally removed.
- Avoid testing trivial getters, setters, constructors, or framework-generated behavior.
- Prefer clear test data over overly generic fixtures.
- Tests should be understandable without reading the whole production implementation.

## 2. Test Pyramid

Prefer this order:

1. Unit tests for pure business logic.
2. Slice tests for Spring MVC, JPA, or specific framework layers.
3. Integration tests for complete flows that need Spring context.
4. End-to-end tests only for critical user-facing flows.

Avoid using `@SpringBootTest` when a unit test or slice test is enough.

## 3. Naming Conventions

- Test classes should end with `Test` for unit and slice tests.
- Integration tests may end with `IT` if the project already follows that convention.
- Test method names should describe the expected behavior.
- Prefer behavior-focused names such as:



Avoid vague names 


## 4. Test Structure

Use the Arrange-Act-Assert pattern:


```

- Keep setup local to the test when possible.
- Use shared setup only when it improves readability.
- Avoid hidden test state that makes tests hard to understand.

## 5. Assertions

- Prefer AssertJ assertions for readability when available.
- Assert meaningful outcomes, not incidental implementation details.
- For collections, assert size and important contents.
- For exceptions, assert the exception type and important message or fields.



## 6. Unit Tests

- Use unit tests for domain logic, application services, validators, and mappers.
- Do not start the Spring context for pure unit tests.
- Instantiate the class under test directly.
- Mock only external dependencies or slow collaborators.
- Avoid mocking value objects, DTOs, entities, or simple data holders.
- Keep unit tests fast and independent.



## 7. Mockito Rules

- Use Mockito only when a real collaborator would make the test slow, fragile, or hard to isolate.
- Prefer constructor injection in production code to make tests easy.
- Verify interactions only when the interaction is the behavior being tested.
- Do not overuse `verifyNoMoreInteractions`.
- Avoid deep stubs.
- Avoid mocking static methods unless there is no better design option.
- Prefer clear stubbing over complex argument matchers.

## 8. Controller Tests

Use `@WebMvcTest` for controller slice tests.

Controller tests should verify:

- HTTP status codes.
- Request validation.
- Response body shape and important fields.
- Error responses.
- Delegation to the application layer when relevant.

Controller tests should not verify:

- Database behavior.
- Full business rules.
- JPA mappings.



## 9. Service and Use Case Tests

- Test application services with unit tests when possible.
- Use mocks for repositories and external adapters when testing orchestration.
- Use integration tests when transaction behavior, persistence behavior, or Spring wiring matters.
- Test both successful paths and important failure paths.
- Keep transaction boundaries in the service layer and test them through behavior.

## 10. Repository and JPA Tests

Use `@DataJpaTest` for persistence tests.

Repository tests should verify:

- Custom queries.
- Entity mappings.
- Constraints that affect application behavior.
- Pagination and sorting when relevant.

Repository tests should not verify Spring Data built-in methods unless behavior is customized.

Prefer Testcontainers when the database behavior matters and differs from H2.

## 11. Integration Tests

Use `@SpringBootTest` only when the test needs the full Spring context.

Integration tests are appropriate for:

- Critical application flows.
- Security configuration.
- Transactional behavior.
- Application wiring.
- Real database interactions.
- External adapter integration with mocked remote services.

Keep integration tests focused. Do not use one integration test to cover every possible case.

## 12. Testcontainers

- Use Testcontainers for realistic database integration tests.
- Reuse containers when the project configuration supports it.
- Keep container setup centralized and simple.
- Do not depend on local developer machines having a specific database installed.
- Avoid hardcoded local ports unless necessary.



## 13. External Services

- Do not call real external services in automated tests.
- Use mocks, stubs, WireMock, MockWebServer, or test adapters.
- Test timeout, retry, and error mapping behavior where important.
- Keep external DTOs isolated from domain and application tests.
- Verify that external failures are handled safely.

## 14. Security Tests

Add tests for security-sensitive behavior, including:

- Authentication requirements.
- Authorization rules.
- Role-based access.
- Rejection of unauthenticated requests.
- Rejection of forbidden actions.
- Avoiding leakage of stack traces or sensitive data.

Use Spring Security test support when available.

## 15. Validation and Error Tests

- Test invalid input at API boundaries.
- Verify validation status codes and error body structure.
- Test business validation in domain or service tests.
- Ensure errors are clear and consistent.
- Do not expose internal exception details in expected responses.

## 16. Test Data

- Prefer test data builders or factory methods for complex objects.
- Keep test data minimal and relevant to the test.
- Avoid large shared fixtures unless they represent stable domain concepts.
- Do not use production secrets, real credentials, or personal data in tests.
- Use realistic values when they improve readability.



## 17. Time, Randomness, and IDs

- Avoid direct use of `Instant.now()`, `LocalDate.now()`, or random values in tests.
- Inject `Clock` where time affects behavior.
- Use fixed timestamps in tests.
- Use deterministic IDs unless randomness is the behavior being tested.



## 18. Transactions in Tests

- Be explicit about transactional behavior in integration tests.
- Do not rely on test rollback when the behavior under test depends on committed data.
- Avoid hiding persistence bugs with excessive use of the same persistence context.
- Flush and clear the persistence context when testing actual database state matters.

## 19. Performance and Reliability

- Tests must be repeatable locally and in CI.
- Avoid sleeps in tests.
- Use Awaitility or similar tools for asynchronous behavior when available.
- Keep unit tests very fast.
- Keep integration tests limited to meaningful scenarios.
- Avoid order-dependent tests.

## 20. CI Expectations

Automated test runs should:

- Pass without local-only configuration.
- Not require manually installed services except Docker when Testcontainers is used.
- Not depend on internet access unless explicitly intended.
- Not require real secrets.
- Produce useful failure messages.

## 21. Claude Code Instructions

When modifying tests, Claude Code should:

- Inspect existing test conventions before adding new tests.
- Use the same test framework and assertion style already present.
- Prefer targeted tests for the changed behavior.
- Add regression tests for bug fixes.
- Avoid broad rewrites of unrelated tests.
- Avoid reformatting unrelated files.
- Update test data builders or fixtures only when necessary.
- Explain any new test dependency before adding it.
- Run or suggest the smallest relevant test command after changes.

## 22. Preferred Defaults

Unless the project already uses different conventions, prefer:

- JUnit 5.
- AssertJ for assertions.
- Mockito for mocks.
- `@WebMvcTest` for controller tests.
- `@DataJpaTest` for repository tests.
- `@SpringBootTest` only for full integration tests.
- Testcontainers for database integration tests.
- MockMvc for Spring MVC APIs.
- Fixed clocks for time-dependent code.
- Test data builders for complex objects.

## 23. Forbidden Practices

Avoid the following unless explicitly justified:

- Starting Spring context for simple unit tests.
- Calling real external services.
- Using real credentials or secrets.
- Depending on test execution order.
- Using arbitrary `Thread.sleep` calls.
- Over-mocking domain objects and DTOs.
- Verifying private methods.
- Testing implementation details instead of behavior.
- Adding flaky tests.
- Ignoring failing tests instead of fixing the cause.
