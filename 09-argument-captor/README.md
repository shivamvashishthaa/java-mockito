# Topic 09 — Mockito ArgumentCaptor

**Repository:** `java-mockito-complete-guide`  
**Folder:** `09-argument-captor/`  
**File:** `README.md`  
**Java:** 21  
**Mockito:** 5.x  
**Testing Framework:** JUnit 5

---

## 1. Learning Objectives

Is topic ko complete karne ke baad tum:

- ArgumentCaptor ka purpose samajh paoge.
- `ArgumentCaptor.forClass()` use kar paoge.
- `@Captor` annotation samajh paoge.
- `capture()` aur `getValue()` use kar paoge.
- Multiple arguments capture kar paoge.
- `getAllValues()` use kar paoge.
- ArgumentCaptor ko `verify()` ke saath use kar paoge.
- ArgumentMatcher aur ArgumentCaptor ka difference samajh paoge.
- Real-world service testing scenarios implement kar paoge.

---

## 2. What Is ArgumentCaptor?

Mockito mein ArgumentCaptor ek utility hai jo mocked dependency ke method ko pass kiye gaye actual argument ko capture karne deta hai.

Suppose service kisi user ko repository mein save karti hai.

```java
public User registerUser(User user) {
    return userRepository.save(user);
}
```

Humein verify karna hai ki service ne repository ko correct user object pass kiya ya nahi.

Sirf ye verify karna sufficient nahi hai:

```java
verify(userRepository).save(any(User.class));
```

Ye confirm karta hai ki `save()` call hua, lekin ye nahi batata ki actual object ki properties correct thi ya nahi.

Yahan ArgumentCaptor use hota hai.

**Definition:** ArgumentCaptor Mockito ka utility hai jo method invocation ke actual arguments ko capture karta hai, jisse hum un arguments par assertions perform kar sakte hain.

---

## 3. Why Do We Need ArgumentCaptor?

Consider karo service incoming request se user object create karti hai.

```java
public User register(String name, String email) {

    User user = new User(
            null,
            name,
            email,
            25
    );

    return userRepository.save(user);
}
```

Ab test mein verify karna hai:

- Correct name pass hua?
- Correct email pass hua?
- Age expected value thi?
- Repository ko actual object pass hua?

ArgumentCaptor ke bina humein complex matching conditions likhni pad sakti hain.

ArgumentCaptor actual object capture karke inspection simple bana deta hai.

---

## 4. ArgumentCaptor Basic Syntax

```java
ArgumentCaptor<User> captor =
        ArgumentCaptor.forClass(User.class);

verify(userRepository).save(captor.capture());

User capturedUser = captor.getValue();
```

### Important Methods

| Method | Purpose |
|---|---|
| `forClass()` | ArgumentCaptor instance create karta hai |
| `capture()` | Verification ke waqt argument capture karta hai |
| `getValue()` | Captured argument return karta hai |
| `getAllValues()` | Saare captured arguments ki list return karta hai |

---

## 5. Project Structure

```text
src/
├── main/
│   └── java/
│       └── com/example/mockito/
│           ├── model/
│           │   └── User.java
│           ├── repository/
│           │   └── UserRepository.java
│           └── service/
│               └── UserService.java
│
└── test/
    └── java/
        └── com/example/mockito/
            └── service/
                └── UserServiceTest.java
```

---

## 6. Practical Implementation

### Step 1 — User.java

```java
package com.example.mockito.model;

public class User {

    private Long id;
    private String name;
    private String email;
    private int age;

    public User(Long id, String name, String email, int age) {
        this.id = id;
        this.name = name;
        this.email = email;
        this.age = age;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getEmail() {
        return email;
    }

    public int getAge() {
        return age;
    }
}
```

### Step 2 — UserRepository.java

```java
package com.example.mockito.repository;

import com.example.mockito.model.User;

public interface UserRepository {

    User save(User user);
}
```

### Step 3 — UserService.java

```java
package com.example.mockito.service;

import com.example.mockito.model.User;
import com.example.mockito.repository.UserRepository;

public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public User register(String name, String email) {

        User user = new User(
                null,
                name,
                email,
                25
        );

        return userRepository.save(user);
    }
}
```

### Step 4 — UserServiceTest.java

