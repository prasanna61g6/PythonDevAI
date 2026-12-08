# Adapter Design Pattern

## 1. What is the Adapter Design Pattern?

The **Adapter Design Pattern** is a structural design pattern that allows two incompatible interfaces to work together.

Sometimes, we want to integrate an existing third-party library into our application, but its methods, parameters, or return types do not match the interface our application expects.

Instead of modifying the existing application or the third-party library, we introduce an **Adapter** that converts one interface into another.

### Real-World Analogy

Imagine you have a Type-C charger, but your laptop has a different charging port.

You cannot directly connect the charger to the laptop because their connections are incompatible.

A charger adapter solves this problem by converting the Type-C connection into the connection that your laptop supports.

The Adapter Design Pattern works in the same way:

- **Charger:** Third-party service.
- **Laptop:** Client application.
- **Charging port expected by the laptop:** Target interface.
- **Charger adapter:** Adapter class.

The adapter acts as a bridge between two incompatible interfaces.

---

## 2. Real-World Problem: Integrating Payment Gateways

Imagine we are developing an online shopping application.

Initially, our application supports payments through a common payment service.

Now, we want to integrate third-party payment gateways such as PayPal and Razorpay.

However, each payment gateway has its own methods and return types.

For example:

| Payment Gateway | Method | Amount Type | Return Type |
|---|---|---|---|
| PayPal | `doTransaction()` | Double | Integer |
| Razorpay | `performTransaction()` | Double | Boolean |

Our application expects a common method:

`pay(double amount, String customerId)`

The problem is that neither gateway directly follows the interface expected by our application.

### Without the Adapter Pattern

We might directly integrate PayPal into our payment service.

For example:

- The payment service calls PayPal's `doTransaction()` method.
- It converts the payment result from an integer into a success or failure message.
- It directly depends on the PayPal implementation.

Initially, everything works.

But when we introduce Razorpay, we must modify the existing payment service to call `performTransaction()` instead.

If we introduce another payment gateway in the future, we must modify the same service again.

This creates **tight coupling**.

### Problems with This Approach

1. The payment service directly depends on third-party implementations.
2. Every new payment gateway requires changes to existing code.
3. Existing functionality must be tested again whenever integrations change.
4. The application becomes difficult to maintain and extend.

We need a better solution.

---

## 3. Solution: Adapter Design Pattern

Instead of making the client understand every payment gateway, we introduce a common interface called `PaymentService`.

This interface acts as the **Target Interface**.

The client communicates only with this interface.

For every third-party payment gateway, we create a separate adapter class.

The adapter:

- Implements the common `PaymentService` interface.
- Holds a reference to the third-party payment gateway.
- Converts the method calls and parameters into the format expected by that gateway.
- Converts the gateway's response into the format expected by the client.

### Main Components

**1. Client**

The application that wants to use a payment gateway.

It communicates with the common payment interface instead of directly accessing third-party libraries.

**2. Target Interface**

The interface expected by the client.

In our example, `PaymentService` defines the common `pay()` method.

**3. Adaptee**

The existing third-party class whose interface is incompatible with the target interface.

Examples: `PayPalGateway` and `RazorpayGateway`.

**4. Adapter**

The class that connects the target interface with the adaptee.

Examples: `PayPalAdapter` and `RazorpayAdapter`.

---

## 4. Implementation in Java

### Step 1: Create the Target Interface

First, create a common interface that defines how our application expects a payment service to work.

```java
interface PaymentService {
    String pay(double amount, String customerId);
}
```

**Explanation:**

- `PaymentService` is our target interface.
- It defines a common `pay()` method.
- Every payment adapter must implement this interface.
- The client does not need to know which payment gateway is being used.

### Step 2: Create Third-Party Payment Gateways

Now, imagine that we are integrating two existing third-party payment gateways.

These classes have their own methods and return types.

**PayPal Gateway**

```java
class PayPalGateway {

    public int doTransaction(double amount, int customerId) {
        System.out.println("Processing payment through PayPal...");
        return 1;
    }
}
```

**Explanation:**

- PayPal provides a method called `doTransaction()`.
- It accepts a `double` amount and an integer customer ID.
- It returns an integer result.
- A return value of `1` indicates success.

However, this method does not match our `PaymentService` interface.

**Razorpay Gateway**

```java
class RazorpayGateway {

    public boolean performTransaction(double amount, String customerId) {
        System.out.println("Processing payment through Razorpay...");
        return true;
    }
}
```

**Explanation:**

- Razorpay provides a method called `performTransaction()`.
- It accepts a `double` amount and a String customer ID.
- It returns a boolean value.
- `true` indicates success, while `false` indicates failure.

