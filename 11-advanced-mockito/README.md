# Topic 11 — Advanced Mockito

**Repository:** `java-mockito-complete-guide`  
**Folder:** `11-advanced-mockito/`  
**File:** `README.md`  
**Java:** 21  
**Mockito:** 5.x  
**Testing Framework:** JUnit 5

---

## 1. Learning Objectives

Is topic ko complete karne ke baad tum:

- `thenAnswer()` aur `Answer<T>` understand kar paoge.
- Custom Answers implement kar paoge.
- `doAnswer()` use kar paoge.
- Consecutive stubbing implement kar paoge.
- Static methods mock kar paoge.
- Constructor mocking samajh paoge.
- `MockedStatic` aur `MockedConstruction` use kar paoge.
- Strict stubbing understand kar paoge.
- Timeout-based verification use kar paoge.
- Deep stubs aur default answers ke trade-offs samajh paoge.

---

## 2. thenAnswer() — Dynamic Stubbing

Normal stubbing mein hum predefined return value provide karte hain.

```java
when(userRepository.findById(1L))
        .thenReturn(Optional.of(user));
```

Lekin agar return value method ke input argument par depend karti ho, toh `thenAnswer()` use kar sakte hain.

### Example

```java
when(userRepository.findById(anyLong()))
        .thenAnswer(invocation -> {

            Long id = invocation.getArgument(0);

            User user = new User(
                    id,
                    "User-" + id,
                    "user@example.com"
            );

            return Optional.of(user);
        });
```

Ab:

```java
userRepository.findById(10L);
```

Return karega:

```text
User id = 10
Name = User-10
```

Aur:

```java
userRepository.findById(20L);
```

Return karega:

```text
User id = 20
Name = User-20
```

### Important Methods

| Method | Purpose |
|---|---|
| `invocation.getArgument(0)` | First argument retrieve karta hai |
| `invocation.getArgument(1)` | Second argument retrieve karta hai |
| `invocation.getArguments()` | Saare arguments retrieve karta hai |
| `invocation.callRealMethod()` | Real implementation execute karta hai |

`callRealMethod()` sirf tab use karo jab real implementation available aur intentionally required ho.

---

## 3. Answer Interface

Mockito ka `Answer<T>` interface custom mock behavior define karne ke liye use hota hai.

```java
import org.mockito.stubbing.Answer;

Answer<String> answer = invocation -> {

    String name = invocation.getArgument(0);

    return "Hello " + name;
};
```

Usage:

```java
when(userService.greet(anyString()))
        .thenAnswer(answer);
```

### Custom Answer Example

```java
Answer<Integer> answer = invocation -> {

    Integer first = invocation.getArgument(0);
    Integer second = invocation.getArgument(1);

    return first + second;
};
```

Is Answer ko two-argument method ki stubbing mein use kar sakte hain.

**Use cases:**

- Input-based dynamic responses.
- Generated IDs.
- Custom callback behavior.
- Complex test scenarios.

Simple return values ke liye `thenReturn()` zyada readable hai.

---

## 4. doAnswer() — Custom Behavior for Void Methods

Void methods ke liye `doAnswer()` useful hai.

Suppose:

```java
public interface NotificationService {

    void sendNotification(String message);
}
```

Test:

```java
doAnswer(invocation -> {

    String message = invocation.getArgument(0);

    System.out.println("Notification: " + message);

    return null;

}).when(notificationService)
        .sendNotification(anyString());
```

### Why return null?

Java void method koi return value nahi deta. Mockito `Answer` callback ko `null` return karna hota hai.

### Argument Verification Alternative

Agar sirf argument inspect karna hai, toh `ArgumentCaptor` bhi use kar sakte ho.

```java
notificationService.sendNotification("Order created");

ArgumentCaptor<String> captor =
        ArgumentCaptor.forClass(String.class);

verify(notificationService).sendNotification(captor.capture());

assertEquals("Order created", captor.getValue());
```

---

## 5. Consecutive Stubbing

Kabhi same method multiple calls par different values return karta hai.

```java
when(paymentService.checkStatus())
        .thenReturn("PENDING")
        .thenReturn("PROCESSING")
        .thenReturn("SUCCESS");
```

Calls:

