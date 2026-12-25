# Topic 10 — Mockito Spy vs Mock

**Repository:** `java-mockito-complete-guide`  
**Folder:** `10-spy-vs-mock/`  
**File:** `README.md`  
**Java:** 21  
**Mockito:** 5.x  
**Testing Framework:** JUnit 5

---

## 1. Learning Objectives

Is topic ko complete karne ke baad tum:

- Mock aur Spy ka difference samajh paoge.
- `@Mock` aur `@Spy` use kar paoge.
- `mock()` aur `spy()` methods samajh paoge.
- Partial mocking implement kar paoge.
- `when().thenReturn()` aur `doReturn().when()` ka difference samajh paoge.
- Void methods ke liye `doNothing()` aur `doThrow()` use kar paoge.
- Spy ke common errors troubleshoot kar paoge.
- Real-world scenarios mein Spy ka appropriate use identify kar paoge.

---

## 2. What Is a Mock?

Mock ek fake object hota hai jo Mockito create karta hai.

Mock object ke methods by default real implementation execute nahi karte. Mockito default return values deta hai, jaise:

- Object return type → `null`
- Boolean → `false`
- Numeric primitives → `0`
- Collection return types → generally empty collections for common collection types
- Void → kuch nahi karta

Example:

```java
@Mock
private UserRepository userRepository;
```

Ya:

```java
UserRepository userRepository =
        mock(UserRepository.class);
```

Mock ka use tab hota hai jab humein dependency ka behavior control karna ho.

---

## 3. What Is a Spy?

Spy ek real object par based Mockito wrapper hota hai.

Spy ke methods by default real implementation execute karte hain. Lekin selected methods ko stub ya override kar sakte hain.

Example:

```java
List<String> list = new ArrayList<>();

List<String> spyList = spy(list);
```

Ab:

```java
spyList.add("Java");

System.out.println(spyList.size());
```

Output:

```text
1
```

Real `ArrayList` behavior execute hua.

Lekin kisi selected method ko stub bhi kar sakte hain:

```java
doReturn(100).when(spyList).size();
```

Ab:

```java
System.out.println(spyList.size());
```

Output:

```text
100
```

**Definition:** Spy ek partial mock hai jo real object ke behavior ko preserve karta hai aur selected methods ko stub karne ki facility deta hai.

---

## 4. Mock vs Spy — Main Difference

| Feature | Mock | Spy |
|---|---|---|
| Object | Mockito-created mock | Real object par based |
| Default behavior | Real methods execute nahi hote | Real methods execute hote hain |
| Stubbing | Supported | Supported |
| Partial mocking | Default behavior nahi | Yes |
| Real method execution | Explicitly configure karna hota hai | Default behavior |
| Typical use | External dependencies isolate karna | Selected methods override karna |

### Mock Example

```java
List<String> list = mock(List.class);

list.add("Java");

System.out.println(list.size());
```

Output:

```text
0
```

`add()` ka real implementation execute nahi hua.

### Spy Example

```java
List<String> list = new ArrayList<>();

List<String> spyList = spy(list);

spyList.add("Java");

System.out.println(spyList.size());
```

Output:

```text
1
```

Real `ArrayList` implementation execute hua.

---

## 5. Creating a Mock

### Using @Mock

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;
}
```

### Using mock()

```java
@Test
void shouldCreateMock() {

    UserRepository repository =
            mock(UserRepository.class);

    when(repository.findById(1L))
            .thenReturn(Optional.empty());

    assertTrue(repository.findById(1L).isEmpty());
}
```

Mock object ko manually create karne ke liye `mock()` use hota hai.

---

## 6. Creating a Spy

### Using spy()

```java
@Test
void shouldCreateSpy() {

    List<String> originalList = new ArrayList<>();

    List<String> spyList = spy(originalList);

    spyList.add("Java");

    assertEquals(1, spyList.size());
}
```

### Using @Spy

```java
@ExtendWith(MockitoExtension.class)
class ListTest {

    @Spy
    private List<String> list = new ArrayList<>();

