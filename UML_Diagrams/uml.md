# UML (Unified Modeling Language)

> **Low-Level Design (LLD) – UML Fundamentals**
>
> Understand the system, draw its design, and then start coding.

## Contents

1. Introduction to UML
2. Types of UML Diagrams
3. Use Case Diagram
4. Class Diagram
5. Interfaces, Abstract Classes and Enums
6. Relationships in UML
7. Multiplicity
8. Object Diagram
9. Sequence Diagram
10. Activity Diagram
11. State Machine Diagram
12. Component Diagram
13. Deployment Diagram
14. UML to Database Design
15. Real-World Example: Online Shopping System
16. Important Interview Questions
17. Practice Questions
18. Summary

---

## 1. Introduction to UML

### What is UML?

UML stands for **Unified Modeling Language**.

It is a visual language used to design and understand software systems before writing code.

Instead of explaining an entire application using words, we can draw diagrams to show:

- What classes are present in an application.
- How different classes are connected.
- How users interact with the application.
- How information moves between different objects.
- How an application works internally.

### Why Do We Need UML?

Imagine you are developing an online shopping application.

Before writing code, you need to understand:

- Who will use the application?
- What features should it provide?
- What classes are required?
- How will customers place orders?
- How will payments be processed?

If you directly start coding without planning, the application can become difficult to manage.

UML helps us visualize the design before implementation.

### Benefits of UML

1. **Easy Understanding:** Diagrams make complex systems easier to understand.
2. **Better Communication:** Developers can discuss the design using common diagrams.
3. **Better Planning:** We can plan the application before writing code.
4. **Easy Maintenance:** New developers can understand an existing system more easily.
5. **Reduced Confusion:** Relationships and responsibilities become clearer.

**Remember:** UML is not a programming language. It is a way of visually representing software designs.

---

## 2. Types of UML Diagrams

UML diagrams are divided into two major categories.

1. Structural Diagrams
2. Behavioral Diagrams

### 2.1 Structural Diagrams

Structural diagrams explain the structure of an application.

They answer:

**What does the system contain?**

They represent classes, objects, components and their relationships.

Examples:

- Class Diagram
- Object Diagram
- Component Diagram
- Deployment Diagram
- Package Diagram

### 2.2 Behavioral Diagrams

Behavioral diagrams explain how an application works.

They answer:

**What happens inside the system?**

They represent workflows, user interactions, communication and changes in states.

Examples:

- Use Case Diagram
- Sequence Diagram
- Activity Diagram
- State Machine Diagram
- Communication Diagram

### Structural vs Behavioral

| Structural | Behavioral |
|---|---|
| Shows the structure of a system. | Shows the behavior of a system. |
| Focuses on classes and objects. | Focuses on activities and interactions. |
| Explains what exists. | Explains what happens. |
| Example: Class Diagram. | Example: Sequence Diagram. |

### Visual Representation

```mermaid
flowchart TD
    A["UML Diagrams"]
    A --> B["Structural Diagrams"]
    A --> C["Behavioral Diagrams"]

    B --> D["Class Diagram"]
    B --> E["Object Diagram"]
    B --> F["Component Diagram"]
    B --> G["Deployment Diagram"]

    C --> H["Use Case Diagram"]
    C --> I["Sequence Diagram"]
    C --> J["Activity Diagram"]
    C --> K["State Machine Diagram"]
```

---

## 3. Use Case Diagram

### What is a Use Case Diagram?

A Use Case Diagram shows how users interact with an application and what features they can use.

It mainly answers:

**Who can do what in the system?**

For example, in an online shopping application:

- Customer can browse products.
- Customer can place orders.
- Customer can make payments.
- Admin can manage products.

### Important Components

**1. Actor**

An actor represents someone or something that interacts with the application.

Examples:
- Customer
- Admin
- Payment Gateway

An actor can be a person or an external system.

**2. Use Case**

A use case represents a feature or action provided by the application.

Examples:
- Login
- Register
- Place Order
- Make Payment

Use case names usually begin with action words.

**3. System Boundary**

