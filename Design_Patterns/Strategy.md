# Strategy Design Pattern

## 1. What is the Strategy Design Pattern?

The **Strategy Design Pattern** is a behavioral design pattern that allows us to define multiple algorithms or behaviors separately and choose which one to use at runtime.

Instead of hardcoding different behaviors inside a class or its child classes, we create separate strategy classes for each behavior.

The main idea is:

- Define each behavior separately.
- Create a common interface for those behaviors.
- Allow the main class to use different strategies.
- Choose or change the strategy at runtime without modifying the main class.

In simple words, **Strategy Pattern allows us to change the behavior of an object without changing its class.**

## 2. Real-World Problem

Imagine we are developing a notification system.

Our application supports three types of notifications:

1. Email Notification
2. SMS Notification
3. Push Notification

Initially, everything works fine. Each notification has its own `send()` implementation.

But as the application grows, we introduce additional requirements.

### Requirement 1: Different Encryption Methods

We want to encrypt notifications before sending them.

- Email uses AES encryption.
- SMS uses AES encryption.
- Push Notification uses RSA encryption.

If we add an `encrypt()` method directly to the Notification class, Email and SMS will contain the same AES encryption code.

This creates **code duplication**.

### Requirement 2: Different Compression Methods

Now, we also want to compress notifications.

- Email uses ZIP compression.
- SMS uses GZIP compression.
- Push Notification uses ZIP compression.

If we add a `compress()` method to the Notification class, we again introduce duplicated code.

The problem becomes more complicated because:

- Email shares encryption behavior with SMS.
- Email shares compression behavior with Push Notification.

There is no fixed group of notification classes that share all their behaviors.

As we introduce more behaviors, the code becomes increasingly difficult to maintain.

## 3. Why Not Use Inheritance?

One possible solution is to create separate interfaces for different behaviors, such as:

- AESNotification
- RSA Notification
- ZIP Notification
- GZIP Notification

However, a notification may need a combination of different behaviors.

For example:

- Email = AES + ZIP
- SMS = AES + GZIP
- Push = RSA + ZIP

Creating separate combinations through inheritance would increase the number of classes and make the design complicated.

We need a better solution.

**This is where Strategy Design Pattern comes into play.**

## 4. How Does Strategy Pattern Solve This Problem?

Instead of keeping encryption and compression methods inside the Notification class, we separate them into independent strategies.

We create two strategy interfaces:

**1. EncryptionStrategy**

Defines the common `encrypt()` method.

Its implementations are:
- AESEncryption
- RSAEncryption

**2. CompressionStrategy**

Defines the common `compress()` method.

Its implementations are:
- ZIP
- GZIP

Now, the Notification class holds references to both strategy interfaces.

Whenever encryption or compression is required, the Notification class delegates the operation to the selected strategy.

The Email, SMS, and Push classes only need to implement their own `send()` behavior.

### Class Structure

```text
                 Notification
                (Abstract Class)
                       |
          ---------------------------
          |            |            |
        Email         SMS          Push
          
          Notification HAS-A:
          |                         |
   EncryptionStrategy       CompressionStrategy
          |                         |
      ------------               ----------
      |          |               |        |
     AES        RSA             ZIP      GZIP
```

The important concept here is **composition over inheritance**.

Instead of inheriting different behaviors, Notification contains references to strategy objects and delegates work to them.

## 5. Implementation in Java

### Step 1: Create EncryptionStrategy Interface

```java
interface EncryptionStrategy {
    void encrypt();
}
```

This interface defines a common contract for all encryption algorithms.

### Step 2: Create Encryption Implementations

```java
class AESEncryption implements EncryptionStrategy {
    public void encrypt() {
        System.out.println("AES Encryption");
    }
}

class RSAEncryption implements EncryptionStrategy {
    public void encrypt() {
        System.out.println("RSA Encryption");
    }
}
```

Both classes implement the same interface but provide different encryption behaviors.

### Step 3: Create CompressionStrategy Interface

```java
interface CompressionStrategy {
    void compress();
}
```

This interface defines a common contract for compression algorithms.

### Step 4: Create Compression Implementations

```java
class ZIP implements CompressionStrategy {
    public void compress() {
        System.out.println("ZIP Compression");
    }
}

class GZIP implements CompressionStrategy {
    public void compress() {
        System.out.println("GZIP Compression");
    }
}
```

Each class provides its own compression implementation.

### Step 5: Create the Notification Abstract Class

```java
abstract class Notification {

    EncryptionStrategy encryptionStrategy;
    CompressionStrategy compressionStrategy;

    Notification(EncryptionStrategy encryptionStrategy,
                 CompressionStrategy compressionStrategy) {

        this.encryptionStrategy = encryptionStrategy;
        this.compressionStrategy = compressionStrategy;
    }

    abstract void send();

    void encrypt() {
        encryptionStrategy.encrypt();
    }

    void compress() {
        compressionStrategy.compress();
    }
}
```

Here, the Notification class contains references to the two strategy interfaces.

**Why do we use interfaces as fields instead of concrete classes?**

Because we want the Notification class to work with any implementation of these interfaces.

For example, it should work with AES, RSA, ZIP, or GZIP without depending on their concrete implementations.

The constructor receives the strategies, allowing us to select the required behaviors when creating a notification object.

The `encrypt()` and `compress()` methods simply delegate the work to the selected strategies.

