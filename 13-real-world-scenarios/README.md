# Topic 13 — Real-World Mockito Scenarios

**Repository:** `java-mockito-complete-guide`  
**Folder:** `13-real-world-scenarios/`  
**File:** `README.md`  
**Java:** 21  
**Mockito:** 5.x  
**JUnit:** 5.x

---

## 1. Learning Objectives

Is topic ko complete karne ke baad tum:

- Real-world service classes ko Mockito se test kar paoge.
- Payment success aur failure scenarios test kar paoge.
- External API failures simulate kar paoge.
- Database exceptions handle karne wale code ko test kar paoge.
- Retry behavior verify kar paoge.
- Notification service interactions verify kar paoge.
- Batch processing ke success/failure scenarios test kar paoge.
- Exception handling aur edge cases cover kar paoge.
- Mock-based tests ko production-oriented test cases mein convert kar paoge.

---

## 2. Real-World Testing Approach

Enterprise application mein service ek dependency par depend nahi karti.

Example:

```text
OrderService
    |
    |---- OrderRepository
    |
    |---- PaymentService
    |
    |---- InventoryService
    |
    |---- NotificationService
```

Order create karne ke process mein:

1. Order validate hota hai.
2. Inventory availability check hoti hai.
3. Payment process hota hai.
4. Order database mein save hota hai.
5. Customer ko notification send hota hai.

Agar kisi step par failure aata hai, toh application ka expected behavior verify karna zaroori hai.

**Important:** Mockito external systems ko simulate karta hai. Ye actual payment gateway, database, Kafka ya external API integration prove nahi karta.

---

## 3. Recommended Project Structure

```text
src/
├── main/
│   └── java/
│       └── com/example/orders/
│           ├── model/
│           │   ├── Order.java
│           │   └── PaymentResponse.java
│           ├── repository/
│           │   └── OrderRepository.java
│           ├── client/
│           │   └── PaymentClient.java
│           ├── service/
│           │   ├── OrderService.java
│           │   ├── InventoryService.java
│           │   └── NotificationService.java
│           └── exception/
│               ├── PaymentFailedException.java
│               └── OrderNotFoundException.java
│
└── test/
    └── java/
        └── com/example/orders/
            └── service/
                ├── OrderServiceTest.java
                ├── PaymentServiceTest.java
                ├── ExternalApiTest.java
                ├── RetryServiceTest.java
                └── BatchServiceTest.java
```

---

## 4. Scenario 1 — Payment Success

### Business Requirement

Customer order place karta hai aur payment successful hota hai.

Expected behavior:

- Payment gateway ko call hona chahiye.
- Successful response receive hona chahiye.
- Order save hona chahiye.
- Customer ko notification send honi chahiye.

### PaymentResponse.java

```java
package com.example.orders.model;

public record PaymentResponse(
        boolean successful,
        String transactionId
) {
}
```

### PaymentClient.java

```java
package com.example.orders.client;

import com.example.orders.model.PaymentResponse;

public interface PaymentClient {

    PaymentResponse processPayment(
            Long orderId,
            double amount
    );
}
```

### Order.java

```java
package com.example.orders.model;

public record Order(
        Long id,
        double amount,
        String status
) {
}
```

### OrderRepository.java

```java
package com.example.orders.repository;

import com.example.orders.model.Order;

public interface OrderRepository {

    Order save(Order order);
}
```

### NotificationService.java

```java
package com.example.orders.service;

public interface NotificationService {

    void sendOrderConfirmation(Long orderId);
}
```

### OrderService.java

```java
package com.example.orders.service;

import com.example.orders.client.PaymentClient;
import com.example.orders.model.Order;
import com.example.orders.model.PaymentResponse;
import com.example.orders.repository.OrderRepository;

import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private final PaymentClient paymentClient;
    private final OrderRepository orderRepository;
    private final NotificationService notificationService;

    public OrderService(
            PaymentClient paymentClient,
            OrderRepository orderRepository,
            NotificationService notificationService
    ) {
        this.paymentClient = paymentClient;
        this.orderRepository = orderRepository;
        this.notificationService = notificationService;
    }

    public Order placeOrder(Long orderId, double amount) {

        PaymentResponse response =
                paymentClient.processPayment(orderId, amount);

        if (!response.successful()) {
            throw new IllegalStateException("Payment failed");
        }

        Order order = new Order(
                orderId,
                amount,
                "CONFIRMED"
        );

        Order savedOrder = orderRepository.save(order);

        notificationService.sendOrderConfirmation(orderId);

        return savedOrder;
    }
}
```