```java
paymentService.checkStatus(); // PENDING
paymentService.checkStatus(); // PROCESSING
paymentService.checkStatus(); // SUCCESS
paymentService.checkStatus(); // SUCCESS
```

**Important:** Last configured answer subsequent calls par continue hota hai.

### Exception in Consecutive Stubbing

```java
when(paymentService.checkStatus())
        .thenReturn("PENDING")
        .thenThrow(new RuntimeException("Service unavailable"));
```

Behavior:

1. First call → `PENDING`.
2. Second call → Exception.
3. Subsequent calls → Exception.

---

## 6. Static Method Mocking

Normally static methods class ke through call hote hain.

```java
public class IdGenerator {

    public static String generate() {
        return UUID.randomUUID().toString();
    }
}
```

Agar test mein generated ID control karni ho, toh Mockito static mocking use kar sakte hain.

### Dependency

Mockito 5 mein static mocking ke liye Mockito inline mock maker default setup mein available hota hai. Mockito 5.x aur compatible JVM instrumentation environment required hai.

### Static Mock Example

```java
import org.junit.jupiter.api.Test;
import org.mockito.MockedStatic;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class IdGeneratorTest {

    @Test
    void shouldMockStaticMethod() {

        try (MockedStatic<IdGenerator> mocked =
                     mockStatic(IdGenerator.class)) {

            mocked.when(IdGenerator::generate)
                    .thenReturn("TEST-ID-101");

            String result = IdGenerator.generate();

            assertEquals("TEST-ID-101", result);

            mocked.verify(IdGenerator::generate);
        }
    }
}
```

### Important: try-with-resources

```java
try (MockedStatic<IdGenerator> mocked =
             mockStatic(IdGenerator.class)) {
    // Static mocking scope
}
```

Static mock scoped hota hai. `close()` hone par static mocking remove ho jati hai.

**Important:** Static mocks current thread ke scope mein work karte hain. Inhe global JVM-wide replacement mat samjho.

---

## 7. Static Mocking with Arguments

Example:

```java
public class CurrencyConverter {

    public static double convert(
            double amount,
            double rate
    ) {
        return amount * rate;
    }
}
```

Test:

```java
@Test
void shouldMockStaticMethodWithArguments() {

    try (MockedStatic<CurrencyConverter> mocked =
                 mockStatic(CurrencyConverter.class)) {

        mocked.when(() ->
                CurrencyConverter.convert(100, 83)
        ).thenReturn(8300.0);

        double result =
                CurrencyConverter.convert(100, 83);

        assertEquals(8300.0, result);
    }
}
```

Argument matchers ke saath:

```java
mocked.when(() ->
        CurrencyConverter.convert(
                anyDouble(),
                anyDouble()
        )
).thenReturn(1000.0);
```

---

## 8. Construction Mocking

Construction mocking se kisi class ke `new` object creation ko mock kar sakte hain.

Example:

```java
public class ExternalClient {

    public String fetchData() {
        return "Real external response";
    }
}
```

Production class:

```java
public class DataService {

    public String getData() {

        ExternalClient client = new ExternalClient();

        return client.fetchData();
    }
}
```

Is design mein dependency directly create ho rahi hai.

Test:

```java
import org.mockito.MockedConstruction;

@Test
void shouldMockConstruction() {

    try (MockedConstruction<ExternalClient> mocked =
                 mockConstruction(
                         ExternalClient.class,
                         (mock, context) -> {

                             when(mock.fetchData())
                                     .thenReturn("Mock response");
                         }
                 )) {

        DataService service = new DataService();

        String result = service.getData();

        assertEquals("Mock response", result);

        assertEquals(1, mocked.constructed().size());
    }
}
```

### MockedConstruction Methods

| Method | Purpose |
|---|---|
| `constructed()` | Created mock instances ki list |
| `context()` | Constructor invocation context |
| `arguments()` | Constructor arguments |

Construction mocking useful hai jab legacy code constructor ke andar dependencies create karta ho.

**Architectural recommendation:** New code mein constructor injection prefer karo. Construction mocking ko legacy testing ka tool samjho, normal dependency injection ka replacement nahi.

---

## 9. Timeout-Based Verification

