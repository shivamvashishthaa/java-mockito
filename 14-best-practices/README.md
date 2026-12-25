# Topic 14 — Mockito Best Practices

**Repository:** `java-mockito-complete-guide`  
**Folder:** `14-best-practices/`  
**File:** `README.md`  
**Java:** 21  
**Mockito:** 5.x  
**JUnit:** 5.x

---

## 1. Learning Objectives

Is topic ko complete karne ke baad tum:

- Clean Mockito tests likh paoge.
- Correct mocking boundaries identify kar paoge.
- Unnecessary mocks avoid kar paoge.
- Test naming aur structure improve kar paoge.
- Stubbing aur verification ka correct use samajh paoge.
- Flaky tests identify aur prevent kar paoge.
- Mockito anti-patterns avoid kar paoge.
- Maintainable unit testing architecture design kar paoge.

---

## 2. Golden Rules of Mockito Testing

Mockito testing ke kuch important principles:

1. Test behavior, implementation details nahi.
2. Sirf external dependencies mock karo.
3. Har test independent hona chahiye.
4. Unnecessary stubbing avoid karo.
5. Meaningful assertions likho.
6. Real business logic ko mock mat karo.
7. Excessive interaction verification avoid karo.
8. Test data predictable rakho.
9. Exception scenarios cover karo.
10. Test readability ko priority do.

---

## 3. Best Practice 1 — Follow AAA Pattern

AAA ka meaning hai:

- Arrange
- Act
- Assert

### Example

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Test
    void shouldReturnUserWhenUserExists() {

        // Arrange: Prepare mock behavior and test data
        User user = new User(
                1L,
                "Shivam",
                "shivam@example.com"
        );

        when(userRepository.findById(1L))
                .thenReturn(Optional.of(user));

        // Act: Execute the actual method
        User result = userService.getUser(1L);

        // Assert: Verify expected behavior
        assertEquals("Shivam", result.getName());
        assertEquals("shivam@example.com", result.getEmail());

        verify(userRepository).findById(1L);
    }
}
```

### Why AAA?

| Phase | Responsibility |
|---|---|
| Arrange | Test data aur mock behavior setup |
| Act | Actual method execute |
| Assert | Result aur required interactions verify |

**Rule:** Ek test method mein multiple unrelated behaviors combine mat karo.

---

## 4. Best Practice 2 — Use Meaningful Test Names

Bad:

```java
@Test
void test1() {
}
```

Better:

```java
@Test
void shouldReturnUserWhenUserExists() {
}
```

Aur business scenario ke according:

```java
@Test
void shouldThrowExceptionWhenUserDoesNotExist() {
}
```

Recommended naming pattern:

```text
shouldExpectedBehaviorWhenCondition
```

Examples:

- `shouldSaveOrderWhenPaymentSucceeds`
- `shouldRejectOrderWhenInventoryUnavailable`
- `shouldThrowExceptionWhenDatabaseFails`
- `shouldNotSendNotificationWhenPaymentFails`

Test name se scenario aur expected behavior clear hona chahiye.

---

## 5. Best Practice 3 — Mock Only External Dependencies

Suppose:

```text
OrderService
    |
    |---- PaymentClient
    |
    |---- OrderRepository
    |
    |---- NotificationService
```

Ye dependencies mock karna reasonable hai because ye external boundaries hain.

Lekin `OrderService` ko mock karke usi ka behavior test karna meaningless hai.

### Bad Approach

```java
@Mock
private OrderService orderService;

@Test
void shouldPlaceOrder() {

    when(orderService.placeOrder(101L, 1000.0))
            .thenReturn(
                    new Order(101L, 1000.0, "CONFIRMED")
            );

    Order result = orderService.placeOrder(101L, 1000.0);

    assertEquals("CONFIRMED", result.status());
}
```

Is test mein actual business logic execute hi nahi ho rahi.

### Correct Approach

```java
@Mock
private PaymentClient paymentClient;

@Mock
private OrderRepository orderRepository;

@Mock
private NotificationService notificationService;

