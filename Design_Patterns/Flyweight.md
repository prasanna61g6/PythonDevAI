# Flyweight Design Pattern

## 1. What is the Flyweight Design Pattern?

The **Flyweight Design Pattern** is a structural design pattern used to reduce memory consumption by sharing existing objects instead of creating new objects repeatedly.

It is useful when an application needs to create a large number of similar objects that share common properties.

Instead of creating a separate object for every request, we create an object once and reuse it whenever needed.

In simple words:

**Flyweight Pattern = Save memory by sharing and reusing objects instead of creating duplicates.**

## 2. Real-World Example – Drawing Circles

Imagine we are developing a drawing application where users can draw thousands of circles in different positions.

Each circle has:
- Color
- X-coordinate
- Y-coordinate

Suppose we need to draw:

- 100 red circles.
- 200 blue circles.
- 150 green circles.

### The Problem

A simple approach would be to create a new Circle object every time the user wants to draw a circle.

For example, if we draw 100 red circles, we create 100 separate objects, even though all of them share the same color.

This results in unnecessary object creation and increased memory consumption.

### The Solution – Flyweight Pattern

Instead of creating a new object for every circle, we share objects based on their common properties.

For example:

- Create one Red Circle object.
- Reuse that same object whenever a red circle is requested.
- Create one Blue Circle object.
- Reuse it whenever a blue circle is requested.

The position of each circle can be passed separately whenever we draw it.

This way, we create objects only when a new color is requested.

## 3. Intrinsic State and Extrinsic State

This is the most important concept in the Flyweight Pattern.

The pattern separates an object's properties into two categories.

### 1. Intrinsic State

Intrinsic state represents the properties that remain the same and can be shared between multiple objects.

In our circle example:

- Color is the intrinsic state.

All red circles can share the same Circle object because their color is the same.

### 2. Extrinsic State

Extrinsic state represents the properties that change from one usage to another.

In our circle example:

- X-coordinate
- Y-coordinate

Even if two circles have the same color, they can be drawn at different positions.

Therefore, we pass their coordinates separately whenever we call the draw method.

**Remember:**

- Intrinsic State = Shared data stored inside the Flyweight object.
- Extrinsic State = Changing data supplied from outside.

## 4. Structure of the Flyweight Pattern

The pattern contains three main components:

| Component | Responsibility |
|---|---|
| Flyweight Interface | Defines the common operations that flyweight objects must implement. |
| Concrete Flyweight | Stores the shared intrinsic state and implements the operations. |
| Flyweight Factory | Maintains a collection of existing objects and returns them whenever requested. |

The factory is the most important part because it ensures that duplicate objects are not unnecessarily created.

## 5. Java Implementation

### Step 1: Create the Shape Interface

This interface defines a common method called `draw()`.

It accepts the X and Y coordinates as arguments because the position is different for every drawing operation.

```java
interface Shape {
    void draw(int x, int y);
}
```

### Step 2: Create the Circle Class

The Circle class implements the Shape interface.

It contains the color property, which is the intrinsic state.

```java
class Circle implements Shape {

    private String color;

    Circle(String color) {
        this.color = color;
        System.out.println("Creating circle of color: " + color);
    }

    public void draw(int x, int y) {
        System.out.println("Drawing " + color +
                           " circle at (" + x + ", " + y + ")");
    }
}
```

Here:

- `color` is stored inside the object because it is shared.
- X and Y coordinates are passed through the `draw()` method because they change for every drawing operation.
- The constructor message helps us observe when a new object is created.

### Step 3: Create the Shape Factory

This is the core component of the Flyweight Pattern.

The factory uses a HashMap to store already-created Circle objects based on their colors.

```java
import java.util.HashMap;
import java.util.Map;

class ShapeFactory {

    private static final Map<String, Shape> circles = new HashMap<>();

    public static Shape getCircle(String color) {

        if (!circles.containsKey(color)) {
            circles.put(color, new Circle(color));
        }

        return circles.get(color);
    }
}
```

Let's understand what happens:

1. The factory receives a requested color.
2. It checks whether a Circle object of that color already exists in the HashMap.
3. If it exists, the factory returns the existing object.
4. If it does not exist, the factory creates a new Circle object, stores it in the HashMap, and returns it.

This ensures that only one shared Circle object is created for each color in this factory.

### Step 4: Main Class

Now let's request circles of different colors and draw them at different positions.

```java
public class Main {

    public static void main(String[] args) {

        Shape red1 = ShapeFactory.getCircle("Red");
        red1.draw(10, 20);

        Shape red2 = ShapeFactory.getCircle("Red");
        red2.draw(30, 40);

        Shape blue1 = ShapeFactory.getCircle("Blue");
        blue1.draw(50, 60);

        Shape red3 = ShapeFactory.getCircle("Red");
        red3.draw(70, 80);
    }
}
```

**Output:**

