# UML Diagrams

This section covers six UML diagrams that I recently explored. Each diagram represents a different aspect of a software system, such as objects, communication, workflows, components, infrastructure, and object states.

To understand them easily, all examples are based on an **Online Shopping System**.

---

## 1. Object Diagram

### What is an Object Diagram?

An Object Diagram represents the actual objects created from classes at a particular moment in time.

A Class Diagram describes the blueprint of a class, whereas an Object Diagram shows real instances of those classes along with their attribute values.

### Example

Consider an online shopping application.

We have a `Customer` class and an `Order` class.

Actual objects could be:

```text
customer1 : Customer
--------------------
name = "Prasanna"
city = "Hyderabad"

order1 : Order
--------------------
orderId = 101
total = 1500
```

Here:
- `Customer` and `Order` are classes.
- `customer1` and `order1` are objects.
- The values represent the current data stored inside those objects.

### When do we use it?

- To represent actual instances of classes.
- To understand relationships between objects.
- To show the state of a system at a particular moment.

**Remember:** Class Diagram = Blueprint. Object Diagram = Actual objects and their values.

---

## 2. Sequence Diagram

### What is a Sequence Diagram?

A Sequence Diagram represents how different objects or components communicate with each other in a particular order over time.

It focuses on the sequence of messages exchanged between participants to complete an operation.

### Example: Placing an Online Order

Consider what happens when a customer places an order:

1. Customer requests to place an order.
2. Order Service creates the order.
3. Order Service requests Payment Service to process the payment.
4. Payment Service processes the payment.
5. Payment Service returns the payment result.
6. Order Service confirms the order to the customer.

### Mermaid Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant OrderService
    participant PaymentService

    Customer->>OrderService: Place Order
    OrderService->>PaymentService: Process Payment
    PaymentService-->>OrderService: Payment Successful
    OrderService-->>Customer: Order Confirmed
```

### Important Elements

- **Actor:** An external user or system interacting with the application.
- **Participants:** Objects or components involved in the interaction.
- **Lifelines:** Vertical dashed lines representing participants over time.
- **Messages:** Arrows representing communication between participants.
- **Activation:** A rectangle on a lifeline representing the period during which a participant is executing an operation.

**Remember:** Sequence Diagram = Who communicates with whom, and in what order?

---

## 3. Activity Diagram

### What is an Activity Diagram?

An Activity Diagram represents the workflow of a process.

It shows the sequence of activities, decisions, and different paths that can occur while completing a task.

It is similar to a flowchart.

### Example: Online Shopping Process

Consider the process of purchasing a product:

1. Start the process.
2. Select a product.
3. Add the product to the cart.
4. Proceed to checkout.
5. Make payment.
6. Check whether payment is successful.
7. If successful, confirm the order.
8. Otherwise, display payment failure.
9. End the process.

### Mermaid Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Select Product]
    B --> C[Add to Cart]
    C --> D[Make Payment]
    D --> E{Payment Successful?}
    E -->|Yes| F[Confirm Order]
    E -->|No| G[Show Payment Failed]
    F --> H([End])
    G --> H
```

### Important Elements

- **Initial Node:** Represents the starting point.
- **Activity:** Represents an action or task.
- **Decision Node:** Represents a condition with different possible paths.
- **Control Flow:** Arrows showing the order of activities.
- **Final Node:** Represents the end of the workflow.

**Remember:** Activity Diagram = What steps happen in a process?

---

## 4. Component Diagram

### What is a Component Diagram?

A Component Diagram represents the major software components or modules of an application and how they depend on or communicate with each other.

It provides a high-level view of the software architecture.

### Example: Online Shopping Application

An online shopping application can be divided into multiple components:

- **Frontend Component:** Displays the website and allows users to interact with it.
- **Authentication Component:** Handles login and registration.
- **Product Component:** Manages product information.
- **Order Component:** Handles order creation and management.
- **Payment Component:** Processes payments.
- **Database Component:** Stores application data.

### Mermaid Diagram

