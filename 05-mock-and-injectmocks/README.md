# Topic 05 — @Mock and @InjectMocks

**Track:** Java Mockito Complete Guide  
**Topic:** 05 — @Mock and @InjectMocks  
**Level:** Beginner to Intermediate  
**Java Version:** 21  
**Mockito Version:** 5.25.0  
**Testing Framework:** JUnit 5

---

## 1. Objective

Is topic ka goal Mockito ke do important annotations ko deeply understand karna hai:

- `@Mock`
- `@InjectMocks`

Is topic ke baad hum:

- Mock object create karna samjhenge.
- Real object aur mock object ka difference samjhenge.
- `@Mock` ka behavior understand karenge.
- `@InjectMocks` ka dependency injection mechanism samjhenge.
- Constructor, setter aur field injection ka behavior samjhenge.
- Mockito injection limitations identify kar payenge.
- Multiple dependencies ke saath practical tests likh payenge.

## 2. What is a Mock Object?

Mock object ek simulated dependency hoti hai jo real implementation ki jagah test mein use hoti hai.

Example:

Ek `OrderService` ko `PaymentService` ki dependency chahiye.

Normally:

```text
OrderService
     |
     v
PaymentService
     |
     v
Payment Gateway
```

Unit testing mein hum actual payment gateway call nahi karna chahte.

Isliye:

```text
OrderService
     |
     v
PaymentService Mock
     |
     v
Configured Test Response
```

Isse hum external dependency ko isolate karke `OrderService` ka business logic test kar sakte hain.

## 3. What is @Mock?

`@Mock` annotation Mockito ko ek mock object create karne ke liye instruct karta hai.

Example:

```java
@Mock
private PaymentService paymentService;
```

Yahan `paymentService` ek Mockito mock object hoga.

Important points:

- Real `PaymentService` implementation execute nahi hogi.
- Mock ka behavior default Mockito behavior follow karega.
- Required behavior hum stubbing ke through define kar sakte hain.
- Mock interactions verify kar sakte hain.

### Without @Mock

```java
PaymentService paymentService =
        Mockito.mock(PaymentService.class);
```

### With @Mock

```java
@Mock
private PaymentService paymentService;
```

Dono approaches mock create karti hain.

Difference ye hai ki annotation approach ko initialize karne ke liye MockitoExtension ya `MockitoAnnotations.openMocks()` ki zaroorat hoti hai.

## 4. What is @InjectMocks?

`@InjectMocks` Mockito ko class-under-test ka instance create karne aur available Mockito mocks ya spies ko uski dependencies mein inject karne ki koshish karne ke liye instruct karta hai.

Example:

```java
@Mock
private PaymentService paymentService;

@InjectMocks
private OrderService orderService;
```

Yahan:

- `paymentService` mock create hoga.
- `orderService` real object hoga.
- Mockito available mock ko `OrderService` mein inject karne ki koshish karega.

**Important:** `@InjectMocks` khud mock object create nahi karta. Ye class-under-test ka real instance initialize karta hai.

## 5. @Mock vs @InjectMocks

| Feature | @Mock | @InjectMocks |
|---|---|---|
| Purpose | Mock dependency create karna | Test object initialize karna |
| Object type | Mock | Usually real object |
| Real methods | Execute nahi hoti | Real methods execute hoti hain |
| Stubbing | Supported | Directly intended nahi |
| Verification | Supported | Usually dependency interactions verify karte hain |
| Injection | Dependency provide karta hai | Available dependencies inject karta hai |

### Mental Model

```text
@Mock
   |
   v
Creates Mock Dependency
   |
   v
@InjectMocks
   |
   v
Creates Real Class Under Test
   |
   v
Attempts Dependency Injection
```

## 6. Required JUnit 5 Configuration

Mockito annotations use karne ke liye test class mein MockitoExtension configure karo.

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
}
```

Required imports:

```java
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.junit.jupiter.MockitoExtension;
```

MockitoExtension automatically Mockito annotations initialize karta hai.

Manual initialization bhi possible hai, lekin normal JUnit 5 tests mein extension approach prefer karo.

## 7. Practical Example — Order Service

Ab ek realistic example implement karte hain.

### Project Structure

```text
src/
├── main/
│   └── java/
│       └── com/learning/
│           ├── model/
│           │   └── Order.java
│           ├── repository/
│           │   └── OrderRepository.java
│           ├── service/
│           │   ├── PaymentService.java
│           │   └── OrderService.java
│           └── notification/
│               └── NotificationService.java
│
└── test/
    └── java/
        └── com/learning/service/
            └── OrderServiceTest.java
