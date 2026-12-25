# JUnit 5 + Mockito — Complete Cheat Sheet

**Java:** 21  
**JUnit:** 5.x  
**Mockito:** 5.x  
**Build Tool:** Maven

---

# 1. JUnit 5 — Basic Annotations

| Annotation | Purpose |
|---|---|
| `@Test` | Test method define karta hai |
| `@BeforeEach` | Har test se pehle execute |
| `@AfterEach` | Har test ke baad execute |
| `@BeforeAll` | Sabhi tests se pehle execute |
| `@AfterAll` | Sabhi tests ke baad execute |
| `@DisplayName` | Readable test name |
| `@Disabled` | Test temporarily disable |
| `@Nested` | Nested test grouping |
| `@Tag` | Tests ko categorize karna |
| `@ParameterizedTest` | Multiple inputs ke saath test |
| `@RepeatedTest` | Test ko multiple times execute |
| `@TestInstance` | Test class lifecycle control |

### Example

```java
@BeforeEach
void setUp() {
    System.out.println("Before each test");
}

@AfterEach
void tearDown() {
    System.out.println("After each test");
}

@Test
@DisplayName("Should add two numbers")
void shouldAddNumbers() {
    assertEquals(30, 10 + 20);
}
```

---

# 2. JUnit 5 — Assertions

| Assertion | Purpose |
|---|---|
| `assertEquals()` | Expected aur actual equal |
| `assertNotEquals()` | Values different |
| `assertTrue()` | Condition true |
| `assertFalse()` | Condition false |
| `assertNull()` | Value null |
| `assertNotNull()` | Value non-null |
| `assertSame()` | Same object reference |
| `assertNotSame()` | Different object references |
| `assertArrayEquals()` | Arrays compare |
| `assertIterableEquals()` | Iterables compare |
| `assertAll()` | Multiple assertions |
| `assertThrows()` | Expected exception type |
| `assertThrowsExactly()` | Exact exception type |
| `assertDoesNotThrow()` | Exception nahi aani chahiye |
| `assertTimeout()` | Execution timeout check |
| `fail()` | Test manually fail |

### Examples

```java
assertEquals(100, actual);

assertTrue(actual > 0);

assertNotNull(user);

assertThrows(
    IllegalArgumentException.class,
    () -> service.createUser(null)
);

assertAll(
    () -> assertEquals(1L, user.getId()),
    () -> assertEquals("Shivam", user.getName())
);
```

### Important Difference

```java
assertThrows(
    RuntimeException.class,
    executable
);
```

Expected exception ya uski subclass accept hoti hai.

```java
assertThrowsExactly(
    RuntimeException.class,
    executable
);
```

Sirf exact exception class accept hoti hai.

---

# 3. JUnit 5 — Parameterized Tests

| Annotation | Purpose |
|---|---|
| `@ParameterizedTest` | Parameterized test |
| `@ValueSource` | Simple values |
| `@CsvSource` | Multiple values |
| `@CsvFileSource` | CSV file input |
| `@MethodSource` | Java method se arguments |
| `@EnumSource` | Enum values |
| `@NullSource` | Null input |
| `@EmptySource` | Empty input |
| `@NullAndEmptySource` | Null + empty input |

### ValueSource

```java
@ParameterizedTest
@ValueSource(ints = {10, 20, 30})
void shouldAcceptPositiveNumbers(int number) {
    assertTrue(number > 0);
}
```

### CsvSource

```java
@ParameterizedTest
@CsvSource({
    "10, 20, 30",
    "5, 5, 10",
    "2, 3, 5"
})
void shouldAddNumbers(int a, int b, int expected) {

    assertEquals(expected, a + b);
}
```

---

# 4. JUnit 5 — Test Lifecycle

Default lifecycle:

```text
@BeforeAll
    |
    v
@BeforeEach
    |
    v
@Test
    |
    v
@AfterEach
    |
    v
@BeforeEach
    |
    v
@Test
    |
    v
@AfterEach
    |
    v
@AfterAll
```

### Important

- Default lifecycle `PER_METHOD` hota hai.
- `@BeforeEach` har test se pehle run hota hai.
- `@AfterEach` har test ke baad run hota hai.
- Default lifecycle mein `@BeforeAll` aur `@AfterAll` methods static hone chahiye.
- `@TestInstance(PER_CLASS)` use karke non-static `@BeforeAll` aur `@AfterAll` possible hain.

---

# 5. Mockito — Basic Annotations

