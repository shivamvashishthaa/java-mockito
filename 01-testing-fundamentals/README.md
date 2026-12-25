# Topic 01 — Testing Fundamentals

**Repository:** Java Mockito Complete Guide  
**Topic:** 01 — Testing Fundamentals  
**Level:** Beginner  
**Status:** In Progress  
**Prerequisites:** Basic Java Programming

---

## 1. What is Software Testing?

Software Testing ek process hai jisme hum verify karte hain ki application expected behaviour ke according kaam kar rahi hai ya nahi.

Iska main objective application mein bugs identify karna aur software quality ensure karna hai.

### Example

Java method:

```java
public int add(int a, int b) {
    return a + b;
}
```

Expected behaviour:

- Input: 10, 20
- Expected Output: 30
- Actual Output: 30

Agar actual output expected output ke equal hai, test pass hoga.

---

## 2. Why Do We Need Software Testing?

Software testing ke important benefits:

1. Bugs ko early identify karna.
2. Application reliability improve karna.
3. Existing functionality ko protect karna.
4. Code changes confidently perform karna.
5. Production issues reduce karna.
6. Application quality maintain karna.
7. Manual repetitive testing reduce karna.

### Without Testing

- Bugs production tak pahunch sakte hain.
- Existing functionality break ho sakti hai.
- Changes karne mein risk badhta hai.
- Manual testing par dependency badhti hai.

### With Automated Testing

- Bugs early detect hote hain.
- Repeated tests automatically execute hote hain.
- Regression issues reduce hote hain.
- Code quality improve hoti hai.

---

## 3. Types of Software Testing

### 3.1 Unit Testing

Unit Testing mein application ke smallest testable components, jaise individual methods ya classes, ko independently test kiya jata hai.

**Example:**

```java
public class Calculator {

    public int add(int a, int b) {
        return a + b;
    }
}
```

Test:

```java
@Test
void shouldAddTwoNumbers() {

    Calculator calculator = new Calculator();

    int result = calculator.add(10, 20);

    assertEquals(30, result);
}
```

**Key Points:**

- Individual method ya class test hoti hai.
- Dependencies ko isolate kiya ja sakta hai.
- Execution fast hota hai.
- JUnit testing ke liye use hota hai.
- Mockito dependencies mock karne ke liye use hota hai.

### 3.2 Integration Testing

Integration Testing mein multiple components ke beech interaction verify kiya jata hai.

**Example:**

```text
OrderService
     |
OrderRepository
     |
PostgreSQL Database
```

Yahan verify karenge ki OrderService aur OrderRepository properly interact kar rahe hain ya nahi.

**Key Points:**

- Multiple components test hote hain.
- Actual database use ho sakta hai.
- Testcontainers use kiya ja sakta hai.
- Unit testing se execution generally slower hota hai.

### 3.3 Functional Testing

Functional Testing verify karti hai ki application business requirements ke according kaam kar rahi hai ya nahi.

**Example:**

- User login kar pa raha hai.
- Product successfully add ho raha hai.
- Order successfully create ho raha hai.
- Payment properly process ho raha hai.

### 3.4 Regression Testing

Regression Testing verify karti hai ki new code changes ke baad existing functionality break to nahi hui.

**Example:**

Order module mein new discount functionality add ki.

Ab verify karna hai:

- Existing order creation working hai.
- Existing payment functionality working hai.
- Existing calculation functionality working hai.

### 3.5 End-to-End Testing

End-to-End Testing complete application workflow verify karti hai.

**Example:**

```text
Login
  |
Product Selection
  |
Add to Cart
  |
Checkout
  |
Payment
  |
Order Confirmation
```

Isme complete user journey verify hoti hai.

---

## 4. Manual Testing vs Automation Testing

| Manual Testing | Automation Testing |
|---|---|
| Human executes test cases | Scripts execute test cases |
| Repetitive execution takes time | Repeated execution is faster |
| Human error possible | Consistent execution |
| Coding is not always required | Programming is generally required |
| Useful for exploratory testing | Useful for repeatable scenarios |

**Important:** Automation Testing manual testing ko completely replace nahi karti. Dono ki apni importance hai.

---

## 5. Unit Testing vs Integration Testing

| Unit Testing | Integration Testing |
|---|---|
| Individual component test | Multiple components test |
| Dependencies isolated | Real dependencies may be used |
| Generally fast | Generally slower |
| Mockito commonly used | Testcontainers / Spring Testing |
| Focus on individual behaviour | Focus on component interaction |

### Practical Example — Order Management

Application architecture:

```text
OrderController
      |
OrderService
      |
OrderRepository
      |
PostgreSQL
```

**Unit Testing:**

- OrderService ko independently test karenge.
- OrderRepository ko mock karenge.
- Actual PostgreSQL database ki requirement nahi hogi.

**Integration Testing:**

- OrderService aur OrderRepository ka integration verify karenge.
- Actual database ya Testcontainers use kar sakte hain.

---

## 6. What is a Test Case?

Test Case ek set of conditions hoti hain jinke through application ka expected behaviour verify kiya jata hai.

### Example

Calculator addition:

| Scenario | Input | Expected Result |
|---|---|---|
| Valid addition | 10, 20 | 30 |
| Zero addition | 0, 10 | 10 |
| Negative input | -5, 10 | 5 |
| Both negative | -5, -10 | -15 |

Har scenario ke liye separate test case likha ja sakta hai.

---

## 7. AAA Testing Pattern

AAA ka full form hai:

1. Arrange
2. Act
3. Assert

Ye testing code ko readable aur structured banata hai.

### Example