A rectangle that represents the application.

All the use cases belonging to that application are placed inside it. Actors are placed outside.

**4. Association**

A line connecting an actor and a use case.

It shows which actor uses which feature.

### Example: Online Shopping Application

```mermaid
flowchart LR
    C([Customer])
    A([Admin])

    subgraph Shop["Online Shopping System"]
        L([Login])
        B([Browse Products])
        O([Place Order])
        P([Make Payment])
        M([Manage Products])
    end

    C --- L
    C --- B
    C --- O
    O -.->|include| P
    A --- L
    A --- M
```

### Understanding the Diagram

- Customer and Admin are actors.
- Login, Browse Products, Place Order and Make Payment are use cases.
- The rectangle represents the shopping application.
- Lines show which actors use which features.
- Placing an order includes making a payment in this simplified example.

### Include vs Extend

These are two important relationships used in Use Case Diagrams.

**Include (<<include>>)**

Include represents a step that is always required as part of another use case.

Example:

Whenever a customer places an order, the application must process payment.

```mermaid
flowchart LR
    A([Place Order]) -.->|"<<include>>"| B([Make Payment])
```

**Extend (<<extend>>)**

Extend represents an optional action that happens only under certain conditions.

Example:

A customer may apply a coupon while placing an order, but applying a coupon is not compulsory.

```mermaid
flowchart LR
    A([Apply Coupon]) -.->|"<<extend>>"| B([Place Order])
```

### Include vs Extend

| Include | Extend |
|---|---|
| Mandatory behavior. | Optional or conditional behavior. |
| Always happens in the base use case. | Happens only when required. |
| Arrow points from base to included use case. | Arrow points from extending use case to base use case. |
| Example: Place Order includes Payment. | Example: Apply Coupon extends Place Order. |

**When do we use it?**

Use Case Diagrams are useful when collecting requirements and understanding what features an application should provide.

---

## 4. Class Diagram

### What is a Class Diagram?

A Class Diagram represents the structure of an application using classes.

It shows:

- Class names.
- Attributes (data).
- Methods (functions).
- Relationships between classes.

It is especially useful in Object-Oriented Programming and Low-Level Design.

### What is a Class?

A class is a blueprint used to create objects.

For example, Student is a class. Individual students are objects created from that class.

### Structure of a Class Diagram

A class is represented using a rectangle divided into three sections.

1. Class Name
2. Attributes
3. Methods

Example:

```text
+--------------------------+
|         Student          |
+--------------------------+
| - name: string           |
| - age: int               |
| - email: string          |
+--------------------------+
| + register(): void       |
| + view_profile(): void   |
+--------------------------+
```

### Understanding the Symbols

| Symbol | Meaning | Explanation |
|---|---|---|
| + | Public | Can be accessed from outside the class. |
| - | Private | Intended to be accessed only inside the class. |
| # | Protected | Intended for the class and its subclasses. |
| ~ | Package | Accessible within the same package. |

### Attributes and Methods

**Attributes:** Variables that store information about an object.

Example:
- name
- age
- email

**Methods:** Functions that describe what an object can do.

Example:
- register()
- login()
- display_details()

### Example in Python

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def display_details(self):
        print(self.name, self.age)
```

Here:

- Student is the class.
- name and age are attributes.
- display_details() is a method.

### UML Representation

```mermaid
classDiagram
    class Student {
        +name: str
        +age: int
        +display_details()
    }
```

**When do we use it?**

When designing classes, understanding their responsibilities and planning relationships between different objects.

---

## 5. Interfaces, Abstract Classes and Enums

These are additional elements that can be represented in Class Diagrams.

### 5.1 Interface

An interface defines a set of methods that a class is expected to implement.

It acts like a contract.

For example, consider a Payment interface.

Different payment methods must provide their own payment implementation.

```mermaid
classDiagram
    class Payment {
        <<interface>>
        +pay(amount)
    }

    class UpiPayment {
        +pay(amount)
    }

    class CardPayment {
        +pay(amount)
    }

    Payment <|.. UpiPayment
    Payment <|.. CardPayment
