# Topic 06 — Mockito Stubbing

**Track:** Java Mockito Complete Guide  
**Topic:** 06 — Stubbing  
**Level:** Beginner to Intermediate  
**Java Version:** 21  
**Mockito Version:** 5.25.0  
**Testing Framework:** JUnit 5

---

## 1. Objective

Is topic ka goal Mockito Stubbing ko practically understand karna hai.

Is topic ke baad hum:

- Stubbing ka concept samajh payenge.
- `when()` aur `thenReturn()` use kar payenge.
- `thenThrow()` se exception simulate kar payenge.
- `thenAnswer()` se dynamic response generate kar payenge.
- Consecutive calls par different responses configure kar payenge.
- `doReturn()`, `doThrow()` aur `doAnswer()` use kar payenge.
- Void methods ko stub kar payenge.
- Common stubbing mistakes identify kar payenge.

## 2. What is Stubbing?

Stubbing ka meaning hai mock object ke method ka expected behavior pehle se define karna.

Example:

```java
when(userRepository.findById(1L))
        .thenReturn(Optional.of(user));
```

Iska meaning:

Jab `userRepository.findById(1L)` call hoga, Mockito configured `Optional.of(user)` return karega.

### Without Stubbing

```java
@Mock
private UserRepository userRepository;

@Test
void testUser() {

    Optional<User> result =
            userRepository.findById(1L);

    System.out.println(result);
}
```

Mockito mock ka default behavior use karega. Object-returning methods ke liye normally `null` return hota hai.

### With Stubbing

```java
when(userRepository.findById(1L))
        .thenReturn(Optional.of(new User(1L, "Shivam")));
```

Ab mock configured response return karega.

### Mental Model

```text
Test Case
   |
   v
Configure Mock Behavior
   |
   v
when(methodCall)
   |
   v
thenReturn(expectedResponse)
   |
   v
Execute Real Service Method
   |
   v
Mock Returns Configured Response
```

## 3. when() and thenReturn()

Mockito mein normal stubbing ke liye `when()` aur `thenReturn()` commonly use hote hain.

### Syntax

```java
when(mockObject.methodName())
        .thenReturn(expectedValue);
```

Example:

```java
when(userRepository.findNameById(1L))
        .thenReturn("Shivam");
```

Breakdown:

| Method | Responsibility |
|---|---|
| `when()` | Mock method invocation specify karta hai |
| `thenReturn()` | Expected response define karta hai |

### Multiple Arguments

```java
when(userRepository.findById(1L))
        .thenReturn(Optional.of(user));
```

Argument exact match hona chahiye, jab tak matchers use na kiye jaayen.

## 4. Practical Example — User Service

### Project Structure

```text
src/
├── main/
│   └── java/
│       └── com/learning/
│           ├── model/
│           │   └── User.java
│           ├── repository/
│           │   └── UserRepository.java
│           └── service/
│               └── UserService.java
│
└── test/
    └── java/
        └── com/learning/service/
            └── UserServiceTest.java
```

### Step 1 — User Model

`User.java`

```java
package com.learning.model;

public class User {

    private Long id;
    private String name;

    public User(Long id, String name) {
        this.id = id;
        this.name = name;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }
}
```

### Step 2 — User Repository

`UserRepository.java`

```java
package com.learning.repository;

import com.learning.model.User;

import java.util.Optional;

public interface UserRepository {

    Optional<User> findById(Long id);
}
```

### Step 3 — User Service

`UserService.java`

```java
package com.learning.service;

import com.learning.model.User;
import com.learning.repository.UserRepository;

public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public String getUserName(Long userId) {

        User user = userRepository.findById(userId)
                .orElseThrow(() ->
                        new IllegalArgumentException("User not found"));

        return user.getName();
    }
}
```

### Step 4 — User Service Test

`UserServiceTest.java`

```java
package com.learning.service;

import com.learning.model.User;
import com.learning.repository.UserRepository;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Test
    void shouldReturnUserNameWhenUserExists() {

        // Arrange
        User user = new User(1L, "Shivam");

        when(userRepository.findById(1L))
                .thenReturn(Optional.of(user));

        // Act
        String result = userService.getUserName(1L);

        // Assert
        assertEquals("Shivam", result);
    }
}
```

**Observation:**

- Repository mock hai.
- UserService real object hai.
- Repository response humne configure kiya.
- Actual database call nahi hua.

## 5. thenThrow() — Exception Stubbing

Kabhi-kabhi hume test karna hota hai ki dependency exception throw kare toh service ka behavior kya hoga.

