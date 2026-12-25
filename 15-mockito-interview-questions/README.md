# Topic 15 — Mockito Interview Questions & Answers

**Repository:** `java-mockito-complete-guide`  
**Folder:** `15-mockito-interview-questions/`  
**File:** `README.md`  
**Java:** 21  
**Mockito:** 5.x  
**JUnit:** 5.x

---

## 1. Basic Mockito Interview Questions

### Q1. What is Mockito?

**Answer:**

Mockito is a Java mocking framework used to create mock objects, stub method behavior, and verify interactions between objects during unit testing.

It helps isolate the class under test from its dependencies.

### Q2. Why do we use Mockito?

**Answer:**

Mockito helps us:

- Isolate business logic.
- Avoid actual database calls.
- Simulate external API responses.
- Test exception scenarios.
- Verify dependency interactions.
- Write fast and deterministic unit tests.

### Q3. What is a Mock Object?

**Answer:**

A mock object is a test double created by a mocking framework. It allows us to configure method responses and verify interactions.

Example:

```java
@Mock
private UserRepository userRepository;
```

### Q4. What is Stubbing?

**Answer:**

Stubbing means defining the expected behavior of a mock object for specific method calls.

Example:

```java
when(userRepository.findById(1L))
        .thenReturn(Optional.of(user));
```

### Q5. What is Verification?

**Answer:**

Verification checks whether a particular method was called on a mock object with expected arguments and invocation count.

Example:

```java
verify(userRepository).findById(1L);
```

### Q6. What is the default return value of a Mockito mock?

**Answer:**

Mockito returns default values based on the method's return type.

Common examples:

- `null` for most object references.
- `0` for numeric primitives.
- `false` for boolean.
- Empty values for some common collection and optional types.
- No operation for void methods.

Exact default behavior can depend on the return type and configured default answer.

### Q7. Does Mockito call the real method by default?

**Answer:**

No. A normal Mockito mock does not execute the real implementation by default. A spy, however, calls real methods unless they are stubbed.

### Q8. What is JUnit?

**Answer:**

JUnit is a Java testing framework used to write and execute automated tests. It provides annotations, assertions, lifecycle methods, and test execution support.

### Q9. What is the difference between JUnit and Mockito?

**Answer:**

JUnit manages test execution and assertions, whereas Mockito creates mock objects, configures mock behavior, and verifies interactions.

### Q10. What is a Test Double?

**Answer:**

A test double is a replacement object used during testing instead of a real dependency.

Common categories include:

- Dummy
- Stub
- Mock
- Fake
- Spy

---

## 2. Intermediate Mockito Questions

### Q11. What is the difference between @Mock and @InjectMocks?

**Answer:**

`@Mock` creates a mock dependency.

`@InjectMocks` creates the actual class under test and attempts to inject its dependencies.

Example:

```java
@Mock
private UserRepository userRepository;

@InjectMocks
private UserService userService;
```

### Q12. What is @Spy?

**Answer:**

`@Spy` creates a partial mock around a real object. Real methods execute by default unless explicitly stubbed.

### Q13. What is the difference between Mock and Spy?

**Answer:**

| Mock | Spy |
|---|---|
| Does not execute real methods by default | Executes real methods by default |
| Behavior generally needs stubbing | Real behavior is available |
| Useful for isolated dependencies | Useful for partial mocking |

### Q14. What is ArgumentMatcher?

**Answer:**

ArgumentMatchers allow flexible matching of method arguments during stubbing and verification.

Example:

```java
when(userRepository.findByName(anyString()))
        .thenReturn(user);
```

### Q15. What is ArgumentCaptor?

**Answer:**

ArgumentCaptor captures actual arguments passed to a mock method so that we can inspect them.

Example:

```java
ArgumentCaptor<User> captor =
        ArgumentCaptor.forClass(User.class);

verify(userRepository).save(captor.capture());

User capturedUser = captor.getValue();
```

### Q16. Difference between any() and anyString()?

**Answer:**

