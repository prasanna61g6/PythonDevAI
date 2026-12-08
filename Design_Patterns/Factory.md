# Factory Design Pattern

## 1. What is the Factory Design Pattern?

The **Factory Design Pattern** is a creational design pattern that provides an interface for creating objects without exposing the object creation logic to the client.

Instead of allowing client classes to create objects directly, we introduce a separate **Factory Class** that is responsible for creating and returning the required objects.

The client only tells the factory what type of object it needs. The factory handles the actual creation process.

### Real-World Example: Food Delivery Application

Consider a food delivery application like Swiggy or Zomato.

Whenever an order is placed, the application needs to send a notification to the customer. Notifications can be delivered through different channels:

- Email Notification
- SMS Notification
- Push Notification

Instead of making the order service responsible for creating every notification object, we can use a Notification Factory to handle object creation.

This makes the application easier to maintain and extend.

---

## 2. Understanding the Problem: Tight Coupling

Imagine we initially support only email and SMS notifications.

We might create notification objects directly inside the Order Service.

### Java – Without Factory Pattern

```java
class EmailNotification {
    public void send() {
        System.out.println("Sending Email Notification");
    }
}

class SMSNotification {
    public void send() {
        System.out.println("Sending SMS Notification");
    }
}

class OrderService {
    public void placeOrder(String notificationType) {

        if (notificationType.equals("email")) {
            EmailNotification email = new EmailNotification();
            email.send();
        }
        else if (notificationType.equals("sms")) {
            SMSNotification sms = new SMSNotification();
            sms.send();
        }
    }
}
```

### Python – Without Factory Pattern

```python
class EmailNotification:
    def send(self):
        print("Sending Email Notification")


class SMSNotification:
    def send(self):
        print("Sending SMS Notification")


class OrderService:
    def place_order(self, notification_type):

        if notification_type == "email":
            notification = EmailNotification()
            notification.send()

        elif notification_type == "sms":
            notification = SMSNotification()
            notification.send()
```

### What is wrong with this approach?

There are several problems:

1. **Tight Coupling:** OrderService directly depends on the concrete notification classes.
2. **Code Modification:** Whenever we introduce a new notification type, we must modify the OrderService class.
3. **Code Duplication:** If multiple services need notifications, each service may repeat the same object creation logic.
4. **Poor Maintainability:** As the application grows, the client classes become larger and harder to manage.

For example, if we introduce WhatsApp notifications, we need to modify the OrderService again.

We need a better way to manage object creation.

---

## 3. Introducing an Interface

The first step is to create a common interface for all notification types.

Every notification class must implement the same `send()` method.

This allows the client to work with notifications without knowing their exact implementation.

### Java – Notification Interface

```java
interface Notification {
    void send();
}
```

Now, different notification classes implement this interface.

```java
class EmailNotification implements Notification {

    public void send() {
        System.out.println("Sending Email Notification");
    }
}

class SMSNotification implements Notification {

    public void send() {
        System.out.println("Sending SMS Notification");
    }
}

class PushNotification implements Notification {

    public void send() {
        System.out.println("Sending Push Notification");
    }
}
```

### Python – Notification Base Class

Python does not have interfaces in the same way Java does. We can use an Abstract Base Class to achieve a similar design.

```python
from abc import ABC, abstractmethod


class Notification(ABC):

    @abstractmethod
    def send(self):
        pass
```

Now, different notification classes inherit from the base class.

```python
class EmailNotification(Notification):

    def send(self):
        print("Sending Email Notification")


class SMSNotification(Notification):

    def send(self):
        print("Sending SMS Notification")


class PushNotification(Notification):

    def send(self):
        print("Sending Push Notification")
```

Now, all notification classes follow a common contract.

However, we still need to separate object creation from the client classes.

That is where the Factory Pattern comes in.

---

## 4. Implementing the Factory Pattern

We introduce a separate class called `NotificationFactory`.

Its responsibility is to create the required notification object based on the type requested by the client.

The client does not need to know which concrete class is being instantiated.

### Java – Notification Factory

```java
class NotificationFactory {

    public static Notification createNotification(String type) {

        if (type.equalsIgnoreCase("email")) {
            return new EmailNotification();
        }

        else if (type.equalsIgnoreCase("sms")) {
            return new SMSNotification();
        }

        else if (type.equalsIgnoreCase("push")) {
            return new PushNotification();
        }

        else {
            throw new IllegalArgumentException(
                "Invalid notification type: " + type
            );
        }
    }
}
```

### Python – Notification Factory

```python
class NotificationFactory:

    @staticmethod
    def create_notification(notification_type):

        if notification_type.lower() == "email":
            return EmailNotification()

        elif notification_type.lower() == "sms":
            return SMSNotification()

        elif notification_type.lower() == "push":
            return PushNotification()

        else:
            raise ValueError(
                f"Invalid notification type: {notification_type}"
            )
```

### What does the Factory do?

