# Topic 07 — Mockito Verification

**Track:** Java Mockito Complete Guide  
**Topic:** 07 — Verification  
**Level:** Beginner to Intermediate  
**Java Version:** 21  
**Mockito Version:** 5.25.0  
**Testing Framework:** JUnit 5

---

## 1. Objective

Is topic ke baad hum:

- Mockito verification ka concept samajh payenge.
- `verify()` use kar payenge.
- Method invocation count verify kar payenge.
- `times()`, `never()`, `atLeast()` aur `atMost()` use kar payenge.
- `verifyNoInteractions()` aur `verifyNoMoreInteractions()` samajh payenge.
- Method arguments verify kar payenge.
- `InOrder` se invocation sequence verify kar payenge.
- `timeout()` aur `after()` ka use samajh payenge.
- Real-world service interactions test kar payenge.

## 2. What is Verification?

Verification ka meaning hai check karna ki test execution ke dauraan mock dependency ke methods expected tarike se invoke hue ya nahi.

Example:

```java
verify(userRepository).save(user);
```

Iska meaning:

`userRepository.save(user)` method test execution ke dauraan call hua hona chahiye.

Agar method call nahi hua, toh test fail ho jayega.

### Stubbing vs Verification

| Stubbing | Verification |
|---|---|
| Expected behavior define karta hai | Actual interaction check karta hai |
| `when()` | `verify()` |
| `thenReturn()` | `times()` |
| Mock response control karta hai | Mock invocation validate karta hai |

Example:

```java
// Stubbing
when(userRepository.findById(1L))
        .thenReturn(Optional.of(user));

// Verification
verify(userRepository).findById(1L);
```

**Mental Model:**

```text
Stubbing
   |
   v
Mock ko batana hai kya response dena hai
   |
   v
Execute Service Method
   |
   v
Verification
   |
   v
Check karna hai kya method call hua
```

## 3. verify() — Basic Verification

Mockito ka `verify()` method mock interactions verify karta hai.

### Syntax

```java
verify(mockObject).methodName();
```

Example:

```java
verify(userRepository).findById(1L);
```

Iska meaning:

- `userRepository` mock par method call hua hona chahiye.
- Method argument `1L` hona chahiye.
- Default expectation exactly one invocation hai.

### Complete Example

```java
@Test
void shouldFetchUserFromRepository() {

    User user = new User(1L, "Shivam");

    when(userRepository.findById(1L))
            .thenReturn(Optional.of(user));

    String result = userService.getUserName(1L);

    assertEquals("Shivam", result);

    verify(userRepository).findById(1L);
}
```

Agar service repository method invoke nahi karti, toh verification fail hoga.

## 4. times() — Invocation Count Verification

`times()` se verify karte hain ki method exactly kitni baar call hua.

### Syntax

```java
verify(mockObject, times(count))
        .methodName();
```

Example:

```java
verify(notificationService, times(3))
        .sendNotification();
```

Meaning: `sendNotification()` exactly three times call hona chahiye.

### Example

```java
@Test
void shouldSendThreeNotifications() {

    notificationService.sendNotification();
    notificationService.sendNotification();
    notificationService.sendNotification();

    verify(notificationService, times(3))
            .sendNotification();
}
```

### Important

```java
verify(notificationService).sendNotification();
```

Ye internally equivalent hai:

```java
verify(notificationService, times(1))
        .sendNotification();
```

## 5. never() — Method Should Not Be Called

`never()` verify karta hai ki method zero times call hua.

Example:

```java
verify(notificationService, never())
        .sendNotification();
```

Use case:

Agar payment fail hota hai, toh order confirmation notification send nahi honi chahiye.

```java
@Test
void shouldNotSendNotificationWhenPaymentFails() {

    Order order = new Order(101L, 1500.0);

    when(paymentService.processPayment(1500.0))
            .thenReturn(false);

    boolean result = orderService.placeOrder(order);

    assertFalse(result);

    verify(notificationService, never())
            .sendOrderConfirmation(101L);

    verify(orderRepository, never())
            .save(order);
}
```

**Important:** `never()` zero invocations check karta hai. Ye `times(0)` ke equivalent hai.

## 6. atLeast() — Minimum Invocation Count

`atLeast()` verify karta hai ki method minimum specified number of times call hua.

Example:

```java
verify(notificationService, atLeast(2))
        .sendNotification();
```

Meaning:

- 2 calls acceptable.
- 3 calls acceptable.
- 4 calls acceptable.
- 1 call acceptable nahi hai.