Asynchronous behavior mein verify karna ho ki method specified duration ke andar call hua ya nahi, toh `timeout()` use kar sakte hain.

```java
verify(notificationService, timeout(1000))
        .sendNotification("Order created");
```

Meaning: Mockito maximum 1000 milliseconds tak wait karega ki expected invocation ho.

### Async Example

```java
@Test
void shouldVerifyAsyncInvocation() {

    ExecutorService executor =
            Executors.newSingleThreadExecutor();

    try {
        executor.submit(() ->
                notificationService.sendNotification(
                        "Order created"
                )
        );

        verify(notificationService, timeout(1000))
                .sendNotification("Order created");

    } finally {
        executor.shutdownNow();
    }
}
```

### timeout() vs after()

| timeout() | after() |
|---|---|
| Invocation milte hi verification pass ho sakta hai | Specified duration ke baad verification evaluate hoti hai |
| Early success possible | Full duration wait karta hai |
| Positive asynchronous checks ke liye useful | Time-window based checks ke liye use ho sakta hai |

**Caution:** Timing-based tests flaky ho sakte hain. Production-quality asynchronous tests mein latches, futures aur deterministic synchronization mechanisms prefer karo.

---

## 10. Strict Stubbing

Strict stubbing unnecessary ya incorrect stubbing detect karne mein help karta hai.

Mockito JUnit Jupiter extension normally strict stubbing behavior use karta hai.

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;
}
```

### Example of Unnecessary Stubbing

```java
@Test
void shouldFindUser() {

    when(userRepository.findById(1L))
            .thenReturn(Optional.empty());

    // Stub configured but never used.
    assertTrue(true);
}
```

Strict stubbing unused stub ko detect kar sakta hai aur `UnnecessaryStubbingException` report kar sakta hai.

### lenient()

Agar kisi particular stub ka unused rehna intentionally acceptable hai:

```java
lenient()
        .when(userRepository.findById(1L))
        .thenReturn(Optional.empty());
```

**Best practice:** `lenient()` ko default solution mat banao. Pehle unused stubbing remove karo.

---

## 11. Default Answer

Mockito mocks ke liye default answer customize kar sakte hain.

```java
UserService service =
        mock(
                UserService.class,
                RETURNS_DEFAULTS
        );
```

Mockito predefined default answers provide karta hai:

| Default Answer | Purpose |
|---|---|
| `RETURNS_DEFAULTS` | Standard default values |
| `RETURNS_SMART_NULLS` | Better diagnostic behavior for certain unstubbed reference returns |
| `RETURNS_DEEP_STUBS` | Chained method calls ke liye nested mocks |
| `CALLS_REAL_METHODS` | Available real methods execute karne ki koshish |

### RETURNS_SMART_NULLS

```java
UserRepository repository =
        mock(
                UserRepository.class,
                RETURNS_SMART_NULLS
        );
```

Smart nulls kuch unstubbed method calls ko debug karne mein better diagnostics de sakte hain.

### RETURNS_DEEP_STUBS

```java
OrderService service =
        mock(
                OrderService.class,
                RETURNS_DEEP_STUBS
        );
```

Deep stubs chained calls ko mock karne mein help karte hain.

Example:

```java
when(service.getOrder().getCustomer().getName())
        .thenReturn("Shivam");
```

**Caution:** Deep stubs test ko production object graph ke internal structure se tightly couple kar sakte hain. Inka use limited rakho.

### CALLS_REAL_METHODS

```java
Calculator calculator =
        mock(
                Calculator.class,
                CALLS_REAL_METHODS
        );
```

Available real implementations execute ho sakti hain. Constructors automatically execute honge, aisa assume mat karo.

---

## 12. BDD Mockito Style

Mockito BDD-style APIs provide karta hai.

Traditional style:

```java
when(userRepository.findById(1L))
        .thenReturn(Optional.of(user));

verify(userRepository).findById(1L);
```

BDD style:

```java
given(userRepository.findById(1L))
        .willReturn(Optional.of(user));

then(userRepository)
        .should()
        .findById(1L);