```text
Creating circle of color: Red
Drawing Red circle at (10, 20)
Drawing Red circle at (30, 40)
Creating circle of color: Blue
Drawing Blue circle at (50, 60)
Drawing Red circle at (70, 80)
```

### Understanding the Output

Let's understand what happened:

**First Request:**

```java
Shape red1 = ShapeFactory.getCircle("Red");
```

- Red does not exist in the HashMap.
- The factory creates a new Red Circle object.
- It stores the object in the HashMap and returns it.

**Second Request:**

```java
Shape red2 = ShapeFactory.getCircle("Red");
```

- Red already exists in the HashMap.
- The factory returns the existing Red Circle object.
- No new object is created.

**Third Request:**

```java
Shape blue1 = ShapeFactory.getCircle("Blue");
```

- Blue does not exist in the HashMap.
- The factory creates a new Blue Circle object and stores it.

**Fourth Request:**

```java
Shape red3 = ShapeFactory.getCircle("Red");
```

- Red already exists.
- The factory returns the same previously created Red Circle object.

Notice that the message `Creating circle of color: Red` appears only once, even though we requested red circles three times.

This confirms that the same object is being reused.

## 6. Python Implementation

The same Flyweight Pattern can also be implemented in Python using a dictionary to store and reuse objects.

### Step 1: Create the Shape Interface

Python does not have interfaces in the same way Java does. We can use an abstract base class to define the common structure.

```python
from abc import ABC, abstractmethod

class Shape(ABC):

    @abstractmethod
    def draw(self, x, y):
        pass
```

### Step 2: Create the Circle Class

```python
class Circle(Shape):

    def __init__(self, color):
        self.color = color
        print("Creating circle of color:", color)

    def draw(self, x, y):
        print(f"Drawing {self.color} circle at ({x}, {y})")
```

The color is stored inside the Circle object, while the coordinates are received through the draw method.

### Step 3: Create the Shape Factory

The factory maintains a dictionary of existing Circle objects.

```python
class ShapeFactory:

    circles = {}

    @staticmethod
    def get_circle(color):

        if color not in ShapeFactory.circles:
            ShapeFactory.circles[color] = Circle(color)

        return ShapeFactory.circles[color]
```

Here:

- The dictionary stores Circle objects using their colors as keys.
- If a requested color already exists, the factory returns the existing object.
- Otherwise, it creates a new object and stores it.

### Step 4: Main Program

```python
red1 = ShapeFactory.get_circle("Red")
red1.draw(10, 20)

red2 = ShapeFactory.get_circle("Red")
red2.draw(30, 40)

blue1 = ShapeFactory.get_circle("Blue")
blue1.draw(50, 60)

red3 = ShapeFactory.get_circle("Red")
red3.draw(70, 80)
```

**Output:**

```text
Creating circle of color: Red
Drawing Red circle at (10, 20)
Drawing Red circle at (30, 40)
Creating circle of color: Blue
Drawing Blue circle at (50, 60)
Drawing Red circle at (70, 80)
```

The output is the same as Java.

Only one Red Circle object and one Blue Circle object are created, even though we use them multiple times.

## 7. Why Use the Flyweight Pattern?

The Flyweight Pattern provides several advantages:

1. **Reduces Memory Usage:** Multiple operations share the same object instead of creating duplicate objects.
2. **Object Reusability:** Existing objects can be reused whenever required.
3. **Reduces Object Creation:** Objects are created only when a new intrinsic state is needed.
4. **Improves Efficiency:** It is useful in applications that handle a very large number of similar objects.
5. **Centralized Object Management:** The factory manages the creation and reuse of shared objects.

## 8. When Should We Use It?

Use the Flyweight Pattern when:

- Your application creates a large number of similar objects.
- Many objects share common properties.
- Memory consumption is high because of repeated object creation.
- You want to reuse existing objects instead of creating duplicates.

### Real-World Applications

- **Text Editors:** Sharing character formatting or glyph data when rendering large amounts of text.
- **Game Engines:** Sharing common tree, grass, or object data across many instances.
- **Drawing Applications:** Reusing shapes with the same properties.
- **UI Systems:** Sharing common resources among repeated components.
- **Caching Systems:** Reusing frequently requested objects or data.

## 9. Key Takeaways

- Flyweight is a **Structural Design Pattern**.
- Its main purpose is to reduce memory consumption.
- It achieves this by sharing and reusing objects.
- It separates intrinsic state from extrinsic state.
- Intrinsic state is stored inside the shared object.
- Extrinsic state is passed from outside whenever required.
- The Flyweight Factory manages object creation and reuse.
- A new object is created only when a matching shared object does not already exist.

**Remember:**

Instead of creating 100 identical objects, create one shared object and reuse it wherever possible.

**In one line:**

*Flyweight Pattern = Reduce memory usage by sharing objects instead of creating duplicate objects.*