```

Here:

- Payment defines the required operation.
- UpiPayment implements the operation.
- CardPayment also implements the operation.

### 5.2 Abstract Class

An abstract class is a class that cannot be directly instantiated.

It can contain common attributes and methods, along with methods that child classes must implement.

Example:

```python
from abc import ABC, abstractmethod

class Animal(ABC):

    @abstractmethod
    def sound(self):
        pass
```

A child class provides the implementation:

```python
class Dog(Animal):

    def sound(self):
        print("Bark")
```

**Remember:** An abstract class provides a common base for related classes.

### 5.3 Enum

An Enum (Enumeration) represents a fixed set of named values.

Example: An order can have only certain predefined statuses.

```python
from enum import Enum

class OrderStatus(Enum):
    PENDING = 1
    CONFIRMED = 2
    SHIPPED = 3
    DELIVERED = 4
```

### UML Representation

```mermaid
classDiagram
    class OrderStatus {
        <<enumeration>>
        PENDING
        CONFIRMED
        SHIPPED
        DELIVERED
    }
```

---

## 6. Relationships in UML

Relationships explain how different classes are connected to each other.

There are six important relationships to understand.

1. Association
2. Aggregation
3. Composition
4. Inheritance (Generalization)
5. Dependency
6. Realization

### 6.1 Association

Association represents a general connection between two classes.

Example:

A Teacher teaches Students.

```mermaid
classDiagram
    Teacher --> Student : teaches
```

Explanation:

- Teacher and Student are separate classes.
- They are connected through a teaching relationship.
- Both can exist independently.

**Notation:** Solid line.

### 6.2 Aggregation

Aggregation represents a weak HAS-A relationship.

It means one class contains or groups objects of another class, but those objects can exist independently.

Example:

A Department has Teachers.

Even if the department is removed, teachers can still exist.

```mermaid
classDiagram
    Department o-- Teacher : has
```

**Notation:** Hollow diamond.

**Remember:** The part can exist without the whole.

### 6.3 Composition

Composition represents a strong HAS-A relationship.

The contained object depends on the whole for its lifecycle in the modeled design.

Example:

A House contains Rooms.

In this model, when the house is destroyed, its rooms are also destroyed as parts of that house.

```mermaid
classDiagram
    House *-- Room : contains
```

**Notation:** Filled diamond.

**Remember:** The part's lifecycle depends on the whole.

### Aggregation vs Composition

| Aggregation | Composition |
|---|---|
| Weak relationship. | Strong relationship. |
| Part can exist independently. | Part depends on the whole. |
| Hollow diamond. | Filled diamond. |
| Example: Department and Teacher. | Example: House and Room. |

### 6.4 Inheritance (Generalization)

Inheritance represents an IS-A relationship.

One class inherits properties and methods from another class.

Example:

A Dog is an Animal.

```mermaid
classDiagram
    Animal <|-- Dog
    Animal <|-- Cat
```

Here:

- Animal is the parent class.
- Dog and Cat are child classes.
- Both inherit from Animal.

Python example:

```python
class Animal:
    def eat(self):
        print("Eating")


class Dog(Animal):
    def bark(self):
        print("Barking")
```

**Notation:** Solid line with a hollow triangle pointing towards the parent class.

### 6.5 Dependency

Dependency represents a relationship where one class temporarily uses another class.

Example:

An OrderService uses a Logger to display or record messages.

```mermaid
classDiagram
    OrderService ..> Logger : uses
```

Python example:

```python
class Logger:
    def log(self, message):
        print(message)


class OrderService:
    def place_order(self, logger):
        logger.log("Order placed")
```

Here, Logger is passed to a method and used temporarily.

**Notation:** Dashed arrow.

### 6.6 Realization

Realization represents a relationship where a class implements an interface.

Example:

A UpiPayment class implements the Payment interface.

```mermaid
classDiagram
    Payment <|.. UpiPayment