Example:

```java
when(userRepository.findById(1L))
        .thenThrow(new RuntimeException("Database unavailable"));
```

Ab jab `findById(1L)` call hoga, Mockito exception throw karega.

### Practical Test

```java
@Test
void shouldPropagateRepositoryException() {

    when(userRepository.findById(1L))
            .thenThrow(new RuntimeException("Database unavailable"));

    RuntimeException exception = assertThrows(
            RuntimeException.class,
            () -> userService.getUserName(1L)
    );

    assertEquals("Database unavailable", exception.getMessage());
}
```

**Use cases:**

- Database unavailable.
- External API failure.
- Payment gateway exception.
- Timeout.
- Third-party service failure.

**Important:** `thenThrow()` method ke declared exception type aur Java checked-exception rules ke compatible hona chahiye.

## 6. thenAnswer() — Dynamic Responses

`thenReturn()` fixed response deta hai.

Lekin kabhi method ke input argument ke according dynamic response chahiye hota hai.

Iske liye `thenAnswer()` use karte hain.

Example:

```java
when(userRepository.findNameById(anyLong()))
        .thenAnswer(invocation -> {

            Long userId = invocation.getArgument(0);

            return "User-" + userId;
        });
```

Agar:

```java
userRepository.findNameById(10L);
```

Toh response:

```text
User-10
```

Agar:

```java
userRepository.findNameById(20L);
```

Toh response:

```text
User-20
```

### Breakdown

| Code | Meaning |
|---|---|
| `thenAnswer()` | Dynamic response configure karta hai |
| `invocation` | Current mock invocation information |
| `getArgument(0)` | First method argument retrieve karta hai |
| `return` | Dynamic result return karta hai |

**Use cases:**

- Input-dependent responses.
- Dynamic object generation.
- Custom test behavior.
- Invocation arguments ke basis par response.

## 7. Consecutive Stubbing

Ek hi method multiple times call hone par different responses configure kar sakte hain.

Example:

```java
when(paymentService.checkStatus())
        .thenReturn("PENDING")
        .thenReturn("PROCESSING")
        .thenReturn("SUCCESS");
```

Expected behavior:

| Invocation | Response |
|---|---|
| First call | PENDING |
| Second call | PROCESSING |
| Third call | SUCCESS |
| Fourth call onward | SUCCESS |

Mockito last configured response ko subsequent calls ke liye continue karta hai.

### Another Example

```java
when(counterService.getCount())
        .thenReturn(10, 20, 30);
```

Expected:

```text
Call 1 -> 10
Call 2 -> 20
Call 3 -> 30
Call 4 -> 30
```

## 8. Void Method Stubbing

`void` method koi value return nahi karta.

Isliye normal `when().thenReturn()` use nahi kar sakte.

Example:

```java
public void sendNotification(Long userId) {
    // Notification logic
}
```

### doNothing()

```java
doNothing()
        .when(notificationService)
        .sendNotification(1L);
```

Ye method explicitly no-op behavior configure karta hai.

**Important:** Mockito void methods par default behavior bhi generally no-op hota hai. Isliye `doNothing()` normal void method ke liye often unnecessary hai.

### doThrow()

```java
doThrow(new RuntimeException("Notification failed"))
        .when(notificationService)
        .sendNotification(1L);
```

Ab configured invocation par exception throw hogi.

### doAnswer()

```java
doAnswer(invocation -> {

    Long userId = invocation.getArgument(0);

    System.out.println("Notification for user: " + userId);

    return null;

}).when(notificationService)
  .sendNotification(anyLong());
```

Void method ke liye `Answer` se `null` return karo.

## 9. doReturn(), doThrow() and doAnswer()

Mockito alternative stubbing syntax bhi provide karta hai.

### doReturn()

```java
doReturn(Optional.of(user))
        .when(userRepository)
        .findById(1L);
```

### doThrow()

```java
doThrow(new RuntimeException("Service unavailable"))
        .when(userRepository)
        .findById(1L);
```

### doAnswer()

```java
doAnswer(invocation -> {

    Long id = invocation.getArgument(0);

    return Optional.of(new User(id, "Shivam"));

}).when(userRepository)
  .findById(anyLong());
```

### Comparison

| Syntax | Purpose |
|---|---|
| `when().thenReturn()` | Standard return-value stubbing |
| `when().thenThrow()` | Exception stubbing |
| `when().thenAnswer()` | Dynamic response |
| `doReturn().when()` | Alternative return-value stubbing |
| `doThrow().when()` | Alternative exception stubbing |
| `doAnswer().when()` | Alternative dynamic behavior |
| `doNothing().when()` | Void method no-op behavior |

