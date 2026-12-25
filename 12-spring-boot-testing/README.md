# Topic 12 — Spring Boot Testing with Mockito

**Repository:** `java-mockito-complete-guide`  
**Folder:** `12-spring-boot-testing/`  
**File:** `README.md`  
**Java:** 21  
**Spring Boot:** 4.x  
**Mockito:** 5.x  
**Testing Framework:** JUnit 5

---

## 1. Learning Objectives

Is topic ko complete karne ke baad tum:

- Spring Boot testing architecture samajh paoge.
- Unit Testing aur Integration Testing ka difference samajh paoge.
- `@SpringBootTest` use kar paoge.
- `@WebMvcTest` aur `MockMvc` implement kar paoge.
- `@MockitoBean` use kar paoge.
- `@MockitoSpyBean` ka purpose samajh paoge.
- Controller, Service aur Repository testing kar paoge.
- `@DataJpaTest` use kar paoge.
- Spring Security ke saath testing ka approach samajh paoge.
- Application Context loading aur test performance troubleshoot kar paoge.

---

## 2. Why Spring Boot Testing?

Plain Mockito mein hum dependencies manually create aur inject karte hain.

Example:

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;
}
```

Yahan Spring Application Context load nahi hota.

Lekin actual Spring Boot application mein:

- Spring beans create karta hai.
- Dependency Injection perform hoti hai.
- Configuration classes load hoti hain.
- Properties resolve hoti hain.
- Controllers aur services register hote hain.
- Database connections configure hote hain.

Spring Boot testing ka purpose hai application ke required parts ko actual Spring configuration ke saath test karna.

---

## 3. Unit Testing vs Integration Testing

| Feature | Unit Testing | Integration Testing |
|---|---|---|
| Scope | Individual class | Multiple components |
| Spring Context | Usually not loaded | Usually loaded |
| Dependencies | Mockito mocks | Real or mocked Spring beans |
| Execution | Fast | Comparatively slower |
| Purpose | Business logic verify | Component integration verify |
| Annotation | `@ExtendWith(MockitoExtension.class)` | `@SpringBootTest` |

### Unit Test Example

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;
}
```

### Spring Integration Test Example

```java
@SpringBootTest
class UserServiceIntegrationTest {

    @Autowired
    private UserService userService;
}
```

**Important:** Har test mein `@SpringBootTest` use karna best practice nahi hai. Isse unnecessary Application Context loading aur test execution time increase ho sakta hai.

---

## 4. Spring Boot Testing Strategy

Spring Boot mein different testing requirements ke liye different annotations available hain.

| Annotation | Purpose |
|---|---|
| `@SpringBootTest` | Full application context testing |
| `@WebMvcTest` | MVC/controller layer testing |
| `@DataJpaTest` | JPA repository layer testing |
| `@JsonTest` | JSON serialization/deserialization testing |
| `@RestClientTest` | REST client testing |

### Decision Guide

- Business logic test karni hai → Mockito Unit Test.
- Controller HTTP behavior test karna hai → `@WebMvcTest`.
- Repository/JPA behavior test karna hai → `@DataJpaTest`.
- Full Spring configuration verify karni hai → `@SpringBootTest`.

---

## 5. Understanding @SpringBootTest

`@SpringBootTest` Spring Boot application ka Application Context load karta hai.

```java
@SpringBootTest
class ApplicationIntegrationTest {

    @Test
    void applicationContextLoads() {
    }
}
```

Agar Application Context successfully load ho gaya, test pass hoga.

### Important Features

1. Spring beans load karta hai.
2. Dependency Injection support karta hai.
3. Application configuration load karta hai.
4. Test properties configure kar sakte hain.
5. Full integration testing support karta hai.

### Web Environment Options

```java
@SpringBootTest(
    webEnvironment = SpringBootTest.WebEnvironment.MOCK
)
class UserIntegrationTest {
}
```