| Annotation | Purpose |
|---|---|
| `@Mock` | Mock dependency create |
| `@InjectMocks` | Mock dependencies inject karne ki koshish |
| `@Spy` | Real object par partial mocking |
| `@Captor` | ArgumentCaptor create |
| `@ExtendWith(MockitoExtension.class)` | JUnit 5 integration |

### Example

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Test
    void shouldFindUser() {

        when(userRepository.findById(1L))
                .thenReturn(
                    Optional.of(new User(1L, "Shivam"))
                );

        User user = userService.getUser(1L);

        assertEquals("Shivam", user.getName());
    }
}
```

---

# 6. Mockito — Mock Creation

| Method | Purpose |
|---|---|
| `@Mock` | Annotation-based mock |
| `mock()` | Programmatic mock |
| `spy()` | Programmatic spy |
| `@InjectMocks` | Dependency injection attempt |
| `@Captor` | Argument captor annotation |
| `MockitoExtension` | JUnit Jupiter integration |

### Programmatic Mock

```java
UserRepository repository =
        mock(UserRepository.class);
```

### Programmatic Spy

```java
List<String> list = new ArrayList<>();

List<String> spyList = spy(list);
```

---

# 7. Mockito — Stubbing

Stubbing ka matlab mock dependency ke expected behavior ko define karna.

| Method | Purpose |
|---|---|
| `when().thenReturn()` | Return value define |
| `when().thenThrow()` | Exception define |
| `when().thenAnswer()` | Dynamic answer |
| `doReturn()` | Spy-safe return stubbing |
| `doThrow()` | Void/spy exception stubbing |
| `doAnswer()` | Custom answer |
| `doNothing()` | Void method no-op |
| `doCallRealMethod()` | Real method call |

### thenReturn()

```java
when(userRepository.findById(1L))
        .thenReturn(Optional.of(user));
```

### thenThrow()

```java
when(userRepository.findById(1L))
        .thenThrow(new RuntimeException("DB Error"));
```

### thenAnswer()

```java
when(userRepository.save(any(User.class)))
        .thenAnswer(invocation ->
                invocation.getArgument(0)
        );
```

### Consecutive Stubbing

```java
when(paymentClient.process())
        .thenThrow(new RuntimeException("Timeout"))
        .thenReturn("SUCCESS");
```

First call exception, second call SUCCESS, subsequent calls bhi SUCCESS.

### Void Method

```java
doThrow(new RuntimeException("Email failed"))
        .when(emailService)
        .sendEmail(anyString());
```

---

# 8. Mockito — Verification

Verification se check karte hain ki mock dependency par expected interaction hua ya nahi.

| Method | Purpose |
|---|---|
| `verify()` | Default exactly once |
| `times(n)` | Exactly n times |
| `never()` | Zero interactions |
| `atLeastOnce()` | Minimum one time |
| `atLeast(n)` | Minimum n times |
| `atMost(n)` | Maximum n times |
| `verifyNoInteractions()` | Koi interaction nahi |
| `verifyNoMoreInteractions()` | Unverified interactions nahi |
| `InOrder` | Interaction order verify |
| `timeout()` | Limited wait ke andar verification |
| `after()` | Given duration ke baad verification |

### Examples

```java
verify(userRepository).save(user);

verify(userRepository, times(2))
        .findById(1L);

verify(emailService, never())
        .sendEmail(anyString());

verifyNoInteractions(paymentService);
```

### InOrder

```java
InOrder inOrder = inOrder(
    inventoryService,
    paymentService,
    orderRepository
);

inOrder.verify(inventoryService).checkStock();
inOrder.verify(paymentService).process();
inOrder.verify(orderRepository).save(any());
```

---

# 9. Mockito — Argument Matchers

| Matcher | Purpose |
|---|---|
| `any()` | Any argument, including null |
| `anyString()` | Any non-null String |
| `anyInt()` | Any int |
| `anyLong()` | Any long |
| `anyDouble()` | Any double |
| `any(Class)` | Any non-null instance of type |
| `eq()` | Equality matching |
| `same()` | Object identity matching |
| `isNull()` | Null argument |
| `notNull()` | Non-null argument |
| `contains()` | String contains |
| `startsWith()` | String starts with |
| `endsWith()` | String ends with |
| `matches()` | Regex matching |
| `argThat()` | Custom condition |
| `refEq()` | Reflection-based field comparison |

### Example

```java
when(userRepository.findById(anyLong()))
        .thenReturn(Optional.of(user));