### OrderServiceTest.java

```java
package com.example.orders.service;

import com.example.orders.client.PaymentClient;
import com.example.orders.model.Order;
import com.example.orders.model.PaymentResponse;
import com.example.orders.repository.OrderRepository;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private PaymentClient paymentClient;

    @Mock
    private OrderRepository orderRepository;

    @Mock
    private NotificationService notificationService;

    @InjectMocks
    private OrderService orderService;

    @Test
    void shouldPlaceOrderWhenPaymentSuccessful() {

        when(paymentClient.processPayment(101L, 1500.0))
                .thenReturn(
                        new PaymentResponse(true, "TXN-101")
                );

        Order expectedOrder =
                new Order(101L, 1500.0, "CONFIRMED");

        when(orderRepository.save(any(Order.class)))
                .thenReturn(expectedOrder);

        Order result = orderService.placeOrder(101L, 1500.0);

        assertNotNull(result);
        assertEquals("CONFIRMED", result.status());

        verify(paymentClient).processPayment(101L, 1500.0);

        verify(orderRepository).save(any(Order.class));

        verify(notificationService)
                .sendOrderConfirmation(101L);
    }
}
```

### What Are We Testing?

- Payment client interaction.
- Repository save interaction.
- Notification interaction.
- Returned order status.

---

## 5. Scenario 2 — Payment Failure

### Business Requirement

Payment gateway payment reject kar deta hai.

Expected behavior:

- Order confirmation nahi hona chahiye.
- Order save nahi hona chahiye.
- Notification send nahi honi chahiye.
- Appropriate exception throw honi chahiye.

### Test Case

```java
@Test
void shouldNotSaveOrderWhenPaymentFails() {

    when(paymentClient.processPayment(102L, 1500.0))
            .thenReturn(
                    new PaymentResponse(false, null)
            );

    assertThrows(
            IllegalStateException.class,
            () -> orderService.placeOrder(102L, 1500.0)
    );

    verify(paymentClient).processPayment(102L, 1500.0);

    verifyNoInteractions(orderRepository);

    verifyNoInteractions(notificationService);
}
```

### Important Learning

Sirf exception verify karna sufficient nahi hota.

Negative scenarios mein ye bhi verify karo ki unwanted operations execute nahi hui.

Example:

- Payment fail hua.
- Order persist nahi hua.
- Confirmation notification send nahi hui.

---

## 6. Scenario 3 — External API Failure

### Real-World Problem

Application third-party service ko call karti hai.

Examples:

- Shipping provider API.
- Payment gateway.
- Address verification API.
- Customer identity API.

External API different failures return kar sakti hai:

- Timeout.
- HTTP 400.
- HTTP 401.
- HTTP 500.
- Connection failure.

### ShippingClient.java

```java
package com.example.orders.client;

public interface ShippingClient {

    String createShipment(Long orderId);
}
```

### ShippingService.java

```java
package com.example.orders.service;

import com.example.orders.client.ShippingClient;

import org.springframework.stereotype.Service;

@Service
public class ShippingService {

    private final ShippingClient shippingClient;

    public ShippingService(ShippingClient shippingClient) {
        this.shippingClient = shippingClient;
    }

    public String createShipment(Long orderId) {

        return shippingClient.createShipment(orderId);
    }
}
```

### Test — External API Success

```java
@ExtendWith(MockitoExtension.class)
class ShippingServiceTest {

    @Mock
    private ShippingClient shippingClient;

    @InjectMocks
    private ShippingService shippingService;

    @Test
    void shouldCreateShipment() {

        when(shippingClient.createShipment(101L))
                .thenReturn("SHIP-101");

        String result = shippingService.createShipment(101L);

        assertEquals("SHIP-101", result);

        verify(shippingClient).createShipment(101L);
    }
}
```

### Test — External API Timeout

```java
@Test
void shouldPropagateExternalApiTimeout() {

    when(shippingClient.createShipment(101L))
            .thenThrow(
                    new RuntimeException("API timeout")
            );

    RuntimeException exception = assertThrows(
            RuntimeException.class,
            () -> shippingService.createShipment(101L)
    );

    assertEquals("API timeout", exception.getMessage());
}
```

