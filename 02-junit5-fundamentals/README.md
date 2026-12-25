# Topic 02 — JUnit 5 Fundamentals

**Repository:** Java Mockito Complete Guide  
**Topic:** 02 — JUnit 5 Fundamentals  
**Level:** Beginner to Intermediate  
**Status:** In Progress  
**Prerequisites:** Core Java, Testing Fundamentals  
**Java Version:** 21  
**Testing Framework:** JUnit 5

---

## Table of Contents

1. What is JUnit?
2. Why Do We Need JUnit?
3. JUnit 4 vs JUnit 5
4. JUnit 5 Architecture
5. JUnit 5 Modules
6. JUnit 5 Test Class
7. JUnit 5 Annotations
8. Test Lifecycle Methods
9. Assertions
10. Exception Testing
11. Grouped Assertions
12. Assumptions
13. Nested Tests
14. Parameterized Tests
15. Test Execution Order
16. Conditional Test Execution
17. Test Naming Conventions
18. Maven Test Execution
19. Real-World Example
20. Common Mistakes
21. Interview Questions
22. Hands-on Exercises
23. Completion Checklist
24. Next Topic

---

## 1. What is JUnit?

JUnit is an open-source testing framework for Java applications.

Iska use automated unit tests likhne, execute karne aur application behaviour verify karne ke liye hota hai.

JUnit 5 modern Java testing framework hai jo annotations, assertions, lifecycle management aur parameterized testing provide karta hai.

### Example

Application class:

```java
public class Calculator {

    public int add(int a, int b) {
        return a + b;
    }
}
```

JUnit test:

```java
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;

class CalculatorTest {

    @Test
    void shouldAddTwoNumbers() {

        Calculator calculator = new Calculator();

        int result = calculator.add(10, 20);

        assertEquals(30, result);
    }
}
```

**Expected Result:** Test Passed.

---

## 2. Why Do We Need JUnit?

JUnit ke important benefits:

1. Automated test execution.
2. Application bugs early identify karna.
3. Regression testing.
4. Expected aur actual results compare karna.
5. Reusable test cases.
6. Maven ke through test execution.
7. CI/CD pipeline integration.
8. Maintainable testing code.

### Without JUnit

Har baar application manually execute karke output verify karna padega.

### With JUnit

Test cases automatically execute honge aur result report milegi.

---

## 3. JUnit 4 vs JUnit 5

| Feature | JUnit 4 | JUnit 5 |
|---|---|---|
| Test Annotation | @Test | @Test |
| Before Test | @Before | @BeforeEach |
| After Test | @After | @AfterEach |
| Before All | @BeforeClass | @BeforeAll |
| After All | @AfterClass | @AfterAll |
| Ignore Test | @Ignore | @Disabled |
| Assertions | Assert | Assertions |
| Parameterized Testing | Additional runner | Built-in support |
| Nested Tests | Limited | @Nested |
| Extension Model | Runner/Rule | Extension API |

**Important:** JUnit 5 ka architecture JUnit 4 se different hai. JUnit 5 mein Jupiter programming model aur Platform execution model use hota hai.

---

## 4. JUnit 5 Architecture

JUnit 5 architecture ke three major components hain.

```text
             JUnit 5
                |
       -------------------
       |        |        |
    Platform Jupiter Vintage
```

### 4.1 JUnit Platform

JUnit Platform test execution foundation provide karta hai.

Responsibilities:

- Test discovery.
- Test execution.
- Test engine integration.
- IDE aur build tool integration.

### 4.2 JUnit Jupiter

JUnit Jupiter JUnit 5 programming model provide karta hai.

Isme available hain:

- @Test
- @BeforeEach
- @AfterEach
- @BeforeAll
- @AfterAll
- Assertions
- Parameterized Tests
- Nested Tests

### 4.3 JUnit Vintage

JUnit Vintage JUnit 3 aur JUnit 4 based tests ko JUnit Platform par execute karne ke liye compatibility engine provide karta hai.

**Important:** New Java projects mein generally JUnit Jupiter use karte hain.

---

## 5. JUnit 5 Modules

| Module | Responsibility |
|---|---|
| junit-jupiter-api | Test annotations and assertions |
| junit-jupiter-engine | Jupiter test execution |
| junit-platform-launcher | Test launching and execution integration |
| junit-platform-engine | Test engine infrastructure |
| junit-vintage-engine | JUnit 3/4 compatibility |

