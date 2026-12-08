# Builder Design Pattern

## 1. What is the Builder Design Pattern?

The **Builder Design Pattern** is a creational design pattern used to create complex objects step by step instead of passing all the required and optional values through a single constructor.

It makes object creation more readable, flexible, and easier to maintain, especially when a class contains multiple fields, some of which are optional.

**Real-world example:**

Imagine creating a food delivery order. An order might contain:

- Customer name
- Food item
- Quantity
- Delivery address
- Coupon code
- Special instructions

Not every order needs a coupon code or special instructions.

Instead of passing all these values into a constructor, we can create an object step by step using a Builder.

## 2. Understanding the Problem Without Builder

Let's consider a food delivery application.

Initially, our `Order` class contains three fields: customer name, food item, and quantity.

### Java

```java
class Order {
    String customerName;
    String foodItem;
    int quantity;

    Order(String customerName, String foodItem, int quantity) {
        this.customerName = customerName;
        this.foodItem = foodItem;
        this.quantity = quantity;
    }
}
```

Creating an object:

```java
Order order = new Order("Prasanna", "Pizza", 2);
```

### Python

```python
class Order:
    def __init__(self, customer_name, food_item, quantity):
        self.customer_name = customer_name
        self.food_item = food_item
        self.quantity = quantity
```

Creating an object:

```python
order = Order("Prasanna", "Pizza", 2)
```

This works perfectly.

But as the application grows, we receive new requirements. We need to add delivery address, coupon code, and special instructions.

Now we have to modify our constructor.

### Java

```java
Order(String customerName, String foodItem,
      int quantity, String address,
      String couponCode, String instructions) {
    // Initialization
}
```

### Python

```python
def __init__(self, customer_name, food_item, quantity,
             address, coupon_code, instructions):
    # Initialization
```

### Problems with this approach

**1. Backward compatibility**

Existing parts of the application still call the old constructor. Changing the constructor can break those existing clients.

**2. Passing null or None values**

Suppose a customer doesn't have a coupon code.

Java:

```java
Order order = new Order(
    "Prasanna", "Pizza", 2,
    "Hyderabad", null, null
);
```

Python:

```python
order = Order(
    "Prasanna", "Pizza", 2,
    "Hyderabad", None, None
)
```

This makes the code difficult to read and understand.

**3. Multiple overloaded constructors**

In Java, we might try creating separate constructors for different combinations of fields.

But as the number of optional fields increases, the number of constructors becomes difficult to manage.

Python doesn't support traditional constructor overloading in the same way as Java, so we might end up using default arguments or other workarounds.

This is where the Builder Pattern helps.

## 3. How Does Builder Solve This Problem?

Instead of directly creating an object using multiple constructor parameters, we introduce a separate Builder.

The Builder is responsible for collecting the values step by step.

Once all the required values are provided, it creates the final object using a `build()` method.

The process is:

1. Create a Builder object.
2. Set values using setter methods.
3. Call the `build()` method.
4. The final object is created and returned.

## 4. Implementing Builder Pattern in Java

Let's implement the pattern using our Order example.

### Step 1: Create the Order class

First, define all the fields required for our Order object.

```java
class Order {
    private String customerName;
    private String foodItem;
    private int quantity;
    private String address;
    private String couponCode;
    private String instructions;
}
```

### Step 2: Create a Builder class

Inside the Order class, create a static nested class called `OrderBuilder`.

A static nested class allows us to create a Builder object without first creating an Order object.

```java
static class OrderBuilder {
    private String customerName;
    private String foodItem;
    private int quantity;
    private String address;
    private String couponCode;
    private String instructions;
}
```

The Builder maintains its own copies of the values while we construct the object.

### Step 3: Create setter methods

Each setter should return the current Builder object using `this`.

```java
public OrderBuilder setCustomerName(String name) {
    this.customerName = name;
    return this;
}

public OrderBuilder setFoodItem(String item) {
    this.foodItem = item;
    return this;
}

public OrderBuilder setQuantity(int quantity) {
    this.quantity = quantity;
    return this;
}

public OrderBuilder setAddress(String address) {
    this.address = address;
    return this;
}

public OrderBuilder setCouponCode(String coupon) {
    this.couponCode = coupon;
    return this;
}

public OrderBuilder setInstructions(String instructions) {
    this.instructions = instructions;
    return this;
}
```