@InjectMocks
private OrderService orderService;
```

**Rule:** Class Under Test real rakho. Uski external dependencies ko requirement ke according mock karo.

---

## 6. Best Practice 4 — Avoid Unnecessary verify()

Mockito ka `verify()` useful hai, lekin har method call verify karna zaroori nahi.

### Over-Verification

```java
@Test
void shouldReturnUser() {

    when(userRepository.findById(1L))
            .thenReturn(Optional.of(user));

    User result = userService.getUser(1L);

    verify(userRepository).findById(1L);

    verifyNoMoreInteractions(userRepository);
}
```

`verifyNoMoreInteractions()` unnecessarily test ko implementation details se couple kar sakta hai.

### Better

```java
@Test
void shouldReturnUser() {

    when(userRepository.findById(1L))
            .thenReturn(Optional.of(user));

    User result = userService.getUser(1L);

    assertEquals("Shivam", result.getName());
}
```

Agar repository interaction khud business requirement hai, tab `verify()` add karo.

**Remember:** Result assertion aur interaction verification alag purposes serve karte hain.

---

## 7. Best Practice 5 — Avoid Unnecessary Stubbing

Bad:

```java
@Test
void shouldReturnUser() {

    when(userRepository.findById(1L))
            .thenReturn(Optional.of(user));

    when(userRepository.findAll())
            .thenReturn(List.of(user));

    User result = userService.getUser(1L);

    assertNotNull(result);
}
```

`findAll()` ka stub test mein use nahi ho raha.

Better:

```java
@Test
void shouldReturnUser() {

    when(userRepository.findById(1L))
            .thenReturn(Optional.of(user));

    User result = userService.getUser(1L);

    assertNotNull(result);
}
```

Mockito JUnit Jupiter extension strict stubbing support provide karta hai. Unused stubbing ko generally detect karke unnecessary test setup identify karne mein help karta hai.

`lenient()` ko routine workaround mat banao.

---

## 8. Best Practice 6 — Prefer Constructor Injection

Production code mein constructor injection prefer karo.

### Good

```java
@Service
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```

### Avoid When Possible

```java
@Service
public class UserService {

    @Autowired
    private UserRepository userRepository;
}
```

Constructor injection ke benefits:

- Dependencies explicit hoti hain.
- Immutable fields possible hain.
- Unit testing simple hoti hai.
- Missing dependencies early detect hoti hain.
- Mockito `@InjectMocks` ke saath easy setup hota hai.

---

## 9. Best Practice 7 — Use @InjectMocks Carefully

```java
@Mock
private UserRepository userRepository;

@InjectMocks
private UserService userService;
```

`@InjectMocks` Mockito ki injection facility hai. Ye Spring Dependency Injection ka replacement nahi hai.

Mockito constructor, setter/property aur field injection strategies attempt karta hai.

### Best Practice

- Production class mein constructor injection use karo.
- Required mocks explicitly declare karo.
- Complex object graph ko `@InjectMocks` ke bharose mat chhodo.
- Missing dependency ko manually create karne ki zaroorat ho toh `@BeforeEach` mein clear setup rakho.

---

## 10. Best Practice 8 — Avoid Deep Stubs

### Bad

```java
@Mock(answer = Answers.RETURNS_DEEP_STUBS)
private OrderService orderService;
```

Deep stubs chained method calls ke liye automatic mocks provide kar sakte hain.

Example:

```java
when(orderService.getOrder()
        .getCustomer()
        .getAddress()
        .getCity())
        .thenReturn("Noida");
```

Problem:

- Object graph ke internal structure se coupling.
- Refactoring difficult.
- Hidden dependencies.
- Test readability poor.

### Better

Required dependency ya simple value ko separately model karo.

```java
Address address = new Address("Noida");

Customer customer = new Customer(address);

Order order = new Order(customer);
```

Aur actual business dependency boundary ko mock karo.

---

## 11. Best Practice 9 — Use ArgumentCaptor Only When Needed

`ArgumentCaptor` tab use karo jab passed object ki actual values verify karni hon.

```java
ArgumentCaptor<User> captor =
        ArgumentCaptor.forClass(User.class);

verify(userRepository).save(captor.capture());

User savedUser = captor.getValue();

assertEquals("Shivam", savedUser.getName());
```

Har simple method call ke liye captor use mat karo.

Agar sirf interaction verify karna hai:

```java
verify(userRepository).findById(1L);
```

Agar stubbing mein condition match karni hai, toh `ArgumentCaptor` ke badle matcher use karna generally better hai.

---

## 12. Best Practice 10 — Use ArgumentMatchers Correctly

Correct:

```java
when(userRepository.findByNameAndStatus(
        eq("Shivam"),
        anyString()
)).thenReturn(user);
```

Incorrect:

```java
when(userRepository.findByNameAndStatus(
        "Shivam",
        anyString()
)).thenReturn(user);
```

Agar ek argument matcher use kiya hai, toh same invocation ke sabhi arguments matchers hone chahiye.

Literal values ke liye `eq()` use karo.

---

## 13. Best Practice 11 — Avoid Testing Private Methods Directly

Mockito private methods ko directly mock ya verify karne ka normal API provide nahi karta.

### Avoid

Private method ko test karne ke liye reflection-heavy test likhna.

### Better

Public behavior test karo:

```java
@Test
void shouldCalculateOrderTotal() {

    Order order = new Order(101L, 1000.0, "CREATED");

    double result = orderService.calculateTotal(order);

    assertEquals(1000.0, result);
}
```

Agar private logic complex hai aur independently testable business responsibility hai, toh use separate class/service mein extract karna consider karo.

---

## 14. Best Practice 12 — Avoid Flaky Tests

Flaky test kabhi pass hota hai aur kabhi fail, bina actual code change ke.

Common causes:

- Thread timing dependency.
- Shared mutable test data.
- Random test data.
- External network calls.
- Test execution order dependency.
- Static shared state.
- Uncontrolled clocks.

### Bad

```java
Thread.sleep(5000);