```java
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;

class CalculatorTest {

    @Test
    void shouldAddTwoNumbers() {

        // Arrange: Prepare test object and input data
        Calculator calculator = new Calculator();

        // Act: Execute the method under test
        int result = calculator.add(10, 20);

        // Assert: Verify expected output
        assertEquals(30, result);
    }
}
```

### Explanation

**Arrange:**

Test execution ke liye required objects aur data prepare karna.

**Act:**

Jis method ko test karna hai usko execute karna.

**Assert:**

Expected result aur actual result compare karna.

---

## 8. Important Testing Terminologies

| Terminology | Meaning |
|---|---|
| Test Case | Individual test scenario |
| Test Suite | Multiple test cases ka collection |
| Assertion | Expected result verify karna |
| Test Fixture | Test execution ke liye required setup |
| Mock | Test double jo dependency ko simulate karta hai |
| Stub | Predefined response provide karta hai |
| Code Coverage | Code ka kitna portion execute hua |
| Regression Testing | Existing functionality verify karna |
| Test Runner | Test cases execute karne wala mechanism |
| Test Lifecycle | Test setup, execution aur cleanup process |

---

## 9. Introduction to Testing Frameworks

Java ecosystem mein commonly ye frameworks use hote hain:

### JUnit 5

JUnit 5 Java applications mein unit tests likhne aur execute karne ke liye use hota hai.

Important features:

- `@Test`
- `@BeforeEach`
- `@AfterEach`
- `@BeforeAll`
- `@AfterAll`
- `@DisplayName`
- Assertions

### Mockito

Mockito Java applications mein mock objects create karne aur dependencies isolate karne ke liye use hota hai.

Important features:

- `@Mock`
- `@InjectMocks`
- `@Spy`
- `@Captor`
- `when()`
- `thenReturn()`
- `verify()`

### AssertJ

AssertJ fluent assertions provide karta hai jisse test assertions readable ban jati hain.

**Important distinction:**

- JUnit: Test execution aur assertions.
- Mockito: Dependency mocking aur interaction verification.
- AssertJ: Fluent assertions.

---

## 10. Interview Questions and Answers

### Q1. What is Software Testing?

Software Testing is the process of verifying whether an application behaves according to its expected requirements and identifying defects.

### Q2. What is Unit Testing?

Unit Testing is the process of testing individual methods or classes independently to verify their expected behaviour.

### Q3. What is Integration Testing?

Integration Testing verifies whether multiple application components interact correctly with each other.

### Q4. Difference between Unit Testing and Integration Testing?

Unit Testing focuses on individual components in isolation, whereas Integration Testing focuses on interactions between multiple components.

### Q5. What is Automation Testing?

Automation Testing involves executing test cases using automated scripts and testing frameworks instead of manually executing every test.

### Q6. Why do we need Mockito?

Mockito helps isolate the class under test by creating mock dependencies and controlling their behaviour during unit testing.

### Q7. What is Regression Testing?

Regression Testing verifies that new code changes have not broken existing application functionality.

### Q8. What is the AAA Pattern?

AAA stands for Arrange, Act, and Assert. It provides a structured approach to writing readable and maintainable test cases.

### Q9. Can we perform Unit Testing without Mockito?

Yes. Mockito is not mandatory for unit testing. We can test classes without external dependencies or manually provide suitable test doubles.

### Q10. Does 100% Code Coverage guarantee bug-free software?

No. Code Coverage only indicates how much code was executed during tests. It does not guarantee that all business scenarios and edge cases were properly verified.

---

## 11. Common Mistakes

1. Sirf happy-path test cases likhna.
2. Negative scenarios ignore karna.
3. Unit Testing aur Integration Testing ko same samajhna.
4. Har dependency ko unnecessarily mock karna.
5. Assertions ke bina test cases likhna.
6. Sirf code coverage percentage par focus karna.
7. Test cases ko independent na rakhna.

---

## 12. Hands-on Practice

### Exercise 1 — Calculator

Ek Calculator class create karo aur following methods test karo:

- Addition
- Subtraction
- Multiplication
- Division

### Exercise 2 — User Validation

Ek UserValidator class create karo:

- Valid username.
- Empty username.
- Null username.
- Invalid email.

### Exercise 3 — Order Calculation

Ek OrderCalculator class create karo:

- Product price calculation.
- Quantity calculation.
- Discount calculation.
- Zero quantity.
- Negative quantity.

**Objective:** JUnit 5 use karke test cases likhna aur AAA pattern follow karna.

---

## 13. Completion Checklist

- [ ] Software Testing fundamentals understood.
- [ ] Testing types understood.
- [ ] Unit Testing understood.
- [ ] Integration Testing understood.
- [ ] Manual vs Automation Testing understood.
- [ ] Regression Testing understood.
- [ ] Test Case and Test Suite understood.
- [ ] AAA Pattern understood.
- [ ] JUnit and Mockito introduction understood.
- [ ] Interview questions revised.
- [ ] Hands-on exercises completed.

---

## 14. Key Takeaways

1. Unit Testing individual components verify karti hai.
2. Integration Testing multiple components ka interaction verify karti hai.
3. JUnit 5 Java test execution ke liye use hota hai.
4. Mockito dependencies ko isolate karne mein help karta hai.
5. AAA pattern readable test cases likhne mein help karta hai.
6. Code Coverage aur test quality same cheez nahi hain.

---

## 15. Next Topic

**Topic 02 — JUnit 5 Fundamentals**

Upcoming coverage:

- JUnit 5 introduction.
- JUnit 5 architecture.
- Maven dependencies.
- JUnit annotations.
- Assertions.
- Lifecycle methods.
- Exception testing.
- Parameterized tests.
- Practical Java examples.

**Previous:** None

**Next:** [Topic 02 — JUnit 5 Fundamentals](../02-junit5-fundamentals/README.md)