**Architectural Note:** Is test mein `RuntimeException` simulate ki gayi hai. Real application mein HTTP client-specific exception ya application-level exception use karna better hai. Timeout, connection failure aur HTTP error ko blindly same exception treat mat karo.

---

## 7. Scenario 4 — Database Exception

### Business Requirement

Database temporarily unavailable hai ya insert operation fail ho raha hai.

Expected behavior:

- Repository exception throw kare.
- Service ka expected exception behavior verify ho.
- Failure ke baad notification send na ho.

### Test Case

```java
@Test
void shouldNotSendNotificationWhenDatabaseSaveFails() {

    when(paymentClient.processPayment(103L, 2000.0))
            .thenReturn(
                    new PaymentResponse(true, "TXN-103")
            );

    when(orderRepository.save(any(Order.class)))
            .thenThrow(
                    new RuntimeException("Database unavailable")
            );

    assertThrows(
            RuntimeException.class,
            () -> orderService.placeOrder(103L, 2000.0)
    );

    verify(paymentClient).processPayment(103L, 2000.0);

    verify(orderRepository).save(any(Order.class));

    verifyNoInteractions(notificationService);
}
```

### Important Production Consideration

Is test mein payment successful hai, lekin database save fail ho gaya.

Real payment system mein ye dangerous scenario hai:

```text
Payment Successful
       |
       v
Database Save Failed
       |
       v
Order State Not Persisted
```

Possible solutions:

- Payment reconciliation.
- Idempotency keys.
- Payment reversal/refund workflow.
- Durable transaction state.
- Outbox/Saga-based orchestration where appropriate.

Mockito test sirf failure path verify karta hai. Distributed transaction consistency guarantee nahi karta.

---

## 8. Scenario 5 — Retry Mechanism

### Business Requirement

External service temporarily fail ho sakti hai.

Application ko limited retries perform karne chahiye.

Example:

```text
Attempt 1 → Failure
Attempt 2 → Failure
Attempt 3 → Success
```

### PaymentRetryService.java

```java
package com.example.orders.service;

import com.example.orders.client.PaymentClient;
import com.example.orders.model.PaymentResponse;

import org.springframework.stereotype.Service;

@Service
public class PaymentRetryService {

    private final PaymentClient paymentClient;

    public PaymentRetryService(PaymentClient paymentClient) {
        this.paymentClient = paymentClient;
    }

    public PaymentResponse processWithRetry(
            Long orderId,
            double amount
    ) {

        RuntimeException lastException = null;

        for (int attempt = 1; attempt <= 3; attempt++) {

            try {
                return paymentClient.processPayment(
                        orderId,
                        amount
                );

            } catch (RuntimeException exception) {

                lastException = exception;
            }
        }

        throw lastException;
    }
}
```

### Retry Test — Success on Third Attempt

```java
@ExtendWith(MockitoExtension.class)
class PaymentRetryServiceTest {

    @Mock
    private PaymentClient paymentClient;

    @InjectMocks
    private PaymentRetryService retryService;

    @Test
    void shouldSucceedOnThirdAttempt() {

        when(paymentClient.processPayment(101L, 1000.0))
                .thenThrow(new RuntimeException("Timeout"))
                .thenThrow(new RuntimeException("Service unavailable"))
                .thenReturn(
                        new PaymentResponse(true, "TXN-101")
                );

        PaymentResponse response =
                retryService.processWithRetry(101L, 1000.0);

        assertTrue(response.successful());

        assertEquals("TXN-101", response.transactionId());

        verify(paymentClient, times(3))
                .processPayment(101L, 1000.0);
    }
}
```

### Retry Test — All Attempts Fail

```java
@Test
void shouldThrowExceptionAfterThreeFailures() {

    when(paymentClient.processPayment(101L, 1000.0))
            .thenThrow(new RuntimeException("Timeout"));

    assertThrows(
            RuntimeException.class,
            () -> retryService.processWithRetry(101L, 1000.0)
    );

    verify(paymentClient, times(3))
            .processPayment(101L, 1000.0);
}
```

### Important Retry Rules

Production retry implementation mein consider karo:

- Maximum attempts.
- Retryable vs non-retryable exceptions.
- Exponential backoff.
- Jitter.
- Request timeout.
- Idempotency.
- Circuit breaker.
- Retry budget.

**Warning:** Payment request ko blindly retry karna duplicate charge create kar sakta hai. Payment gateway idempotency support aur stable idempotency key zaroor consider karo.

Mockito consecutive stubbing sirf mock ke successive responses configure karta hai. Ye khud retry mechanism implement nahi karta.

---

## 9. Scenario 6 — Notification Service

### Business Requirement

Order successfully create hone par notification send honi chahiye.

Notification service fail ho jaaye toh business requirement ke according behavior decide karna hoga.

Do common approaches:

**Approach A — Notification failure order operation fail kare**

```text
Order Saved
    |
    v
Notification Failed
    |
    v
Request Failed
```

**Approach B — Notification asynchronous/retryable ho**

```text
Order Saved
    |
    v
Notification Event Published
    |
    v
Notification Processed Separately
```

### Test — Notification Called

```java
@Test
void shouldSendNotificationAfterOrderSaved() {

    when(paymentClient.processPayment(104L, 500.0))
            .thenReturn(
                    new PaymentResponse(true, "TXN-104")
            );

    when(orderRepository.save(any(Order.class)))
            .thenReturn(
                    new Order(104L, 500.0, "CONFIRMED")
            );

    orderService.placeOrder(104L, 500.0);

    InOrder inOrder = inOrder(
            orderRepository,
            notificationService
    );

    inOrder.verify(orderRepository)
            .save(any(Order.class));

    inOrder.verify(notificationService)
            .sendOrderConfirmation(104L);
}
```

### Why InOrder?

Kabhi-kabhi sirf interaction hona sufficient nahi hota.

Business workflow mein operation ka sequence bhi important hota hai.

Example:

1. Order save.
2. Notification send.

`InOrder` interaction sequence verify karta hai.

**Note:** Sequence verification tabhi add karo jab sequence actual business requirement ho. Har method call ka order verify karna unnecessary coupling create kar sakta hai.

---

## 10. Scenario 7 — Batch Processing

### Business Requirement

Batch job multiple records process karti hai.

```text
Record 1 → Success
Record 2 → Success
Record 3 → Failure
Record 4 → Success
```

Requirement ke according ek record fail hone par remaining records process hone chahiye.

### BatchProcessor.java

```java
package com.example.orders.service;

import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class BatchProcessor {

    private final NotificationService notificationService;

    public BatchProcessor(NotificationService notificationService) {
        this.notificationService = notificationService;
    }

    public int process(List<Long> orderIds) {

        int successCount = 0;

        for (Long orderId : orderIds) {

            try {
                notificationService.sendOrderConfirmation(orderId);

                successCount++;

            } catch (RuntimeException exception) {

                // Failed record is skipped.
                // Production implementation should log and record failure.
            }
        }

        return successCount;
    }
}
```

### BatchProcessorTest.java

```java
package com.example.orders.service;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class BatchProcessorTest {

    @Mock
    private NotificationService notificationService;

    @InjectMocks
    private BatchProcessor batchProcessor;

    @Test
    void shouldContinueProcessingAfterOneRecordFails() {

        doThrow(new RuntimeException("Notification failed"))
                .when(notificationService)
                .sendOrderConfirmation(3L);

        int result = batchProcessor.process(
                List.of(1L, 2L, 3L, 4L)
        );

        assertEquals(3, result);

        verify(notificationService, times(1))
                .sendOrderConfirmation(1L);

        verify(notificationService, times(1))
                .sendOrderConfirmation(2L);

        verify(notificationService, times(1))
                .sendOrderConfirmation(3L);

        verify(notificationService, times(1))
                .sendOrderConfirmation(4L);
    }
}
```

### Learning

Batch processing mein verify karo:

- Total records.
- Successful records.
- Failed records.
- Remaining records processing.
- Duplicate processing behavior.
- Failure logging/recording.

Real batch applications mein failure details ko silently ignore nahi karna chahiye. Failed records ko durable storage ya retry mechanism mein capture karna important hai.

---

## 11. Scenario 8 — ArgumentCaptor in Business Testing

### Business Requirement

Order save karte waqt correct status aur amount persist hona chahiye.

Sirf `verify(orderRepository).save(any())` se actual saved object verify nahi hota.