verify(notificationService).sendNotification();
```

### Better

Deterministic synchronization use karo.

Example: `CountDownLatch` ke through async event completion ka wait karo.

```java
CountDownLatch latch = new CountDownLatch(1);

doAnswer(invocation -> {
    latch.countDown();
    return null;
}).when(notificationService).sendNotification();

asyncService.process();

assertTrue(latch.await(2, TimeUnit.SECONDS));

verify(notificationService).sendNotification();
```

Is example mein `CountDownLatch` completion signal provide karta hai. Actual production async workflow aur executor behavior ko bhi integration tests mein validate karna chahiye.

---

## 15. Best Practice 13 — Separate Unit and Integration Tests

Recommended structure:

```text
src/test/java/
├── unit/
│   ├── UserServiceTest.java
│   └── OrderServiceTest.java
│
└── integration/
    ├── UserControllerIT.java
    └── OrderRepositoryIT.java
```

Naming convention aur Maven Surefire/Failsafe configuration ko consistent rakho.

Example:

- Unit tests: `*Test`
- Integration tests: `*IT`

Surefire normally `*Test` naming patterns run karta hai. Failsafe commonly integration tests ke liye `*IT` naming pattern use karta hai, provided plugin configuration is set up.

---

## 16. Best Practice 14 — Use Test Data Builders for Complex Objects

Large object creation ko har test mein repeat mat karo.

### Without Builder

```java
User user = new User(
        1L,
        "Shivam",
        "shivam@example.com"
);
```

Simple object ke liye ye perfectly fine hai.

Complex object ke liye test data factory/builder helpful ho sakta hai.

### Example

```java
public class UserTestData {

    public static User validUser() {

        return new User(
                1L,
                "Shivam",
                "shivam@example.com"
        );
    }
}
```

Usage:

```java
@Test
void shouldReturnUser() {

    User user = UserTestData.validUser();

    when(userRepository.findById(1L))
            .thenReturn(Optional.of(user));

    User result = userService.getUser(1L);

    assertEquals("Shivam", result.getName());
}
```

Test data factory tab useful hai jab same valid object multiple tests mein required ho.

---

## 17. Best Practice 15 — Test Negative Scenarios

Sirf happy path test karna sufficient nahi hai.

Example:

| Scenario | Expected Behavior |
|---|---|
| User exists | Return user |
| User missing | Throw exception |
| Repository failure | Propagate/translate exception |
| Null response | Handle safely |
| Invalid input | Reject request |
| External API timeout | Apply failure policy |
| Payment rejected | Do not confirm order |

Negative scenario example:

```java
@Test
void shouldThrowExceptionWhenUserDoesNotExist() {

    when(userRepository.findById(99L))
            .thenReturn(Optional.empty());

    assertThrows(
            UserNotFoundException.class,
            () -> userService.getUser(99L)
    );

    verify(userRepository).findById(99L);
}
```

---

## 18. Best Practice 16 — Keep Test Isolation

Har test ko independently execute kar paana chahiye.

Avoid:

- Shared mutable static test data.
- Ek test ke result par doosre test ki dependency.
- Database cleanup ke bina shared records.
- Test order assume karna.

JUnit `@BeforeEach` har test se pehle setup run karta hai.

```java
@BeforeEach
void setUp() {

    // Prepare fresh test data.
}
```

MockitoExtension ke saath mocks automatically initialize hote hain. Normally manually `MockitoAnnotations.openMocks()` call karne ki zaroorat nahi hoti.

---

## 19. Best Practice 17 — Use Appropriate Assertions

Weak:

```java
assertNotNull(result);
```

Stronger:

```java
assertNotNull(result);
assertEquals(101L, result.getId());
assertEquals("CONFIRMED", result.getStatus());
```

Exception assertion:

```java
UserNotFoundException exception = assertThrows(
        UserNotFoundException.class,
        () -> userService.getUser(99L)
);

