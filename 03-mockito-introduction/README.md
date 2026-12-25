# Topic 03 — Mockito Introduction

**Repository:** Java Mockito Complete Guide  
**Topic:** 03 — Mockito Introduction  
**Level:** Beginner to Intermediate  
**Status:** In Progress  
**Prerequisites:** Core Java, JUnit 5, Unit Testing Fundamentals  
**Java Version:** 21  
**Mockito Version:** 5.x

---

## Table of Contents

1. What is Mockito?
2. Why Do We Need Mockito?
3. Problems Without Mockito
4. What is Mocking?
5. What is a Test Double?
6. Types of Test Doubles
7. Dummy vs Stub vs Fake vs Mock vs Spy
8. Mockito vs JUnit
9. How Mockito Works
10. Mockito Architecture
11. Dependency Isolation
12. Mockito Basic Example
13. Real-World Example
14. Advantages of Mockito
15. Limitations of Mockito
16. Common Mistakes
17. Best Practices
18. Interview Questions
19. Hands-on Exercises
20. Completion Checklist
21. Next Topic

---

## 1. What is Mockito?

Mockito is an open-source mocking framework for Java applications.

Iska primary purpose unit testing ke time dependent objects ke behaviour ko simulate karna hai.

Mockito ki help se hum mock objects create kar sakte hain, unke method responses configure kar sakte hain aur verify kar sakte hain ki expected method interactions hui hain ya nahi.

### Example

Suppose humare paas OrderService hai jo OrderRepository par dependent hai.

```text
OrderService
     |
OrderRepository
     |
Database
```

OrderService ko test karne ke liye har baar actual database ki requirement nahi honi chahiye.

Mockito ke through hum OrderRepository ka mock object create kar sakte hain.

```text
OrderServiceTest
      |
      v
OrderService
      |
      v
Mock OrderRepository
```

Ab hum repository ka behaviour control kar sakte hain bina actual database connect kiye.

**Important:** Mockito actual database ya external service ka replacement nahi hai. Ye unit testing mein dependencies ka controlled test double provide karta hai.

---

## 2. Why Do We Need Mockito?

Real-world Spring Boot applications mein ek class multiple dependencies par depend karti hai.

Example:

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final PaymentService paymentService;
    private final NotificationService notificationService;

    public OrderService(
            OrderRepository orderRepository,
            PaymentService paymentService,
            NotificationService notificationService) {

        this.orderRepository = orderRepository;
        this.paymentService = paymentService;
        this.notificationService = notificationService;
    }
}
```

Agar hum OrderService ko test karna chahte hain toh humein uski dependencies ka behaviour control karna padega.

Mockito ye kaam easy banata hai.

### Benefits

1. Dependencies ko isolate karna.
2. External services ki dependency reduce karna.
3. Database connection ke bina service test karna.
4. Expected dependency responses configure karna.
5. Exception scenarios test karna.
6. Method interactions verify karna.
7. Faster unit tests likhna.
8. Negative scenarios test karna.

---

## 3. Problems Without Mockito

Suppose hum ek OrderService test kar rahe hain.

```java
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public String createOrder() {

        orderRepository.saveOrder();

        return "Order Created";
    }
}
```

Repository:

```java
public class OrderRepository {

    public void saveOrder() {

        // Database save operation
    }
}
```

Agar actual repository use karenge toh test ke liye database setup ki requirement ho sakti hai.

Problems:

- Database availability required ho sakti hai.
- Test execution slow ho sakta hai.
- Database data cleanup manage karna padega.
- External dependency ki failure se test fail ho sakta hai.
- Service logic aur database behaviour mix ho sakte hain.

### Mockito Solution

Mockito se repository ka mock object create karenge.

```java
OrderRepository repository = mock(OrderRepository.class);

OrderService orderService = new OrderService(repository);

String result = orderService.createOrder();

assertEquals("Order Created", result);

verify(repository).saveOrder();
```

Yahan actual database call execute nahi hogi.

Mockito mock method interaction record karega aur hum verify kar sakte hain ki `saveOrder()` call hua ya nahi.

---

## 4. What is Mocking?

Mocking ek technique hai jisme actual dependency ki jagah controlled mock object use kiya jata hai.

Mock object:

- Actual implementation execute nahi karta.
- Configured responses return kar sakta hai.
- Method calls record karta hai.
- Interaction verification support karta hai.

### Example

```java
UserRepository repository = mock(UserRepository.class);
```

Yahan `repository` actual database repository nahi hai.

Ye Mockito-generated mock object hai.

Hum iska behaviour configure kar sakte hain:

```java
when(repository.findUserName())
        .thenReturn("Shivam");