`any()` can match null references, whereas `anyString()` matches non-null String values.

### Q17. What is eq()?

**Answer:**

`eq()` is an argument matcher used to match a specific value when other arguments in the same invocation also use matchers.

```java
when(userRepository.findByNameAndStatus(
        eq("Shivam"),
        anyString()
)).thenReturn(user);
```

### Q18. What is verifyNoInteractions()?

**Answer:**

It verifies that no methods were called on the specified mock objects.

```java
verifyNoInteractions(userRepository);
```

### Q19. What is verifyNoMoreInteractions()?

**Answer:**

It verifies that no additional unverified interactions occurred on the specified mocks.

It should be used carefully because excessive usage can make tests tightly coupled to implementation details.

### Q20. What is InOrder?

**Answer:**

`InOrder` verifies the order of interactions between mock objects.

```java
InOrder order = inOrder(
        orderRepository,
        notificationService
);

order.verify(orderRepository).save(any());

order.verify(notificationService).sendNotification();
```

---

## 3. Advanced Mockito Questions

### Q21. What is thenAnswer()?

**Answer:**

`thenAnswer()` provides dynamic mock behavior based on method invocation arguments.

```java
when(userRepository.findById(anyLong()))
        .thenAnswer(invocation -> {

            Long id = invocation.getArgument(0);

            return Optional.of(
                    new User(id, "Shivam", "shivam@example.com")
            );
        });
```

### Q22. Difference between thenReturn() and thenAnswer()?

**Answer:**

`thenReturn()` returns a predefined value, whereas `thenAnswer()` calculates the response dynamically using invocation details.

### Q23. How do you mock void methods?

**Answer:**

Void methods can be stubbed using `doNothing()`, `doThrow()`, or `doAnswer()`.

```java
doThrow(new RuntimeException("Email failed"))
        .when(notificationService)
        .sendEmail();
```

### Q24. How do you mock static methods?

**Answer:**

Mockito provides `MockedStatic` for scoped static method mocking.

```java
try (MockedStatic<Utility> mocked =
             Mockito.mockStatic(Utility.class)) {

    mocked.when(Utility::getValue)
            .thenReturn("MOCKED");

    assertEquals("MOCKED", Utility.getValue());
}
```

Static mocking requires an appropriate Mockito mock maker and compatible JVM instrumentation environment. Always close the static mock.

### Q25. What is Construction Mocking?

**Answer:**

Mockito provides `MockedConstruction` to intercept object construction for a specific class within a scoped block.

It is useful for legacy code that directly creates dependencies using `new`.

For new code, dependency injection is generally a better design.

### Q26. What is Strict Stubbing?

**Answer:**

Strict stubbing helps detect unnecessary or mismatched stubbing, improving test clarity and reducing setup mistakes.

Mockito's JUnit Jupiter extension supports strict stubbing behavior.

### Q27. What is lenient()?

**Answer:**

`lenient()` marks a specific stubbing as lenient so that strict-stubbing validation does not report it as unnecessary or mismatched in the usual way.

It should be used sparingly.

### Q28. What are Deep Stubs?

**Answer:**

Deep stubs allow chained method calls on nested mock objects without manually creating each intermediate mock.

They can make tests tightly coupled to internal object structures, so avoid overusing them.

### Q29. What is BDDMockito?

**Answer:**

BDDMockito provides BDD-style syntax for Mockito.

Example:

```java
given(userRepository.findById(1L))
        .willReturn(Optional.of(user));

then(userRepository)
        .should()
        .findById(1L);
```

### Q30. Can Mockito mock final classes and methods?

**Answer:**

Mockito 5 uses the inline mock maker by default, which supports mocking final classes and methods, subject to JVM instrumentation and platform constraints.

---

## 4. JUnit 5 + Mockito Questions

### Q31. How do you integrate Mockito with JUnit 5?

**Answer:**