```

**Notation:** Dashed line with a hollow triangle pointing towards the interface.

### All Six Relationships Together

```mermaid
classDiagram
    Animal <|-- Dog : Inheritance
    Payment <|.. UpiPayment : Realization
    Teacher --> Student : Association
    Department o-- Teacher : Aggregation
    House *-- Room : Composition
    OrderService ..> Logger : Dependency
```

### Quick Revision

| Relationship | Easy way to remember |
|---|---|
| Association | Connected to |
| Aggregation | Weak HAS-A |
| Composition | Strong HAS-A |
| Inheritance | IS-A |
| Dependency | Uses temporarily |
| Realization | Implements an interface |

**Important:** Aggregation and composition are not the same as inheritance. A Car is not an Engine; it has an Engine.

---

## 7. Multiplicity

### What is Multiplicity?

Multiplicity tells us how many objects can participate in a relationship.

It is written near the ends of the connecting lines in a Class Diagram.

### Common Multiplicity Symbols

| Symbol | Meaning |
|---|---|
| 1 | Exactly one |
| 0..1 | Zero or one |
| 0..* | Zero or many |
| * | Zero or many |
| 1..* | One or many |

### Example

A customer can place multiple orders.

```mermaid
classDiagram
    Customer "1" --> "0..*" Order : places
```

Explanation:

- One Customer can place zero or more Orders.
- Each Order belongs to exactly one Customer in this example.

Another example:

A Student can enroll in multiple Courses, and a Course can have multiple Students.

```mermaid
classDiagram
    Student "0..*" --> "0..*" Course : enrolls in
```

**When do we use multiplicity?**

When we need to specify how many objects can be connected through a relationship.

---

## 8. Object Diagram

### What is an Object Diagram?

An Object Diagram represents actual objects created from classes at a particular moment.

Remember:

- Class Diagram shows the blueprint.
- Object Diagram shows actual instances of that blueprint.

Example:

Consider a Student class.

```text
Student
----------------
name
age
```

We can create multiple objects from it.

```text
student1 : Student
------------------
name = "Prasanna"
age = 19

student2 : Student
------------------
name = "Anu"
age = 20
```

### UML Representation

```mermaid
flowchart TD
    A["student1 : Student<br/>name = Prasanna<br/>age = 19"]
    B["student2 : Student<br/>name = Anu<br/>age = 20"]
```

### Class Diagram vs Object Diagram

| Class Diagram | Object Diagram |
|---|---|
| Represents classes. | Represents objects. |
| Shows the general structure. | Shows actual values. |
| Acts as a blueprint. | Shows instances of the blueprint. |

**When do we use it?**

When we want to understand how actual objects and their values are connected at a specific point in time.

---

## 9. Sequence Diagram

### What is a Sequence Diagram?

A Sequence Diagram shows how different objects or components communicate with each other in a particular order.

It mainly focuses on the order of messages exchanged over time.

### Important Components

**1. Actor:** The user or external entity interacting with the system.

**2. Participants:** Objects or components involved in the process.

**3. Lifeline:** A vertical dashed line showing the participant's existence during the interaction.

**4. Messages:** Arrows representing communication between participants.

**5. Activation Bar:** A narrow rectangle showing when a participant is performing an operation.

### Example: Login Process

```mermaid
sequenceDiagram
    actor User
    participant UI as Login Page
    participant Auth as Authentication Service
    participant DB as Database

    User->>UI: Enter credentials
    UI->>Auth: Send login details
    Auth->>DB: Verify credentials
    DB-->>Auth: Return result
    Auth-->>UI: Login status
    UI-->>User: Display result