Both gateways perform the same payment operation, but their interfaces are different.

### Step 3: Create PayPal Adapter

Now, create an adapter that connects PayPal with our common payment interface.

```java
class PayPalAdapter implements PaymentService {

    private PayPalGateway paypal;

    public PayPalAdapter(PayPalGateway paypal) {
        this.paypal = paypal;
    }

    @Override
    public String pay(double amount, String customerId) {

        int result = paypal.doTransaction(
            amount,
            Integer.parseInt(customerId)
        );

        return result == 1 ? "SUCCESS" : "FAILED";
    }
}
```

**Explanation:**

- `PayPalAdapter` implements the `PaymentService` interface.
- It holds a reference to the existing `PayPalGateway` object.
- The constructor receives the gateway object through constructor injection.
- The `pay()` method converts the customer ID from String to integer.
- It calls PayPal's `doTransaction()` method.
- Finally, it converts the integer result into a String status.

The client can now use PayPal through the common `pay()` method without knowing anything about PayPal's internal method.

### Step 4: Create Razorpay Adapter

Similarly, create another adapter for Razorpay.

```java
class RazorpayAdapter implements PaymentService {

    private RazorpayGateway razorpay;

    public RazorpayAdapter(RazorpayGateway razorpay) {
        this.razorpay = razorpay;
    }

    @Override
    public String pay(double amount, String customerId) {

        boolean result = razorpay.performTransaction(
            amount,
            customerId
        );

        return result ? "SUCCESS" : "FAILED";
    }
}
```

**Explanation:**

- `RazorpayAdapter` also implements the same `PaymentService` interface.
- It holds a reference to the `RazorpayGateway` object.
- It calls Razorpay's `performTransaction()` method.
- It converts the boolean response into the common String response expected by the client.

Notice that both adapters provide the same `pay()` method even though the underlying gateways have different method names and return types.

### Step 5: Create the Client

Now, create a client that communicates only with the `PaymentService` interface.

```java
class PaymentClient {

    private PaymentService paymentService;

    public PaymentClient(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

    public void makePayment(double amount, String customerId) {

        String result = paymentService.pay(amount, customerId);

        if (result.equals("SUCCESS")) {
            System.out.println("Payment completed successfully!");
        } else {
            System.out.println("Payment failed!");
        }
    }
}
```

**Explanation:**

- The client receives a `PaymentService` object through its constructor.
- It does not directly depend on PayPal or Razorpay.
- It simply calls the common `pay()` method.
- The adapter handles all the conversions internally.
- The client receives the same response format regardless of the gateway being used.

### Step 6: Execute the Application

```java
public class Main {

    public static void main(String[] args) {

        PayPalGateway paypal = new PayPalGateway();

        PaymentService paypalService =
            new PayPalAdapter(paypal);

        PaymentClient client =
            new PaymentClient(paypalService);

        client.makePayment(1500.0, "101");


        RazorpayGateway razorpay = new RazorpayGateway();

        PaymentService razorpayService =
            new RazorpayAdapter(razorpay);

        client = new PaymentClient(razorpayService);

        client.makePayment(2000.0, "102");
    }
}
```

**Expected Output:**

```text
Processing payment through PayPal...
Payment completed successfully!

Processing payment through Razorpay...
Payment completed successfully!
```

**What happened here?**

Initially, we passed the PayPal adapter to the client.

Later, we replaced it with the Razorpay adapter.

The client code did not need to change because both adapters implement the same `PaymentService` interface.

This is the main advantage of the Adapter Design Pattern.

---

## 5. Implementation in Python

Python does not require an explicit interface declaration like Java.

We can use an abstract base class to define the common target interface.

### Step 1: Create the Target Interface

```python
from abc import ABC, abstractmethod

class PaymentService(ABC):

    @abstractmethod
    def pay(self, amount, customer_id):
        pass
```

**Explanation:**

- `ABC` stands for Abstract Base Class.
- `PaymentService` acts as our target interface.
- `@abstractmethod` ensures that subclasses provide their own implementation of `pay()`.
- Every adapter must follow this common structure.

### Step 2: Create Third-Party Payment Gateways

**PayPal Gateway**

```python
class PayPalGateway:

    def do_transaction(self, amount, customer_id):
        print("Processing payment through PayPal...")
        return 1
```

**Explanation:**

- PayPal provides its own `do_transaction()` method.
- It returns an integer result.
- It does not directly follow our expected `pay()` interface.

**Razorpay Gateway**

```python
class RazorpayGateway:

    def perform_transaction(self, amount, customer_id):
        print("Processing payment through Razorpay...")
        return True
```