### Why doReturn() Exists

Spy objects ke saath `when(spy.method())` use karne par real method stubbing ke time execute ho sakta hai.

Example:

```java
List<String> spyList = spy(new ArrayList<>());

when(spyList.get(0))
        .thenReturn("Mockito");
```

Yahan stubbing ke waqt real `get(0)` execute ho sakta hai. Empty list hone ke kaaran exception aa sakti hai.

Alternative:

```java
doReturn("Mockito")
        .when(spyList)
        .get(0);
```

Is case mein `doReturn()` useful hai.

**Rule:** Normal mocks ke liye `when().thenReturn()` preferred hai. Spies ya special cases mein `doReturn()` use karo.

## 10. Stubbing with Multiple Conditions

Suppose same method ko different input ke liye different response dena hai.

```java
when(userRepository.findNameById(1L))
        .thenReturn("Shivam");

when(userRepository.findNameById(2L))
        .thenReturn("Rahul");
```

Expected:

```text
findNameById(1) -> Shivam
findNameById(2) -> Rahul
findNameById(3) -> null
```

Exact arguments ke liye separate stubbing configure kar sakte hain.

**Note:** Unstubbed invocation par Mockito mock ka default answer apply hota hai.

## 11. Stubbing with Argument Matchers

Mockito matchers se flexible stubbing kar sakte hain.

Example:

```java
when(userRepository.findNameById(anyLong()))
        .thenReturn("Test User");
```

Ab kisi bhi `long` argument ke liye `"Test User"` return hoga.

Common matchers:

```java
any()
anyString()
anyInt()
anyLong()
eq(10L)
isNull()
notNull()
```

**Important rule:** Agar kisi method invocation mein ek argument matcher use karte ho, toh baaki arguments ko bhi matcher ke through specify karna hota hai.

Incorrect:

```java
when(userRepository.findUser(anyLong(), "ACTIVE"))
        .thenReturn(user);
```

Correct:

```java
when(userRepository.findUser(anyLong(), eq("ACTIVE")))
        .thenReturn(user);
```

Argument Matchers ko Topic 08 mein detail mein cover karenge.

## 12. Strict Stubbing

Mockito JUnit Jupiter extension strict stubbing validation provide karta hai.

Strict stubbing ka purpose:

- Unnecessary stubs detect karna.
- Incorrect argument usage identify karna.
- Test code ko clean rakhna.

Example:

```java
when(userRepository.findById(1L))
        .thenReturn(Optional.of(user));
```

Agar test mein `findById(1L)` call hi nahi hua, toh unused stubbing issue aa sakta hai.

**Best practice:** Sirf wahi stubs configure karo jo current test mein required hain.

## 13. Common Mistakes

### Mistake 1 — Stubbing Real Object

Incorrect:

```java
UserRepository repository = new UserRepositoryImpl();

when(repository.findById(1L))
        .thenReturn(Optional.of(user));
```

`when()` normal Mockito mock invocation ke liye hai. Real object ko is tarah stub nahi kar sakte.

Solution:

```java
@Mock
private UserRepository repository;
```

### Mistake 2 — Incorrect Matcher Combination

Incorrect:

```java
when(repository.findUser(anyLong(), "ACTIVE"))
        .thenReturn(user);
```

Correct:

```java
when(repository.findUser(anyLong(), eq("ACTIVE")))
        .thenReturn(user);
```

### Mistake 3 — Void Method with thenReturn()

Incorrect:

```java
when(notificationService.sendNotification(1L))
        .thenReturn(true);
```

Agar method `void` return karta hai, toh ye compile nahi hoga.

Correct:

```java
doThrow(new RuntimeException("Failed"))
        .when(notificationService)
        .sendNotification(1L);
```

### Mistake 4 — Unnecessary Stubbing

Har test ke setup mein saare possible responses configure mat karo.

Har test ka Arrange section usi scenario ke according rakho.

### Mistake 5 — Overusing thenAnswer()

Simple fixed response ke liye `thenReturn()` use karo.

Dynamic behavior required ho tabhi `thenAnswer()` use karo.

## 14. Best Practices

1. Normal mocks ke liye `when().thenReturn()` prefer karo.
2. Exception scenarios ke liye `thenThrow()` use karo.
3. Dynamic responses ke liye `thenAnswer()` use karo.
4. Void method stubbing ke liye `doThrow()` ya `doAnswer()` use karo.
5. Spy stubbing ke special cases mein `doReturn()` use karo.
6. Unnecessary stubbing avoid karo.
7. Har test ko independent rakho.
8. Matchers ko consistently use karo.
9. Business logic ke expected outcomes assert karo.
10. Sirf mock response verify karna sufficient nahi hai; service behavior bhi test karo.