    @Test
    void shouldUseRealMethod() {

        list.add("Java");

        assertEquals(1, list.size());
    }
}
```

**Important:** `@Spy` field ko real object se initialize karna recommended hai. Uninitialized interface fields ko spy karne ki koshish mat karo.

---

## 7. Understanding Partial Mocking

Partial mocking ka matlab hai:

- Kuch methods real implementation execute karein.
- Kuch selected methods mocked behavior execute karein.

Example:

```java
class Calculator {

    public int add(int a, int b) {
        return a + b;
    }

    public int multiply(int a, int b) {
        return a * b;
    }
}
```

Test:

```java
@ExtendWith(MockitoExtension.class)
class CalculatorTest {

    @Spy
    private Calculator calculator = new Calculator();

    @Test
    void shouldUseRealAndMockedMethods() {

        // Real method
        assertEquals(10, calculator.add(5, 5));

        // Override selected method
        doReturn(100)
                .when(calculator)
                .multiply(5, 5);

        assertEquals(100, calculator.multiply(5, 5));
    }
}
```

Yahan:

- `add()` real implementation execute karta hai.
- `multiply()` mocked result return karta hai.

---

## 8. when().thenReturn() vs doReturn().when()

Ye Spy ka sabse important concept hai.

### Normal Mock

```java
when(userRepository.findById(1L))
        .thenReturn(Optional.empty());
```

Normal mock mein method ka real implementation execute nahi hota, isliye ye approach generally safe hai.

### Spy with when().thenReturn()

```java
List<String> spyList = spy(new ArrayList<>());

when(spyList.get(0))
        .thenReturn("Java");
```

Problem: `when()` ke andar `spyList.get(0)` pehle execute hota hai.

List empty hai, toh `IndexOutOfBoundsException` aa sakta hai.

### Spy with doReturn().when()

```java
List<String> spyList = spy(new ArrayList<>());

doReturn("Java")
        .when(spyList)
        .get(0);
```

Ab actual `get(0)` stubbing ke waqt execute nahi hota.

### Comparison

| when().thenReturn() | doReturn().when() |
|---|---|
| Method call pehle execute hota hai | Stubbing ke waqt real method execute nahi hota |
| Normal mocks ke liye preferred | Spies ke liye useful |
| Return type compile-time checked | Return type safety comparatively weaker |
| Spy par side effects ho sakte hain | Spy ke real method side effects avoid karta hai |

**Architectural recommendation:** Normal mocks par `when().thenReturn()` prefer karo. Spy par aise methods stub karne ke liye `doReturn().when()` use karo jinka real execution unsafe ya unwanted ho.

---

## 9. doThrow() with Spy

Agar spy method par exception simulate karna ho:

```java
List<String> spyList = spy(new ArrayList<>());

doThrow(new RuntimeException("Operation failed"))
        .when(spyList)
        .clear();
```

Test:

```java
assertThrows(
        RuntimeException.class,
        () -> spyList.clear()
);
```

---

## 10. doNothing() with Void Methods

Void method ke real execution ko suppress karne ke liye `doNothing()` use kar sakte hain.

```java
doNothing()
        .when(spyList)
        .clear();
```

Ab `clear()` call hone par real implementation execute nahi hoga.

Note: Normal Mockito mocks par void methods by default no-op hote hain. Isliye `doNothing()` mostly spies par useful hota hai.

---

## 11. doAnswer() with Spy

Agar custom behavior execute karna ho:

```java
doAnswer(invocation -> {

    System.out.println("Spy method intercepted");

    return null;

}).when(spyList).clear();
```

Void method ke liye `null` return karna hota hai.

`doAnswer()` tab useful hai jab method arguments inspect karne hon ya custom response behavior define karna ho.

---

## 12. Practical Example — UserService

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

    public User(Long id, String name, String email) {
        this.id = id;
        this.name = name;
        this.email = email;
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
}
```

### UserRepository.java

```java
package com.example.mockito.repository;

import com.example.mockito.model.User;

import java.util.Optional;

public interface UserRepository {

    Optional<User> findById(Long id);
}
```

### UserService.java