### Example

```java
@Test
void shouldSendAtLeastTwoNotifications() {

    notificationService.sendNotification();
    notificationService.sendNotification();
    notificationService.sendNotification();

    verify(notificationService, atLeast(2))
            .sendNotification();
}
```

## 7. atMost() — Maximum Invocation Count

`atMost()` verify karta hai ki method maximum specified number of times call hua.

Example:

```java
verify(notificationService, atMost(3))
        .sendNotification();
```

Meaning:

- 0 calls acceptable.
- 1 call acceptable.
- 2 calls acceptable.
- 3 calls acceptable.
- 4 calls acceptable nahi hai.

## 8. Invocation Count Comparison

| Verification | Expected behavior |
|---|---|
| `times(1)` | Exactly 1 call |
| `times(3)` | Exactly 3 calls |
| `never()` | Zero calls |
| `times(0)` | Zero calls |
| `atLeast(2)` | Minimum 2 calls |
| `atLeastOnce()` | Minimum 1 call |
| `atMost(3)` | Maximum 3 calls |

## 9. verifyNoInteractions()

Ye verify karta hai ki specified mock objects ke saath koi interaction nahi hua.

Example:

```java
verifyNoInteractions(notificationService);
```

Agar test execution ke dauraan `notificationService` ka koi method call hua hai, toh verification fail hoga.

### Multiple Mocks

```java
verifyNoInteractions(
        userRepository,
        notificationService
);
```

Meaning: Dono mocks ke saath koi interaction nahi hua hona chahiye.

### Use Case

Agar user validation fail ho jaati hai aur business rule ke according repository access nahi hona chahiye, toh:

```java
verifyNoInteractions(userRepository);
```

## 10. verifyNoMoreInteractions()

Ye verify karta hai ki already verified interactions ke alawa mock par koi additional interaction nahi hua.

Example:

```java
userRepository.findById(1L);
userRepository.findById(2L);

verify(userRepository).findById(1L);

verifyNoMoreInteractions(userRepository);
```

Is test mein second invocation unverified hai, isliye `verifyNoMoreInteractions()` fail hoga.

Correct:

```java
verify(userRepository).findById(1L);
verify(userRepository).findById(2L);

verifyNoMoreInteractions(userRepository);
```

### Difference

| Method | Meaning |
|---|---|
| `verifyNoInteractions()` | Mock par koi interaction nahi hua |
| `verifyNoMoreInteractions()` | Koi additional unverified interaction nahi hua |

**Architect recommendation:** `verifyNoMoreInteractions()` ko har test mein blindly use mat karo. Isse tests unnecessarily implementation details ke saath tightly coupled ho sakte hain.

## 11. Argument Verification

Mockito method invocation ke arguments bhi verify kar sakta hai.

Example:

```java
verify(userRepository).findById(10L);
```

Ye exact argument `10L` verify karta hai.

### Any Argument

```java
verify(userRepository).findById(anyLong());
```

### Exact Argument with eq()

```java
verify(userRepository).findById(eq(10L));
```

### String Argument

```java
verify(notificationService)
        .sendMessage(eq("Order confirmed"));
```

### Important Rule

Agar method ke multiple arguments hain aur ek argument matcher use karte ho, toh baaki arguments bhi matchers hone chahiye.

Incorrect:

```java
verify(userRepository)
        .findUser(anyLong(), "ACTIVE");
```

Correct:

```java
verify(userRepository)
        .findUser(anyLong(), eq("ACTIVE"));
```

Argument matchers ki detailed coverage Topic 08 mein hogi.

## 12. InOrder — Verify Invocation Sequence

Kabhi-kabhi sirf method call hona sufficient nahi hota. Hume correct sequence bhi verify karna hota hai.

Example:

Order processing ka expected sequence:

```text
1. Payment Process
2. Order Save
3. Notification Send
```

Mockito mein `InOrder` use karte hain.

### Example

```java
@Test
void shouldExecuteOrderOperationsInCorrectOrder() {

    Order order = new Order(101L, 1500.0);

    when(paymentService.processPayment(1500.0))
            .thenReturn(true);

    orderService.placeOrder(order);

    InOrder inOrder = inOrder(
            paymentService,
            orderRepository,
            notificationService
    );

    inOrder.verify(paymentService)
            .processPayment(1500.0);

    inOrder.verify(orderRepository)
            .save(order);

    inOrder.verify(notificationService)
            .sendOrderConfirmation(101L);
}
```

### InOrder Flow