```

Jab `findUserName()` call hoga, mock `"Shivam"` return karega.

**Important:** Mockito mock by default methods ke liye default values return karta hai, jaise object ke liye `null`, boolean ke liye `false`, numeric primitives ke liye zero. Har method ko manually stub karna zaroori nahi hota.

---

## 5. What is a Test Double?

Test Double ek generic term hai jo testing ke purpose se use hone wale replacement objects ko describe karti hai.

Real dependency ki jagah test double use kiya ja sakta hai.

Example:

```text
Real Payment Gateway
        |
        | Replaced During Testing
        |
Mock Payment Gateway
```

Testing ke time hum actual payment process execute nahi karna chahte.

Isliye controlled test double use karte hain.

Test doubles ke commonly discussed types:

1. Dummy
2. Stub
3. Fake
4. Mock
5. Spy

---

## 6. Types of Test Doubles

### 6.1 Dummy

Dummy object sirf method arguments fulfil karne ke liye pass kiya jata hai.

Iska actual behaviour testing mein important nahi hota.

Example:

```java
public class NotificationService {

    public void sendNotification(String message) {
        System.out.println(message);
    }
}
```

Dummy object example:

```java
@Test
void shouldProcessOrder() {

    Object dummyContext = new Object();

    // Dummy context is only supplied as an argument.
}
```

**Use Case:** Jab method signature ko argument required ho lekin test mein us argument ka use nahi hota.

### 6.2 Stub

Stub predefined responses return karta hai.

Example:

```java
when(userRepository.findUserName())
        .thenReturn("Shivam");
```

Jab method execute hoga, configured value return hogi.

**Use Case:**

- Database response simulate karna.
- External API response simulate karna.
- Payment success response simulate karna.

### 6.3 Fake

Fake ek lightweight working implementation hoti hai jo actual dependency ka simplified behaviour provide karti hai.

Example:

```java
public interface UserRepository {

    void save(String username);

    String find();
}
```

Fake implementation:

```java
public class FakeUserRepository implements UserRepository {

    private String username;

    @Override
    public void save(String username) {
        this.username = username;
    }

    @Override
    public String find() {
        return username;
    }
}
```

Ye actual database use nahi karta.

Isme simplified in-memory storage use ho rahi hai.

**Use Case:** Testing ke liye lightweight in-memory implementation provide karna.

### 6.4 Mock

Mock object interactions record karta hai aur verify karne deta hai ki expected methods call hue ya nahi.

Example:

```java
UserRepository repository = mock(UserRepository.class);

UserService service = new UserService(repository);

service.createUser();

verify(repository).save();
```

**Use Case:**

- Repository method call verify karna.
- Notification service call verify karna.
- Payment service invocation verify karna.

### 6.5 Spy

Spy ek real object ko wrap karta hai aur uski real behaviour ko generally retain karta hai.

Specific methods ko override ya stub bhi kar sakte hain.

Example:

```java
List<String> list = new ArrayList<>();

List<String> spyList = spy(list);

spyList.add("Java");

assertEquals(1, spyList.size());

verify(spyList).add("Java");
```

**Use Case:** Existing real object ki behaviour ke saath selected method interactions observe karna.

---

## 7. Dummy vs Stub vs Fake vs Mock vs Spy

| Type | Purpose | Example |
|---|---|---|
| Dummy | Required argument provide karna | Unused context |
| Stub | Predefined response dena | Return username |
| Fake | Simplified working implementation | In-memory repository |
| Mock | Interactions verify karna | Verify save() |
| Spy | Real object behaviour observe karna | Spy on ArrayList |

### Easy Mental Model

- Dummy: Bas argument complete karna hai.
- Stub: Fixed response chahiye.
- Fake: Lightweight working implementation chahiye.
- Mock: Verify karna hai ki method call hua ya nahi.
- Spy: Real object ko use karte hue selected interactions observe karne hain.

**Important:** Ye roles hain, completely separate technologies nahi. Mockito mocks ko stub bhi kar sakta hai aur spies par interactions verify bhi kar sakta hai.

---

## 8. Mockito vs JUnit

Mockito aur JUnit dono ka purpose different hai.

| JUnit 5 | Mockito |
|---|---|
| Testing framework | Mocking framework |
| Test execution | Mock object creation |
| Assertions | Stubbing |
| Lifecycle management | Interaction verification |
| @Test | @Mock |
| assertEquals() | when() |
| assertThrows() | thenThrow() |

### Combined Usage

```java
@Test
void shouldReturnUser() {

    UserRepository repository = mock(UserRepository.class);

    when(repository.findUserName())
            .thenReturn("Shivam");

    String result = repository.findUserName();

    assertEquals("Shivam", result);

    verify(repository).findUserName();
}
```

Yahan:

- `@Test` — JUnit.
- `when()` — Mockito.
- `thenReturn()` — Mockito.
- `assertEquals()` — JUnit.
- `verify()` — Mockito.

---

## 9. How Mockito Works

Mockito internally mock objects create karta hai aur unki method invocations intercept karta hai.

Mockito 5 mein inline mock maker default hota hai.

Is implementation mein Byte Buddy based instrumentation use hoti hai.

Simplified flow:

```text
Test Class
    |
    v