Iske liye `ArgumentCaptor` use kar sakte hain.

```java
@Test
void shouldSaveOrderWithCorrectDetails() {

    when(paymentClient.processPayment(105L, 2500.0))
            .thenReturn(
                    new PaymentResponse(true, "TXN-105")
            );

    when(orderRepository.save(any(Order.class)))
            .thenAnswer(invocation ->
                    invocation.getArgument(0)
            );

    orderService.placeOrder(105L, 2500.0);

    ArgumentCaptor<Order> captor =
            ArgumentCaptor.forClass(Order.class);

    verify(orderRepository).save(captor.capture());

    Order capturedOrder = captor.getValue();

    assertEquals(105L, capturedOrder.id());

    assertEquals(2500.0, capturedOrder.amount());

    assertEquals("CONFIRMED", capturedOrder.status());
}
```

### Why ArgumentCaptor?

- Method ko passed object inspect kar sakte ho.
- Business fields verify kar sakte ho.
- Persisted object ka expected state validate kar sakte ho.

---

## 12. Scenario 9 — Null and Empty Response

External services kabhi empty ya incomplete responses return kar sakti hain.

Example:

```java
when(paymentClient.processPayment(106L, 1000.0))
        .thenReturn(null);
```

Ab question hai: application ka expected behavior kya hona chahiye?

Production code ko null response ke liye explicit handling deni chahiye.

Example service handling:

```java
PaymentResponse response =
        paymentClient.processPayment(orderId, amount);

if (response == null) {
    throw new IllegalStateException(
            "Payment service returned empty response"
    );
}
```

Test:

```java
@Test
void shouldHandleNullPaymentResponse() {

    when(paymentClient.processPayment(106L, 1000.0))
            .thenReturn(null);

    assertThrows(
            IllegalStateException.class,
            () -> orderService.placeOrder(106L, 1000.0)
    );

    verifyNoInteractions(orderRepository);

    verifyNoInteractions(notificationService);
}
```

Ye test tabhi valid hai jab `OrderService` mein null-response guard implement kiya gaya ho.

---

## 13. Scenario 10 — Multiple Dependencies and Failure Boundaries

Enterprise service mein multiple dependencies ho sakti hain.

Example:

```text
OrderService
    |
    |---- InventoryService
    |
    |---- PaymentClient
    |
    |---- OrderRepository
    |
    |---- NotificationService
```

Test scenarios ko dependency-wise divide karo:

| Scenario | Inventory | Payment | Database | Notification |
|---|---|---|---|---|
| Success | Success | Success | Success | Called |
| Inventory failure | Failure | Not called | Not called | Not called |
| Payment failure | Success | Failure | Not called | Not called |
| Database failure | Success | Success | Failure | Not called |
| Notification failure | Success | Success | Success | Failure |

Ye matrix test coverage plan banane mein help karta hai.

**Important:** Har possible combination test karna zaroori nahi. Business-critical paths, failure boundaries aur expected recovery behavior prioritize karo.

---

## 14. Common Mockito Patterns in Real Projects

| Requirement | Mockito Technique |
|---|---|
| Return successful response | `when().thenReturn()` |
| Simulate exception | `when().thenThrow()` |
| Void method exception | `doThrow().when()` |
| Verify method called | `verify()` |
| Verify not called | `never()` |
| Verify call count | `times()` |
| Inspect method argument | `ArgumentCaptor` |
| Verify call sequence | `InOrder` |
| Dynamic response | `thenAnswer()` |
| Multiple successive responses | Consecutive stubbing |

---

## 15. Real-World Testing Best Practices

1. Test behavior, implementation details nahi.
2. Success ke saath failure scenarios bhi cover karo.
3. External dependencies ko unit tests mein mock karo.
4. Database behavior ke liye separate integration tests rakho.
5. Payment operations mein idempotency consider karo.
6. Retry logic mein exception classification verify karo.
7. Notification failures ke expected business behavior ko define karo.
8. Batch processing mein partial failure test karo.
9. `ArgumentCaptor` se important business payload inspect karo.
10. `InOrder` sirf required execution order ke liye use karo.
11. Excessive `verifyNoMoreInteractions()` avoid karo.
12. Mock behavior realistic rakho.
13. Har test independent aur deterministic hona chahiye.
14. External API contract testing ko Mockito unit testing ka replacement mat samjho.