```

### Step 1 — Create Order Model

`Order.java`

```java
package com.learning.model;

public class Order {

    private Long id;
    private double amount;

    public Order(Long id, double amount) {
        this.id = id;
        this.amount = amount;
    }

    public Long getId() {
        return id;
    }

    public double getAmount() {
        return amount;
    }
}
```

### Step 2 — Create Payment Service

`PaymentService.java`

```java
package com.learning.service;

public class PaymentService {

    public boolean processPayment(double amount) {

        // Actual payment processing logic
        return true;
    }
}
```

### Step 3 — Create Notification Service

`NotificationService.java`

```java
package com.learning.notification;

public class NotificationService {

    public void sendOrderConfirmation(Long orderId) {

        // Actual notification logic
        System.out.println("Order confirmed: " + orderId);
    }
}
```

### Step 4 — Create Order Repository

`OrderRepository.java`

```java
package com.learning.repository;

import com.learning.model.Order;

public interface OrderRepository {

    void save(Order order);
}
```

### Step 5 — Create Order Service

`OrderService.java`

```java
package com.learning.service;

import com.learning.model.Order;
import com.learning.repository.OrderRepository;
import com.learning.notification.NotificationService;

public class OrderService {

    private final PaymentService paymentService;
    private final OrderRepository orderRepository;
    private final NotificationService notificationService;

    public OrderService(
            PaymentService paymentService,
            OrderRepository orderRepository,
            NotificationService notificationService) {

        this.paymentService = paymentService;
        this.orderRepository = orderRepository;
        this.notificationService = notificationService;
    }

    public boolean placeOrder(Order order) {

        boolean paymentSuccessful =
                paymentService.processPayment(order.getAmount());

        if (!paymentSuccessful) {
            return false;
        }

        orderRepository.save(order);

        notificationService.sendOrderConfirmation(order.getId());

        return true;
    }
}
```

### Step 6 — Create Order Service Test

`OrderServiceTest.java`

```java
package com.learning.service;

import com.learning.model.Order;
import com.learning.repository.OrderRepository;
import com.learning.notification.NotificationService;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private PaymentService paymentService;

    @Mock
    private OrderRepository orderRepository;

    @Mock
    private NotificationService notificationService;

    @InjectMocks
    private OrderService orderService;

    @Test
    void shouldPlaceOrderSuccessfully() {

        // Arrange
        Order order = new Order(101L, 1500.0);

        when(paymentService.processPayment(1500.0))
                .thenReturn(true);

        // Act
        boolean result = orderService.placeOrder(order);

        // Assert
        assertTrue(result);

        verify(paymentService).processPayment(1500.0);

        verify(orderRepository).save(order);

        verify(notificationService)
                .sendOrderConfirmation(101L);
    }
}
```

### Expected Flow

```text
Test Method
    |
    v
orderService.placeOrder()
    |
    v
PaymentService Mock
    |
    |-- Returns true
    |
    v
OrderRepository Mock
    |
    |-- save(order)
    |
    v
NotificationService Mock
    |
    |-- sendOrderConfirmation()
    |
    v
Returns true
```

### Important Observation

`OrderService` real object hai.

Lekin uski dependencies mocked hain.

Isliye:

- `placeOrder()` ka real business logic execute hota hai.
- Payment ka real processing nahi hota.
- Database mein actual save nahi hota.
- Actual notification send nahi hota.

Yahi unit testing mein dependency isolation ka purpose hai.

## 8. How @InjectMocks Injection Works

Mockito available mocks aur spies ko class-under-test mein inject karne ke liye injection strategies use karta hai.

Generally documented strategy order:

1. Constructor injection
2. Setter/property injection
3. Field injection

Mockito successful injection ke baad next strategy par generally proceed nahi karta.

### 8.1 Constructor Injection

Example:

```java
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

Test:

```java
@Mock
private PaymentService paymentService;

@InjectMocks
private OrderService orderService;
```

Mockito constructor ke through available dependency inject kar sakta hai.

**Recommended:** Production code mein constructor injection prefer karo. Dependencies explicit hoti hain aur object immutable design karna easier hota hai.

