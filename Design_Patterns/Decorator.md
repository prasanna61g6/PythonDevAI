# Decorator Design Pattern

## 1. What is the Decorator Design Pattern?

The **Decorator Design Pattern** is a structural design pattern that allows us to add new features or behaviors to an existing object dynamically, without modifying its original class.

Instead of creating separate classes for every possible combination of features, we wrap an existing object inside another object that adds the required functionality.

In simple words:

**Decorator Pattern = Wrapping an existing object to add extra features without modifying its original implementation.**

## 2. Real-World Example – Pizza Shop

Imagine we own a pizza shop.

A customer starts with a basic **Margherita Pizza**, but they may want additional toppings such as:

- Cheese
- Mushroom
- Olives

Different customers may choose different combinations:

- Customer 1: Margherita + Cheese
- Customer 2: Margherita + Mushroom
- Customer 3: Margherita + Cheese + Mushroom
- Customer 4: Margherita + Cheese + Mushroom + Olives

### The Problem

One approach is to create separate classes for every combination:

- CheesePizza
- MushroomPizza
- CheeseMushroomPizza
- CheeseMushroomOlivesPizza

As the number of toppings increases, the number of possible combinations also increases.

This leads to **class explosion**, making the application difficult to maintain.

### The Solution – Decorator Pattern

Instead of creating a class for every combination, we:

1. Create a basic pizza object.
2. Wrap it inside a Cheese Decorator to add cheese.
3. Wrap that object inside a Mushroom Decorator to add mushrooms.
4. Wrap it again inside an Olives Decorator to add olives.

Each decorator adds its own feature and passes the existing pizza's information forward.

This allows us to combine toppings in any order without creating separate classes for every combination.

## 3. Structure of the Decorator Pattern

The pattern contains the following components:

| Component | Responsibility |
|---|---|
| Pizza Interface | Defines common methods for all pizzas. |
| Concrete Component | Implements the basic pizza. |
| Pizza Decorator | Implements the Pizza interface and holds a reference to another Pizza object. |
| Concrete Decorators | Add individual features such as cheese, mushrooms, and olives. |

### Important Concept: IS-A and HAS-A Relationships

The most important concept in the Decorator Pattern is that the decorator has both relationships.

**1. IS-A Relationship**

The Pizza Decorator implements the Pizza interface.

Therefore, a decorator is also considered a Pizza.

**2. HAS-A Relationship**

The Pizza Decorator contains a reference to another Pizza object.

This allows it to wrap an existing pizza and use its description and cost.

For example:

- Cheese Decorator IS-A Pizza.
- Cheese Decorator HAS-A Pizza.

Both relationships make it possible to wrap one pizza object inside another.

## 4. Java Implementation

### Step 1: Create the Pizza Interface

The interface defines two common methods:

- `getDescription()` – Returns the pizza name and its toppings.
- `getCost()` – Returns the total price.

```java
interface Pizza {
    String getDescription();
    double getCost();
}
```

### Step 2: Create the Basic Pizza

This is the original pizza before adding any toppings.

```java
class MargheritaPizza implements Pizza {

    public String getDescription() {
        return "Margherita Pizza";
    }

    public double getCost() {
        return 200;
    }
}
```

The basic pizza costs ₹200.

### Step 3: Create the Abstract Pizza Decorator

This is the most important class in the pattern.

It implements the Pizza interface and contains a reference to another Pizza object.

```java
abstract class PizzaDecorator implements Pizza {

    protected Pizza pizza;

    PizzaDecorator(Pizza pizza) {
        this.pizza = pizza;
    }
}
```

Here:

- `implements Pizza` establishes the IS-A relationship.
- `Pizza pizza` establishes the HAS-A relationship.
- The constructor accepts an existing Pizza object and stores it.

We make this class abstract because individual decorators will implement the methods.

### Step 4: Create the Concrete Decorators

Each decorator adds one topping and its corresponding cost.

**Cheese Decorator**

```java
class CheeseDecorator extends PizzaDecorator {

    CheeseDecorator(Pizza pizza) {
        super(pizza);
    }

    public String getDescription() {
        return pizza.getDescription() + ", Cheese";
    }

    public double getCost() {
        return pizza.getCost() + 50;
    }
}
```

**Mushroom Decorator**

```java
class MushroomDecorator extends PizzaDecorator {

    MushroomDecorator(Pizza pizza) {
        super(pizza);
    }

    public String getDescription() {
        return pizza.getDescription() + ", Mushroom";
    }

    public double getCost() {
        return pizza.getCost() + 80;
    }
}
```

**Olives Decorator**

```java
class OlivesDecorator extends PizzaDecorator {

    OlivesDecorator(Pizza pizza) {
        super(pizza);
    }

    public String getDescription() {
        return pizza.getDescription() + ", Olives";
    }

    public double getCost() {
        return pizza.getCost() + 100;
    }
}
```

Notice that every decorator:

1. Receives an existing Pizza object.
2. Calls the existing object's methods.
3. Adds its own topping to the description.
4. Adds its own price to the existing cost.

This is how each decorator extends the functionality of the object it wraps.

### Step 5: Main Class

Now let's combine the decorators.