JUnit 5 ke modules Maven dependencies ke through configure kiye ja sakte hain.

Dependency setup ka complete practical implementation Topic 04 — Mockito Setup mein project configuration ke saath cover karenge.

---

## 6. JUnit 5 Test Class

JUnit test class mein test methods define kiye jaate hain.

### Example

```java
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {

    @Test
    void shouldAddNumbers() {

        Calculator calculator = new Calculator();

        int result = calculator.add(10, 20);

        assertEquals(30, result);
    }

    @Test
    void shouldSubtractNumbers() {

        Calculator calculator = new Calculator();

        int result = calculator.subtract(20, 10);

        assertEquals(10, result);
    }
}
```

### Important Points

- `@Test` test method identify karta hai.
- Test methods generally package-private ho sakte hain.
- JUnit Jupiter test classes ke liye public modifier mandatory nahi hai.
- Assertions expected output verify karti hain.
- Ek test method ideally ek specific behaviour verify kare.

---

## 7. JUnit 5 Annotations

Annotations JUnit ko batati hain ki test methods aur lifecycle methods ko kaise execute karna hai.

### 7.1 @Test

Method ko test method declare karta hai.

```java
@Test
void shouldReturnSuccess() {

    assertEquals(10, 5 + 5);
}
```

### 7.2 @BeforeEach

Har test method execute hone se pehle run hota hai.

```java
@BeforeEach
void setUp() {

    System.out.println("Before Each Test");
}
```

Use cases:

- Test object initialization.
- Test data preparation.
- Required test setup.

### 7.3 @AfterEach

Har test method execute hone ke baad run hota hai.

```java
@AfterEach
void tearDown() {

    System.out.println("After Each Test");
}
```

Use cases:

- Resource cleanup.
- Temporary data cleanup.
- Test-specific cleanup.

### 7.4 @BeforeAll

Current test class ke saare tests se pehle ek baar execute hota hai.

```java
@BeforeAll
static void beforeAll() {

    System.out.println("Before All Tests");
}
```

By default `@BeforeAll` method static hota hai.

`@TestInstance(TestInstance.Lifecycle.PER_CLASS)` use karne par non-static `@BeforeAll` bhi possible hai.

### 7.5 @AfterAll

Current test class ke saare tests execute hone ke baad ek baar execute hota hai.

```java
@AfterAll
static void afterAll() {

    System.out.println("After All Tests");
}
```

### 7.6 @DisplayName

Test class ya method ko readable name provide karta hai.

```java
@Test
@DisplayName("Should calculate total price correctly")
void calculateTotal() {

    assertEquals(200, 100 + 100);
}
```

### 7.7 @Disabled

Test method ya class ko temporarily disable karta hai.

```java
@Test
@Disabled("Feature implementation pending")
void shouldProcessPayment() {

    // Test implementation
}
```

### 7.8 @Nested

Related test cases ko logically group karta hai.

```java
@Nested
class AdditionTests {

    @Test
    void shouldAddPositiveNumbers() {

        assertEquals(30, 10 + 20);
    }
}
```

### Annotation Summary

| Annotation | Purpose |
|---|---|
| @Test | Test method |
| @BeforeEach | Before every test |
| @AfterEach | After every test |
| @BeforeAll | Before all tests |
| @AfterAll | After all tests |
| @DisplayName | Custom test name |
| @Disabled | Disable test |
| @Nested | Group related tests |
| @Tag | Categorize tests |
| @RepeatedTest | Repeat test execution |
| @ParameterizedTest | Execute with multiple inputs |

---

## 8. Test Lifecycle Methods

JUnit test lifecycle define karta hai ki test execution ke different stages par kaunsa method execute hoga.

### Example

```java
import org.junit.jupiter.api.*;

class LifecycleTest {

    @BeforeAll
    static void beforeAll() {
        System.out.println("1. Before All");
    }

    @BeforeEach
    void beforeEach() {
        System.out.println("2. Before Each");
    }

    @Test
    void testOne() {
        System.out.println("3. Test One");
    }

    @Test
    void testTwo() {
        System.out.println("4. Test Two");
    }

    @AfterEach
    void afterEach() {
        System.out.println("5. After Each");
    }

    @AfterAll
    static void afterAll() {
        System.out.println("6. After All");
    }
}
```