assertEquals("User not found", exception.getMessage());
```

Assertion ko business requirement ke according rakho.

---

## 20. Mockito Anti-Patterns

| Anti-Pattern | Problem | Better Approach |
|---|---|---|
| Mocking class under test | Actual logic execute nahi hoti | Real class use karo |
| Too many mocks | Excessive coupling | Dependencies simplify karo |
| Deep stubs | Object graph coupling | Explicit dependencies |
| Unnecessary stubbing | Confusing setup | Minimum stubbing |
| Excessive verification | Implementation coupling | Important interactions only |
| Testing private methods | Internal details coupling | Public behavior test |
| Shared test state | Flaky tests | Independent setup |
| Thread.sleep() | Timing-dependent tests | Deterministic synchronization |
| Mocking everything | Real integration verify nahi hoti | Appropriate integration tests |
| Blind lenient() | Unused stubs hide hote hain | Strict stubbing maintain karo |

---

## 21. Production-Grade Test Review Checklist

Code review ke waqt ye questions check karo:

- Kya test actual business behavior verify karta hai?
- Kya class under test real hai?
- Kya unnecessary dependencies mock ki gayi hain?
- Kya test meaningful assertions rakhta hai?
- Kya failure scenarios cover hain?
- Kya interaction verification necessary hai?
- Kya test deterministic hai?
- Kya test independent hai?
- Kya test naming readable hai?
- Kya unit aur integration test boundaries clear hain?
- Kya mocks realistic behavior represent karte hain?
- Kya test refactoring ke baad bhi meaningful rahega?

---

## 22. Interview Questions

**Q1. What are Mockito best practices?**

Mock only required dependencies, follow AAA, use meaningful test names, avoid unnecessary stubbing, and verify business behavior.

**Q2. Why should we avoid mocking the class under test?**

Class under test ko mock karne par actual business logic execute nahi hoti.

**Q3. Why should we avoid deep stubs?**

Deep stubs object graph ke internal structure ke saath tight coupling create karte hain.

**Q4. What is strict stubbing?**

Strict stubbing unnecessary ya mismatched stubbing detect karne mein help karta hai.

**Q5. Why is verifyNoMoreInteractions() discouraged when overused?**

Ye tests ko internal implementation details ke saath tightly couple kar sakta hai.

**Q6. How do you avoid flaky tests?**

Deterministic data, isolated test state, controlled async synchronization aur external dependency isolation use karke.

**Q7. Should we mock repositories in every test?**

Nahi. Service unit tests mein repository mock ho sakti hai. Repository behavior ke liye actual database integration test chahiye.

**Q8. What is the AAA pattern?**

Arrange, Act, Assert — test setup, execution aur verification ke three phases.

**Q9. What is the difference between unit and integration tests?**

Unit tests isolated component behavior test karti hain. Integration tests multiple components ya infrastructure interactions validate karti hain.

**Q10. Why is constructor injection preferred?**

Dependencies explicit hoti hain, immutability possible hoti hai aur unit testing easy hoti hai.

---

## 23. Hands-on Assignments

- [ ] Existing Mockito tests ko AAA pattern mein refactor karo.
- [ ] Test method names improve karo.
- [ ] Unnecessary stubbing remove karo.
- [ ] Unnecessary `verifyNoMoreInteractions()` remove karo.
- [ ] Class under test ko real rakho.
- [ ] Complex test data factory implement karo.
- [ ] Negative scenarios add karo.
- [ ] Shared mutable state remove karo.
- [ ] Flaky async test ko deterministic banao.
- [ ] Unit aur integration tests separate karo.
- [ ] Test suite ka execution time compare karo.
- [ ] Code review checklist apply karo.

---

## 24. Completion Checklist

**Concepts**

- [ ] AAA Pattern.
- [ ] Meaningful test naming.
- [ ] Mocking boundaries.
- [ ] Strict stubbing.
- [ ] Constructor injection.
- [ ] ArgumentCaptor best practices.
- [ ] Deep stubs avoidance.
- [ ] Flaky test prevention.
- [ ] Test isolation.
- [ ] Unit vs Integration separation.

**Practical**

- [ ] Existing tests refactored.
- [ ] Anti-patterns identified.
- [ ] Negative scenarios covered.
- [ ] Test suite independently executable.
- [ ] Maven test execution successful.
- [ ] Code review checklist applied.

---

## 25. Navigation

- Previous: [Topic 13 — Real-World Mockito Scenarios](../13-real-world-scenarios/README.md)
- Next: [Topic 15 — Mockito Interview Questions](../15-mockito-interview-questions/README.md)
- Main Guide: [Mockito Complete Guide](../README.md)

---

## 26. Learning Progress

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
| 15 — Mockito Interview Questions | Not Started |
| Practical Projects | Not Started |

**Status Rule:** Documentation draft complete hone se topic Completed nahi hota. Practical implementation aur verification bhi required hain.
