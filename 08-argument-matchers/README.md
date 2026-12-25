# Topic 08 — Mockito Argument Matchers

**Repository:** `java-mockito-complete-guide`  
**Folder:** `08-argument-matchers/`  
**File:** `README.md`  
**Java:** 21  
**Mockito:** 5.x  
**Testing Framework:** JUnit 5

---

## 1. Learning Objectives

Is topic ko complete karne ke baad tum:

- Argument Matchers ka purpose samajh paoge.
- `any()`, `anyString()`, `anyInt()` aur other matchers use kar paoge.
- `eq()` se exact arguments match kar paoge.
- `isNull()` aur `notNull()` ka difference samajh paoge.
- `argThat()` se custom matching conditions likh paoge.
- Stubbing aur verification mein matchers use kar paoge.
- Argument Matcher aur ArgumentCaptor ka difference samajh paoge.
- Common Mockito matcher errors troubleshoot kar paoge.

---

## 2. What Are Argument Matchers?

Mockito mein normally hum exact argument ke basis par method stub ya verify karte hain.

### Without Argument Matcher

```java
when(userRepository.findByEmail("shivam@example.com"))
        .thenReturn(Optional.of(user));
```

Ye stub tabhi match karega jab method ko exactly `"shivam@example.com"` pass kiya jayega.

Lekin agar humein kisi bhi email ke liye same response return karna ho, toh?

Yahan Argument Matchers useful hote hain.

### With Argument Matcher

```java
when(userRepository.findByEmail(anyString()))
        .thenReturn(Optional.of(user));
```

Ab method kisi bhi non-null String argument ke saath call ho, stub match ho sakta hai.

**Definition:** Argument Matchers Mockito ke methods hain jo method arguments ko exact values ke bajaye matching conditions ke basis par identify karte hain.

---

## 3. Why Do We Need Argument Matchers?

Consider karo ek service multiple users ke email par repository call karti hai.

```java
public User findUser(String email) {
    return userRepository.findByEmail(email)
            .orElseThrow(() ->
                    new RuntimeException("User not found"));
}
```

Agar har possible email ke liye separate stub likhna pade, toh test unnecessarily lengthy ho jayega.

Argument Matcher se hum generic behavior define kar sakte hain.

```java
when(userRepository.findByEmail(anyString()))
        .thenReturn(Optional.of(user));
```

### Main Benefits

1. Flexible stubbing.
2. Dynamic argument matching.
3. Reusable test setup.
4. Complex verification conditions.
5. Custom business-rule validation.

---

## 4. Common Mockito Argument Matchers

Mockito provides several built-in matchers through `ArgumentMatchers`.

### 4.1 any()

Kisi bhi argument ko match karta hai, including `null`.

```java
when(userRepository.findByEmail(any()))
        .thenReturn(Optional.of(user));
```

Important: `any()` generic matcher hai. Reference types ke saath use kar sakte ho.

### 4.2 anyString()

Kisi bhi non-null String ko match karta hai.

```java
when(userRepository.findByEmail(anyString()))
        .thenReturn(Optional.of(user));
```

`null` ko match nahi karta.

### 4.3 anyInt()

Kisi bhi integer value ko match karta hai.

```java
when(userRepository.findByAge(anyInt()))
        .thenReturn(Optional.of(user));
```

### 4.4 anyLong()

Kisi bhi primitive `long` value ko match karta hai.

```java
when(orderRepository.findById(anyLong()))
        .thenReturn(Optional.of(order));
```

### 4.5 anyBoolean()

```java
when(userRepository.findByActive(anyBoolean()))
        .thenReturn(List.of(user));
```

### 4.6 anyList()

Kisi bhi non-null List ko match karta hai.

```java
when(userRepository.saveAll(anyList()))
        .thenReturn(List.of(user));
```

### 4.7 anyMap()

Kisi bhi non-null Map ko match karta hai.

```java
when(configurationService.update(anyMap()))
        .thenReturn(true);
```

### 4.8 any(Class.class)

