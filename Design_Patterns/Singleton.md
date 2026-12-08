# Singleton Design Pattern

## 1. What is Singleton Design Pattern?

Singleton is a **Creational Design Pattern** that ensures only one object of a class is created throughout the application. Whenever any part of the application needs that object, it receives the already existing object instead of creating a new one.

### Real-World Example: Online Shopping Application

Consider an online shopping application that has different modules such as User, Order, Payment, and Product. The User Module stores customer details, the Order Module manages orders, the Payment Module handles payment information, and the Product Module retrieves product details. All these modules need to communicate with the database.

Instead of allowing every module to create its own DatabaseManager object, we can create one DatabaseManager object and share it with all four modules.

This is the main idea behind the Singleton Design Pattern.

## 2. Why Do We Need Singleton?

Normally, whenever we create an object using a constructor, a new object is created.

```java
DatabaseManager userDB = new DatabaseManager();
DatabaseManager orderDB = new DatabaseManager();
DatabaseManager paymentDB = new DatabaseManager();
```

Here, all three variables refer to different objects, even though they belong to the same class. To avoid this, we need to control object creation and make sure that every module gets the same object.

### Making the Constructor Private

The first step is to make the constructor private. This prevents other classes from directly creating objects using the `new` keyword.

```java
class DatabaseManager {

    private DatabaseManager() {
    }

}
```

Now, other classes cannot directly create DatabaseManager objects. We need to provide a method through which they can access the single object.

## 3. Types of Singleton Initialization

There are two common ways to create a Singleton object: Eager Initialization and Lazy Initialization.

### A. Eager Initialization

In Eager Initialization, the object is created as soon as the class is loaded, even if nobody has requested it yet. The object is stored in a static variable, and whenever any module requests it, the same object is returned.

**Java:**

```java
class DatabaseManager {

    private static final DatabaseManager obj =
            new DatabaseManager();

    private DatabaseManager() {
    }

    public static DatabaseManager getInstance() {
        return obj;
    }
}
```

**Python:**

```python
class DatabaseManager:

    _instance = None

    def __new__(cls):

        if cls._instance is None:
            cls._instance = super().__new__(cls)

        return cls._instance


# Create the object immediately
DatabaseManager._instance = DatabaseManager()
```

**Advantages:**
- Simple to implement.
- Thread-safe during initialization.
- No need to check whether the object is null when accessing it.

**Disadvantage:**
- The object is created even if it is never used, which may waste memory or resources.

### B. Lazy Initialization

In Lazy Initialization, the object is created only when it is needed. Initially, we keep the instance as `null`. Whenever a module calls the `getInstance()` method, we check whether the object already exists. If it is null, we create a new object; otherwise, we return the existing object.

**Java:**

```java
class DatabaseManager {

    private static DatabaseManager obj = null;

    private DatabaseManager() {
    }

    public static DatabaseManager getInstance() {

        if (obj == null) {
            obj = new DatabaseManager();
        }

        return obj;
    }
}
```

**Python:**

```python
class DatabaseManager:

    _instance = None

    def __new__(cls):

        if cls._instance is None:
            cls._instance = super().__new__(cls)

        return cls._instance
```

**Accessing the same object:**

Java:

```java
DatabaseManager userDB = DatabaseManager.getInstance();
DatabaseManager orderDB = DatabaseManager.getInstance();

System.out.println(userDB == orderDB);
```

Python:

```python
userDB = DatabaseManager()
orderDB = DatabaseManager()

print(userDB is orderDB)
```

Output:

```text
True
```

Both variables refer to the same object.

**Problem with Lazy Initialization:**

The above implementation works when only one thread accesses the method at a time. However, consider two threads calling `getInstance()` simultaneously. Both may check the instance before either of them creates it. Since both find it null, they may create two different objects. This breaks the Singleton rule.

To solve this problem, we need Thread Safety.

## 4. Thread Safety Using Synchronization

Thread safety means making sure that multiple threads do not create multiple objects at the same time.

In Java, we use the `synchronized` keyword. When one thread enters a synchronized method, other threads must wait until that thread finishes executing the method.

**Java:**