```java
public class Main {
    public static void main(String[] args) {

        Pizza pizza = new MargheritaPizza();

        pizza = new CheeseDecorator(pizza);

        pizza = new MushroomDecorator(pizza);

        pizza = new OlivesDecorator(pizza);

        System.out.println("Description: " + pizza.getDescription());
        System.out.println("Total Cost: " + pizza.getCost());
    }
}
```

**Output:**

```text
Description: Margherita Pizza, Cheese, Mushroom, Olives
Total Cost: 430.0
```

### Understanding How It Works

Let's understand what happens when we wrap the objects one by one.

**Initially:**

```java
Pizza pizza = new MargheritaPizza();
```

The pizza contains:

- Description: Margherita Pizza
- Cost: ₹200

**After adding cheese:**

```java
pizza = new CheeseDecorator(pizza);
```

The Cheese Decorator receives the Margherita Pizza object.

It adds cheese to the description and ₹50 to the cost.

- Description: Margherita Pizza, Cheese
- Cost: ₹250

**After adding mushrooms:**

```java
pizza = new MushroomDecorator(pizza);
```

The Mushroom Decorator receives the already decorated pizza.

It adds mushrooms and ₹80 to the existing cost.

- Description: Margherita Pizza, Cheese, Mushroom
- Cost: ₹330

**After adding olives:**

```java
pizza = new OlivesDecorator(pizza);
```

The Olives Decorator receives the pizza containing cheese and mushrooms.

It adds olives and ₹100 to the existing cost.

- Description: Margherita Pizza, Cheese, Mushroom, Olives
- Cost: ₹430

The important point is that every decorator wraps the previous object instead of replacing its functionality.

## 5. Python Implementation

The same Decorator Pattern can also be implemented in Python.

### Step 1: Create the Pizza Interface

Python does not have interfaces in the same way Java does. We can use an abstract base class to define the common structure.

```python
from abc import ABC, abstractmethod

class Pizza(ABC):

    @abstractmethod
    def get_description(self):
        pass

    @abstractmethod
    def get_cost(self):
        pass
```

### Step 2: Create the Basic Pizza

```python
class MargheritaPizza(Pizza):

    def get_description(self):
        return "Margherita Pizza"

    def get_cost(self):
        return 200
```

### Step 3: Create the Abstract Pizza Decorator

```python
class PizzaDecorator(Pizza):

    def __init__(self, pizza):
        self.pizza = pizza
```

The decorator inherits from Pizza and stores another Pizza object inside it.

This establishes the same IS-A and HAS-A relationships as in Java.

### Step 4: Create the Concrete Decorators

**Cheese Decorator**

```python
class CheeseDecorator(PizzaDecorator):

    def get_description(self):
        return self.pizza.get_description() + ", Cheese"

    def get_cost(self):
        return self.pizza.get_cost() + 50
```

**Mushroom Decorator**

```python
class MushroomDecorator(PizzaDecorator):

    def get_description(self):
        return self.pizza.get_description() + ", Mushroom"

    def get_cost(self):
        return self.pizza.get_cost() + 80
```

**Olives Decorator**

```python
class OlivesDecorator(PizzaDecorator):

    def get_description(self):
        return self.pizza.get_description() + ", Olives"

    def get_cost(self):
        return self.pizza.get_cost() + 100
```

Each decorator receives an existing pizza object and adds its own topping and price.

### Step 5: Main Program

```python
pizza = MargheritaPizza()

pizza = CheeseDecorator(pizza)

pizza = MushroomDecorator(pizza)

pizza = OlivesDecorator(pizza)

print("Description:", pizza.get_description())
print("Total Cost:", pizza.get_cost())
```

**Output:**

```text
Description: Margherita Pizza, Cheese, Mushroom, Olives
Total Cost: 430
```

## 6. Why Use the Decorator Pattern?

The Decorator Pattern provides several advantages:

1. **Avoids Class Explosion:** We don't need separate classes for every possible combination of features.
2. **Dynamic Functionality:** We can add features at runtime whenever required.
3. **Code Reusability:** Individual decorators can be reused with different pizza objects.
4. **Flexible Combinations:** We can add decorators in different orders and choose only the features we need.
5. **Follows Open/Closed Principle:** We can introduce new decorators without modifying the existing pizza classes.

## 7. When Should We Use It?

Use the Decorator Pattern when:

- You want to add features to objects dynamically.
- An object needs different combinations of additional functionality.
- Creating subclasses for every combination would make the code difficult to manage.
- You want to extend functionality without modifying the original class.

## 8. Key Takeaways

- Decorator is a **Structural Design Pattern**.
- It adds new functionality to an existing object dynamically.
- It uses object composition and wrapping.
- The decorator has both IS-A and HAS-A relationships with the component.
- The decorator implements the same interface as the original object.
- Each decorator wraps an existing object and adds its own behavior.
- Multiple decorators can be combined to create different feature combinations.

**Remember:**

The Decorator Pattern does not create a new class for every combination. Instead, it wraps existing objects with additional functionality whenever required.

**In one line:**

*Decorator Pattern = Add features by wrapping objects instead of creating more subclasses.*