**Explanation:**

- Razorpay provides a different method called `perform_transaction()`.
- It returns a boolean value.
- Its interface is also incompatible with our target interface.

### Step 3: Create PayPal Adapter

```python
class PayPalAdapter(PaymentService):

    def __init__(self, paypal):
        self.paypal = paypal

    def pay(self, amount, customer_id):

        result = self.paypal.do_transaction(
            amount,
            int(customer_id)
        )

        return "SUCCESS" if result == 1 else "FAILED"
```

**Explanation:**

- `PayPalAdapter` inherits from `PaymentService`.
- It receives a PayPal gateway object through its constructor.
- It converts the customer ID into an integer.
- It calls PayPal's original method.
- It converts the integer response into a common String status.

### Step 4: Create Razorpay Adapter

```python
class RazorpayAdapter(PaymentService):

    def __init__(self, razorpay):
        self.razorpay = razorpay

    def pay(self, amount, customer_id):

        result = self.razorpay.perform_transaction(
            amount,
            customer_id
        )

        return "SUCCESS" if result else "FAILED"
```

**Explanation:**

- `RazorpayAdapter` also follows the `PaymentService` interface.
- It receives a Razorpay gateway object through its constructor.
- It calls the original `perform_transaction()` method.
- It converts the boolean response into the common String status.

### Step 5: Create the Client

```python
class PaymentClient:

    def __init__(self, payment_service):
        self.payment_service = payment_service

    def make_payment(self, amount, customer_id):

        result = self.payment_service.pay(
            amount,
            customer_id
        )

        if result == "SUCCESS":
            print("Payment completed successfully!")
        else:
            print("Payment failed!")
```

**Explanation:**

- The client receives a payment service object.
- It does not need to know which gateway is being used.
- It calls only the common `pay()` method.
- The adapter handles the communication with the third-party gateway.

### Step 6: Execute the Application

```python
paypal = PayPalGateway()

paypal_service = PayPalAdapter(paypal)

client = PaymentClient(paypal_service)

client.make_payment(1500.0, "101")


razorpay = RazorpayGateway()

razorpay_service = RazorpayAdapter(razorpay)

client = PaymentClient(razorpay_service)

client.make_payment(2000.0, "102")
```

**Expected Output:**

```text
Processing payment through PayPal...
Payment completed successfully!

Processing payment through Razorpay...
Payment completed successfully!
```

Again, we can switch between payment gateways without changing the client's payment logic.

---

## 6. How Does the Adapter Pattern Work?

The complete flow can be understood as follows:

```text
                CLIENT
                   |
                   |
          PaymentService
          (Target Interface)
                   |
           -----------------
           |               |
           |               |
      PayPalAdapter   RazorpayAdapter
           |               |
           |               |
     PayPalGateway   RazorpayGateway
```

**Flow:**

1. The client requests a payment.
2. The client calls the common `pay()` method.
3. The appropriate adapter receives the request.
4. The adapter converts the request into the format required by the third-party gateway.
5. The gateway processes the payment.
6. The adapter converts the gateway's response into the expected format.
7. The client receives the result.

The client never needs to know the internal implementation of the third-party gateway.

---

## 7. How Does the Adapter Pattern Follow the Open-Closed Principle?

The **Open-Closed Principle (OCP)** is one of the SOLID principles.

It states:

Software entities should be open for extension but closed for modification.

In our example:

- We already have a working `PaymentClient`.
- We already have a common `PaymentService` interface.
- Now, suppose we want to integrate another payment gateway.
- We simply create a new adapter implementing `PaymentService`.
- We do not need to modify the existing client or payment interface.

This means we extend the application's functionality without changing its tested code.

**Important:** The Adapter Pattern helps us achieve the Open-Closed Principle by introducing a separate adapter for each new integration.

---

## 8. Advantages of the Adapter Design Pattern

1. **Reusability:** Existing third-party classes can be reused without modifying their original implementation.
2. **Loose Coupling:** The client communicates with a common interface instead of depending directly on third-party classes.
3. **Extensibility:** New payment gateways can be integrated by adding new adapter classes.
4. **Maintainability:** Changes in third-party interfaces can be handled inside their respective adapters.
5. **Open-Closed Principle:** New functionality can be introduced without modifying existing client code.
6. **Compatibility:** Incompatible interfaces can work together through a conversion layer.

## 9. When Should We Use the Adapter Pattern?

Use the Adapter Pattern when:

- You want to integrate a third-party library with an incompatible interface.
- You cannot modify the existing third-party class.
- Different services provide similar functionality through different methods.
- You want to reuse legacy code in a new application.
- You want to keep your client code independent of external implementations.