```text
PaymentService.processPayment()
            |
            v
OrderRepository.save()
            |
            v
NotificationService.sendOrderConfirmation()
```

Agar order incorrect hua, toh verification fail hoga.

**Important:** `InOrder` verified interactions ke relative order ko check karta hai. Har possible mock interaction ko verify karna automatically mandatory nahi hota.

## 13. timeout() — Asynchronous Verification

`timeout()` asynchronous operations mein useful hai.

Ye specified time ke andar expected invocation hone ka wait karta hai.

Example:

```java
verify(notificationService, timeout(1000))
        .sendNotification();
```

Meaning:

Mockito maximum 1000 milliseconds tak invocation ka wait karega aur invocation detect hone par verification pass ho jayega.

### Asynchronous Example

```java
@Test
void shouldVerifyAsyncNotification() {

    ExecutorService executor =
            Executors.newSingleThreadExecutor();

    try {
        executor.submit(() ->
                notificationService.sendNotification()
        );

        verify(notificationService, timeout(1000))
                .sendNotification();

    } finally {
        executor.shutdownNow();
    }
}
```

Required imports:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

import static org.mockito.Mockito.timeout;
import static org.mockito.Mockito.verify;
```

**Important:**

- `timeout()` asynchronous verification ke liye hai.
- Ye fixed delay nahi hai; invocation milne par jaldi pass ho sakta hai.
- Thread completion ya business result verify karne ke liye proper synchronization bhi important hai.
- Simple synchronous unit tests mein iski zaroorat nahi hoti.

## 14. after() — Delayed Verification

`after()` specified duration wait karta hai aur uske baad verification evaluate karta hai.

Example:

```java
verify(notificationService, after(1000).never())
        .sendNotification();
```

Meaning: Given waiting period ke baad verify karta hai ki notification invocation nahi hui.

### timeout() vs after()

| Feature | timeout() | after() |
|---|---|---|
| Purpose | Invocation aane ka wait | Duration ke baad verification |
| Pass behavior | Invocation milte hi pass ho sakta hai | Configured wait ke baad evaluate hota hai |
| Typical use | Async event expected | Bounded waiting period mein event absent check karna |

**Note:** `after()` aur `timeout()` timing-sensitive tests introduce kar sakte hain. Inhe limited aur carefully use karo.

## 15. Real-World Example — Payment Failure

Scenario:

- Order customer ne place kiya.
- Payment processing fail hui.
- Order save nahi hona chahiye.
- Confirmation notification send nahi honi chahiye.

```java
@Test
void shouldNotSaveOrderWhenPaymentFails() {

    Order order = new Order(101L, 1500.0);

    when(paymentService.processPayment(1500.0))
            .thenReturn(false);

    boolean result = orderService.placeOrder(order);

    assertFalse(result);

    verify(paymentService, times(1))
            .processPayment(1500.0);

    verify(orderRepository, never())
            .save(order);

    verify(notificationService, never())
            .sendOrderConfirmation(101L);
}
```

Is test mein hum sirf response nahi check kar rahe. Hum business workflow ke expected interactions bhi verify kar rahe hain.

## 16. Common Mistakes

### Mistake 1 — Verifying Wrong Argument

Incorrect:

```java
verify(userRepository).findById(2L);
```

Jab actual call `findById(1L)` hua tha.

Solution: Expected business input ke according verification likho.

### Mistake 2 — Wrong Invocation Count

```java
verify(notificationService, times(2))
        .sendNotification();
```

Agar method ek hi baar call hua, toh test fail hoga.

### Mistake 3 — Verifying Before Method Execution

Incorrect:

```java
verify(userRepository).findById(1L);

userService.getUserName(1L);
```

Correct:

```java
userService.getUserName(1L);