1. Receives the requested notification type.
2. Checks which notification object is required.
3. Creates the corresponding object.
4. Returns the created object to the client.
5. Handles invalid notification types.

Notice that the factory is responsible for object creation, while each notification class is responsible for sending its notification.

This separation makes the code cleaner.

---

## 5. Using the Factory in the Client Class

Now, the OrderService does not create notification objects directly.

Instead, it requests the required object from the NotificationFactory.

### Java – Order Service

```java
class OrderService {

    public void placeOrder(String notificationType) {

        Notification notification =
            NotificationFactory.createNotification(notificationType);

        notification.send();
    }
}
```

### Python – Order Service

```python
class OrderService:

    def place_order(self, notification_type):

        notification = NotificationFactory.create_notification(
            notification_type
        )

        notification.send()
```

### Executing the Application

**Java**

```java
public class Main {

    public static void main(String[] args) {

        OrderService orderService = new OrderService();

        orderService.placeOrder("email");
        orderService.placeOrder("sms");
        orderService.placeOrder("push");
    }
}
```

**Python**

```python
order_service = OrderService()

order_service.place_order("email")
order_service.place_order("sms")
order_service.place_order("push")
```

### Output

```text
Sending Email Notification
Sending SMS Notification
Sending Push Notification
```

The client only specifies the notification type. The factory takes care of creating the appropriate object.

---

## 6. Creating Multiple Notification Objects

Sometimes, an application may need to send notifications through multiple channels.

For example, after placing an order, we may want to notify the customer through both email and SMS.

We can request multiple notification objects from the factory and store them in a collection.

### Java

```java
import java.util.ArrayList;
import java.util.List;

class OrderService {

    public void placeOrder(List<String> notificationTypes) {

        List<Notification> notifications = new ArrayList<>();

        for (String type : notificationTypes) {

            Notification notification =
                NotificationFactory.createNotification(type);

            notifications.add(notification);
        }

        for (Notification notification : notifications) {
            notification.send();
        }
    }
}
```

**Usage:**

```java
import java.util.Arrays;

public class Main {

    public static void main(String[] args) {

        OrderService orderService = new OrderService();

        orderService.placeOrder(
            Arrays.asList("email", "sms", "push")
        );
    }
}
```

### Python

```python
class OrderService:

    def place_order(self, notification_types):

        notifications = []

        for notification_type in notification_types:

            notification = NotificationFactory.create_notification(
                notification_type
            )

            notifications.append(notification)

        for notification in notifications:
            notification.send()
```

**Usage:**

```python
order_service = OrderService()

order_service.place_order(["email", "sms", "push"])
```

### Output

```text
Sending Email Notification
Sending SMS Notification
Sending Push Notification
```

Using a collection allows us to dynamically create and manage multiple notification objects.

---

## 7. How Does the Factory Pattern Work?

The overall flow can be understood as follows:

```text
          Client
            |
            | Requests notification
            | (Email / SMS / Push)
            v
    Notification Factory
            |
            | Checks requested type
            |
      +-----+-----+
      |     |     |
      v     v     v
    Email  SMS   Push
      |     |     |
      v     v     v
   Notification Objects
            |
            v
       Common Interface
            |
            v
       Send Notification
```

The important point is that the client communicates with the factory instead of directly creating concrete objects.

---

## 8. Advantages of the Factory Pattern

1. **Encapsulation:** Object creation logic is hidden inside the factory.
2. **Loose Coupling:** Client classes depend on a common interface rather than concrete implementations.
3. **Code Reusability:** Multiple services can use the same factory.
4. **Maintainability:** Object creation logic is centralized in one place.
5. **Extensibility:** New notification types can be introduced without rewriting the object creation logic in every client.
6. **Separation of Concerns:** The factory handles object creation, while notification classes handle notification delivery.

**Important:** Adding a new notification type still requires adding its implementation and registering its creation logic in this basic factory. The benefit is that client classes do not need to be modified.

---

## 9. When Should We Use the Factory Pattern?

The Factory Pattern is useful when:

- A system needs to create different types of objects based on input.
- Object creation logic is becoming complex.
- Multiple classes are creating the same types of objects.
- We want to hide implementation details from client classes.
- We expect new object types to be introduced in the future.

**Examples:**
- Notification systems (Email, SMS, Push).
- Payment gateways (UPI, Credit Card, Debit Card).
- Database connection creation.
- Different types of document exporters (PDF, Word, Excel).
- Different types of vehicles in a vehicle management system.

---

## 10. Key Takeaway

The Factory Design Pattern centralizes object creation in a separate factory class.

Instead of creating objects directly, the client requests the required object from the factory.

This reduces tight coupling, avoids repeated object creation logic across client classes, and makes the application easier to maintain.

**Remember the core idea:**

*The client decides what type of object it needs, and the factory decides how to create it.*

The goal is not to memorize the code but to understand why object creation should be separated from the classes that use those objects.