| Mode | Behavior |
|---|---|
| `MOCK` | Mock web environment; embedded server start nahi hota |
| `RANDOM_PORT` | Real embedded server random port par start hota hai |
| `DEFINED_PORT` | Configured application port par server start hota hai |
| `NONE` | Non-web Application Context |

Default mode `MOCK` hai.

### RANDOM_PORT Example

```java
@SpringBootTest(
    webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT
)
class UserApiIntegrationTest {

    @LocalServerPort
    private int port;

    @Test
    void shouldStartApplicationServer() {

        assertTrue(port > 0);
    }
}
```

Is mode mein actual embedded web server start hota hai.

---

## 6. @MockitoBean — Spring Bean Mocking

Plain Mockito ka `@Mock` aur Spring ka `@MockitoBean` different purposes serve karte hain.

### @Mock

```java
@Mock
private UserRepository userRepository;
```

Ye Mockito mock create karta hai. Apne aap Spring Application Context ke existing bean ko replace nahi karta.

### @MockitoBean

```java
@SpringBootTest
class UserServiceIntegrationTest {

    @MockitoBean
    private UserRepository userRepository;

    @Autowired
    private UserService userService;
}
```

`@MockitoBean` Spring Application Context mein matching bean ko Mockito mock se replace karta hai.

Ab `UserService` ko Spring Context ke through wahi mocked repository inject hogi.

### Comparison

| @Mock | @MockitoBean |
|---|---|
| Mockito annotation | Spring Test annotation |
| Standalone mock create karta hai | Spring bean override karta hai |
| MockitoExtension commonly use hota hai | Spring Test Context use hota hai |
| Spring bean replacement nahi karta | Existing bean replace karta hai |

### Important Version Difference

| Version | Annotation |
|---|---|
| Spring Boot 3.x | `@MockBean` commonly used |
| Spring Boot 4.x | `@MockitoBean` |

Spring Boot 4 mein legacy `@MockBean` support remove kar diya gaya hai. New projects mein `@MockitoBean` use karo.

---

## 7. Practical Project Structure

```text
src/
├── main/
│   └── java/
│       └── com/example/mockito/
│           ├── MockitoApplication.java
│           ├── model/
│           │   └── User.java
│           ├── repository/
│           │   └── UserRepository.java
│           ├── service/
│           │   └── UserService.java
│           └── controller/
│               └── UserController.java
│
└── test/
    └── java/
        └── com/example/mockito/
            ├── service/
            │   └── UserServiceIntegrationTest.java
            ├── controller/
            │   └── UserControllerTest.java
            └── repository/
                └── UserRepositoryTest.java
```

---

## 8. Create Application Components

### User.java

```java
package com.example.mockito.model;

public class User {

    private Long id;
    private String name;
    private String email;

    public User() {
    }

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

import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public class UserRepository {

    public Optional<User> findById(Long id) {

        if (id == 1L) {
            return Optional.of(
                    new User(
                            1L,
                            "Shivam",
                            "shivam@example.com"
                    )
            );
        }

        return Optional.empty();
    }
}
```

Ye demonstration ke liye simple repository hai. Is topic ke baad actual Spring Data JPA repository bhi implement karenge.

### UserService.java

```java
package com.example.mockito.service;

import com.example.mockito.model.User;
import com.example.mockito.repository.UserRepository;

import org.springframework.stereotype.Service;

@Service
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public User getUser(Long id) {

        return userRepository.findById(id)
                .orElseThrow(() ->
                        new RuntimeException("User not found")
                );
    }
}
```

### UserController.java

```java
package com.example.mockito.controller;

import com.example.mockito.model.User;
import com.example.mockito.service.UserService;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {

        return userService.getUser(id);
    }
}
```

---

## 9. Testing Service with @SpringBootTest