verify(userRepository).findById(1L);
```

### Mistake 4 — Excessive Verification

Har internal helper method aur har implementation detail verify karne se tests brittle ho jaate hain.

Solution: Important business interactions verify karo.

### Mistake 5 — Confusing Verification with Assertion

```java
verify(userRepository).findById(1L);
```

Ye method invocation verify karta hai.

```java
assertEquals("Shivam", result);
```

Ye output verify karta hai.

Dono ka purpose alag hai.

## 17. Best Practices

1. Important external interactions verify karo.
2. Invocation count sirf tab check karo jab business requirement ho.
3. `never()` se unwanted side effects test karo.
4. `InOrder` sirf sequence-sensitive workflows mein use karo.
5. `verifyNoMoreInteractions()` unnecessarily mat use karo.
6. `timeout()` ko simple synchronous tests mein avoid karo.
7. Method output ke liye assertions bhi likho.
8. Verification ko implementation details ke saath over-couple mat karo.
9. Har test ko ek clear scenario par focused rakho.
10. Negative scenarios ko bhi test karo.

## 18. Interview Questions

### Q1. What is Mockito verification?

**Answer:**

Mockito verification checks whether expected methods were invoked on mock objects during test execution.

### Q2. What is the default behavior of verify()?

**Answer:**

`verify(mock)` expects the specified method invocation exactly once by default.

### Q3. Difference between times() and atLeast()?

**Answer:**

`times()` checks an exact invocation count. `atLeast()` checks a minimum invocation count.

### Q4. What is never()?

**Answer:**

It verifies that a particular method was never invoked.

### Q5. Difference between verifyNoInteractions() and verifyNoMoreInteractions()?

**Answer:**

`verifyNoInteractions()` checks that no interactions occurred. `verifyNoMoreInteractions()` checks that no additional unverified interactions remain.

### Q6. What is InOrder?

**Answer:**

`InOrder` verifies that interactions with one or more mocks happened in the expected sequence.

### Q7. What is timeout()?

**Answer:**

`timeout()` waits for an expected mock invocation for a specified maximum duration, making it useful for asynchronous tests.

### Q8. Can we verify method arguments?

**Answer:**

Yes. Mockito supports exact arguments, argument matchers and captors for verifying method arguments.

### Q9. Does verify() check method return values?

**Answer:**

No. `verify()` checks interactions. Return values should be checked using assertions.

## 19. Practical Exercises

### Exercise 1 — Basic Verification

- [ ] `verify()` use karo.
- [ ] Repository invocation verify karo.
- [ ] Correct argument verify karo.

### Exercise 2 — Invocation Counts

- [ ] `times(1)` test karo.
- [ ] `times(3)` test karo.
- [ ] `never()` test karo.
- [ ] `atLeast()` test karo.
- [ ] `atMost()` test karo.

### Exercise 3 — Negative Verification

- [ ] Payment failure scenario banao.
- [ ] Verify karo order save nahi hua.
- [ ] Verify karo notification send nahi hui.

### Exercise 4 — Interaction Verification

- [ ] `verifyNoInteractions()` test karo.
- [ ] `verifyNoMoreInteractions()` test karo.
- [ ] Dono ka difference demonstrate karo.

### Exercise 5 — InOrder

- [ ] Payment operation verify karo.
- [ ] Repository save verify karo.
- [ ] Notification operation verify karo.
- [ ] Incorrect sequence ka test bhi try karo.

### Exercise 6 — Asynchronous Verification

- [ ] ExecutorService use karo.
- [ ] `timeout()` test karo.
- [ ] `after()` behavior understand karo.
- [ ] Thread cleanup ensure karo.

## 20. Completion Checklist

| Task | Status |
|---|---|
| verify() | Not started |
| times() | Not started |
| never() | Not started |
| atLeast() | Not started |
| atMost() | Not started |
| verifyNoInteractions() | Not started |
| verifyNoMoreInteractions() | Not started |
| Argument verification | Not started |
| InOrder | Not started |
| timeout() | Not started |
| after() | Not started |
| Real-world payment scenario | Not started |
| Practical execution | Not started |

## 21. Key Takeaways

```text
Mockito Verification
        |
        |-- verify()
        |
        |-- Invocation Count
        |      |-- times()
        |      |-- never()
        |      |-- atLeast()
        |      |-- atMost()
        |
        |-- Interaction Checks
        |      |-- verifyNoInteractions()
        |      |-- verifyNoMoreInteractions()
        |
        |-- Sequence
        |      |-- InOrder
        |
        |-- Async Verification
               |-- timeout()
               |-- after()
```

**Remember:**

- Stubbing defines expected mock behavior.
- Verification checks actual mock interactions.
- Assertions check returned results.
- `InOrder` checks interaction sequence.
- Negative verification checks unwanted side effects.

---

## 22. References

- [Mockito Official Documentation](https://site.mockito.org/)
- [Mockito GitHub Repository](https://github.com/mockito/mockito)
- [Mockito API Documentation](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html)
- [JUnit 5 User Guide](https://docs.junit.org/5.14.5/user-guide/)

---

## Navigation

- **Previous:** [Topic 06 — Stubbing](../06-stubbing/README.md)
- **Next:** [Topic 08 — Argument Matchers](../08-argument-matchers/README.md)