```

Static imports:

```java
import static org.mockito.BDDMockito.*;
```

### BDD Structure

- Given → Test setup.
- When → Actual operation.
- Then → Expected behavior verification.

BDD style behavior-oriented tests ko readable banata hai.

---

## 13. Real-World Practical Example

### Scenario: Payment Retry

Requirement:

1. First payment attempt fails.
2. Second attempt fails.
3. Third attempt succeeds.

Service:

```java
public class PaymentService {

    private final PaymentGateway paymentGateway;

    public PaymentService(PaymentGateway paymentGateway) {
        this.paymentGateway = paymentGateway;
    }

    public String processPayment() {

        return paymentGateway.charge();
    }
}
```

Test:

```java
@ExtendWith(MockitoExtension.class)
class PaymentServiceTest {

    @Mock
    private PaymentGateway paymentGateway;

    @InjectMocks
    private PaymentService paymentService;

    @Test
    void shouldReturnSuccessAfterRetries() {

        when(paymentGateway.charge())
                .thenThrow(
                        new RuntimeException("Temporary failure")
                )
                .thenThrow(
                        new RuntimeException("Temporary failure")
                )
                .thenReturn("SUCCESS");

        assertThrows(
                RuntimeException.class,
                () -> paymentService.processPayment()
        );

        assertThrows(
                RuntimeException.class,
                () -> paymentService.processPayment()
        );

        String result =
                paymentService.processPayment();

        assertEquals("SUCCESS", result);

        verify(paymentGateway, times(3)).charge();
    }
}
```

Note: Ye example consecutive stubbing demonstrate karta hai. Actual retry mechanism ko production service mein implement aur independently test karna hoga. Sirf consecutive stubbing se automatic retry behavior create nahi hota.

---

## 14. Common Mistakes

### Mistake 1 — Forgetting to Close Static Mock

Incorrect:

```java
MockedStatic<IdGenerator> mocked =
        mockStatic(IdGenerator.class);