**Why do we return `this`?**

`this` refers to the current Builder object.

Returning it allows us to call multiple methods on the same object without creating a new Builder every time.

This is called **Method Chaining**.

Example:

```java
builder.setCustomerName("Prasanna")
       .setFoodItem("Pizza")
       .setQuantity(2);
```

### Step 4: Create a private constructor

Now create a constructor inside the Order class that accepts an OrderBuilder object.

```java
private Order(OrderBuilder builder) {
    this.customerName = builder.customerName;
    this.foodItem = builder.foodItem;
    this.quantity = builder.quantity;
    this.address = builder.address;
    this.couponCode = builder.couponCode;
    this.instructions = builder.instructions;
}
```

We pass only one object (`OrderBuilder`) instead of passing multiple parameters.

**Why private?**

We don't want clients to create Order objects directly using the constructor. We want object creation to happen through the Builder.

### Step 5: Create the build() method

Inside the Builder class, create a method called `build()`.

```java
public Order build() {
    return new Order(this);
}
```

Here, `this` refers to the current OrderBuilder object. It passes the Builder to the private Order constructor, which initializes and returns the final Order object.

### Step 6: Complete Java Implementation

```java
class Order {

    private String customerName;
    private String foodItem;
    private int quantity;
    private String address;
    private String couponCode;
    private String instructions;

    private Order(OrderBuilder builder) {
        this.customerName = builder.customerName;
        this.foodItem = builder.foodItem;
        this.quantity = builder.quantity;
        this.address = builder.address;
        this.couponCode = builder.couponCode;
        this.instructions = builder.instructions;
    }

    static class OrderBuilder {

        private String customerName;
        private String foodItem;
        private int quantity;
        private String address;
        private String couponCode;
        private String instructions;

        public OrderBuilder setCustomerName(String name) {
            this.customerName = name;
            return this;
        }

        public OrderBuilder setFoodItem(String item) {
            this.foodItem = item;
            return this;
        }

        public OrderBuilder setQuantity(int quantity) {
            this.quantity = quantity;
            return this;
        }

        public OrderBuilder setAddress(String address) {
            this.address = address;
            return this;
        }

        public OrderBuilder setCouponCode(String coupon) {
            this.couponCode = coupon;
            return this;
        }

        public OrderBuilder setInstructions(String instructions) {
            this.instructions = instructions;
            return this;
        }

        public Order build() {
            return new Order(this);
        }
    }
}
```

### Creating objects using Builder

**Customer 1: Places a normal order**

```java
Order order1 = new Order.OrderBuilder()
        .setCustomerName("Prasanna")
        .setFoodItem("Pizza")
        .setQuantity(2)
        .setAddress("Hyderabad")
        .build();
```

**Customer 2: Places an order with a coupon**

```java
Order order2 = new Order.OrderBuilder()
        .setCustomerName("Anu")
        .setFoodItem("Burger")
        .setQuantity(1)
        .setCouponCode("SAVE20")
        .build();
```

Notice that we don't need to provide every field. Fields that are not provided retain their default values, such as `null` for reference types and `0` for integers.

## 5. Implementing Builder Pattern in Python

Python doesn't require us to create a separate nested class in the same way as Java. However, we can implement the same Builder concept using a separate class.

Let's build the same Order object.

### Step 1: Create the Order class

Define all the fields required for our Order object.

```python
class Order:

    def __init__(self, builder):
        self.customer_name = builder.customer_name
        self.food_item = builder.food_item
        self.quantity = builder.quantity
        self.address = builder.address
        self.coupon_code = builder.coupon_code
        self.instructions = builder.instructions
```

Notice that the constructor accepts a Builder object instead of multiple parameters.

### Step 2: Create the OrderBuilder class

The Builder maintains its own fields while the object is being constructed.

```python
class OrderBuilder:

    def __init__(self):
        self.customer_name = None
        self.food_item = None
        self.quantity = 0
        self.address = None
        self.coupon_code = None
        self.instructions = None
```

### Step 3: Create setter methods

Each setter assigns a value and returns `self`.

In Python, `self` refers to the current object, just like `this` in Java.