```java
package com.example.mockito.service;

import com.example.mockito.model.User;
import com.example.mockito.repository.UserRepository;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

import org.mockito.ArgumentCaptor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Test
    void shouldCaptureUserPassedToRepository() {

        User savedUser = new User(
                1L,
                "Shivam",
                "shivam@example.com",
                25
        );

        when(userRepository.save(any(User.class)))
                .thenReturn(savedUser);

        // Step 1: Create ArgumentCaptor
        ArgumentCaptor<User> captor =
                ArgumentCaptor.forClass(User.class);

        // Step 2: Execute service method
        User result = userService.register(
                "Shivam",
                "shivam@example.com"
        );

        // Step 3: Capture actual argument
        verify(userRepository).save(captor.capture());

        // Step 4: Read captured object
        User capturedUser = captor.getValue();

        // Step 5: Assertions
        assertEquals("Shivam", capturedUser.getName());

        assertEquals(
                "shivam@example.com",
                capturedUser.getEmail()
        );

        assertEquals(25, capturedUser.getAge());

        assertEquals(savedUser, result);
    }
}
```

### Execution Flow

1. `UserService` ek User object create karti hai.
2. Service `userRepository.save(user)` call karti hai.
3. Mockito verification ke waqt `captor.capture()` actual argument capture karta hai.
4. `getValue()` captured object return karta hai.
5. Assertions object ki properties verify karti hain.

**Important:** ArgumentCaptor ka `capture()` normally `verify()` expression ke andar use hota hai, stubbing ke liye nahi. Stubbing mein matching ke liye ArgumentMatchers use karo.

---

## 7. Using @Captor Annotation

Agar baar-baar `ArgumentCaptor.forClass()` likhna nahi chahte, toh Mockito ka `@Captor` annotation use kar sakte ho.

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Captor
    private ArgumentCaptor<User> userCaptor;

    @Test
    void shouldCaptureUser() {

        User savedUser = new User(
                1L,
                "Shivam",
                "shivam@example.com",
                25
        );

        when(userRepository.save(any(User.class)))
                .thenReturn(savedUser);

        userService.register(
                "Shivam",
                "shivam@example.com"
        );

        verify(userRepository).save(userCaptor.capture());

        User capturedUser = userCaptor.getValue();

        assertEquals("Shivam", capturedUser.getName());
        assertEquals(25, capturedUser.getAge());
    }
}
```

### @Captor vs forClass()

| @Captor | forClass() |
|---|---|
| Annotation-based initialization | Manual initialization |
| MockitoExtension ke saath convenient | Standalone use ke liye convenient |
| Generic type declaration readable | Explicit class parameter required |

Dono approaches valid hain.

---

## 8. Capturing Multiple Arguments

Agar same mocked method multiple times call hota hai, toh `getAllValues()` use kar sakte hain.

Example:

```java
@Test
void shouldCaptureMultipleUsers() {

    User firstUser = new User(
            1L, "Shivam", "shivam@example.com", 25
    );

    User secondUser = new User(
            2L, "Rahul", "rahul@example.com", 28
    );

    userRepository.save(firstUser);
    userRepository.save(secondUser);

    ArgumentCaptor<User> captor =
            ArgumentCaptor.forClass(User.class);

    verify(userRepository, times(2)).save(captor.capture());

    List<User> capturedUsers = captor.getAllValues();

    assertEquals(2, capturedUsers.size());

    assertEquals(
            "Shivam",
            capturedUsers.get(0).getName()
    );

    assertEquals(
            "Rahul",
            capturedUsers.get(1).getName()
    );
}
```

Yahan example mein direct mock calls demonstrate kiye gaye hain. Real application test mein in calls ko service method ke through trigger karna prefer karo.

### getValue() vs getAllValues()

| Method | Behavior |
|---|---|
| `getValue()` | Last captured value return karta hai |
| `getAllValues()` | Saare captured values list mein return karta hai |

---

## 9. Capturing Arguments from Multiple Invocations

Suppose service multiple users register karti hai.

```java
public void registerUsers(List<User> users) {

    for (User user : users) {
        userRepository.save(user);
    }
}
```

Test:

```java
@Test
void shouldCaptureAllRegisteredUsers() {

    List<User> users = List.of(
            new User(1L, "Shivam", "shivam@example.com", 25),
            new User(2L, "Rahul", "rahul@example.com", 28),
            new User(3L, "Amit", "amit@example.com", 30)
    );

    userService.registerUsers(users);

    ArgumentCaptor<User> captor =
            ArgumentCaptor.forClass(User.class);

    verify(userRepository, times(3)).save(captor.capture());

    List<User> capturedUsers = captor.getAllValues();

    assertEquals(3, capturedUsers.size());

    assertEquals("Shivam", capturedUsers.get(0).getName());
    assertEquals("Rahul", capturedUsers.get(1).getName());
    assertEquals("Amit", capturedUsers.get(2).getName());
}
```

Is example ke liye `UserService` mein `registerUsers()` method add karna hoga.

---

## 10. Capturing List Arguments

ArgumentCaptor sirf individual objects ke liye nahi, collections ke liye bhi use hota hai.

Repository:

```java
public interface UserRepository {