Mockito API
    |
    v
Mock Creation
    |
    v
Method Invocation Interception
    |
    v
Configured Behaviour
    |
    v
Return Value / Exception
    |
    v
Interaction Verification
```

### Step-by-Step

1. Test class mock object create karti hai.
2. Mockito mock implementation prepare karta hai.
3. Test method mock dependency call karta hai.
4. Mockito invocation intercept karta hai.
5. Configured stubbing check hoti hai.
6. Matching behaviour execute hota hai.
7. Interaction verify ki ja sakti hai.

**Note:** Ye simplified conceptual flow hai. Mockito ki actual internal implementation mein invocation handlers, mock makers aur bytecode instrumentation jaise components hote hain.

---

## 10. Mockito Architecture

Important components:

| Component | Responsibility |
|---|---|
| Mockito API | Mocking operations provide karna |
| Mock Maker | Mock objects create karna |
| Byte Buddy | Runtime bytecode generation/instrumentation |
| Invocation Handler | Method invocation handle karna |
| Stubbing | Configured method behaviour |
| Verification | Method interaction verify karna |

### Mock Creation Flow

```text
Mockito.mock()
      |
      v
Mock Maker
      |
      v
Byte Buddy Instrumentation
      |
      v
Generated Mock Object
      |
      v
Invocation Handling
```

Mockito 5 ka default inline mock maker final classes aur final methods ko bhi mock kar sakta hai, subject to JVM instrumentation and platform limitations.

---

## 11. Dependency Isolation

Dependency Isolation ka matlab hai jis class ko test karna hai uski external dependencies ko control karna.

### Example Architecture

```text
OrderService
    |
    |-------------------|
    |         |         |
    v         v         v
Repository  Payment  Notification
            Service    Service
```

Testing mein:

```text
             OrderServiceTest
                    |
                    v
                OrderService
                    |
          -----------------------
          |          |          |
          v          v          v
        Mock       Mock       Mock
      Repository  Payment   Notification
                  Service     Service
```

Ab OrderService ka business logic independently test kiya ja sakta hai.

### Benefits

- External systems ki dependency kam.
- Controlled test scenarios.
- Faster execution.
- Independent unit testing.
- Failure scenarios simulate karna easy.

**Important:** Dependency isolation ka matlab ye nahi ki actual integrations ko kabhi test nahi karna. Integration testing separately required hai.

---

## 12. Mockito Basic Example

### Step 1 — Create Interface

```java
public interface UserRepository {

    String findUserName();
}
```

### Step 2 — Create Service

```java
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public String getUserName() {

        return userRepository.findUserName();
    }
}
```

### Step 3 — Create Test Class

```java
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.Mockito.*;

class UserServiceTest {

    @Test
    void shouldReturnUserName() {

        // Arrange
        UserRepository repository = mock(UserRepository.class);

        UserService userService = new UserService(repository);

        when(repository.findUserName())
                .thenReturn("Shivam");

        // Act
        String result = userService.getUserName();

        // Assert
        assertEquals("Shivam", result);

        verify(repository).findUserName();
    }
}
```

### Explanation

**1. Mock Creation**

```java
UserRepository repository = mock(UserRepository.class);
```

Mockito repository ka mock object create karta hai.

**2. Service Initialization**

```java
UserService userService = new UserService(repository);
```

Mock repository constructor ke through inject hota hai.

**3. Stubbing**

```java
when(repository.findUserName())
        .thenReturn("Shivam");
```

Mock method ke liye predefined response configure hota hai.

**4. Method Execution**

```java
String result = userService.getUserName();
```

Service mock repository ka method call karti hai.

**5. Assertion**

```java
assertEquals("Shivam", result);
```

Expected aur actual values compare hoti hain.

**6. Verification**

```java
verify(repository).findUserName();
```

Verify karta hai ki repository method call hua.

---

## 13. Real-World Example — Order Management

Suppose hum OrderService test kar rahe hain.

### Business Flow

```text
Create Order
     |
     v