```java
package com.example.mockito.service;

import com.example.mockito.model.User;
import com.example.mockito.repository.UserRepository;

import org.junit.jupiter.api.Test;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;

import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@SpringBootTest
class UserServiceIntegrationTest {

    @Autowired
    private UserService userService;

    @MockitoBean
    private UserRepository userRepository;

    @Test
    void shouldReturnUser() {

        User user = new User(
                1L,
                "Shivam",
                "shivam@example.com"
        );

        when(userRepository.findById(1L))
                .thenReturn(Optional.of(user));

        User result = userService.getUser(1L);

        assertEquals("Shivam", result.getName());

        verify(userRepository).findById(1L);
    }

    @Test
    void shouldThrowExceptionWhenUserNotFound() {

        when(userRepository.findById(10L))
                .thenReturn(Optional.empty());

        assertThrows(
                RuntimeException.class,
                () -> userService.getUser(10L)
        );

        verify(userRepository).findById(10L);
    }
}
```

### Execution Flow

1. Spring Boot Application Context load hota hai.
2. `UserService` Spring bean ke roop mein create hoti hai.
3. `UserRepository` ka existing bean mock se replace hota hai.
4. Spring mocked dependency ko `UserService` mein inject karta hai.
5. Test actual Spring-managed service execute karta hai.
6. Mockito repository interaction verify karta hai.

**Important:** Ye pure unit test nahi hai. Ye Spring Context ke saath integration-style test hai, jisme repository dependency mocked hai.

---

## 10. @WebMvcTest — Controller Layer Testing

`@WebMvcTest` sirf MVC-related components ka limited test context load karta hai.

Generally:

- Controller load hota hai.
- MVC infrastructure configure hota hai.
- MockMvc auto-configure hota hai.
- Service beans automatically load nahi hote.
- Required collaborators ko `@MockitoBean` se provide karte hain.

### UserControllerTest.java

```java
package com.example.mockito.controller;

import com.example.mockito.model.User;
import com.example.mockito.service.UserService;

import org.junit.jupiter.api.Test;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import static org.mockito.Mockito.*;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

import static org.mockito.BDDMockito.given;

@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private UserService userService;

    @Test
    void shouldReturnUser() throws Exception {

        User user = new User(
                1L,
                "Shivam",
                "shivam@example.com"
        );

        given(userService.getUser(1L))
                .willReturn(user);

        mockMvc.perform(get("/api/users/1"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.id").value(1))
                .andExpect(jsonPath("$.name").value("Shivam"))
                .andExpect(jsonPath("$.email")
                        .value("shivam@example.com"));

        verify(userService).getUser(1L);
    }
}
```

### MockMvc Kya Hai?

`MockMvc` Spring MVC request handling ko test karta hai bina actual HTTP server start kiye.

Ye test kar sakta hai:

- HTTP methods.
- URL mappings.
- Request parameters.
- Path variables.
- Request body.
- Response status.
- JSON response.
- Headers.
- Exception handling.

### MockMvc Execution Flow

<escape>HTTP Request → DispatcherServlet → Controller → Mocked Service → HTTP Response</escape>

Is test mein real network request nahi hoti.

---

## 11. @WebMvcTest vs @SpringBootTest

| Feature | @WebMvcTest | @SpringBootTest |
|---|---|---|
| Context | MVC slice | Full application context |
| Controller | Yes | Yes |
| Service | Usually mocked | Real unless overridden |
| Repository | Not loaded normally | Real unless overridden |
| MockMvc | Auto-configured | Add `@AutoConfigureMockMvc` |
| Server | No real server | Depends on webEnvironment |
| Execution | Generally faster | Generally slower |
| Purpose | Controller testing | Integration testing |

### When to Use?

Controller request/response behavior verify karna hai:

```java
@WebMvcTest(UserController.class)
```

Full application integration verify karna hai:

```java
@SpringBootTest
```

Full context ke saath MockMvc chahiye:

```java
@SpringBootTest
@AutoConfigureMockMvc
```

---

## 12. @MockitoSpyBean