### Lifecycle Flow

```text
@BeforeAll
    |
@BeforeEach
    |
@Test
    |
@AfterEach
    |
@BeforeEach
    |
@Test
    |
@AfterEach
    |
@AfterAll
```

**Important:** JUnit test methods ka default execution order guaranteed nahi hota. Upar diya gaya flow lifecycle samjhane ke liye hai.

### PER_METHOD vs PER_CLASS

JUnit 5 default lifecycle `PER_METHOD` hai.

| Lifecycle | Behaviour |
|---|---|
| PER_METHOD | Har test method ke liye new test class instance |
| PER_CLASS | Entire test class ke liye single instance |

Example:

```java
@TestInstance(TestInstance.Lifecycle.PER_CLASS)
class UserServiceTest {

    @BeforeAll
    void initialize() {

        System.out.println("Non-static BeforeAll");
    }
}
```

---

## 9. JUnit 5 Assertions

Assertions test results verify karne ke liye use hoti hain.

### 9.1 assertEquals()

Expected aur actual values compare karta hai.

```java
@Test
void testEquals() {

    int expected = 30;
    int actual = 10 + 20;

    assertEquals(expected, actual);
}
```

### 9.2 assertNotEquals()

Verify karta hai ki values equal nahi hain.

```java
@Test
void testNotEquals() {

    assertNotEquals(100, 10 + 20);
}
```

### 9.3 assertTrue()

Condition true honi chahiye.

```java
@Test
void testTrue() {

    assertTrue(10 > 5);
}
```

### 9.4 assertFalse()

Condition false honi chahiye.

```java
@Test
void testFalse() {

    assertFalse(10 < 5);
}
```

### 9.5 assertNull()

Verify karta hai ki object null hai.

```java
@Test
void testNull() {

    String name = null;

    assertNull(name);
}
```

### 9.6 assertNotNull()

Verify karta hai ki object null nahi hai.

```java
@Test
void testNotNull() {

    String name = "Shivam";

    assertNotNull(name);
}
```

### 9.7 assertSame()

Verify karta hai ki dono references same object ko point karte hain.

```java
@Test
void testSame() {

    Object obj1 = new Object();
    Object obj2 = obj1;

    assertSame(obj1, obj2);
}
```

### 9.8 assertNotSame()

Verify karta hai ki references different objects ko point karte hain.

```java
@Test
void testNotSame() {

    Object obj1 = new Object();
    Object obj2 = new Object();

    assertNotSame(obj1, obj2);
}
```

### 9.9 assertArrayEquals()

Arrays ke elements compare karta hai.

```java
@Test
void testArrayEquals() {

    int[] expected = {10, 20, 30};
    int[] actual = {10, 20, 30};

    assertArrayEquals(expected, actual);
}
```

### 9.10 assertIterableEquals()

Iterable elements aur unke order ko compare karta hai.

```java
@Test
void testIterableEquals() {

    List<Integer> expected = List.of(10, 20, 30);
    List<Integer> actual = List.of(10, 20, 30);

    assertIterableEquals(expected, actual);
}
```

### Assertion Summary

| Assertion | Purpose |
|---|---|
| assertEquals() | Values equal |
| assertNotEquals() | Values not equal |
| assertTrue() | Condition true |
| assertFalse() | Condition false |
| assertNull() | Object null |
| assertNotNull() | Object not null |
| assertSame() | Same reference |
| assertNotSame() | Different references |
| assertArrayEquals() | Array comparison |
| assertIterableEquals() | Iterable comparison |

---

## 10. Exception Testing

JUnit 5 mein `assertThrows()` ka use expected exception verify karne ke liye hota hai.

### Example

Application class:

```java
public class UserService {

    public String getUsername(Long id) {

        if (id == null) {
            throw new IllegalArgumentException("User ID cannot be null");
        }

        return "Shivam";
    }
}
```

Test class:

```java
@Test
void shouldThrowExceptionWhenIdIsNull() {

    UserService userService = new UserService();

    IllegalArgumentException exception =
            assertThrows(
                IllegalArgumentException.class,
                () -> userService.getUsername(null)
            );

    assertEquals("User ID cannot be null", exception.getMessage());
}
```

### assertThrows() vs assertThrowsExactly()

- `assertThrows()` expected exception class ya uski subclass accept karta hai.
- `assertThrowsExactly()` exactly specified exception class expect karta hai.