**Real-world examples:**

- Integrating PayPal, Razorpay, or Stripe into a common payment system.
- Connecting different cloud storage providers through one interface.
- Integrating multiple external APIs into an application.
- Using different logging libraries through a common interface.

---

## 10. Combining Adapter with Factory and Registry

We can combine the **Adapter, Factory, and Registry Design Patterns** to make our application more flexible, maintainable, and extensible.

In our original Adapter implementation, we manually created adapters and passed them to the client.

As our application grows and more payment gateways are introduced, managing the creation of different adapters manually can become difficult.

We can improve this implementation by introducing Factory and Registry.

### 10.1 Understanding the Responsibility of Each Pattern

| Design Pattern | Responsibility |
|---|---|
| Adapter | Converts incompatible interfaces into a common interface |
| Factory | Creates the required adapter object |
| Registry | Stores and retrieves registered adapter creators |

### 10.2 How Do They Work Together?

When a client requests a particular payment gateway:

1. The client specifies the gateway name.
2. The Registry looks for the corresponding registered creator.
3. The Factory retrieves that creator from the Registry.
4. The Factory creates the required adapter.
5. The Adapter communicates with the third-party gateway.
6. The result is converted into the format expected by the client.

### Architecture

```text
                  CLIENT
                     |
              Gateway Name
                     |
                     v
                 REGISTRY
                     |
             Finds the Creator
                     |
                     v
                  FACTORY
                     |
             Creates Adapter
                     |
                     v
                  ADAPTER
                     |
          -----------------------
          |                     |
          v                     v
     PayPalGateway       RazorpayGateway
```

### 10.3 Keep the Existing Adapter Implementation

We don't need to change our existing classes:

- `PaymentService` – Target Interface.
- `PayPalGateway` – Third-party PayPal implementation.
- `RazorpayGateway` – Third-party Razorpay implementation.
- `PayPalAdapter` – Converts PayPal's interface.
- `RazorpayAdapter` – Converts Razorpay's interface.

The adapters continue performing the same job: converting third-party methods, parameters, and responses into the common format expected by our application.

Factory and Registry will only help us manage adapter creation.

### 10.4 Introduce the Registry Pattern

A **Registry** is a central place where we store and manage available objects or their creators.

In our example, the Registry maintains the relationship between payment gateway names and their corresponding adapter creators.

```python
class PaymentRegistry:

    _gateways = {}

    @classmethod
    def register(cls, name, creator):
        cls._gateways[name] = creator

    @classmethod
    def get(cls, name):

        if name not in cls._gateways:
            raise ValueError("Gateway not registered")

        return cls._gateways[name]
```

**Explanation:**

**1. `_gateways = {}`**

We use a dictionary to store the registered payment gateways.

For example:

```python
{
    "paypal": paypal_creator,
    "razorpay": razorpay_creator
}
```

**2. `register()`**

This method registers a gateway with its corresponding creator.

It accepts:

- `name` – The gateway name.
- `creator` – A function that knows how to create the adapter.

**3. `get()`**

This method retrieves the creator associated with the requested gateway name.

If the gateway is not registered, it raises an error.

**Important Point:**

We store adapter creators rather than already-created adapter objects.

This allows us to create a new adapter whenever the Factory requests one.

### 10.5 Introduce the Factory Pattern

A **Factory** is responsible for creating objects without exposing the object creation logic to the client.

Previously, we might have used multiple `if-else` conditions to decide which adapter to create.

Now, we can make the Factory communicate with the Registry.

```python
class PaymentFactory:

    @staticmethod
    def create_payment(gateway):

        creator = PaymentRegistry.get(gateway)

        return creator()
```

**Explanation:**

**1. `create_payment()`**

This method receives the requested gateway name.

**2. `PaymentRegistry.get(gateway)`**

It retrieves the registered creator for that gateway.

**3. `creator()`**

It calls the creator function, which creates and returns the required adapter object.

The Factory does not need to know how every adapter is constructed.

It simply retrieves the creator and uses it.

### 10.6 Register the Payment Gateways

Now, register the available payment gateways with the Registry.

```python
PaymentRegistry.register(
    "paypal",
    lambda: PayPalAdapter(PayPalGateway())
)

PaymentRegistry.register(
    "razorpay",
    lambda: RazorpayAdapter(RazorpayGateway())
)
```

**Explanation:**

We register each gateway with a lambda function.

For PayPal:

```python
lambda: PayPalAdapter(PayPalGateway())
```

When called, this function:

1. Creates a PayPal gateway object.
2. Passes it to the PayPal adapter.
3. Returns the newly created adapter.