`@MockitoSpyBean` Spring Context ke existing bean ko spy karta hai.

Example:

```java
@SpringBootTest
class UserServiceSpyTest {

    @Autowired
    private UserService userService;

    @MockitoSpyBean
    private UserRepository userRepository;

    @Test
    void shouldCallRealRepositoryMethod() {

        User result = userService.getUser(1L);

        assertEquals("Shivam", result.getName());

        verify(userRepository).findById(1L);
    }
}
```

Difference:

- `@MockitoBean` → Existing bean ko mock se replace karta hai.
- `@MockitoSpyBean` → Existing bean ko spy se wrap karta hai.

**Caution:** Spy real method execute kar sakta hai. Agar real repository database access karti hai, toh actual database interaction ho sakta hai. Test environment aur side effects carefully control karo.

---

## 13. @DataJpaTest — Repository Testing

`@DataJpaTest` JPA-related components ko test karne ke liye focused test slice provide karta hai.

Generally:

- Entity classes scan hoti hain.
- Spring Data JPA repositories configure hote hain.
- JPA infrastructure configure hota hai.
- Embedded database available ho toh use ho sakta hai.
- Tests default transaction ke andar execute hote hain.
- Test ke end mein transaction rollback hota hai.

### Repository Example

```java
package com.example.mockito.repository;

import com.example.mockito.model.User;

import org.springframework.data.jpa.repository.JpaRepository;

public interface UserJpaRepository
        extends JpaRepository<User, Long> {
}
```

Is example ke liye `User` ko JPA entity banana hoga, including `@Entity`, `@Id` aur required constructors.

### UserJpaRepositoryTest.java

```java
package com.example.mockito.repository;

import com.example.mockito.model.User;

import org.junit.jupiter.api.Test;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;

import static org.junit.jupiter.api.Assertions.*;

@DataJpaTest
class UserJpaRepositoryTest {

    @Autowired
    private UserJpaRepository userRepository;

    @Test
    void shouldSaveAndFindUser() {

        User user = new User(
                null,
                "Shivam",
                "shivam@example.com"
        );

        User savedUser = userRepository.save(user);

        assertNotNull(savedUser.getId());

        User result = userRepository
                .findById(savedUser.getId())
                .orElseThrow();

        assertEquals("Shivam", result.getName());
    }
}
```

### Important

`@DataJpaTest` mein actual repository behavior test karte hain. Repository ko mock kar dene se database integration test ka purpose hi khatam ho jayega.

Real PostgreSQL behavior verify karna ho toh Testcontainers ke through PostgreSQL test database use kar sakte ho. Embedded database aur PostgreSQL behavior identical assume mat karna.

---

## 14. @SpringBootTest with MockMvc

Agar controller se lekar Spring configuration tak test karna hai, lekin actual server start nahi karna, toh:

```java
@SpringBootTest
@AutoConfigureMockMvc
class UserFullIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void shouldReturnUser() throws Exception {

        mockMvc.perform(get("/api/users/1"))
                .andExpect(status().isOk());
    }
}
```

Is test mein:

- Full Spring Context load hota hai.
- Controller real hota hai.
- Service real hoti hai.
- Repository real hoti hai.
- Database configuration actual test configuration par depend karti hai.
- HTTP handling MockMvc ke through hoti hai.

Agar actual server aur network-level HTTP behavior test karna hai, toh `RANDOM_PORT` use karo.

---

## 15. Spring Security Testing

Agar application mein Spring Security enabled hai, toh `@WebMvcTest` ke saath security filters bhi test context mein aa sakte hain.

Security test ke liye Spring Security Test support use karo.

Example:

```java
@WebMvcTest(UserController.class)
class SecureUserControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private UserService userService;

    @Test
    @WithMockUser(username = "shivam", roles = "USER")
    void shouldAllowAuthenticatedUser() throws Exception {

        mockMvc.perform(get("/api/users/1"))
                .andExpect(status().isOk());
    }
}
```