Example:

```java
assertThrowsExactly(
    IllegalArgumentException.class,
    () -> userService.getUsername(null)
);
```

---

## 11. Grouped Assertions

`assertAll()` multiple assertions ko ek group mein execute karta hai.

Agar ek assertion fail ho jaaye, toh remaining assertions bhi execute hoti hain.

### Example

```java
@Test
void shouldValidateUser() {

    String name = "Shivam";
    int age = 25;
    String email = "shivam@example.com";

    assertAll(

        () -> assertEquals("Shivam", name),

        () -> assertEquals(25, age),

        () -> assertNotNull(email),

        () -> assertTrue(email.contains("@"))
    );
}
```

**Use Case:** Jab ek object ke multiple fields verify karne hon.

---

## 12. Assumptions

Assumptions ka use conditionally test execution control karne ke liye hota hai.

Agar assumption fail hota hai, toh remaining test execution skip ho jati hai.

### assumeTrue()

```java
@Test
void shouldRunOnlyOnLinux() {

    assumeTrue(
        System.getProperty("os.name").toLowerCase().contains("linux")
    );

    System.out.println("Running Linux-specific test");
}
```

### assumeFalse()

```java
@Test
void shouldNotRunOnWindows() {

    assumeFalse(
        System.getProperty("os.name").toLowerCase().contains("windows")
    );
}
```

### assert vs assume

| Assertions | Assumptions |
|---|---|
| Expected result verify | Execution condition verify |
| Failure means test failed | Failed assumption means test aborted |
| Business behaviour testing | Environment-dependent testing |

---

## 13. Nested Tests

`@Nested` related test scenarios ko organize karne ke liye use hota hai.

### Example

```java
class CalculatorTest {

    @Nested
    class AdditionTests {

        @Test
        void shouldAddPositiveNumbers() {

            assertEquals(30, 10 + 20);
        }

        @Test
        void shouldAddNegativeNumbers() {

            assertEquals(-30, -10 + -20);
        }
    }

    @Nested
    class SubtractionTests {

        @Test
        void shouldSubtractNumbers() {

            assertEquals(10, 20 - 10);
        }
    }
}
```

**Benefit:** Related tests logically organized aur maintainable rehte hain.

---

## 14. Parameterized Tests

Parameterized tests ka use same test logic ko multiple input values ke saath execute karne ke liye hota hai.

Iske liye `junit-jupiter-params` module required hota hai.

### 14.1 @ValueSource

Simple values ke liye.

```java
@ParameterizedTest
@ValueSource(ints = {2, 4, 6, 8, 10})
void shouldIdentifyEvenNumbers(int number) {

    assertEquals(0, number % 2);
}
```

### 14.2 @CsvSource

Multiple arguments ke liye.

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

### 14.3 @NullSource

Null value test karne ke liye.

```java
@ParameterizedTest
@NullSource
void shouldHandleNull(String value) {

    assertNull(value);
}
```

### 14.4 @EmptySource

Empty values test karne ke liye.

```java
@ParameterizedTest
@EmptySource
void shouldHandleEmptyString(String value) {

    assertEquals("", value);
}
```

### 14.5 @MethodSource

Complex test data provide karne ke liye.

```java
static Stream<Arguments> additionData() {

    return Stream.of(
        Arguments.of(10, 20, 30),
        Arguments.of(5, 5, 10),
        Arguments.of(2, 3, 5)
    );
}

@ParameterizedTest
@MethodSource("additionData")
void shouldAddNumbers(int a, int b, int expected) {

    assertEquals(expected, a + b);
}
```

---

## 15. Test Execution Order

JUnit 5 default mein test methods ka execution order deterministic ya guaranteed nahi hota.

Agar specific order required ho toh `@TestMethodOrder` use kar sakte hain.

### OrderAnnotation

```java
@TestMethodOrder(MethodOrderer.OrderAnnotation.class)
class UserTest {

    @Test
    @Order(1)
    void createUser() {

        System.out.println("Create User");
    }

    @Test
    @Order(2)
    void updateUser() {

        System.out.println("Update User");
    }

    @Test
    @Order(3)
    void deleteUser() {

        System.out.println("Delete User");
    }
}
```

Available ordering strategies:

- MethodOrderer.OrderAnnotation
- MethodOrderer.MethodName
- MethodOrderer.DisplayName
- MethodOrderer.Random