```

Agar close nahi kiya toh same thread par baad ke tests affect ho sakte hain.

Correct:

```java
try (MockedStatic<IdGenerator> mocked =
             mockStatic(IdGenerator.class)) {
    // Test
}
```

### Mistake 2 — Overusing Static Mocking

Static methods heavily mock karne pad rahe hain toh design mein dependencies ko injectable banane par consider karo.

### Mistake 3 — Using lenient() Everywhere

Unused stubs hide ho sakte hain aur tests less reliable ban sakte hain.

### Mistake 4 — Overusing Deep Stubs

Long chained mocks brittle tests create kar sakte hain.

### Mistake 5 — Confusing Stubbing with Real Retry Logic

Multiple return values configure karne se retry algorithm implement nahi hota.

### Mistake 6 — Uncontrolled Timeout Tests

Fixed sleep aur arbitrary timeouts tests ko flaky bana sakte hain. Synchronization primitives prefer karo.

---

## 15. Best Practices

1. Simple stubbing ke liye `thenReturn()` prefer karo.
2. Dynamic response ke liye `thenAnswer()` use karo.
3. Void methods ke custom behavior ke liye `doAnswer()` use karo.
4. Static mocking ko legacy code tak limit rakho.
5. Static mocks ko try-with-resources mein close karo.
6. Constructor injection prefer karo; construction mocking exceptional situations ke liye rakho.
7. Strict stubbing enabled rakho.
8. Unnecessary `lenient()` avoid karo.
9. Deep stubs ko limited use karo.
10. Asynchronous tests deterministic synchronization se likho.
11. Mocked behavior ko actual business logic ka replacement mat samjho.

---

## 16. Maven Commands

### Run All Tests

```bash
mvn clean test
```

### Run Specific Test Class

```bash
mvn -Dtest=PaymentServiceTest test
```

### Run Specific Test Method

```bash
mvn -Dtest=PaymentServiceTest#shouldReturnSuccessAfterRetries test
```

### Run Tests with Detailed Output

```bash
mvn -Dtest=PaymentServiceTest -Dsurefire.useFile=false test
```

---

## 17. Interview Questions

**Q1. What is thenAnswer() in Mockito?**

`thenAnswer()` dynamic response define karta hai jo invocation arguments ya context par depend kar sakta hai.

**Q2. Difference between thenReturn() and thenAnswer()?**

`thenReturn()` fixed response deta hai. `thenAnswer()` invocation ke basis par dynamic response generate kar sakta hai.

**Q3. What is doAnswer()?**

`doAnswer()` custom behavior define karta hai, especially void methods aur spies ke liye.

**Q4. What is consecutive stubbing?**

Same method ke consecutive calls ke liye different return values ya exceptions configure karna.

**Q5. Can Mockito mock static methods?**

Haan. `MockedStatic` aur `mockStatic()` use karke static methods mock kar sakte hain.

**Q6. What is MockedConstruction?**

Ye constructor invocation ke through create hone wale objects ko mock karne deta hai.

**Q7. Why should MockedStatic be closed?**

Static mocking scoped hoti hai. Close karne se us scope mein configured static mock remove ho jata hai.

**Q8. What is strict stubbing?**

Unused ya inconsistent stubbing detect karke test quality improve karne wala Mockito behavior.

**Q9. What is RETURNS_DEEP_STUBS?**

Chained method calls ke liye nested mocks automatically provide karta hai.

**Q10. What is the problem with excessive deep stubbing?**

Tests production object graph aur internal implementation details se tightly coupled ho sakte hain.

**Q11. Difference between timeout() and after()?**

`timeout()` expected invocation milte hi pass ho sakta hai, jabki `after()` specified duration ke baad verification evaluate karta hai.

**Q12. Does consecutive stubbing implement retry logic?**

Nahi. Ye sirf different calls ke liye different mock responses configure karta hai. Retry logic application code mein implement hota hai.

---

## 18. Hands-on Exercises

- [ ] `thenAnswer()` se dynamic user response generate karo.
- [ ] `Answer<T>` interface implement karo.
- [ ] `doAnswer()` se void method arguments inspect karo.
- [ ] Consecutive stubbing implement karo.
- [ ] Consecutive stubbing mein exception configure karo.
- [ ] Static method mocking implement karo.
- [ ] `MockedStatic` lifecycle verify karo.
- [ ] Construction mocking implement karo.
- [ ] `timeout()` verification implement karo.
- [ ] Unnecessary stubbing error reproduce karo.
- [ ] `lenient()` ka impact compare karo.
- [ ] `RETURNS_DEEP_STUBS` experiment karo.
- [ ] Traditional Mockito aur BDD Mockito style compare karo.
- [ ] Payment retry test implement karo.

---

## 19. Completion Checklist

**Documentation**

- [ ] thenAnswer() understood.
- [ ] Answer interface understood.
- [ ] doAnswer() understood.
- [ ] Consecutive stubbing understood.
- [ ] Static mocking understood.
- [ ] Construction mocking understood.
- [ ] Timeout verification understood.
- [ ] Strict stubbing understood.
- [ ] Default answers understood.
- [ ] BDD Mockito understood.

**Practical**

- [ ] All examples implemented.
- [ ] Static mock lifecycle verified.
- [ ] Construction mocking tested.
- [ ] Payment scenario tested.
- [ ] All Maven tests passing.
- [ ] Common mistakes reproduced and fixed.

---

## 20. Navigation

- Previous: [Topic 10 — Spy vs Mock](../10-spy-vs-mock/README.md)
- Next: [Topic 12 — Spring Boot Testing](../12-spring-boot-testing/README.md)
- Main Guide: [Mockito Complete Guide](../README.md)

---

## 21. Learning Progress

| Topic | Status |
|---|---|
| 01 — Testing Fundamentals | In Progress |
| 02 — JUnit 5 Fundamentals | In Progress |
| 03 — Mockito Introduction | In Progress |
| 04 — Mockito Setup | In Progress |
| 05 — @Mock and @InjectMocks | In Progress |
| 06 — Mockito Stubbing | In Progress |
| 07 — Mockito Verification | In Progress |
| 08 — Argument Matchers | In Progress |
| 09 — ArgumentCaptor | In Progress |
| 10 — Spy vs Mock | In Progress |
| 11 — Advanced Mockito | In Progress |
| 12 — Spring Boot Testing | Not Started |
| 13 — Real-World Scenarios | Not Started |
| 14 — Best Practices | Not Started |
| 15 — Mockito Interview Questions | Not Started |
| Practical Projects | Not Started |

**Status Rule:** Topic tabhi Completed hoga jab documentation, practical implementation aur test verification teeno complete honge.