```mermaid
flowchart TD
    A[Frontend] --> B[Authentication]
    A --> C[Product Component]
    A --> D[Order Component]
    D --> E[Payment Component]
    B --> F[(Database)]
    C --> F
    D --> F
    E --> F
```

### When do we use it?

- To understand the high-level architecture of an application.
- To identify different software modules.
- To understand dependencies between components.
- To plan and organize large applications.

**Remember:** Component Diagram = What are the major software modules, and how are they connected?

---

## 5. Deployment Diagram

### What is a Deployment Diagram?

A Deployment Diagram represents how software is deployed on physical or virtual machines and how those machines communicate with each other.

It focuses on the hardware or execution environment where the application runs.

### Example: Online Shopping Application

An online shopping application may use the following infrastructure:

1. **Client Device:** The customer's laptop or mobile phone.
2. **Web Server:** Receives incoming requests from the client.
3. **Application Server:** Executes business logic, such as order processing and payment handling.
4. **Database Server:** Stores customer, product, and order information.

### Simple Representation

```text
Customer's Laptop
       |
       v
    Web Server
       |
       v
 Application Server
       |
       v
  Database Server
```

### When do we use it?

- To understand where an application is deployed.
- To represent servers and devices.
- To understand communication between machines.
- To plan the infrastructure required to run an application.

**Remember:** Deployment Diagram = Where does the software run, and how are the machines connected?

---

## 6. State Machine Diagram

### What is a State Machine Diagram?

A State Machine Diagram represents the different states of an object and how it moves from one state to another when an event occurs.

It focuses on the lifecycle of an individual object.

### Example: Order Lifecycle

Consider an order in an online shopping application.

An order can move through different states:

1. **Pending:** The order has been placed but is not yet confirmed.
2. **Confirmed:** The order and payment have been confirmed.
3. **Shipped:** The product has been dispatched.
4. **Delivered:** The customer has received the product.
5. **Cancelled:** The order has been cancelled before completion.

### Mermaid Diagram

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Confirmed: Payment Successful
    Pending --> Cancelled: Cancel Order
    Confirmed --> Shipped: Dispatch
    Shipped --> Delivered: Delivery Complete
    Delivered --> [*]
    Cancelled --> [*]
```

### Important Elements

- **State:** Represents the current condition of an object.
- **Transition:** Represents movement from one state to another.
- **Event:** Something that triggers a state transition.
- **Initial State:** Represents where the lifecycle begins.
- **Final State:** Represents where the lifecycle ends.

**Remember:** State Machine Diagram = What states can an object have, and what events change those states?

---

## 7. Difference Between These Diagrams

| Diagram | What does it represent? |
|---|---|
| Object Diagram | Actual objects and their values |
| Sequence Diagram | Communication between objects over time |
| Activity Diagram | Workflow and steps in a process |
| Component Diagram | Major software modules and their connections |
| Deployment Diagram | Physical or virtual infrastructure where software runs |
| State Machine Diagram | States and transitions in an object's lifecycle |

---

## 8. Important Differences to Remember

### Activity Diagram vs State Machine Diagram

These two diagrams may look similar because both use arrows and transitions, but they represent different things.

- **Activity Diagram:** Describes the flow of activities involved in completing a process.
- **State Machine Diagram:** Describes how a particular object changes its state throughout its lifecycle.

Example:

- Placing an order is a process → Activity Diagram.
- An order changing from Pending to Confirmed to Shipped → State Machine Diagram.

### Component Diagram vs Deployment Diagram

- **Component Diagram:** Describes the software modules that make up an application.
- **Deployment Diagram:** Describes where those software modules are deployed and executed.

Example:

- Authentication, Order, and Payment modules → Component Diagram.
- Web Server, Application Server, and Database Server → Deployment Diagram.

---

## Summary

UML diagrams help us understand different aspects of a software system.

- Object Diagram helps us understand actual objects.
- Sequence Diagram helps us understand communication.
- Activity Diagram helps us understand workflows.
- Component Diagram helps us understand software architecture.
- Deployment Diagram helps us understand infrastructure.
- State Machine Diagram helps us understand object lifecycles.

**My key takeaway:** Every UML diagram has a different purpose. Before drawing one, understand what information you want to represent.