    List<User> saveAll(List<User> users);
}
```

Test:

```java
@Captor
private ArgumentCaptor<List<User>> usersCaptor;

@Test
void shouldCaptureUserList() {

    List<User> users = List.of(
            new User(1L, "Shivam", "shivam@example.com", 25),
            new User(2L, "Rahul", "rahul@example.com", 28)
    );

    userRepository.saveAll(users);

    verify(userRepository).saveAll(usersCaptor.capture());

    List<User> capturedUsers = usersCaptor.getValue();

    assertEquals(2, capturedUsers.size());
    assertEquals("Shivam", capturedUsers.get(0).getName());
}
```

Note: Java generics type erasure ke karan `ArgumentCaptor.forClass(List.class)` mein raw class pass hoti hai. `@Captor` generic declaration ko readable banata hai, lekin runtime par generic element type independently enforce nahi hota.

---

## 11. Real-World Scenario — Payment Service

Suppose payment service payment request create karke repository ko pass karti hai.

```java
public class PaymentRequest {

    private String orderId;
    private double amount;
    private String status;

    public PaymentRequest(
            String orderId,
            double amount,
            String status
    ) {
        this.orderId = orderId;
        this.amount = amount;
        this.status = status;
    }

    public String getOrderId() {
        return orderId;
    }

    public double getAmount() {
        return amount;
    }

    public String getStatus() {
        return status;
    }
}
```

Service:

```java
public class PaymentService {

    private final PaymentRepository paymentRepository;

    public PaymentService(PaymentRepository paymentRepository) {
        this.paymentRepository = paymentRepository;
    }

    public void initiatePayment(String orderId, double amount) {

        PaymentRequest request = new PaymentRequest(
                orderId,
                amount,
                "PENDING"
        );

        paymentRepository.save(request);
    }
}
```

Test:

```java
@Test
void shouldSavePaymentWithPendingStatus() {

    paymentService.initiatePayment("ORD-101", 1500.00);

    ArgumentCaptor<PaymentRequest> captor =
            ArgumentCaptor.forClass(PaymentRequest.class);

    verify(paymentRepository).save(captor.capture());

    PaymentRequest captured = captor.getValue();

    assertEquals("ORD-101", captured.getOrderId());
    assertEquals(1500.00, captured.getAmount());
    assertEquals("PENDING", captured.getStatus());
}
```

### Production Testing Use Cases

- Order create hone par correct Order object save hua.
- Payment request mein correct amount aur order ID pass hua.
- Notification service ko correct message mila.
- Kafka publisher ko expected event pass hua.
- Audit service ko correct audit record mila.

---

## 12. ArgumentCaptor vs ArgumentMatcher

| Feature | ArgumentCaptor | ArgumentMatcher |
|---|---|---|
| Purpose | Actual argument capture karna | Argument matching condition define karna |
| Main API | `capture()` | `any()`, `eq()`, `argThat()` |
| Inspection | Yes | Direct capture nahi |
| Assertions | Captured object par | Matching condition ke through |
| Best use | Argument properties verify karna | Stubbing aur verification conditions |

### ArgumentMatcher

```java
verify(userRepository).save(
        argThat(user -> user.getAge() >= 18)
);
```

### ArgumentCaptor

```java
verify(userRepository).save(userCaptor.capture());

User captured = userCaptor.getValue();

assertEquals(25, captured.getAge());
```

**Rule of thumb:**

- Sirf matching condition verify karni hai → ArgumentMatcher.
- Actual object inspect karna hai → ArgumentCaptor.

---

## 13. Common Mistakes

### Mistake 1 — Capture Without Verification

Incorrect usage:

```java
User captured = captor.getValue();
```

Agar koi argument capture hi nahi hua, toh `getValue()` se expected captured object nahi milega.

Correct:

```java
verify(userRepository).save(captor.capture());

User captured = captor.getValue();
```

### Mistake 2 — Using Captor for Stubbing

Avoid:

```java
when(userRepository.save(captor.capture()))
        .thenReturn(user);
```

Captor ka primary purpose verification ke through actual arguments inspect karna hai.

Prefer:

```java
when(userRepository.save(any(User.class)))
        .thenReturn(user);