Use `MockitoExtension`.

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
}
```

### Q32. What is MockitoAnnotations.openMocks()?

**Answer:**

It initializes Mockito annotations such as `@Mock`, `@Spy`, and `@InjectMocks`.

```java
@BeforeEach
void setUp() {
    MockitoAnnotations.openMocks(this);
}
```

When using `MockitoExtension`, manual initialization is generally unnecessary.

If manually using `openMocks()`, close the returned `AutoCloseable` when the test lifecycle ends.

### Q33. What is @BeforeEach?

**Answer:**

`@BeforeEach` executes before every test method. It is useful for preparing fresh test data and common setup.

### Q34. What is @Test?

**Answer:**

`@Test` marks a method as a test method in JUnit 5.

### Q35. How do you test exceptions in JUnit 5?

**Answer:**

Use `assertThrows()`.

```java
assertThrows(
        UserNotFoundException.class,
        () -> userService.getUser(99L)
);
```

`assertThrows()` accepts the expected exception type or a subtype. Use `assertThrowsExactly()` when the exact exception class is required.

### Q36. What is the difference between assertThrows() and assertThrowsExactly()?

**Answer:**

`assertThrows()` accepts the expected exception type or its subclasses.

`assertThrowsExactly()` requires the exact exception type.

### Q37. Can we use Mockito without JUnit?

**Answer:**

Yes. Mockito can be used with other testing frameworks or manually, but JUnit is a common choice for Java unit testing.

---

## 5. Spring Boot + Mockito Questions

### Q38. What is @SpringBootTest?

**Answer:**

`@SpringBootTest` loads the Spring Boot Application Context and supports integration testing.

### Q39. What is @WebMvcTest?

**Answer:**

`@WebMvcTest` loads a focused MVC test context, generally for testing controllers with MockMvc.

### Q40. What is @MockitoBean?

**Answer:**

`@MockitoBean` overrides a bean in the Spring Test Application Context with a Mockito mock.

### Q41. Difference between @Mock and @MockitoBean?

**Answer:**

`@Mock` creates a standalone Mockito mock. `@MockitoBean` registers a mock as an override of a Spring-managed bean in the test context.

### Q42. What is @DataJpaTest?

**Answer:**

`@DataJpaTest` provides a focused test slice for JPA entities and repositories.

### Q43. Should we use @SpringBootTest for every unit test?

**Answer:**

No. Loading the complete Application Context for every test can slow down the suite. Use focused tests wherever possible.

### Q44. Can we mock a Spring service dependency in @WebMvcTest?

**Answer:**

Yes. Use `@MockitoBean` to provide a mock for the controller's service dependency.

### Q45. What is MockMvc?

**Answer:**

MockMvc tests Spring MVC request processing without starting a real HTTP server.

---

## 6. Scenario-Based Interview Questions

### Q46. Payment gateway returns failure. How would you test it?

**Answer:**

I would mock the payment client to return a failed response or throw an exception. Then I would verify the expected exception/result and ensure that the order is not confirmed or saved incorrectly.

```java
when(paymentClient.processPayment(101L, 1000.0))
        .thenReturn(new PaymentResponse(false, null));

assertThrows(
        PaymentFailedException.class,
        () -> orderService.placeOrder(101L, 1000.0)
);

verifyNoInteractions(notificationService);
```

### Q47. Database save operation fails. How would you test it?

**Answer:**

I would configure the repository mock to throw a database exception and verify the service's failure handling and downstream behavior.

```java
when(orderRepository.save(any()))
        .thenThrow(new RuntimeException("Database unavailable"));

assertThrows(
        RuntimeException.class,
        () -> orderService.placeOrder(101L, 1000.0)
);
```

### Q48. External API fails twice and succeeds on the third attempt. How would you test it?

**Answer:**

I would use consecutive stubbing to simulate two failures followed by success, then verify that the client was called exactly three times.

```java
when(paymentClient.processPayment(101L, 1000.0))
        .thenThrow(new RuntimeException("Timeout"))
        .thenThrow(new RuntimeException("Unavailable"))
        .thenReturn(new PaymentResponse(true, "TXN-101"));