Similarly, Razorpay gets its own creator function.

**Why use lambda?**

A lambda allows us to store the object creation logic without executing it immediately.

The adapter is created only when the Factory requests it.

This separates registration from object creation.

### 10.7 Update the Client

Previously, the client received an already-created adapter object.

Now, the client only needs to specify the gateway name.

```python
class PaymentClient:

    def __init__(self, gateway):
        self.payment_service = PaymentFactory.create_payment(gateway)

    def make_payment(self, amount, customer_id):

        result = self.payment_service.pay(amount, customer_id)

        if result == "SUCCESS":
            print("Payment completed successfully!")
        else:
            print("Payment failed!")
```

**Explanation:**

- The client receives the gateway name.
- It asks the Factory to create the required adapter.
- The Factory retrieves the creator through the Registry.
- The client receives the adapter and uses its common `pay()` method.
- The adapter handles communication with the third-party gateway.

The client does not need to know how the adapter is created or how the third-party gateway works.

### 10.8 Execute the Application

Now, we can select a payment gateway simply by passing its name.

```python
client = PaymentClient("paypal")
client.make_payment(1500.0, "101")

client = PaymentClient("razorpay")
client.make_payment(2000.0, "102")
```

**Expected Output:**

```text
Processing payment through PayPal...
Payment completed successfully!

Processing payment through Razorpay...
Payment completed successfully!
```

Both payment gateways work through the same client-facing interface.

The only difference is the gateway name passed to the client.

### 10.9 What Happens When We Add a New Payment Gateway?

Imagine that our application now needs to support Stripe.

With Factory and Registry, we can extend our application through registration.

**Step 1: Create the Stripe Gateway**

Assume Stripe provides a third-party class with its own incompatible interface.

```python
class StripeGateway:

    def execute_payment(self, amount, customer_id):
        print("Processing payment through Stripe...")
        return 1
```

**Step 2: Create the Stripe Adapter**

```python
class StripeAdapter(PaymentService):

    def __init__(self, stripe):
        self.stripe = stripe

    def pay(self, amount, customer_id):

        result = self.stripe.execute_payment(
            amount,
            customer_id
        )

        return "SUCCESS" if result == 1 else "FAILED"
```

**Step 3: Register Stripe**

```python
PaymentRegistry.register(
    "stripe",
    lambda: StripeAdapter(StripeGateway())
)
```

That's it!

We can now use Stripe:

```python
client = PaymentClient("stripe")
client.make_payment(3000.0, "103")
```

**Expected Output:**

```text
Processing payment through Stripe...
Payment completed successfully!
```

Notice that we did not modify:

- Existing PayPal adapter.
- Existing Razorpay adapter.
- Payment Factory.
- Payment Client.

We only created a new gateway, its adapter, and registered it.

### 10.10 Advantages of Combining These Patterns

1. **Loose Coupling:** The client does not directly depend on third-party gateway implementations.
2. **Centralized Object Creation:** The Factory manages adapter creation in one place.
3. **Easy Registration:** The Registry allows new gateways to be registered without changing existing creation logic.
4. **Extensibility:** New payment gateways can be integrated by adding new adapters and registrations.
5. **Maintainability:** Each pattern has a separate responsibility, making the application easier to understand and maintain.
6. **Open-Closed Principle:** Existing client and factory logic can remain unchanged when new gateways are added through registration.

### 10.11 Important Distinction

Don't confuse their responsibilities:

- **Adapter:** How do I communicate with an incompatible class?
- **Factory:** How do I create the required adapter?
- **Registry:** Where do I find the creator for the requested adapter?

Factory and Registry are not mandatory parts of the Adapter Pattern. They are additional design patterns that we combine to improve object creation and management.

---

## 11. Key Takeaways

- Adapter is a **structural design pattern**.
- It allows incompatible interfaces to work together.
- It acts as a bridge between the client and an existing third-party class.
- The Target Interface defines what the client expects.
- The Adaptee is the existing class with an incompatible interface.
- The Adapter implements the Target Interface and wraps the Adaptee.
- The client communicates only with the Target Interface.
- Each new third-party integration can have its own adapter.
- Factory handles adapter creation.
- Registry stores and retrieves adapter creators.
- Factory uses Registry to find the appropriate adapter creator.
- Combining these patterns improves flexibility, reusability, and extensibility.

### Remember

**Adapter = Converts**

**Factory = Creates**

**Registry = Stores and Retrieves**

**Adapter Pattern = Convert an existing interface into the interface expected by the client without modifying the original class.**

Just like a charger adapter connects incompatible charging ports, a software adapter connects incompatible interfaces.