---

## 16. Interview Questions

**Q1. How do you test payment failure using Mockito?**

Payment client ko `thenReturn()` se failure response ya `thenThrow()` se exception configure karte hain. Uske baad exception/result aur downstream interactions verify karte hain.

**Q2. How do you verify that an email or notification was sent?**

`verify(notificationService).sendNotification(...)` use karte hain.

**Q3. How do you test retry logic?**

Consecutive stubbing se successive failures aur success configure karte hain. Phir final result aur method invocation count verify karte hain.

**Q4. How do you test database failure?**

Repository mock par `thenThrow()` configure karte hain aur service ka failure behavior verify karte hain. Actual database behavior ke liye integration test chahiye.

**Q5. What is the purpose of ArgumentCaptor?**

Mock method ko passed argument capture karke uske fields aur values inspect karna.

**Q6. How do you verify execution order?**

Mockito ka `InOrder` use karte hain.

**Q7. Can Mockito test a real payment gateway?**

Nahi. Mockito gateway ko simulate karta hai. Real gateway integration verify karne ke liye sandbox environment aur integration testing chahiye.

**Q8. Why is retry testing important in distributed systems?**

Network failures aur temporary service unavailability common hain. Retry behavior, maximum attempts aur duplicate request protection verify karna important hai.

**Q9. What is partial batch failure?**

Jab batch ke kuch records successfully process hote hain aur kuch fail hote hain. Test mein remaining records ka behavior verify karna chahiye.

**Q10. What is the difference between unit testing and contract testing?**

Unit testing isolated component behavior verify karti hai. Contract testing service-to-service communication ke agreed request/response contract ko verify karti hai.

---

## 17. Hands-on Assignments

- [ ] Payment success test implement karo.
- [ ] Payment failure test implement karo.
- [ ] Database save failure test implement karo.
- [ ] External API timeout test implement karo.
- [ ] External API HTTP error handling test karo.
- [ ] Retry success on third attempt test karo.
- [ ] Retry exhausted test karo.
- [ ] Notification failure test karo.
- [ ] Batch partial failure test karo.
- [ ] ArgumentCaptor se saved order inspect karo.
- [ ] InOrder se required workflow sequence verify karo.
- [ ] Null external response handling test karo.
- [ ] Negative interactions verify karo.
- [ ] Test coverage report generate karo.

---

## 18. Completion Checklist

**Concepts**

- [ ] Payment testing.
- [ ] External API failure testing.
- [ ] Database exception testing.
- [ ] Retry testing.
- [ ] Notification testing.
- [ ] Batch processing testing.
- [ ] ArgumentCaptor in business tests.
- [ ] Failure boundary testing.

**Practical**

- [ ] All success scenarios implemented.
- [ ] All critical failure scenarios implemented.
- [ ] Retry scenarios verified.
- [ ] Batch partial failure verified.
- [ ] Maven tests passing.
- [ ] No flaky tests.
- [ ] Test coverage reviewed.

---

## 19. Navigation

- Previous: [Topic 12 — Spring Boot Testing](../12-spring-boot-testing/README.md)
- Next: [Topic 14 — Mockito Best Practices](../14-best-practices/README.md)
- Main Guide: [Mockito Complete Guide](../README.md)

---

## 20. Learning Progress

| Topic | Status |
|---|---|
| 01 — Testing Fundamentals | In Progress |
| 02 — JUnit 5 Fundamentals | In Progress |
| 03 — Mockito Introduction | In Progress |
| 04 — Mockito Setup | In Progress |
| 05 — Mock and InjectMocks | In Progress |
| 06 — Stubbing | In Progress |
| 07 — Verification | In Progress |
| 08 — Argument Matchers | In Progress |
| 09 — ArgumentCaptor | In Progress |
| 10 — Spy vs Mock | In Progress |
| 11 — Advanced Mockito | In Progress |
| 12 — Spring Boot Testing | In Progress |
| 13 — Real-World Scenarios | In Progress |
| 14 — Best Practices | Not Started |
| 15 — Mockito Interview Questions | Not Started |
| Practical Projects | Not Started |

**Status Rule:** Documentation draft complete hone ka matlab practical topic complete hona nahi hai. Topic tabhi Completed hoga jab implementation aur test verification bhi ho jaaye.