Check Inventory
     |
     v
Process Payment
     |
     v
Save Order
     |
     v
Send Notification
```

### Dependencies

```java
public interface InventoryService {

    boolean isAvailable(String productId);
}

public interface PaymentService {

    boolean processPayment(double amount);
}

public interface OrderRepository {

    void saveOrder(String productId, double amount);
}

public interface NotificationService {

    void sendNotification(String message);
}
```

### OrderService

```java
public class OrderService {

    private final InventoryService inventoryService;
    private final PaymentService paymentService;
    private final OrderRepository orderRepository;
    private final NotificationService notificationService;

    public OrderService(
            InventoryService inventoryService,
            PaymentService paymentService,
            OrderRepository orderRepository,
            NotificationService notificationService) {

        this.inventoryService = inventoryService;
        this.paymentService = paymentService;
        this.orderRepository = orderRepository;
        this.notificationService = notificationService;
    }

    public String createOrder(String productId, double amount) {

        if (!inventoryService.isAvailable(productId)) {
            return "OUT_OF_STOCK";
        }

        if (!paymentService.processPayment(amount)) {
            return "PAYMENT_FAILED";
        }

        orderRepository.saveOrder(productId, amount);

        notificationService.sendNotification("Order Created");

        return "SUCCESS";
    }
}
```

### Mockito Test

```java
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.Mockito.*;

class OrderServiceTest {