```java
package com.example.mockito.service;

import com.example.mockito.model.User;
import com.example.mockito.repository.UserRepository;

import java.util.Optional;

public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public Optional<User> findUser(Long id) {
        return userRepository.findById(id);
    }

    public String normalizeName(String name) {
        return name.trim().toUpperCase();
    }

    public String generateDisplayName(String name) {
        return normalizeName(name) + " - USER";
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
import org.mockito.Spy;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Spy
    private UserService userServiceSpy =
            new UserService(userRepository);

    @Test
    void shouldUseMockRepository() {

        User user = new User(
                1L,
                "Shivam",
                "shivam@example.com"
        );

        when(userRepository.findById(1L))
                .thenReturn(Optional.of(user));

        Optional<User> result =
                userService.findUser(1L);

        assertTrue(result.isPresent());

        verify(userRepository).findById(1L);
    }

    @Test
    void shouldUseRealSpyMethod() {

        String result =
                userServiceSpy.normalizeName(" Shivam ");

        assertEquals("SHIVAM", result);
    }

    @Test
    void shouldStubSelectedSpyMethod() {

        doReturn("MOCKED NAME")
                .when(userServiceSpy)
                .normalizeName("Shivam");

        String result =
                userServiceSpy.normalizeName("Shivam");

        assertEquals("MOCKED NAME", result);
    }

    @Test
    void shouldUseRealAndStubbedMethodsTogether() {

        doReturn("MOCKED")
                .when(userServiceSpy)
                .normalizeName("Shivam");

        String result =
                userServiceSpy.generateDisplayName("Shivam");

        assertEquals("MOCKED - USER", result);
    }
}
```

**Practical note:** Upar `userServiceSpy` ka initialization `userRepository` ke injected field ke initialization order par depend kar sakta hai. Java field initializers `@Mock` initialization se pehle execute hote hain. Isliye robust implementation ke liye spy ko `@BeforeEach` mein create karo:

```java
private UserService userServiceSpy;

@BeforeEach
void setUp() {
    userServiceSpy = spy(new UserService(userRepository));
}
```

Is approach mein MockitoExtension pehle mock initialize karega, phir spy create hoga.

---

## 13. Important Spy Behavior

### 13.1 Spy Is Not a Live View of Original Object

```java
List<String> original = new ArrayList<>();

List<String> spyList = spy(original);

original.add("Java");

System.out.println(spyList.size());
```

Expected output:

```text
0
```

Mockito spy generally passed object ki copy-like internal state par kaam karta hai; original object ke baad ke changes spy mein automatically reflect nahi hote.

Isliye spy create karne ke baad original reference aur spy reference ko mix mat karo.

### 13.2 Real Methods Execute by Default

```java
List<String> spyList = spy(new ArrayList<>());

spyList.add("Java");
```

Yahan actual list implementation execute hoti hai.

Agar real method database, network ya filesystem access karta hai, toh spy use karna dangerous ho sakta hai.

### 13.3 Avoid Excessive Partial Mocking

Agar class ke almost har method ko stub karna pad raha hai, toh design review karo.

Possible issues:

- Class responsibilities bahut zyada hain.
- Dependencies properly separate nahi hain.
- Unit test implementation details par dependent hai.

Better approach: Class ko smaller services/components mein divide karo.

---

## 14. Common Mistakes

### Mistake 1 — Using when() on Unsafe Spy Method

Incorrect:

```java
when(spyList.get(0)).thenReturn("Java");
```

Empty list par real method execute ho sakta hai.

Correct:

```java
doReturn("Java").when(spyList).get(0);
```

### Mistake 2 — Expecting Mock to Execute Real Method

```java
List<String> list = mock(List.class);

list.add("Java");

assertEquals(1, list.size());
```

Ye assertion fail hoga, kyunki mock real `ArrayList` implementation nahi hai.

### Mistake 3 — Spy on Uninitialized Interface

Incorrect:

```java
@Spy
private List<String> list;
```

Correct:

```java
@Spy
private List<String> list = new ArrayList<>();
```

### Mistake 4 — Ignoring Real Method Side Effects

Spy ka real method database ya external service access kar sakta hai.

Testing mein side effects isolate karna important hai.

### Mistake 5 — Mixing Original and Spy References

Original object aur spy object ko same live mutable state samajhna incorrect hai.

Spy ke through interaction karo.

---

## 15. Best Practices