**Best Practice:** Test methods ko independent rakho. Ek test ka result doosre test ke execution par depend nahi hona chahiye.

---

## 16. Conditional Test Execution

JUnit 5 conditions ke basis par tests execute ya skip kar sakta hai.

Important annotations:

| Annotation | Purpose |
|---|---|
| @EnabledOnOs | Specific operating system |
| @DisabledOnOs | Specific OS par disable |
| @EnabledOnJre | Specific Java version |
| @DisabledOnJre | Specific Java version par disable |
| @EnabledIfSystemProperty | System property condition |
| @DisabledIfSystemProperty | System property ke basis par disable |
| @EnabledIfEnvironmentVariable | Environment variable condition |
| @DisabledIfEnvironmentVariable | Environment variable ke basis par disable |

### Example

```java
@Test
@EnabledOnOs(OS.LINUX)
void shouldRunOnLinux() {

    assertTrue(true);
}
```

Required imports:

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.condition.EnabledOnOs;
import org.junit.jupiter.api.condition.OS;
```

---

## 17. Test Naming Conventions

Test method names meaningful hone chahiye.

Recommended naming styles:

```java
shouldAddTwoNumbers()

shouldReturnUserWhenIdExists()

shouldThrowExceptionWhenUserNotFound()

shouldRejectPaymentWhenBalanceIsInsufficient()
```

Another common convention:

```java
methodName_condition_expectedResult
```

Example:

```java
getUserById_whenUserExists_returnsUser()
```

**Best Practice:** Test method ka naam padhkar uska expected behaviour samajh aana chahiye.

---

## 18. Maven Test Execution

JUnit tests Maven Surefire Plugin ke through execute kiye ja sakte hain.

### Execute All Tests

```bash
mvn test
```

### Clean and Execute Tests

```bash
mvn clean test
```

### Skip Tests

```bash
mvn package -DskipTests
```

Ye tests execute nahi karta, lekin test sources compile ho sakte hain.

### Skip Test Compilation and Execution

```bash
mvn package -Dmaven.test.skip=true
```

### Execute Specific Test Class

```bash
mvn -Dtest=CalculatorTest test
```

### Important Maven Commands

| Command | Purpose |
|---|---|
| mvn test | Execute tests |
| mvn clean test | Clean and execute tests |
| mvn package | Package application |
| mvn -DskipTests package | Skip execution |
| mvn -Dtest=CalculatorTest test | Execute selected class |

---

## 19. Real-World Example — User Service Testing

### Application Class

```java
public class UserService {