    @Test
    void shouldCreateOrderSuccessfully() {

        // Arrange
        InventoryService inventory = mock(InventoryService.class);
        PaymentService payment = mock(PaymentService.class);
        OrderRepository repository = mock(OrderRepository.class);
        NotificationService notification = mock(NotificationService.class);

        OrderService orderService = new OrderService(
                inventory,
                payment,
                repository,
                notification
        );

        when(inventory.isAvailable("P101"))
                .thenReturn(true);

        when(payment.processPayment(1000))
                .thenReturn(true);

        // Act
        String result = orderService.createOrder("P101", 1000);

        // Assert
        assertEquals("SUCCESS", result);

        verify(inventory).isAvailable("P101");
        verify(payment).processPayment(1000);
        verify(repository).saveOrder("P101", 1000);
        verify(notification).sendNotification("Order Created");
    }
}
```

### Test Scenario

| Scenario | Expected Result |
|---|---|
| Inventory available + Payment success | SUCCESS |
| Inventory unavailable | OUT_OF_STOCK |
| Payment failure | PAYMENT_FAILED |
| Successful order | Save and notification called |

Is example se samajh aata hai ki Mockito external dependencies ko control karke service business logic test karne mein help karta hai.

---

## 14. Advantages of Mockito

1. Dependencies isolate karna.
2. Mock objects quickly create karna.
3. External API responses simulate karna.
4. Database calls avoid karna in unit tests.
5. Exception scenarios simulate karna.
6. Method invocation verify karna.
7. JUnit 5 ke saath integration.
8. Readable testing code.

---

## 15. Limitations of Mockito

1. Mockito actual integration testing replace nahi karta.
2. Excessive mocking tests ko implementation-dependent bana sakti hai.
3. Mocked dependencies ka behaviour actual systems se different ho sakta hai.
4. Over-verification tests ko brittle bana sakta hai.
5. Mockito use karne se automatically good test coverage guarantee nahi hoti.
6. Complex mocking se real business logic testing weak ho sakti hai.

---

## 16. Common Mistakes

1. Har class ko mock kar dena.
2. Class under test ko hi mock kar dena.
3. Mock aur Spy ko same samajhna.
4. Stub aur Mock ke roles confuse karna.
5. Actual dependency integration test na karna.
6. Har method call par unnecessary verification karna.
7. Unnecessary stubbing karna.
8. Constructor injection ke benefits ignore karna.

---

## 17. Best Practices

- Constructor Injection prefer karo.
- Sirf external dependencies mock karo.
- Business logic ko real execute hone do.
- Meaningful test scenarios likho.
- Happy path aur failure path dono test karo.
- Unnecessary stubbing avoid karo.
- Interaction verification sirf jab important ho tab use karo.
- Unit aur Integration Testing separately maintain karo.

---

## 18. Interview Questions and Answers

### Q1. What is Mockito?

Mockito is a Java mocking framework used to create mock objects, configure their behaviour, and verify interactions during unit testing.

### Q2. Why do we use Mockito?

Mockito helps isolate dependencies so that a class can be tested independently without requiring actual external systems.

### Q3. What is Mocking?

Mocking is a testing technique in which a controlled replacement object is used instead of a real dependency.

### Q4. What is a Test Double?

A Test Double is a generic term for a replacement object used during testing, such as a Dummy, Stub, Fake, Mock, or Spy.

### Q5. Difference between Stub and Mock?

A Stub provides predefined responses, whereas a Mock is commonly used to verify interactions. Mockito mocks can perform both roles.

### Q6. Difference between Mock and Spy?

A Mock generally uses configured behaviour, whereas a Spy wraps a real object and generally retains its real behaviour.

### Q7. Can Mockito mock interfaces?

Yes. Mockito can create mock implementations for interfaces.

### Q8. Can Mockito mock final classes?

Yes. Mockito 5 uses the inline mock maker by default, which supports final classes and final methods, subject to instrumentation limitations.

### Q9. Can Mockito replace an actual database?

Mockito can simulate repository dependency behaviour during unit testing, but it does not replace actual database integration testing.

### Q10. What is Dependency Isolation?

Dependency Isolation means testing a class independently by controlling or replacing its external dependencies.

### Q11. What is Byte Buddy?

Byte Buddy is a Java library used for runtime bytecode generation and instrumentation. Mockito uses it in its mock creation infrastructure.

### Q12. Can we use Mockito without JUnit?

Yes. Mockito can be used with other testing frameworks. JUnit is commonly used alongside Mockito for Java unit testing.

### Q13. Does Mockito execute actual method implementation?

For ordinary mocks, unstubbed methods do not execute the original implementation. Spies generally invoke real methods unless their behaviour is changed through stubbing.

### Q14. What is Interaction Verification?

It verifies whether a particular method was called with expected arguments and invocation count.

### Q15. What is the difference between Unit Testing and Mocking?

Unit Testing is a testing approach, whereas Mocking is a technique used to isolate dependencies during testing.

---

## 19. Hands-on Exercises

### Exercise 01 — User Service

Create:

- UserRepository interface.
- UserService class.
- UserServiceTest class.

Test:

- User found.
- User not found.
- Repository response configured using Mockito.

### Exercise 02 — Payment Service

Create PaymentService and PaymentGateway.

Test:

- Payment successful.
- Payment failed.
- Gateway exception.

### Exercise 03 — Test Double Comparison

Implement:

- Dummy example.
- Stub example.
- Fake repository.
- Mockito mock.
- Mockito spy.

Identify when each technique is appropriate.

### Exercise 04 — Order Management

Implement the OrderService example.

Test:

- Inventory success.
- Inventory failure.
- Payment success.
- Payment failure.
- Repository invocation.
- Notification invocation.

---

## 20. Completion Checklist

- [ ] Mockito introduction understood.
- [ ] Why Mockito is needed understood.
- [ ] Mocking concept understood.
- [ ] Test Double understood.
- [ ] Dummy understood.
- [ ] Stub understood.
- [ ] Fake understood.
- [ ] Mock understood.
- [ ] Spy understood.
- [ ] Mockito vs JUnit understood.
- [ ] Mockito internal working understood.
- [ ] Dependency Isolation understood.
- [ ] Basic Mockito example executed.
- [ ] Order Management example implemented.
- [ ] Interview questions revised.
- [ ] Hands-on exercises completed.

---

## 21. Key Takeaways

1. Mockito is a Java mocking framework.
2. Mockito helps isolate external dependencies.
3. Test Doubles include Dummy, Stub, Fake, Mock, and Spy.
4. Stubbing configures mock responses.
5. Verification checks method interactions.
6. Mockito works alongside JUnit.
7. Mockito does not replace Integration Testing.
8. Good unit tests should focus on business behaviour rather than excessive mocking.

---

## 22. Next Topic

**Topic 04 — Mockito Setup**

Upcoming coverage:

- Mockito Maven dependencies.
- JUnit 5 and Mockito compatibility.
- Mockito Core.
- Mockito JUnit Jupiter Extension.
- Maven Surefire Plugin.
- Project configuration.
- First complete Maven testing project.
- Mockito setup verification.
- Running tests from terminal and IDE.

**Previous:** [Topic 02 — JUnit 5 Fundamentals](../02-junit5-fundamentals/README.md)

**Next:** [Topic 04 — Mockito Setup](../04-mockito-setup/README.md)