```

### Understanding the Flow

1. User enters username and password.
2. Login page sends the details to the authentication service.
3. Authentication service checks the database.
4. Database returns the result.
5. Authentication service sends the login status.
6. Login page displays the result.

### Common Message Types

- Synchronous: Sender waits for the operation to finish.
- Asynchronous: Sender does not wait for completion.
- Return Message: Represents the response from another participant.
- Self Message: An object calls one of its own operations.

**When do we use it?**

When designing API interactions, login processes, payment flows and communication between objects.

---

## 10. Activity Diagram

### What is an Activity Diagram?

An Activity Diagram represents the workflow of a process.

It shows the different steps involved in completing a task, including decisions and possible paths.

Think of it as a flowchart with UML-specific symbols.

### Important Symbols

| Symbol | Meaning |
|---|---|
| Filled circle | Starting point |
| Rounded rectangle | Activity or action |
| Diamond | Decision or merge |
| Arrow | Direction of flow |
| Thick bar | Fork or Join (parallel activities) |
| Final node | Ending point |

### Example: Online Order Process

```mermaid
flowchart TD
    A([Start]) --> B[Select Products]
    B --> C[Add to Cart]
    C --> D[Checkout]
    D --> E[Make Payment]
    E --> F{Payment Successful?}
    F -->|Yes| G[Confirm Order]
    F -->|No| H[Retry Payment]
    H --> E
    G --> I[Send Confirmation]
    I --> J([End])
```

### Understanding the Flow

1. Customer selects products.
2. Products are added to the cart.
3. Customer proceeds to checkout.
4. Payment is processed.
5. If payment succeeds, the order is confirmed.
6. If payment fails, the customer can retry.
7. Confirmation is sent.

**When do we use it?**

When explaining workflows, business processes and decision-making steps.

---

## 11. State Machine Diagram

### What is a State Machine Diagram?

A State Machine Diagram shows the different states of an object and how it moves from one state to another.

A state represents the current condition of an object.

A transition happens when an event causes the object to change its state.

### Example: Order Management System

An order can have different states:

- Pending
- Confirmed
- Shipped
- Delivered
- Cancelled

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Confirmed: Payment successful
    Pending --> Cancelled: Cancel order
    Confirmed --> Shipped: Dispatch order
    Shipped --> Delivered: Delivery successful
    Delivered --> [*]
    Cancelled --> [*]
```

### Understanding the Flow

- Initially, the order is Pending.
- After successful payment, it becomes Confirmed.
- Once dispatched, it becomes Shipped.
- After delivery, it becomes Delivered.
- An order can also be Cancelled before confirmation in this example.

### Activity Diagram vs State Machine Diagram

| Activity Diagram | State Machine Diagram |
|---|---|
| Shows steps in a process. | Shows states of an object. |
| Focuses on workflow. | Focuses on state changes. |
| Example: Order placement steps. | Example: Order status lifecycle. |

**When do we use it?**

When an object has different states and its behavior depends on its current state.

Examples: Orders, ATM machines, traffic lights and booking systems.

---

## 12. Component Diagram

### What is a Component Diagram?

A Component Diagram shows the major software modules of an application and how they depend on one another.

A component is a separate part of an application responsible for a particular functionality.

### Example: E-commerce Application

Consider an application with the following components:

- Authentication
- Product Management
- Order Management
- Payment Processing
- Database

```mermaid
flowchart TD
    UI[Frontend]
    AUTH[Authentication Component]
    PRODUCT[Product Component]
    ORDER[Order Component]
    PAYMENT[Payment Component]
    DB[(Database)]

    UI --> AUTH
    UI --> PRODUCT
    UI --> ORDER
    ORDER --> PAYMENT
    ORDER --> DB
    PAYMENT --> DB
```

### Understanding the Diagram

- Frontend communicates with different components.
- Authentication handles login and registration.
- Product Component manages products.
- Order Component manages customer orders.
- Payment Component processes payments.
- Database stores application information.

**When do we use it?**

When planning application architecture and understanding how different modules depend on each other.

---

## 13. Deployment Diagram

### What is a Deployment Diagram?

A Deployment Diagram shows where an application is physically or virtually deployed.

It represents the hardware devices, servers and environments where the software runs.

### Important Components

**1. Node:** Represents a device or computing environment.

Examples:
- Laptop
- Mobile
- Application Server
- Database Server

**2. Artifact:** Represents a software file or application package deployed on a node.

Examples:
- JAR file
- Executable file
- Application package

**3. Communication Path:** Shows how different nodes communicate.

### Example: Web Application