## 15. Interview Questions

### Q1. What is Mockito stubbing?

**Answer:**

Stubbing is the process of defining expected behavior for a mock object's method invocation.

### Q2. What is the difference between thenReturn() and thenThrow()?

**Answer:**

`thenReturn()` configures a return value, whereas `thenThrow()` configures an exception to be thrown when the mock method is invoked.

### Q3. What is thenAnswer()?

**Answer:**

`thenAnswer()` allows dynamic responses based on invocation details such as method arguments.

### Q4. What is the difference between when().thenReturn() and doReturn().when()?

**Answer:**

Both configure return values. `when().thenReturn()` is the standard approach. `doReturn().when()` is particularly useful when stubbing spies because it avoids executing the real method during stubbing.

### Q5. How do you stub a void method?

**Answer:**

Use `doNothing()`, `doThrow()` or `doAnswer()` with the `when()` method.

### Q6. What happens when a mock method is called without stubbing?

**Answer:**

Mockito returns a default answer. Depending on the return type, this may be `null`, a primitive default value, an empty optional or an empty collection in applicable cases.

### Q7. Can we configure multiple responses for the same method?

**Answer:**

Yes. Consecutive stubbing allows different responses for successive invocations. After the configured sequence is exhausted, the last response continues.

### Q8. Why should unnecessary stubbing be avoided?

**Answer:**

It makes tests harder to understand and maintain. Strict stubbing can also detect unused stubs.

## 16. Practical Exercises

### Exercise 1 — Basic Stubbing

- [ ] `when()` use karo.
- [ ] `thenReturn()` use karo.
- [ ] Repository response configure karo.
- [ ] Service response assert karo.

### Exercise 2 — Exception Stubbing

- [ ] `thenThrow()` use karo.
- [ ] Database exception simulate karo.
- [ ] `assertThrows()` se verify karo.

### Exercise 3 — Dynamic Stubbing

- [ ] `thenAnswer()` use karo.
- [ ] Method argument retrieve karo.
- [ ] Input-based response generate karo.

### Exercise 4 — Consecutive Stubbing

- [ ] Three different responses configure karo.
- [ ] Method ko multiple times call karo.
- [ ] Har invocation ka response verify karo.

### Exercise 5 — Void Method Stubbing

- [ ] `doNothing()` test karo.
- [ ] `doThrow()` test karo.
- [ ] `doAnswer()` test karo.

### Exercise 6 — Spy Stubbing

- [ ] Ek real list ka spy create karo.
- [ ] `when().thenReturn()` behavior observe karo.
- [ ] `doReturn().when()` test karo.
- [ ] Difference document karo.

## 17. Completion Checklist

| Task | Status |
|---|---|
| Stubbing concept | Not started |
| when() and thenReturn() | Not started |
| thenThrow() | Not started |
| thenAnswer() | Not started |
| Consecutive stubbing | Not started |
| Void method stubbing | Not started |
| doReturn() | Not started |
| doThrow() | Not started |
| doAnswer() | Not started |
| Argument matcher basics | Not started |
| Strict stubbing | Not started |
| Practical test execution | Not started |

## 18. Key Takeaways

```text
Mockito Stubbing
       |
       |-- when()
       |      |
       |      |-- thenReturn()
       |      |-- thenThrow()
       |      |-- thenAnswer()
       |
       |-- doReturn()
       |-- doThrow()
       |-- doAnswer()
       |-- doNothing()
```

**Remember:**

- `thenReturn()` = Fixed response.
- `thenThrow()` = Exception response.
- `thenAnswer()` = Dynamic response.
- `doReturn()` = Alternative return stubbing.
- `doThrow()` = Void or special-case exception stubbing.
- `doAnswer()` = Custom invocation behavior.
- `doNothing()` = Explicit no-op for void method.

---

## 19. References

- [Mockito Official Documentation](https://site.mockito.org/)
- [Mockito GitHub Repository](https://github.com/mockito/mockito)
- [Mockito Ongoing API Documentation](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html)
- [Mockito Answer API](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/stubbing/Answer.html)

---

## Navigation

- **Previous:** [Topic 05 — @Mock and @InjectMocks](../05-mock-and-injectmocks/README.md)
- **Next:** [Topic 07 — Verification](../07-verification/README.md)