```python
    def set_customer_name(self, name):
        self.customer_name = name
        return self

    def set_food_item(self, item):
        self.food_item = item
        return self

    def set_quantity(self, quantity):
        self.quantity = quantity
        return self

    def set_address(self, address):
        self.address = address
        return self

    def set_coupon_code(self, coupon):
        self.coupon_code = coupon
        return self

    def set_instructions(self, instructions):
        self.instructions = instructions
        return self
```

Returning `self` allows us to chain multiple method calls on the same Builder object.

### Step 4: Create the build() method

The `build()` method creates and returns the final Order object.

```python
    def build(self):
        return Order(self)
```

### Step 5: Complete Python Implementation

```python
class Order:

    def __init__(self, builder):
        self.customer_name = builder.customer_name
        self.food_item = builder.food_item
        self.quantity = builder.quantity
        self.address = builder.address
        self.coupon_code = builder.coupon_code
        self.instructions = builder.instructions


class OrderBuilder:

    def __init__(self):
        self.customer_name = None
        self.food_item = None
        self.quantity = 0
        self.address = None
        self.coupon_code = None
        self.instructions = None

    def set_customer_name(self, name):
        self.customer_name = name
        return self

    def set_food_item(self, item):
        self.food_item = item
        return self

    def set_quantity(self, quantity):
        self.quantity = quantity
        return self

    def set_address(self, address):
        self.address = address
        return self

    def set_coupon_code(self, coupon):
        self.coupon_code = coupon
        return self

    def set_instructions(self, instructions):
        self.instructions = instructions
        return self

    def build(self):
        return Order(self)
```

### Creating objects using Builder

**Customer 1: Places a normal order**

```python
order1 = (
    OrderBuilder()
    .set_customer_name("Prasanna")
    .set_food_item("Pizza")
    .set_quantity(2)
    .set_address("Hyderabad")
    .build()
)
```

**Customer 2: Places an order with a coupon**

```python
order2 = (
    OrderBuilder()
    .set_customer_name("Anu")
    .set_food_item("Burger")
    .set_quantity(1)
    .set_coupon_code("SAVE20")
    .build()
)
```

We can also display the created objects:

```python
print(order1.customer_name)
print(order1.food_item)
print(order1.address)

print(order2.customer_name)
print(order2.coupon_code)
```

Python doesn't enforce private constructors like Java. The underscore naming convention can communicate that a constructor or method is intended for internal use, but it does not provide the same access restriction as Java's `private`.

## 6. Adding New Fields Without Breaking Existing Clients

Suppose our application introduces a new requirement: customers can now provide a landmark for delivery.

Without Builder, changing constructor parameters could break existing clients.

With Builder:

1. Add the `landmark` field to the Order class.
2. Add the corresponding field to the Builder.
3. Create a `setLandmark()` method in Java or `set_landmark()` in Python.
4. Initialize it inside the Order constructor.

Existing clients can continue using their previous Builder calls without modification.

This makes the application easier to extend.

## 7. Advantages of Builder Pattern

1. **Improves readability:** We can clearly understand which values are being assigned.
2. **Avoids multiple constructors:** No need to create overloaded constructors for different combinations of fields.
3. **Backward compatibility:** Adding optional fields doesn't require changing existing client calls.
4. **Flexibility:** We can set only the fields required for a particular object.
5. **Maintainability:** Object creation becomes easier to manage as requirements grow.

## 8. Disadvantages of Builder Pattern

1. **More boilerplate code:** We need to create additional Builder fields and setter methods.
2. **Extra complexity:** For objects with only two or three simple fields, Builder may be unnecessary.
3. **Maintenance effort:** Whenever we add a field, we generally need to update both the main class and its Builder.

## 9. Where Is Builder Pattern Used in Real-World Development?

Builder-style APIs are used in many programming libraries.

- `HttpRequest.newBuilder()` – constructs HTTP requests with configurable options in Java.
- `OkHttp Request.Builder` – constructs HTTP requests with headers, methods, and URLs.

These APIs let developers configure objects without passing a long list of constructor arguments.

## 10. Quick Revision

| Concept | Meaning |
|---|---|
| Builder | Responsible for constructing an object |
| Method chaining | Calling multiple methods using returned `this` or `self` |
| `build()` | Creates and returns the final object |
| Private constructor | Prevents direct object creation in Java |
| Static nested Builder | Allows Builder creation without an outer object in Java |

**Remember:**

The Builder Design Pattern separates complex object construction from the object itself, allowing us to create objects step by step in a readable, flexible, and maintainable way.