Required import:

```java
import org.springframework.security.test.context.support.WithMockUser;
```

Required dependency: Spring Security Test module.

**Note:** Ye example tabhi pass hoga jab endpoint security configuration authenticated USER role ko access allow karti ho aur mocked service required response return karti ho. Real JWT/OAuth2 authentication testing ke liye separate security test configuration chahiye.

---

## 16. Common Mistakes

### Mistake 1 — Using @Mock Instead of @MockitoBean

```java
@SpringBootTest
class UserServiceTest {

    @Mock
    private UserRepository userRepository;
}
```

`@Mock` Spring bean replace nahi karta.

Correct:

```java
@SpringBootTest
class UserServiceTest {

    @MockitoBean
    private UserRepository userRepository;
}
```

### Mistake 2 — Loading Full Context for Every Test

Avoid:

```java
@SpringBootTest
class SimpleCalculatorTest {
}
```

Agar sirf calculator logic test karni hai, normal JUnit test sufficient hai.

### Mistake 3 — Using @WebMvcTest for Repository Testing

`@WebMvcTest` repository testing ke liye designed nahi hai.

Use:

```java
@DataJpaTest
```

### Mistake 4 — Forgetting MockMvc Expectations

Incorrect:

```java
mockMvc.perform(get("/api/users/1"));
```

Isse request execute hogi, lekin response verify nahi hoga.

Correct:

```java
mockMvc.perform(get("/api/users/1"))
        .andExpect(status().isOk());
```

### Mistake 5 — Using @MockitoBean in Plain Mockito Unit Tests

Agar Spring Context load hi nahi kar rahe, toh `@MockitoBean` ki zaroorat nahi.

Use:

```java
@ExtendWith(MockitoExtension.class)
```

### Mistake 6 — Confusing MockMvc with Real HTTP

MockMvc actual TCP/network request nahi bhejta. Ye MVC request processing ko mock servlet environment mein exercise karta hai.

### Mistake 7 — Repository Test with Mocked Repository

Repository ka actual SQL/JPA behavior verify karna hai toh real test repository aur test database use karo.

---

## 17. Best Practices

1. Pure business logic ke liye plain Mockito unit tests use karo.
2. Controller layer ke liye `@WebMvcTest` prefer karo.
3. JPA repository ke liye `@DataJpaTest` use karo.
4. Full application integration ke liye `@SpringBootTest` use karo.
5. Spring Boot 4 projects mein `@MockitoBean` prefer karo.
6. Spring bean replacement aur standalone Mockito mock ka difference samjho.
7. Database integration ke liye Testcontainers consider karo.
8. Security behavior ko explicitly test karo.
9. Unnecessary full Application Context loading avoid karo.
10. Test data deterministic rakho.
11. Spring Context caching ka benefit lo.
12. Mock aur real dependency boundaries clear rakho.

---

## 18. Maven Commands

### Run All Tests

```bash
mvn clean test
```

### Run Specific Test Class

```bash
mvn -Dtest=UserControllerTest test
```

### Run Integration Test

```bash
mvn -Dtest=UserServiceIntegrationTest test
```

### Run Repository Test

```bash
mvn -Dtest=UserJpaRepositoryTest test
```

### Skip Tests During Packaging

```bash
mvn -DskipTests package
```

Ye test execution skip karta hai, lekin test sources compile ho sakte hain.

---

## 19. Interview Questions

**Q1. What is @SpringBootTest?**

Ye Spring Boot Application Context load karke integration testing support karta hai.

**Q2. Difference between @Mock and @MockitoBean?**

`@Mock` standalone Mockito mock create karta hai. `@MockitoBean` Spring Application Context mein matching bean ko mock se replace karta hai.

**Q3. What is @WebMvcTest?**

Ye MVC test slice load karta hai aur controller testing ke liye MockMvc provide karta hai.