PaymentResponse result =
        retryService.processWithRetry(101L, 1000.0);

assertTrue(result.successful());

verify(paymentClient, times(3))
        .processPayment(101L, 1000.0);
```

### Q49. How would you test that a notification is not sent when payment fails?

**Answer:**

I would simulate payment failure and verify that the notification service has no interactions.

```java
verifyNoInteractions(notificationService);
```

### Q50. How would you test multiple records in batch processing?

**Answer:**

I would simulate a failure for one record and verify that the remaining records are processed according to the batch failure policy.

### Q51. A Mockito test is passing locally but failing in CI. What would you investigate?

**Answer:**

I would investigate:

- Java and Maven version differences.
- Dependency version conflicts.
- JVM instrumentation compatibility.
- Test execution order assumptions.
- Shared mutable state.
- Environment-specific configuration.
- Timing-dependent tests.
- External service dependencies.

### Q52. Why is a test using Thread.sleep() problematic?

**Answer:**

Thread.sleep() introduces timing assumptions. The test may become flaky depending on machine load and scheduling. I prefer deterministic synchronization mechanisms such as latches or futures.

### Q53. A developer mocks every dependency, including the class under test. What is wrong?

**Answer:**

The actual business logic is never executed. A unit test should execute the real class under test and mock only its required dependencies.

### Q54. How do you test a private method?

**Answer:**

I generally test private logic through public behavior. If private logic contains substantial independent business responsibility, I consider extracting it into a separate class.

### Q55. How do you test a third-party REST API integration?

**Answer:**

Mockito can test how my service reacts to simulated client responses. For actual HTTP client behavior, I would use an HTTP stub server or integration testing, and contract testing where appropriate.

---

## 7. Tricky Mockito Questions

### Q56. Does any() match null?

**Answer:**

Yes. Generic `any()` can match null references. Typed matchers such as `anyString()` generally exclude null.

### Q57. Can we use a raw value and matcher in the same method invocation?

**Answer:**

No. If one argument uses an argument matcher, all arguments in that invocation must use matchers.

### Q58. Does thenReturn() implement retry logic?

**Answer:**

No. Consecutive `thenReturn()` or `thenThrow()` calls configure successive mock responses. Application code must implement retry logic.

### Q59. Does @InjectMocks create a Spring bean?

**Answer:**

No. It creates and injects an object using Mockito's injection strategies. It does not register the object in Spring's Application Context.

### Q60. Is a Spy a copy or a live reference to the original object?

**Answer:**

Mockito's spy behavior is based on a copy of the supplied instance rather than a continuously synchronized live view. Changes through the original reference should not be assumed to appear in the spy.

### Q61. What happens when we stub a spy using when().thenReturn()?

**Answer:**

The real method can execute during stubbing.

For methods with side effects, use:

```java
doReturn("MOCKED")
        .when(spyObject)
        .getValue();