1. External dependencies ke liye mocks prefer karo.
2. Spy ka use limited aur justified situations mein karo.
3. Spy par unsafe methods stub karne ke liye `doReturn()` use karo.
4. Real method side effects identify karo.
5. Spy ko initialized object se create karo.
6. Excessive partial mocking avoid karo.
7. Production design mein unnecessary complexity ho toh refactor consider karo.
8. Test ka purpose behavior verify karna hona chahiye, internal implementation ko blindly reproduce karna nahi.

---

## 16. Maven Commands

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
mvn -Dtest=UserServiceTest#shouldUseRealSpyMethod test
```

---

## 17. Interview Questions

**Q1. What is the difference between Mock and Spy?**

Mock ka default behavior mocked hota hai. Spy real object ke methods execute karta hai aur selected methods ko stub karne deta hai.

**Q2. What is partial mocking?**

Jab same object ke kuch methods real implementation execute karte hain aur kuch methods mocked behavior execute karte hain, use partial mocking kehte hain.

**Q3. Why do we use doReturn() with Spy?**

`when()` stubbing ke waqt real method execute kar sakta hai. `doReturn()` real method execute kiye bina selected method stub karta hai.

**Q4. Does Spy execute real methods by default?**

Haan, spy ke methods by default real implementation execute karte hain.

**Q5. Can we use @Spy with an interface?**

Interface ka uninitialized field directly spy nahi kar sakte. Ek real implementation initialize karke spy karna chahiye.

**Q6. What is the difference between spy() and @Spy?**

`spy()` programmatically spy create karta hai, jabki `@Spy` annotation Mockito initialization ke through spy create karta hai.

**Q7. Should we always prefer Spy over Mock?**

Nahi. Unit testing mein external dependencies isolate karne ke liye mock generally better hai. Spy limited use cases ke liye hai.

**Q8. What happens when we call a real method on a Spy?**

Real method execute hota hai, jab tak us method ko stub nahi kiya gaya ho.

**Q9. Can we mock void methods on Spy?**

Haan. `doNothing()`, `doThrow()` aur `doAnswer()` use kar sakte hain.

**Q10. Why is excessive partial mocking a design smell?**

Ye indicate kar sakta hai ki class ke responsibilities mixed hain ya dependencies properly separate nahi hain.

---

## 18. Hands-on Exercises

- [ ] Mock aur Spy ke behavior ko `ArrayList` ke saath compare karo.
- [ ] `@Mock` annotation se mock create karo.
- [ ] `@Spy` annotation se real object spy karo.
- [ ] `mock()` aur `spy()` methods use karo.
- [ ] Spy ke real method ka execution verify karo.
- [ ] `doReturn()` se selected method stub karo.
- [ ] `doThrow()` se exception simulate karo.
- [ ] `doNothing()` se void method ka real execution suppress karo.
- [ ] `doAnswer()` se custom behavior implement karo.
- [ ] Original object aur spy reference ke behavior ko compare karo.
- [ ] Spy initialization order ka issue reproduce karke fix karo.

---

## 19. Completion Checklist

**Documentation**
- [ ] Mock fundamentals understood.
- [ ] Spy fundamentals understood.
- [ ] Mock vs Spy understood.
- [ ] Partial mocking understood.
- [ ] `@Spy` and `spy()` understood.
- [ ] `when()` vs `doReturn()` understood.
- [ ] `doThrow()`, `doNothing()`, `doAnswer()` understood.
- [ ] Spy limitations understood.

**Practical**
- [ ] All examples implemented.
- [ ] All exercises completed.
- [ ] Tests passing.
- [ ] Common spy errors reproduced and fixed.

---

## 20. Navigation

- Previous: [Topic 09 — Mockito ArgumentCaptor](../09-argument-captor/README.md)
- Next: [Topic 11 — Advanced Mockito](../11-advanced-mockito/README.md)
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
| 11 — Advanced Mockito | Not Started |
| 12 — Spring Boot Testing | Not Started |
| 13 — Real-World Scenarios | Not Started |
| 14 — Best Practices | Not Started |
| 15 — Mockito Interview Questions | Not Started |
| Practical Projects | Not Started |

**Status Rule:** Topic tabhi Completed hoga jab documentation, practical implementation aur test verification teeno complete honge.