```mermaid
flowchart TD
    U[User Device]
    W[Web Server]
    A[Application Server]
    D[(Database Server)]

    U -->|HTTPS| W
    W --> A
    A -->|SQL| D
```

### Understanding the Diagram

1. User accesses the application through a browser.
2. Web Server receives the request.
3. Application Server processes the request.
4. Database Server stores and retrieves information.

**When do we use it?**

When planning server architecture, cloud deployment and communication between different environments.

---

## 14. UML to Database Design

UML Class Diagrams can help us plan database tables.

The main idea is:

- Classes can represent entities.
- Attributes can become table columns.
- Relationships help us decide where foreign keys should be placed.

### Example: Student and Course

A student can enroll in multiple courses.

A course can have multiple students.

This is called a Many-to-Many relationship.

### Understanding Database Relationships

**1. One-to-One (1:1)**

One user has one profile.

**2. One-to-Many (1:M)**

One customer can place multiple orders.

**3. Many-to-Many (M:M)**

Multiple students can enroll in multiple courses.

### How Are These Represented in a Database?

| Relationship | Database Implementation |
|---|---|
| One-to-One | Foreign key with a uniqueness constraint |
| One-to-Many | Foreign key on the many side |
| Many-to-Many | Separate junction or join table |

### Many-to-Many Example

Instead of storing multiple course IDs inside one Student record, we create a separate table.

```mermaid
erDiagram
    STUDENT ||--o{ ENROLLMENT : has
    COURSE ||--o{ ENROLLMENT : includes

    STUDENT {
        int student_id PK
        string name
    }

    COURSE {
        int course_id PK
        string course_name
    }

    ENROLLMENT {
        int student_id FK
        int course_id FK
    }
```

Here:

- Student stores student details.
- Course stores course details.
- Enrollment connects students and courses.

**Remember:** A Many-to-Many relationship is usually implemented using a separate join table.

---

## 15. Real-World Example: Online Shopping System

Let's bring everything together.

Imagine we are designing an online shopping application.

### 15.1 Identify the Classes

First, identify the main entities:

- Customer
- Product
- Order
- Payment

These become our candidate classes.

### 15.2 Class Diagram

```mermaid
classDiagram
    class Customer {
        +customer_id: int
        +name: str
        +login()
        +place_order()
    }

    class Product {
        +product_id: int
        +name: str
        +price: float
    }

    class Order {
        +order_id: int
        +status: str
        +create_order()
        +cancel_order()
    }

    class Payment {
        +payment_id: int
        +amount: float
        +process_payment()
    }

    Customer "1" --> "0..*" Order : places
    Order "1" --> "1..*" Product : contains
    Order "1" --> "1" Payment : has
```

### 15.3 Use Case Diagram

Shows what customers and administrators can do.

```mermaid
flowchart LR
    C([Customer])
    A([Admin])

    subgraph Shop["Shopping Application"]
        B([Browse Products])
        O([Place Order])
        T([Track Order])
        M([Manage Products])
    end

    C --- B
    C --- O
    C --- T
    A --- M
```

### 15.4 Sequence Diagram

Shows how an order is placed.

```mermaid
sequenceDiagram
    actor Customer
    participant App
    participant OrderService
    participant PaymentService
    participant DB as Database

    Customer->>App: Place order
    App->>OrderService: Create order
    OrderService->>PaymentService: Process payment
    PaymentService-->>OrderService: Payment successful
    OrderService->>DB: Save order
    DB-->>OrderService: Confirmation
    OrderService-->>App: Order created
    App-->>Customer: Display confirmation
```

### 15.5 Activity Diagram

Shows the order placement workflow.

```mermaid
flowchart TD
    A([Start]) --> B[Select Products]
    B --> C[Add to Cart]
    C --> D[Checkout]
    D --> E[Make Payment]
    E --> F{Payment Successful?}
    F -->|Yes| G[Confirm Order]
    F -->|No| H[Retry Payment]
    H --> E
    G --> I([End])
```

### 15.6 State Machine Diagram