    public String getUserStatus(int age) {

        if (age < 18) {
            return "MINOR";
        }

        return "ADULT";
    }
}
```

### Test Class

```java
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class UserServiceTest {

    private final UserService userService = new UserService();

    @Test
    void shouldReturnAdultForAgeAbove18() {

        String result = userService.getUserStatus(25);

        assertEquals("ADULT", result);
    }

    @Test
    void shouldReturnMinorForAgeBelow18() {

        String result = userService.getUserStatus(15);

        assertEquals("MINOR", result);
    }

    @Test
    void shouldReturnAdultForAge18() {

        String result = userService.getUserStatus(18);

        assertEquals("ADULT", result);
    }
}
```

### Test Scenarios

| Age | Expected Result |
|---|---|
| 25 | ADULT |
| 15 | MINOR |
| 18 | ADULT |

---

## 20. Common Mistakes

1. Assertions use nahi karna.
2. Test methods ko ek doosre par dependent banana.
3. `@BeforeAll` aur `@BeforeEach` confuse karna.
4. JUnit 4 aur JUnit 5 imports mix karna.
5. Har test mein unnecessary setup repeat karna.
6. Meaningless test names use karna.
7. Sirf positive test cases cover karna.
8. Tests ko unnecessarily execution order par dependent banana.
9. Exception testing ignore karna.
10. Code coverage ko test quality samajhna.

---

## 21. Interview Questions and Answers

### Q1. What is JUnit 5?

JUnit 5 is a Java testing framework that provides APIs and execution infrastructure for writing and running automated tests.

### Q2. What are the three components of JUnit 5?

JUnit Platform, JUnit Jupiter, and JUnit Vintage.

### Q3. Difference between @BeforeEach and @BeforeAll?

`@BeforeEach` runs before every test method, whereas `@BeforeAll` runs once before all test methods in a test class.

### Q4. Why is @BeforeAll static?

By default, JUnit uses the PER_METHOD test instance lifecycle. Therefore, `@BeforeAll` runs without relying on a particular test class instance and is declared static.

### Q5. What is assertThrows()?

It verifies that the specified executable throws the expected exception type.

### Q6. Difference between assertEquals() and assertSame()?

`assertEquals()` checks equality of values, whereas `assertSame()` checks whether both references point to the same object.

### Q7. What is @ParameterizedTest?

It allows the same test method to execute multiple times with different input arguments.

### Q8. What is @Nested?

It allows grouping related test methods inside nested test classes.

### Q9. What is JUnit Vintage?

It provides support for running JUnit 3 and JUnit 4 tests on the JUnit Platform.

### Q10. What is the default JUnit test instance lifecycle?

PER_METHOD. Each test method gets a new test class instance by default.

### Q11. What is @Disabled?

It prevents a test method or test class from being executed.

### Q12. What is the difference between Assertions and Assumptions?

Assertions verify expected results. Assumptions determine whether a test should continue executing under particular conditions.

### Q13. Can JUnit execute tests in parallel?

Yes. JUnit 5 supports parallel test execution through its execution configuration.

### Q14. What is @DisplayName?

It provides a custom, readable name for a test class or test method.

### Q15. Can we use Mockito without JUnit?

Yes. Mockito can be used with other testing frameworks or independently for mock creation, although JUnit is commonly used for executing Java unit tests.

---

## 22. Hands-on Exercises

### Exercise 01 — Calculator Testing

Create Calculator class with:

- add()
- subtract()
- multiply()
- divide()

Write tests for:

- Positive values.
- Negative values.
- Zero values.
- Division by zero.

### Exercise 02 — User Validation

Create UserValidator class.

Validate:

- Username cannot be null.
- Username cannot be empty.
- Email should contain valid format.
- Age should be valid.

### Exercise 03 — Parameterized Testing

Create a test for checking even numbers using:

- @ValueSource
- @CsvSource
- @MethodSource

### Exercise 04 — Exception Testing

Create a BankAccount class.

Test:

- Withdrawal with sufficient balance.
- Withdrawal with insufficient balance.
- Negative withdrawal amount.
- Invalid account operations.

### Exercise 05 — Lifecycle Testing

Create a test class with:

- @BeforeAll
- @BeforeEach
- @Test
- @AfterEach
- @AfterAll

Observe execution behaviour.

---

## 23. Completion Checklist

- [ ] JUnit 5 fundamentals understood.
- [ ] JUnit 5 architecture understood.
- [ ] Platform, Jupiter and Vintage understood.
- [ ] JUnit annotations understood.
- [ ] Test lifecycle understood.
- [ ] Assertions understood.
- [ ] Exception testing understood.
- [ ] Grouped assertions understood.
- [ ] Assumptions understood.
- [ ] Nested tests understood.
- [ ] Parameterized tests understood.
- [ ] Test execution order understood.
- [ ] Conditional execution understood.
- [ ] Maven test commands understood.
- [ ] Interview questions revised.
- [ ] Hands-on exercises completed.

---

## 24. Key Takeaways

1. JUnit 5 Java applications ke automated tests likhne aur execute karne ke liye use hota hai.
2. JUnit Platform test execution infrastructure provide karta hai.
3. JUnit Jupiter testing annotations aur programming model provide karta hai.
4. Lifecycle annotations test setup aur cleanup manage karti hain.
5. Assertions expected behaviour verify karti hain.
6. Parameterized tests multiple inputs ke saath same test execute karte hain.
7. Tests independent aur maintainable hone chahiye.

---

## 25. Next Topic

**Topic 03 — Mockito Introduction**

Upcoming coverage:

- What is Mockito?
- Why Mockito is needed.
- What is Mocking?
- What is Test Double?
- Dummy vs Stub vs Mock vs Fake vs Spy.
- How Mockito works internally.
- Mockito architecture.
- Mockito vs JUnit.
- Real-world dependency isolation.
- First Mockito example.

**Previous:** [Topic 01 — Testing Fundamentals](../01-testing-fundamentals/README.md)

**Next:** [Topic 03 — Mockito Introduction](../03-mockito-introduction/README.md)