Specified type ke non-null argument ko match karta hai.

```java
when(userRepository.save(any(User.class)))
        .thenReturn(user);
```

`any(User.class)` null ko match nahi karta.

### Matcher Quick Reference

| Matcher | Matching behavior |
|---|---|
| `any()` | Any value, including null |
| `anyString()` | Any non-null String |
| `anyInt()` | Any int |
| `anyLong()` | Any long |
| `anyBoolean()` | Any boolean |
| `anyList()` | Any non-null List |
| `anyMap()` | Any non-null Map |
| `any(User.class)` | Any non-null User |
| `isNull()` | Only null |
| `notNull()` | Any non-null value |

---

## 5. eq() — Exact Argument Matching

`eq()` tab use hota hai jab humein exact value match karni ho aur same method invocation mein doosre arguments ke liye matchers bhi use ho rahe hon.

```java
when(userRepository.findByEmail(
        eq("shivam@example.com")
)).thenReturn(Optional.of(user));
```

### Multiple Arguments Example

Suppose repository method:

```java
User findByEmailAndStatus(String email, String status);
```

Stubbing:

```java
when(userRepository.findByEmailAndStatus(
        anyString(),
        eq("ACTIVE")
)).thenReturn(user);
```

Meaning:

- Email: koi bhi non-null String.
- Status: exactly `"ACTIVE"`.

### Important Rule

Agar ek method invocation mein ek bhi argument matcher use kiya hai, toh us invocation ke sabhi arguments matchers hone chahiye.

**Incorrect:**

```java
when(userRepository.findByEmailAndStatus(
        anyString(),
        "ACTIVE"
)).thenReturn(user);
```

**Correct:**

```java
when(userRepository.findByEmailAndStatus(
        anyString(),
        eq("ACTIVE")
)).thenReturn(user);
```

Ye rule stubbing aur verification dono par apply hota hai.

---

## 6. Null Matchers

### isNull()

Only null argument match karta hai.

```java
when(userRepository.findByEmail(isNull()))
        .thenReturn(Optional.empty());
```

### notNull()

Kisi bhi non-null argument ko match karta hai.

```java
when(userRepository.findByEmail(notNull()))
        .thenReturn(Optional.of(user));
```

### Difference

```java
any()
```

Null aur non-null dono accept karta hai.

```java
anyString()
```

Sirf non-null String accept karta hai.

```java
isNull()
```

Sirf null accept karta hai.

```java
notNull()
```

Sirf non-null argument accept karta hai.

---

## 7. same() — Object Identity Matching

`same()` reference identity check karta hai.

```java
User user = new User();

when(userRepository.save(same(user)))
        .thenReturn(user);
```

Iska matlab exact wahi object reference pass hona chahiye.

Do objects ka data same ho sakta hai, lekin references different hon toh `same()` match nahi karega.

```java
User first = new User(1L, "Shivam");
User second = new User(1L, "Shivam");

// first and second are different object references.
```

**Use case:** Jab object identity important ho, tab `same()` use karo.

---

## 8. refEq() — Reflection-Based Equality

`refEq()` objects ke fields ko reflection ke through compare karta hai.

```java
User expected = new User(1L, "Shivam");

when(userRepository.save(refEq(expected)))
        .thenReturn(expected);
```

Specific fields exclude bhi kar sakte hain:

```java
when(userRepository.save(
        refEq(expected, "createdAt", "updatedAt")
)).thenReturn(expected);
```

**Caution:** `refEq()` field-based comparison ke liye hai. Ye object ke custom `equals()` implementation ka replacement nahi hai. Nested objects aur complex equality requirements mein behavior carefully test karo.

Prefer:
- Simple equality ke liye `eq()`.
- Reference identity ke liye `same()`.
- Reflection-based field comparison ke liye `refEq()`.

---

## 9. argThat() — Custom Argument Matching

Jab built-in matchers sufficient na hon, tab `argThat()` use karte hain.

Example: Humein sirf wahi user match karna hai jiska age 18 ya usse zyada ho.