Shows the different states of an order.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Confirmed: Payment Successful
    Confirmed --> Shipped
    Shipped --> Delivered
    Delivered --> [*]
    Pending --> Cancelled
    Cancelled --> [*]
```

**Important:** Each diagram shows a different view of the same application. Together, they help us understand the complete system.

---

## 16. Important Interview Questions

**1. What is UML?**

UML stands for Unified Modeling Language. It is a visual language used to design and understand software systems.

**2. What are the two main categories of UML diagrams?**

Structural and Behavioral diagrams.

**3. What is the difference between Structural and Behavioral diagrams?**

Structural diagrams represent the structure of an application, while Behavioral diagrams represent how the application works.

**4. What is a Use Case Diagram?**

It shows the actors interacting with the system and the functionalities they can access.

**5. What is a Class Diagram?**

It represents classes, attributes, methods and relationships between classes.

**6. What is the difference between a Class Diagram and an Object Diagram?**

A Class Diagram represents a blueprint, whereas an Object Diagram represents actual instances of that blueprint.

**7. What is the difference between Aggregation and Composition?**

Aggregation represents weak ownership, where the part can exist independently. Composition represents strong ownership, where the part's lifecycle depends on the whole.

**8. What is Inheritance?**

Inheritance allows a child class to acquire attributes and methods from a parent class.

**9. What is Dependency?**

Dependency represents a relationship where one class temporarily uses another class.

**10. What is Realization?**

Realization represents a class implementing an interface.

**11. What is a Sequence Diagram?**

It represents the order of communication between different participants.

**12. What is an Activity Diagram?**

It represents the workflow and steps involved in completing a process.

**13. What is a State Machine Diagram?**

It represents the different states of an object and the transitions between them.

**14. What is Multiplicity?**

Multiplicity specifies how many objects can participate in a relationship.

**15. Is UML a programming language?**

No. UML is a visual modeling language used to design and document software systems.

---

## 17. Practice Questions

Try drawing these diagrams yourself.

### Practice 1: Library Management System

A library has students, faculty members and books.

- Students can borrow books.
- Faculty members can borrow books.
- Admin can manage books.

**Task:** Create a Use Case Diagram.

### Practice 2: Student Management System

A student has a name, email and roll number.

A student can enroll in multiple courses.

**Task:** Create a Class Diagram with the correct relationship and multiplicity.

### Practice 3: ATM Machine

An ATM allows users to:

- Insert a card.
- Enter a PIN.
- Check balance.
- Withdraw money.
- Print a receipt.

**Task:** Create an Activity Diagram.

### Practice 4: Online Payment

A customer places an order and makes payment through a payment gateway.

**Task:** Create a Sequence Diagram showing communication between the customer, application, payment service and database.

### Practice 5: Order Management

An order moves through these states:

Pending → Confirmed → Shipped → Delivered.

An order can also be cancelled.

**Task:** Create a State Machine Diagram.

---

## 18. Summary

| Concept | Remember |
|---|---|
| UML | Visual language for software design |
| Structural Diagrams | What exists in a system? |
| Behavioral Diagrams | What happens in a system? |
| Use Case Diagram | Who can do what? |
| Class Diagram | What classes exist? |
| Object Diagram | What objects exist? |
| Sequence Diagram | Who communicates and in what order? |
| Activity Diagram | What steps happen in a process? |
| State Machine Diagram | What states can an object enter? |
| Component Diagram | What software modules exist? |
| Deployment Diagram | Where does the software run? |
| Association | General connection |
| Aggregation | Weak HAS-A |
| Composition | Strong HAS-A |
| Inheritance | IS-A |
| Dependency | Temporary usage |
| Realization | Interface implementation |
| Multiplicity | How many objects are connected? |

### Final Takeaway

UML helps us think about the design of an application before writing code.

When developing a software system:

1. Understand the requirements.
2. Identify the main entities and functionalities.
3. Draw the appropriate UML diagrams.
4. Understand the relationships between components.
5. Start implementing the design using code.

**Don't memorize every diagram. Understand what problem each diagram solves and when to use it.**