```java
public static synchronized DatabaseManager getInstance() {

    if (obj == null) {
        obj = new DatabaseManager();
    }

    return obj;
}
```

Now, only one thread can execute this method at a time.

In Python, we use a Lock to achieve the same result. The lock allows only one thread to enter the object-creation section at a time.

**Python:**

```python
import threading

class DatabaseManager:

    _instance = None
    _lock = threading.Lock()

    def __new__(cls):

        with cls._lock:

            if cls._instance is None:
                cls._instance = super().__new__(cls)

            return cls._instance
```

**Drawback of Synchronization:**

Every time a thread calls the synchronized method, it needs to acquire the lock, even when the object has already been created. This introduces unnecessary overhead.

To avoid this, we use Double-Checked Locking.

## 5. Double-Checked Locking

Double-Checked Locking reduces unnecessary locking by checking whether the object is null twice.

1. First, we check outside the synchronized block.
2. If the object is null, we enter the synchronized block.
3. Inside the block, we check again before creating the object.

**Why do we check twice?**

Imagine two threads trying to access `getInstance()` at the same time. Both threads may pass the first null check, but only one can enter the synchronized block at a time.

Suppose Thread 1 enters first and creates the object. Thread 2 must wait. When Thread 2 enters the block, it checks again and finds that the object is already created. Therefore, it does not create another object.

The first check avoids unnecessary locking when the object already exists, while the second check prevents another object from being created.

**Java:**

```java
private static volatile DatabaseManager obj = null;

public static DatabaseManager getInstance() {

    if (obj == null) {

        synchronized (DatabaseManager.class) {

            if (obj == null) {
                obj = new DatabaseManager();
            }
        }
    }

    return obj;
}
```

**Why do we use `volatile` in Java?**

The `volatile` keyword ensures that changes to the instance variable are visible to other threads and prevents unsafe instruction reordering during object creation.

**Python:**

```python
import threading

class DatabaseManager:

    _instance = None
    _lock = threading.Lock()

    def __new__(cls):

        if cls._instance is None:

            with cls._lock:

                if cls._instance is None:
                    cls._instance = super().__new__(cls)

        return cls._instance
```

The first check avoids acquiring the lock when the object already exists. The second check makes sure another thread has not created the object while the current thread was waiting for the lock.

## 6. Practical Usage

In our online shopping application, the User, Order, Payment, and Product modules can all access the same DatabaseManager object.

```java
DatabaseManager userDB = DatabaseManager.getInstance();
DatabaseManager orderDB = DatabaseManager.getInstance();
DatabaseManager paymentDB = DatabaseManager.getInstance();
DatabaseManager productDB = DatabaseManager.getInstance();
```

All four variables refer to the same DatabaseManager object. This avoids creating separate manager objects for each module.

**Note:** In real applications, database connection pools are generally used to manage multiple database connections. Singleton can be used for a shared DatabaseManager, but it does not mean that the application must have only one database connection.

## 7. Advantages

1. Ensures that only one object of a class is created.
2. Avoids unnecessary object creation.
3. Provides a common point of access to the object.
4. Makes sharing resources easier.
5. Can be made thread-safe using synchronization.

## 8. Disadvantages

1. Introduces global state into the application.
2. Can make unit testing difficult because different modules share the same object.
3. Synchronization adds extra complexity.
4. Can create tight coupling between classes.
5. Overusing Singleton can make code difficult to maintain.

## 9. Where Can We Use Singleton?

Some common examples include:

- **Logger:** To manage application logs using one shared object.
- **Configuration Manager:** To access common application settings.
- **Database Manager:** To manage database access from different modules.
- **Cache Manager:** To maintain and manage shared cached data.

Singleton should be used only when the application actually needs one shared instance.

## 10. Key Takeaways

- Singleton is a creational design pattern.
- It ensures that only one instance of a class is created.
- A private constructor prevents direct object creation in Java.
- Eager initialization creates the object when the class is loaded.
- Lazy initialization creates the object only when required.
- Synchronization prevents multiple threads from creating multiple instances.
- Double-checked locking reduces unnecessary locking.

**In simple words:** Singleton allows us to create one object and share that same object whenever different parts of an application need it.