```

### Multiple Arguments

```java
when(userRepository.findByNameAndAge(
        eq("Shivam"),
        anyInt()
)).thenReturn(user);
```

**Important Rule:** Agar ek argument matcher use kiya hai, to us method invocation ke sabhi arguments matchers hone chahiye.

Wrong:

```java
when(repository.find("Shivam", anyInt()))
        .thenReturn(user);
```

Correct:

```java
when(repository.find(eq("Shivam"), anyInt()))
        .thenReturn(user);
```

---

# 10. Mockito — ArgumentCaptor

Method ko diye gaye actual arguments capture aur inspect karne ke liye.

### Annotation

```java
@Captor
private ArgumentCaptor<User> userCaptor;
```

### Example

```java
verify(userRepository).save(userCaptor.capture());

User capturedUser = userCaptor.getValue();

assertEquals("Shivam", capturedUser.getName());
```

### Multiple Calls

```java
verify(userRepository, times(2))
        .save(userCaptor.capture());

List<User> users = userCaptor.getAllValues();
```

**Remember:**
- `getValue()` last captured value deta hai.
- `getAllValues()` sab captured values deta hai.
- Captor ka primary use verification hai.
- Stubbing ke liye generally matchers use karo.

---

# 11. Mockito — Mock vs Spy

| Feature | Mock | Spy |
|---|---|---|
| Default behavior | Default mock responses | Real method behavior |
| Real method execution | Normally no | Yes |
| Partial mocking | Stubbed behavior | Supported |
| Use case | External dependencies | Legacy/partial behavior |

### Mock

```java
List<String> mockList = mock(List.class);

when(mockList.size()).thenReturn(10);

assertEquals(10, mockList.size());
```

### Spy

```java
List<String> spyList = spy(new ArrayList<>());

spyList.add("Java");

assertEquals(1, spyList.size());
```

### Spy Stubbing

Risky:

```java
when(spyList.get(0)).thenReturn("Mocked");
```

Ye stubbing ke dauran real method call kar sakta hai.

Safer:

```java
doReturn("Mocked")
        .when(spyList)
        .get(0);
```

---

# 12. Mockito — Advanced Features

| Feature | API | Purpose |
|---|---|---|
| Static mocking | `mockStatic()` | Static methods mock |
| Constructor mocking | `mockConstruction()` | Object construction intercept |
| Dynamic response | `thenAnswer()` | Runtime response |
| Void custom behavior | `doAnswer()` | Void method behavior |
| BDD stubbing | `given()` | BDD-style setup |
| BDD verification | `then().should()` | BDD-style verification |
| Strict stubbing | `MockitoExtension` | Unnecessary stubbing detection |
| Lenient stubbing | `lenient()` | Specific stubbing strictness relaxation |

### Static Mocking

```java
try (MockedStatic<Utility> mocked =
             mockStatic(Utility.class)) {

    mocked.when(Utility::getValue)
            .thenReturn("MOCKED");

    assertEquals("MOCKED", Utility.getValue());
}
```

### BDD Mockito

```java
given(userRepository.findById(1L))
        .willReturn(Optional.of(user));

then(userRepository)
        .should()
        .findById(1L);
```

**Important:** Static aur constructor mocking ko legacy code ke liye limited rakho. New code mein dependency injection prefer karo.

---

# 13. Mockito + JUnit 5 Integration

Recommended:

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository repository;

    @InjectMocks
    private UserService service;

}
```

Alternative:

```java
@BeforeEach
void setUp() {
    MockitoAnnotations.openMocks(this);
}
```

Dono initialization approaches ko ek hi test class mein unnecessarily combine mat karo.

---

# 14. Spring Boot Testing Cheat Sheet

| Annotation | Purpose |
|---|---|
| `@SpringBootTest` | Full application context |
| `@WebMvcTest` | MVC layer testing |
| `@DataJpaTest` | JPA layer testing |
| `@MockitoBean` | Spring bean ko Mockito mock se override |
| `@MockitoSpyBean` | Spring bean ko spy se override |
| `@AutoConfigureMockMvc` | MockMvc auto-configuration |