```

Then:

```java
verify(userRepository).save(captor.capture());
```

### Mistake 3 — Ignoring Invocation Count

Agar multiple calls expected hain, toh explicit invocation count verify karo.

```java
verify(userRepository, times(3)).save(captor.capture());
```

### Mistake 4 — Assuming getValue() Returns First Value

Multiple invocations mein `getValue()` last captured value return karta hai.

Saare values inspect karne ke liye:

```java
captor.getAllValues();
```

### Mistake 5 — Capturing When Matcher Is Enough

Har test mein ArgumentCaptor use karna zaroori nahi.

Agar sirf ye verify karna hai ki repository ko koi User object pass hua:

```java
verify(userRepository).save(any(User.class));
```

Captor add karne se test unnecessarily complex ho sakta hai.

---

## 14. Best Practices

1. ArgumentCaptor ko primarily verification ke saath use karo.
2. Captured object ki meaningful business properties assert karo.
3. Simple argument matching ke liye ArgumentMatcher use karo.
4. Repeated capture declarations ke liye `@Captor` prefer kar sakte ho.
5. Multiple invocations ke liye `getAllValues()` use karo.
6. Invocation count explicitly verify karo.
7. Captured object ke internal implementation details ke bajaye business-relevant behavior test karo.
8. Excessive captors se tests ko unnecessarily complex mat banao.

---

## 15. Maven Commands

### Run All Tests

```bash
mvn clean test
```

### Run Specific Test Class

```bash
mvn -Dtest=UserServiceTest test
```

### Run Specific Test Method

```bash
mvn -Dtest=UserServiceTest#shouldCaptureUserPassedToRepository test
```

---

## 16. Interview Questions

**Q1. What is ArgumentCaptor in Mockito?**

ArgumentCaptor ek utility hai jo mocked method ko pass kiye gaye actual arguments capture karke unki properties inspect karne deta hai.

**Q2. Why do we use ArgumentCaptor?**

Jab humein verify karna hota hai ki dependency ko correct object ya data pass hua hai, tab use karte hain.

**Q3. What is the difference between capture() and getValue()?**

`capture()` verification ke waqt argument capture karta hai. `getValue()` captured argument return karta hai.

**Q4. What is getAllValues()?**

Ye multiple invocations mein capture hue arguments ki list return karta hai.

**Q5. What is @Captor?**

`@Captor` Mockito annotation hai jo ArgumentCaptor instance initialize karta hai.

**Q6. Can ArgumentCaptor be used for List?**

Haan, `ArgumentCaptor<List<User>>` use karke List argument capture kar sakte hain.

**Q7. Difference between ArgumentCaptor and ArgumentMatcher?**

ArgumentCaptor actual argument inspect karne ke liye hai, jabki ArgumentMatcher matching condition define karne ke liye hai.

**Q8. Should ArgumentCaptor be used for stubbing?**

Normally nahi. Iska primary intended use verification ke waqt arguments capture karna hai. Stubbing ke liye ArgumentMatchers prefer karo.

**Q9. What does getValue() return when multiple arguments are captured?**

Latest captured value. Saare captured arguments ke liye `getAllValues()` use karo.

**Q10. Can ArgumentCaptor capture custom objects?**

Haan, custom classes, DTOs, events aur request objects capture kar sakte hain.

---

## 17. Hands-on Exercises

- [ ] `ArgumentCaptor.forClass()` use karke User capture karo.
- [ ] `@Captor` annotation use karke same test implement karo.
- [ ] Captured User ka name verify karo.
- [ ] Captured User ka email verify karo.
- [ ] Captured User ki age verify karo.
- [ ] Multiple repository calls ke arguments capture karo.
- [ ] `getAllValues()` se captured list inspect karo.
- [ ] List argument capture karo.
- [ ] Payment request capture karke amount aur status verify karo.
- [ ] ArgumentCaptor aur ArgumentMatcher ka same scenario mein comparison karo.

---

## 18. Completion Checklist

**Documentation**
- [ ] ArgumentCaptor fundamentals understood.
- [ ] `forClass()` understood.
- [ ] `@Captor` understood.
- [ ] `capture()` and `getValue()` understood.
- [ ] `getAllValues()` understood.
- [ ] Multiple invocations understood.
- [ ] List argument capturing understood.
- [ ] ArgumentMatcher comparison understood.

**Practical**
- [ ] UserService tests implemented.
- [ ] Multiple argument capture tested.
- [ ] Payment scenario implemented.
- [ ] All tests passing.
- [ ] Common mistakes reproduced and fixed.

---

## 19. Navigation

- Previous: [Topic 08 — Mockito Argument Matchers](../08-argument-matchers/README.md)
- Next: [Topic 10 — Spy vs Mock](../10-spy-vs-mock/README.md)
- Main Guide: [Mockito Complete Guide](../README.md)

---

## 20. Learning Progress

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
| 10 — Spy vs Mock | Not Started |
| 11 — Advanced Mockito | Not Started |
| 12 — Spring Boot Testing | Not Started |
| 13 — Real-World Scenarios | Not Started |
| 14 — Best Practices | Not Started |
| 15 — Mockito Interview Questions | Not Started |
| Practical Projects | Not Started |

**Status Rule:** Topic tabhi Completed hoga jab documentation, practical implementation aur test verification teeno complete honge.