**Q4. What is MockMvc?**

MockMvc actual server start kiye bina Spring MVC request processing aur HTTP response behavior test karne deta hai.

**Q5. Difference between @WebMvcTest and @SpringBootTest?**

`@WebMvcTest` limited MVC context load karta hai. `@SpringBootTest` full application context load karta hai.

**Q6. What is @DataJpaTest?**

Ye JPA entities aur repositories ko test karne ke liye focused Spring Boot test slice hai.

**Q7. What is @MockitoSpyBean?**

Ye existing Spring bean ko Mockito spy ke through wrap karta hai, jisse real methods execute aur selected methods stub kiye ja sakte hain.

**Q8. Does @SpringBootTest always start an embedded server?**

Nahi. Default `MOCK` mode mein actual embedded server start nahi hota. `RANDOM_PORT` ya `DEFINED_PORT` use karna hota hai.

**Q9. Can we use Mockito with Spring Boot integration tests?**

Haan. `@MockitoBean` se Spring-managed dependencies replace karke Mockito stubbing aur verification use kar sakte hain.

**Q10. Why should we avoid @SpringBootTest for every test?**

Full Application Context loading expensive ho sakta hai aur test execution slow kar sakta hai.

**Q11. Does @DataJpaTest always use production database?**

Nahi. Available embedded database use ho sakta hai. Production-like database behavior ke liye Testcontainers ya dedicated test database configure karo.

**Q12. What is the difference between @MockBean and @MockitoBean?**

`@MockBean` older Spring Boot testing annotation tha. Spring Boot 4 mein ise remove karke Spring Framework ka `@MockitoBean` approach use kiya jata hai.

---

## 20. Hands-on Exercises

- [ ] `@SpringBootTest` se Application Context load test karo.
- [ ] `@MockitoBean` se repository mock karo.
- [ ] Spring-managed UserService test karo.
- [ ] User not found scenario test karo.
- [ ] `@WebMvcTest` se controller test karo.
- [ ] MockMvc se GET endpoint verify karo.
- [ ] HTTP 200 response verify karo.
- [ ] JSON response fields verify karo.
- [ ] `@MockitoSpyBean` experiment karo.
- [ ] `@DataJpaTest` se repository test karo.
- [ ] Test transaction rollback verify karo.
- [ ] `@SpringBootTest` + `@AutoConfigureMockMvc` implement karo.
- [ ] Spring Security authenticated endpoint test karo.
- [ ] Unit test aur Spring integration test execution time compare karo.

---

## 21. Completion Checklist

**Documentation**

- [ ] Spring Boot Testing architecture understood.
- [ ] Unit vs Integration Testing understood.
- [ ] @SpringBootTest understood.
- [ ] @MockitoBean understood.
- [ ] @WebMvcTest understood.
- [ ] MockMvc understood.
- [ ] @MockitoSpyBean understood.
- [ ] @DataJpaTest understood.
- [ ] Spring Security testing understood.

**Practical**

- [ ] Service integration tests implemented.
- [ ] Controller tests implemented.
- [ ] Repository tests implemented.
- [ ] Full context MockMvc test implemented.
- [ ] All Maven tests passing.
- [ ] Common mistakes reproduced and fixed.

---

## 22. Navigation

- Previous: [Topic 11 — Advanced Mockito](../11-advanced-mockito/README.md)
- Next: [Topic 13 — Real-World Mockito Scenarios](../13-real-world-scenarios/README.md)
- Main Guide: [Mockito Complete Guide](../README.md)

---

## 23. Learning Progress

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
| 12 — Spring Boot Testing | In Progress |
| 13 — Real-World Scenarios | Not Started |
| 14 — Best Practices | Not Started |
| 15 — Mockito Interview Questions | Not Started |
| Practical Projects | Not Started |

**Status Rule:** Topic tabhi Completed hoga jab documentation, practical implementation aur test verification teeno complete honge.