```java
when(userRepository.save(
        argThat(user -> user.getAge() >= 18)
)).thenReturn(user);
```

### Custom Condition

```java
when(userRepository.save(
        argThat(user ->
                user != null &&
                user.getAge() >= 18 &&
                user.getEmail() != null
        )
)).thenReturn(user);
```

Null handling explicitly karna useful hai, kyunki custom matcher mein null dereference hone par test fail ho sakta hai.

### Verification Example

```java
verify(userRepository).save(
        argThat(user ->
                user.getEmail().endsWith("@gmail.com")
        )
);
```

Meaning: Repository ko aisa user save karne ke liye call kiya gaya jiska email Gmail domain par end hota hai.

---

## 10. Custom ArgumentMatcher

Complex matching logic ke liye `ArgumentMatcher<T>` implement kar sakte hain.

```java
import org.mockito.ArgumentMatcher;

public class AdultUserMatcher implements ArgumentMatcher<User> {

    @Override
    public boolean matches(User user) {

        return user != null
                && user.getAge() >= 18;
    }
}
```

Usage:

```java
when(userRepository.save(
        argThat(new AdultUserMatcher())
)).thenReturn(user);
```

Custom matcher tab useful hai jab:
- Matching logic complex ho.
- Same condition multiple tests mein reuse karni ho.
- Matcher ko descriptive naam dena ho.

Simple conditions ke liye lambda-based `argThat()` zyada readable hota hai.

---

## 11. Practical Example — User Service

### Project Structure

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

### User.java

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

### UserRepository.java

```java
package com.example.mockito.repository;

import com.example.mockito.model.User;

import java.util.Optional;

public interface UserRepository {

    Optional<User> findByEmail(String email);

    User save(User user);

    Optional<User> findByEmailAndStatus(
            String email,
            String status
    );
}
```

### UserService.java

```java
package com.example.mockito.service;

import com.example.mockito.model.User;
import com.example.mockito.repository.UserRepository;

public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public User findUser(String email) {

        return userRepository.findByEmail(email)
                .orElseThrow(() ->
                        new RuntimeException("User not found"));
    }

    public User registerUser(User user) {

        if (user.getAge() < 18) {
            throw new IllegalArgumentException(
                    "User must be an adult"
            );
        }

        return userRepository.save(user);
    }
}
```

### UserServiceTest.java

```java
package com.example.mockito.service;

import com.example.mockito.model.User;
import com.example.mockito.repository.UserRepository;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Test
    void shouldFindUserUsingAnyStringMatcher() {

        User user = new User(
                1L,
                "Shivam",
                "shivam@example.com",
                25
        );

        when(userRepository.findByEmail(anyString()))
                .thenReturn(Optional.of(user));

        User result = userService.findUser(
                "another@example.com"
        );

        assertEquals("Shivam", result.getName());

        verify(userRepository).findByEmail(
                anyString()
        );
    }

    @Test
    void shouldMatchExactStatusUsingEq() {

        User user = new User(
                1L,
                "Shivam",
                "shivam@example.com",
                25
        );

        when(userRepository.findByEmailAndStatus(
                anyString(),
                eq("ACTIVE")
        )).thenReturn(Optional.of(user));

        Optional<User> result =
                userRepository.findByEmailAndStatus(
                        "shivam@example.com",
                        "ACTIVE"
                );

        assertTrue(result.isPresent());

        verify(userRepository).findByEmailAndStatus(
                anyString(),
                eq("ACTIVE")
        );
    }

    @Test
    void shouldRegisterAdultUserUsingArgThat() {

        User user = new User(
                1L,
                "Shivam",
                "shivam@example.com",
                25
        );

        when(userRepository.save(
                argThat(candidate ->
                        candidate != null &&
                        candidate.getAge() >= 18
                )
        )).thenReturn(user);

        User result = userService.registerUser(user);

        assertEquals(25, result.getAge());

        verify(userRepository).save(
                argThat(candidate ->
                        candidate != null &&
                        candidate.getAge() >= 18
                )
        );
    }

    @Test
    void shouldRejectMinorUser() {

        User minor = new User(
                2L,
                "Test",
                "test@example.com",
                15
        );

        assertThrows(
                IllegalArgumentException.class,
                () -> userService.registerUser(minor)
        );

        verify(userRepository, never()).save(any(User.class));
    }
}
```