### 8.2 Setter Injection

Production class:

```java
public class OrderService {

    private PaymentService paymentService;

    public void setPaymentService(
            PaymentService paymentService) {

        this.paymentService = paymentService;
    }
}
```

Test:

```java
@Mock
private PaymentService paymentService;

@InjectMocks
private OrderService orderService;
```

Agar suitable constructor injection available nahi hai, Mockito setter/property injection attempt kar sakta hai.

### 8.3 Field Injection

Production class:

```java
public class OrderService {

    private PaymentService paymentService;
}
```

Test:

```java
@Mock
private PaymentService paymentService;

@InjectMocks
private OrderService orderService;
```

Mockito eligible field ko reflectively inject karne ki koshish kar sakta hai.

**Architect recommendation:** Production application mein field injection avoid karo. Constructor injection zyada explicit, testable aur maintainable hai.

## 9. Important Rules and Limitations

### Rule 1 — @InjectMocks Does Not Create Missing Mocks

```java
@Mock
private PaymentService paymentService;

@InjectMocks
private OrderService orderService;
```

Agar `OrderService` ki kisi dependency ka mock available nahi hai, Mockito har situation mein us dependency ko automatically create nahi karega.

### Rule 2 — Constructor Injection Is Preferred

Agar class mein multiple constructors hain, Mockito constructor selection ke liye apne documented rules follow karta hai.

Ambiguous dependency designs se bacho.

### Rule 3 — Missing Dependencies Can Cause Null Values

Agar dependency inject nahi hui, field `null` reh sakti hai.

Mockito successful injection ki guarantee nahi deta.

### Rule 4 — @InjectMocks Is Not a Dependency Injection Container

Mockito ka injection mechanism Spring IoC container ke equivalent nahi hai.

Ye limited test object initialization support hai.

### Rule 5 — Do Not Mock the Class Under Test

Incorrect:

```java
@Mock
private OrderService orderService;
```

Agar goal `OrderService` ka business logic test karna hai, toh ise mock nahi karna chahiye.

Correct:

```java
@InjectMocks
private OrderService orderService;
```

Class under test real rakho aur uski external dependencies mock karo.

## 10. Manual Initialization vs MockitoExtension

### Approach 1 — MockitoExtension

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private PaymentService paymentService;

    @InjectMocks
    private OrderService orderService;
}
```

### Approach 2 — MockitoAnnotations.openMocks()

```java
class OrderServiceTest {

    private AutoCloseable mocks;

    @Mock
    private PaymentService paymentService;

    @InjectMocks
    private OrderService orderService;

    @BeforeEach
    void setUp() {
        mocks = MockitoAnnotations.openMocks(this);
    }