```

### Q62. Can we mock static methods globally for all tests?

**Answer:**

Static mocking is scoped and thread-local. It should be closed after use, generally with try-with-resources.

### Q63. What is the default behavior of a void method on a mock?

**Answer:**

It generally performs no operation unless custom behavior is configured.

### Q64. Is verify() mandatory after every stubbing?

**Answer:**

No. Verify interactions only when the interaction itself is part of the behavior being tested.

### Q65. Can Mockito verify private method calls?

**Answer:**

Mockito does not provide normal direct private-method verification. Tests should generally validate externally observable behavior.

---

## 8. Practical Coding Interview Tasks

### Task 1 — User Service

Requirements:

- Return user when present.
- Throw exception when user is missing.
- Verify repository interaction.

### Task 2 — Payment Service

Requirements:

- Simulate successful payment.
- Simulate payment failure.
- Verify failed payment is not treated as success.
- Test duplicate request protection at the service boundary.

### Task 3 — Retry Service

Requirements:

- Retry on transient exceptions.
- Stop after maximum attempts.
- Verify exact invocation count.
- Do not retry non-retryable failures.

### Task 4 — Order Service

Requirements:

- Verify inventory before payment.
- Verify order persistence after successful payment.
- Verify notification after successful persistence.
- Verify failure behavior at every boundary.

### Task 5 — Controller Testing

Requirements:

- Use `@WebMvcTest`.
- Mock service using `@MockitoBean`.
- Verify HTTP status.
- Verify JSON response.
- Verify error response.

---

## 9. Interview Preparation Strategy

### Beginner Level

Focus:

- Mockito introduction.
- @Mock.
- @InjectMocks.
- when().thenReturn().
- verify().
- JUnit 5 integration.

### Intermediate Level

Focus:

- ArgumentMatchers.
- ArgumentCaptor.
- Spy vs Mock.
- Exception testing.
- InOrder.
- Strict stubbing.

### Advanced Level

Focus:

- Static mocking.
- Construction mocking.
- thenAnswer().
- Async testing.
- Spring Boot integration testing.
- Test isolation and performance.

### Real-World Level

Focus:

- Payment failures.
- Database failures.
- External API timeouts.
- Retry behavior.
- Batch processing.
- Distributed system failure boundaries.

---

## 10. Final Interview Revision Cheat Sheet

| Concept | Key API |
|---|---|
| Create mock | `@Mock` |
| Inject dependencies | `@InjectMocks` |
| Create spy | `@Spy` |
| Initialize Mockito | `@ExtendWith(MockitoExtension.class)` |
| Stub return value | `when().thenReturn()` |
| Stub exception | `thenThrow()` |
| Dynamic behavior | `thenAnswer()` |
| Void method stubbing | `doThrow()` / `doAnswer()` |
| Verify invocation | `verify()` |
| Verify count | `times()` |
| Verify no calls | `verifyNoInteractions()` |
| Capture argument | `ArgumentCaptor` |
| Flexible argument | `any()` / `eq()` |
| Verify order | `InOrder` |
| Static mocking | `MockedStatic` |
| Constructor mocking | `MockedConstruction` |
| Spring bean mock | `@MockitoBean` |
| Controller slice | `@WebMvcTest` |
| Full context | `@SpringBootTest` |
| JPA slice | `@DataJpaTest` |

---

## 11. Final Hands-on Checklist

- [ ] All basic Mockito questions revised.
- [ ] Intermediate concepts revised.
- [ ] Advanced Mockito APIs revised.
- [ ] JUnit 5 integration revised.
- [ ] Spring Boot testing revised.
- [ ] Payment scenario implemented.
- [ ] Database failure scenario implemented.
- [ ] Retry scenario implemented.
- [ ] Batch processing scenario implemented.
- [ ] Controller test implemented.
- [ ] At least 5 coding interview tasks completed.
- [ ] All practical tests passing.

---

## 12. Navigation

- Previous: [Topic 14 — Mockito Best Practices](../14-best-practices/README.md)
- Main Guide: [Mockito Complete Guide](../README.md)
- Practical Projects: [Practical Projects](../practical-projects/README.md)

---

## 13. Learning Progress

| Topic | Status |
|---|---|
| 01 — Testing Fundamentals | In Progress |
| 02 — JUnit 5 Fundamentals | In Progress |
| 03 — Mockito Introduction | In Progress |
| 04 — Mockito Setup | In Progress |
| 05 — Mock and InjectMocks | In Progress |
| 06 — Stubbing | In Progress |
| 07 — Verification | In Progress |
| 08 — Argument Matchers | In Progress |
| 09 — ArgumentCaptor | In Progress |
| 10 — Spy vs Mock | In Progress |
| 11 — Advanced Mockito | In Progress |
| 12 — Spring Boot Testing | In Progress |
| 13 — Real-World Scenarios | In Progress |
| 14 — Best Practices | In Progress |
| 15 — Interview Questions | In Progress |
| Practical Projects | Not Started |

**Status Rule:** Interview notes complete hone ka matlab practical preparation complete hona nahi hai. Coding tasks aur practical verification bhi required hain.