### MVC Test

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private UserService userService;
}
```

### Full Context Test

```java
@SpringBootTest
class ApplicationIntegrationTest {
}
```

### Important Difference

| Test Type | What It Tests |
|---|---|
| Unit Test | Isolated Java class |
| MVC Slice Test | Controller/MVC layer |
| JPA Slice Test | Repository/JPA layer |
| Integration Test | Multiple real application components |

---

# 15. Maven Testing Commands

| Command | Purpose |
|---|---|
| `mvn test` | Tests execute |
| `mvn clean test` | Clean + tests |
| `mvn package` | Package project |
| `mvn verify` | Verification lifecycle |
| `mvn -Dtest=UserServiceTest test` | Specific test class |
| `mvn -Dtest=UserServiceTest#shouldFindUser test` | Specific test method |
| `mvn -DskipTests package` | Test execution skip, test compilation generally hoti hai |
| `mvn -Dmaven.test.skip=true package` | Test compilation aur execution dono skip |

---

# 16. AAA Pattern — Most Important

Har test ko teen sections mein organize karo:

```java
@Test
void shouldReturnUser() {

    // Arrange
    when(repository.findById(1L))
            .thenReturn(Optional.of(user));

    // Act
    User result = service.getUser(1L);

    // Assert
    assertEquals("Shivam", result.getName());
}
```

| Phase | Meaning |
|---|---|
| Arrange | Test data aur mock behavior setup |
| Act | Actual method execute |
| Assert | Result verify |

---

# 17. Common Mistakes

| Mistake | Correct Approach |
|---|---|
| Har class ko mock karna | Sirf required dependencies mock karo |
| Private methods mock karna | Public behavior test karo |
| Excessive verification | Important interactions verify karo |
| Real external API call | Mock ya HTTP stub server use karo |
| Spy ke saath unsafe stubbing | `doReturn()` prefer karo |
| Matcher aur raw value mix karna | `eq()` use karo |
| Unnecessary stubbing | Unused stubs remove karo |
| Test order assume karna | Independent tests likho |
| `Thread.sleep()` use karna | Deterministic synchronization use karo |
| Sirf coverage chase karna | Meaningful behavior test karo |

---

# 18. Interview Quick Revision

| Question | Short Answer |
|---|---|
| JUnit kya hai? | Java testing framework |
| Mockito kya hai? | Mocking framework |
| Mock kya hai? | Dependency ka simulated object |
| Spy kya hai? | Real object par partial mocking |
| `@InjectMocks` kya karta hai? | Mock dependencies inject karne ki koshish |
| `@Captor` kya karta hai? | Actual method arguments capture |
| Stubbing kya hai? | Mock behavior configure karna |
| Verification kya hai? | Mock interactions check karna |
| `thenReturn()` vs `thenThrow()`? | Value return vs exception |
| `doReturn()` kab use hota hai? | Especially spy-safe stubbing |
| `any()` vs `eq()`? | General matching vs equality matching |
| `verify()` default behavior? | Exactly one invocation |
| `@BeforeEach`? | Har test se pehle |
| `@BeforeAll`? | Sabhi tests se pehle |
| `assertThrows()`? | Expected exception type ya subtype |
| `assertThrowsExactly()`? | Exact exception type |
| `@WebMvcTest`? | MVC slice testing |
| `@SpringBootTest`? | Application context testing |

---

# 19. Golden Rules

1. JUnit test execute aur assertions validate karta hai.
2. Mockito dependencies ka behavior simulate karta hai.
3. Unit tests fast aur isolated hone chahiye.
4. Har test independent hona chahiye.
5. Constructor injection prefer karo.
6. Mock external boundaries, business logic nahi.
7. Stubbing aur verification ka difference samjho.
8. Exception aur negative scenarios test karo.
9. Integration tests ko unit tests se separate rakho.
10. Meaningful assertions code coverage se zyada important hain.

---

# 20. Quick Revision Flow

```text
JUnit 5
  |
  |-- @Test
  |-- @BeforeEach
  |-- @AfterEach
  |-- Assertions
  |-- Parameterized Tests
  |
  v
Mockito
  |
  |-- @Mock
  |-- @InjectMocks
  |-- @Spy
  |-- Stubbing
  |-- Verification
  |-- ArgumentMatchers
  |-- ArgumentCaptor
  |
  v
Advanced Mockito
  |
  |-- Static Mocking
  |-- Constructor Mocking
  |-- thenAnswer()
  |-- InOrder
  |
  v
Spring Boot Testing
  |
  |-- @WebMvcTest
  |-- @DataJpaTest
  |-- @SpringBootTest
  |-- @MockitoBean
  |
  v
Practical Projects
```

**End Goal:** Java application mein unit testing, dependency mocking, exception handling aur integration testing confidently implement karna.