---

## 12. Argument Matchers vs ArgumentCaptor

Dono ka purpose different hai.

| Argument Matcher | ArgumentCaptor |
|---|---|
| Argument ko match karta hai | Actual argument capture karta hai |
| Stubbing mein useful | Verification ke baad inspection mein useful |
| Condition check karta hai | Captured value par assertions karne deta hai |
| `anyString()`, `eq()`, `argThat()` | `@Captor`, `capture()` |

### Matcher Example

```java
verify(userRepository).save(
        argThat(user -> user.getAge() >= 18)
);
```

Yahan hum sirf matching condition verify kar rahe hain.

### Captor Example

```java
ArgumentCaptor<User> captor =
        ArgumentCaptor.forClass(User.class);

verify(userRepository).save(captor.capture());

User capturedUser = captor.getValue();

assertEquals(25, capturedUser.getAge());
```

Yahan hum actual passed object ko capture karke uski properties verify kar rahe hain.

**Detailed ArgumentCaptor implementation next Topic 09 mein cover hoga.**

---

## 13. Important Rules and Common Mistakes

### Rule 1 — Do Not Mix Raw Values and Matchers

Incorrect:

```java
when(repository.search(anyString(), 10))
        .thenReturn(result);
```

Correct:

```java
when(repository.search(anyString(), eq(10)))
        .thenReturn(result);
```

### Rule 2 — Matchers Are Not Actual Values

Incorrect:

```java
String email = anyString();
```

Correct:

```java
when(repository.findByEmail(anyString()))
        .thenReturn(Optional.empty());
```

Matcher methods internally Mockito ke matcher state ko register karte hain aur dummy return values dete hain. Inhe normal Java values ki tarah store ya pass nahi karna chahiye.

### Rule 3 — Understand Null Behavior

```java
any()
```

Null accept karta hai.

```java
anyString()
```

Null accept nahi karta.

Null matching ke liye:

```java
isNull()
```

### Rule 4 — Primitive Types

Primitive parameters ke liye correct matcher use karo.

```java
when(repository.findByAge(anyInt()))
        .thenReturn(Optional.of(user));
```

Primitive arguments ke saath generic matchers use karne par Java unboxing issues aa sakte hain. Isliye `anyInt()`, `anyLong()` jaise primitive-specific matchers prefer karo.

### Rule 5 — Avoid Overusing any()

Ye test weak bana sakta hai:

```java
verify(paymentService).process(any());
```

Agar actual requirement specific payment amount ya payment type hai, toh meaningful matcher use karo.

```java
verify(paymentService).process(
        argThat(payment ->
                payment.getAmount() > 0
        )
);
```

### Rule 6 — Keep Matchers Readable

Complex matching logic ko reusable custom matcher mein extract karo. Lekin simple condition ke liye unnecessary custom class mat banao.

---

## 14. Maven Commands

### Run All Tests

```bash
mvn clean test
```

- `clean`: Previous build output remove karta hai.
- `test`: Test compilation aur execution perform karta hai.

### Run Specific Test Class

```bash
mvn -Dtest=UserServiceTest test
```

- `-Dtest`: Specific test class select karta hai.
- `test`: Maven test lifecycle execute karta hai.

### Run Specific Test Method

```bash
mvn -Dtest=UserServiceTest#shouldFindUserUsingAnyStringMatcher test
```

Ye sirf specified test method run karega.

---

## 15. Interview Questions

**Q1. What are Argument Matchers in Mockito?**

Argument Matchers Mockito methods hain jo method arguments ko exact values ke bajaye matching conditions ke basis par identify karte hain.

**Q2. Difference between any() and anyString()?**