### Step 6: Create Notification Child Classes

```java
class Email extends Notification {

    Email(EncryptionStrategy e, CompressionStrategy c) {
        super(e, c);
    }

    void send() {
        System.out.println("Sending Email");
    }
}

class SMS extends Notification {

    SMS(EncryptionStrategy e, CompressionStrategy c) {
        super(e, c);
    }

    void send() {
        System.out.println("Sending SMS");
    }
}

class Push extends Notification {

    Push(EncryptionStrategy e, CompressionStrategy c) {
        super(e, c);
    }

    void send() {
        System.out.println("Sending Push Notification");
    }
}
```

Each child class extends Notification and provides its own implementation of `send()`.

Notice that we no longer need to implement encryption or compression separately in these classes.

They automatically get those behaviors from the parent class through the strategy objects.

### Step 7: Choose Strategies at Runtime

```java
public class Main {
    public static void main(String[] args) {

        Notification email =
            new Email(new AESEncryption(), new ZIP());

        Notification sms =
            new SMS(new AESEncryption(), new GZIP());

        Notification push =
            new Push(new RSAEncryption(), new ZIP());

        email.encrypt();
        email.compress();

        sms.encrypt();
        sms.compress();

        push.encrypt();
        push.compress();
    }
}
```

Here, we select the required encryption and compression strategies while creating the notification objects.

For example:

- Email uses AES + ZIP.
- SMS uses AES + GZIP.
- Push uses RSA + ZIP.

We can also change the strategies without modifying the Email, SMS, or Push classes.

This is the main advantage of Strategy Pattern.

## 6. Implementation in Python

Python follows the same design using abstract base classes and composition.

### Step 1: Create EncryptionStrategy

```python
from abc import ABC, abstractmethod

class EncryptionStrategy(ABC):

    @abstractmethod
    def encrypt(self):
        pass
```

### Step 2: Create Encryption Implementations

```python
class AESEncryption(EncryptionStrategy):

    def encrypt(self):
        print("AES Encryption")


class RSAEncryption(EncryptionStrategy):

    def encrypt(self):
        print("RSA Encryption")
```

### Step 3: Create CompressionStrategy

```python
class CompressionStrategy(ABC):

    @abstractmethod
    def compress(self):
        pass
```

### Step 4: Create Compression Implementations

```python
class ZIP(CompressionStrategy):

    def compress(self):
        print("ZIP Compression")


class GZIP(CompressionStrategy):

    def compress(self):
        print("GZIP Compression")
```

### Step 5: Create Notification Class

```python
class Notification:

    def __init__(self, encryption_strategy, compression_strategy):
        self.encryption_strategy = encryption_strategy
        self.compression_strategy = compression_strategy

    def send(self):
        raise NotImplementedError

    def encrypt(self):
        self.encryption_strategy.encrypt()

    def compress(self):
        self.compression_strategy.compress()
```

The Notification class receives both strategies through its constructor and delegates the corresponding operations to them.

### Step 6: Create Notification Child Classes

```python
class Email(Notification):

    def send(self):
        print("Sending Email")


class SMS(Notification):

    def send(self):
        print("Sending SMS")


class Push(Notification):

    def send(self):
        print("Sending Push Notification")
```

Each child class only defines its own sending behavior.

### Step 7: Choose Strategies at Runtime

```python
email = Email(AESEncryption(), ZIP())

sms = SMS(AESEncryption(), GZIP())

push = Push(RSAEncryption(), ZIP())

email.encrypt()
email.compress()

sms.encrypt()
sms.compress()

push.encrypt()
push.compress()
```

Just like Java, we can choose different combinations of strategies while creating objects.

## 7. Advantages of Strategy Design Pattern

1. **Avoids Code Duplication:** Common behaviors are implemented once and reused through separate strategy classes.
2. **Improves Flexibility:** We can choose different behaviors at runtime.
3. **Follows Open/Closed Principle:** We can introduce new strategies without modifying existing strategy implementations or notification subclasses.
4. **Reduces Tight Coupling:** The main class depends on strategy interfaces instead of concrete implementations.
5. **Improves Maintainability:** Each behavior is maintained independently.
6. **Supports Composition:** We can combine different behaviors without creating multiple inheritance-based combinations.

## 8. When Should We Use Strategy Pattern?

Use Strategy Pattern when:

- A class has multiple ways of performing the same operation.
- Different objects need different combinations of behaviors.
- You want to switch algorithms or behaviors at runtime.
- You want to avoid large conditional statements for selecting algorithms.
- You want to separate frequently changing behaviors from the main class.

### Other Real-World Examples

- Payment systems: UPI, Credit Card, Debit Card.
- Navigation systems: Walking, Driving, Cycling.
- Sorting systems: Quick Sort, Merge Sort, Bubble Sort.
- Discount systems: Festival Discount, Student Discount, Membership Discount.
- Authentication systems: Password, OTP, Google Login.

## 9. Key Takeaways

- Strategy Pattern is a **Behavioral Design Pattern**.
- It defines a family of algorithms or behaviors and encapsulates each one separately.
- Each strategy follows a common interface.
- The main class uses composition to hold strategy objects.
- The required strategy can be selected or changed at runtime.
- It promotes composition over inheritance.
- It helps follow the Open/Closed Principle and reduces code duplication.

**Remember:** Instead of creating multiple classes for every possible combination of behaviors, create independent strategies and combine them whenever needed.