    @AfterEach
    void tearDown() throws Exception {
        mocks.close();
    }
}
```

| Feature | MockitoExtension | openMocks() |
|---|---|---|
| Initialization | Automatic through JUnit extension | Manual |
| JUnit 5 integration | Yes | Not automatic |
| Cleanup | Extension-managed | Close handle manually |
| Recommended | Yes | Alternative |

Dono approaches ko ek hi test class mein combine mat karo.

## 11. Common Mistakes

### Mistake 1 — Missing MockitoExtension

```java
@Mock
private PaymentService paymentService;
```

Agar Mockito annotations initialize nahi hue, toh field `null` ho sakti hai.

**Solution:**

```java
@ExtendWith(MockitoExtension.class)
```

### Mistake 2 — Mocking Every Class

Har class ko mock kar dene se actual business logic test nahi hota.

**Solution:** Class under test real rakho aur external dependencies mock karo.

### Mistake 3 — Incorrect Dependency Injection Assumption

`@InjectMocks` ko Spring dependency injection samajhna incorrect hai.

**Solution:** Mockito injection limited hai; complex object graphs mein manual construction prefer karo.

### Mistake 4 — Missing Constructor Dependency

Agar constructor ko required dependencies nahi milti, toh initialization fail ho sakta hai.

**Solution:** Required mocks explicitly declare karo ya test mein object manually construct karo.

## 12. Best Practices

1. `@Mock` external dependencies ke liye use karo.
2. `@InjectMocks` class under test ke liye use karo.
3. Constructor injection prefer karo.
4. Class under test ko real rakho.
5. MockitoExtension use karo.
6. Missing dependencies ko explicitly handle karo.
7. Complex injection cases mein manual construction consider karo.
8. Spring container behavior test karna ho toh appropriate Spring testing support use karo.
9. Unnecessary mocks create mat karo.
10. Tests ko independent aur focused rakho.

## 13. Interview Questions

### Q1. What is the difference between @Mock and @InjectMocks?

**Answer:**

`@Mock` creates a mock dependency. `@InjectMocks` initializes the class under test and attempts to inject available mocks or spies into its dependencies.

### Q2. Does @InjectMocks create a mock object?

**Answer:**

No. It creates or initializes the actual class-under-test instance. Its dependencies may be Mockito mocks.

### Q3. How does Mockito inject dependencies?

**Answer:**

Mockito attempts constructor injection first, followed by setter/property injection and field injection.

### Q4. Is @InjectMocks equivalent to Spring @Autowired?

**Answer:**

No. `@InjectMocks` is a limited Mockito test initialization mechanism. `@Autowired` is part of Spring's dependency injection infrastructure.

### Q5. Can we use @Mock without @InjectMocks?

**Answer:**

Yes. A mock can be created and passed manually to the class under test through its constructor.

### Q6. Can we use @InjectMocks without @Mock?

**Answer:**

Yes, but it is useful only when the class can be initialized without Mockito-managed dependencies or when dependencies are supplied through other means.

### Q7. Why is constructor injection preferred?

**Answer:**

It makes dependencies explicit, supports immutability and simplifies unit testing.

### Q8. What happens if Mockito cannot inject a dependency?

**Answer:**

The dependency may remain uninitialized or null, or initialization may fail depending on the construction and injection situation. Mockito does not guarantee that every dependency is resolved.

## 14. Practical Exercises

### Exercise 1 — Basic Mock Creation

- [ ] `PaymentService` mock create karo.
- [ ] `@Mock` use karo.
- [ ] MockitoExtension configure karo.
- [ ] Verify karo ki annotation initialize ho raha hai.

### Exercise 2 — Dependency Injection

- [ ] `OrderService` create karo.
- [ ] `PaymentService` mock create karo.
- [ ] `@InjectMocks` use karo.
- [ ] Constructor injection verify karo.

### Exercise 3 — Multiple Dependencies

- [ ] `OrderRepository` mock create karo.
- [ ] `NotificationService` mock create karo.
- [ ] Sabhi mocks `OrderService` mein inject karo.
- [ ] Successful order flow test karo.

### Exercise 4 — Injection Strategies

- [ ] Constructor injection example banao.
- [ ] Setter injection example banao.
- [ ] Field injection example banao.
- [ ] Inke differences compare karo.

### Exercise 5 — Manual Initialization

- [ ] MockitoExtension approach test karo.
- [ ] `openMocks()` approach test karo.
- [ ] Dono approaches ka difference document karo.

## 15. Completion Checklist

| Task | Status |
|---|---|
| @Mock concept | Not started |
| @InjectMocks concept | Not started |
| Real vs mock object | Not started |
| MockitoExtension | Not started |
| Constructor injection | Not started |
| Setter injection | Not started |
| Field injection | Not started |
| Multiple dependencies | Not started |
| Practical test execution | Not started |
| Injection limitations | Not started |

## 16. Key Takeaways

```text
@Mock
   |
   v
Creates Mock Dependency
   |
   v
@InjectMocks
   |
   v
Initializes Real Class Under Test
   |
   v
Attempts Dependency Injection
   |
   v
JUnit Executes Test
   |
   v
Assertions + Verification
```

**Remember:**

- `@Mock` = Mock dependency.
- `@InjectMocks` = Real object initialization with attempted mock injection.
- `MockitoExtension` = JUnit 5 integration.
- Constructor injection = Preferred production design.
- Mockito injection = Not a replacement for Spring IoC.

## 17. References

- [Mockito Official Documentation](https://site.mockito.org/)
- [Mockito GitHub Repository](https://github.com/mockito/mockito)
- [MockitoExtension API](https://javadoc.io/doc/org.mockito/mockito-junit-jupiter/latest/org/mockito/junit/jupiter/MockitoExtension.html)
- [InjectMocks API](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/InjectMocks.html)
- [Mock API](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mock.html)

---

## Navigation

- **Previous:** [Topic 04 — Mockito Setup](../04-mockito-setup/README.md)
- **Next:** [Topic 06 — Stubbing](../06-stubbing/README.md)