`any()` null aur non-null arguments dono match karta hai, jabki `anyString()` only non-null String arguments match karta hai.

**Q3. Why do we use eq()?**

Jab same method invocation mein matchers aur specific literal values combine karni hoti hain, tab `eq()` use karte hain.

**Q4. Can we mix raw values and matchers?**

Nahi. Agar kisi invocation mein ek argument matcher hai, toh us invocation ke sabhi arguments matchers hone chahiye.

**Q5. What is argThat()?**

`argThat()` custom condition ke basis par method argument match karne ke liye use hota hai.

**Q6. Difference between same() and eq()?**

`same()` reference identity check karta hai, jabki `eq()` equality comparison use karta hai.

**Q7. What is refEq()?**

`refEq()` reflection-based field comparison perform karta hai.

**Q8. Can Argument Matchers be used outside stubbing and verification?**

Nahi. Matcher methods ko standalone Java values ki tarah use nahi karna chahiye. Ye Mockito stubbing aur verification expressions ke andar use hote hain.

**Q9. Difference between ArgumentMatcher and ArgumentCaptor?**

ArgumentMatcher matching condition define karta hai. ArgumentCaptor actual passed argument ko capture karke inspect karne deta hai.

**Q10. Why can anyString() fail to match null?**

Mockito ke typed matchers, jaise `anyString()`, null ko match nahi karte. Null ke liye `isNull()` use karna chahiye.

---

## 16. Hands-on Exercises

In exercises ko khud implement karna hai:

- [ ] `anyString()` use karke generic email lookup stub karo.
- [ ] `anyInt()` use karke age-based repository call stub karo.
- [ ] `eq()` use karke exact status match karo.
- [ ] `isNull()` use karke null argument verify karo.
- [ ] `notNull()` use karke non-null argument verify karo.
- [ ] `same()` use karke object identity verify karo.
- [ ] `argThat()` use karke adult user match karo.
- [ ] Custom `ArgumentMatcher<User>` implement karo.
- [ ] Raw argument aur matcher mixing ka error reproduce karke fix karo.
- [ ] `ArgumentMatcher` aur `ArgumentCaptor` ka practical difference demonstrate karo.

---

## 17. Best Practices

1. Simple matching ke liye built-in matchers prefer karo.
2. Exact values ke liye `eq()` use karo.
3. Null conditions ke liye explicit `isNull()` / `notNull()` use karo.
4. Complex conditions ke liye `argThat()` use karo.
5. Repeated complex logic ko custom matcher mein extract karo.
6. Har argument ko `any()` se match mat karo.
7. Business requirements ko test assertions mein clearly represent karo.
8. Actual object inspection ke liye ArgumentCaptor prefer karo.

---

## 18. Completion Checklist

**Documentation**
- [ ] Argument Matcher fundamentals understood.
- [ ] Built-in matchers understood.
- [ ] `eq()` and null matching understood.
- [ ] `same()` and `refEq()` understood.
- [ ] `argThat()` understood.
- [ ] Custom ArgumentMatcher understood.
- [ ] ArgumentMatcher vs ArgumentCaptor understood.

**Practical**
- [ ] All examples implemented.
- [ ] All exercises completed.
- [ ] Maven tests passing.
- [ ] Common matcher errors reproduced and fixed.

---

## 19. Navigation

- Previous: [Topic 07 — Mockito Verification](../07-verification/README.md)
- Next: [Topic 09 — Mockito ArgumentCaptor](../09-argument-captor/README.md)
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
| 09 — ArgumentCaptor | Not Started |
| 10 — Spy vs Mock | Not Started |
| 11 — Advanced Mockito | Not Started |
| 12 — Spring Boot Testing | Not Started |
| 13 — Real-World Scenarios | Not Started |
| 14 — Best Practices | Not Started |
| 15 — Mockito Interview Questions | Not Started |
| Practical Projects | Not Started |

**Status Rule:** Topic tabhi Completed hoga jab documentation, practical implementation aur test verification teeno complete honge.
