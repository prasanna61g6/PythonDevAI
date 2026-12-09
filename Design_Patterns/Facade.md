# Facade Design Pattern

## 1. What is the Facade Design Pattern?

The **Facade Design Pattern** is a structural design pattern that provides a simplified, unified interface to a complex subsystem.

In real-world applications, a single operation may involve multiple classes working together. Instead of making the client interact with every class individually, we introduce a Facade class that provides a simple interface to perform the required operation.

The Facade handles the communication between different subsystem classes internally.

The client only needs to interact with the Facade without knowing how the internal components work or communicate with each other.

### Real-World Analogy

Imagine entering a hotel.

You don't need to contact the housekeeping department, kitchen, reception, and maintenance team separately to get everything done.

Instead, you contact the reception desk, which coordinates with the appropriate departments.

Here:

- **You:** Client.
- **Reception desk:** Facade.
- **Housekeeping, kitchen, maintenance:** Subsystem classes.

The reception desk provides a single point of interaction and hides the complexity of coordinating different departments.

Similarly, the Facade Design Pattern provides one simplified interface to access multiple complex classes.

---

## 2. Real-World Problem: Starting a Computer

Imagine we are developing a computer system.

Starting a computer is not as simple as pressing a button. Internally, several components must work together.

For example:

1. The power supply provides electricity.
2. The cooling system starts.
3. The CPU initializes.
4. The BIOS performs the boot process.
5. Memory performs its self-test.
6. The hard drive becomes ready.
7. The operating system loads into memory.

Each operation is handled by a separate subsystem class.

### Without the Facade Pattern

Suppose our client wants to start a computer.

Without a Facade, the client must interact with every subsystem individually.

The client needs to know:

- Which component should start first?
- Which method should be called?
- Which component depends on another component?
- What should happen if one operation fails?

This creates unnecessary complexity in the client.

### Problems with This Approach

1. The client directly depends on multiple subsystem classes.
2. The client must understand the internal startup process.
3. Changes in subsystem interactions may require changes in client code.
4. The client becomes tightly coupled to the internal implementation.
5. The application becomes difficult to maintain.

We need a simpler solution.

---

## 3. Solution: Facade Design Pattern

Instead of making the client communicate with every subsystem, we introduce a class called `ComputerFacade`.

This class provides a single method called `startComputer()`.

Internally, the Facade communicates with all the required subsystem classes and performs the startup operations in the correct order.

The client only calls:

`computer.startComputer()`

It does not need to know anything about CPU initialization, memory testing, BIOS operations, or operating system loading.

### Main Components

**1. Client**

The class that wants to perform an operation.

In our example, the client wants to start the computer.

**2. Facade**

The class that provides a simplified interface to the client.

In our example, `ComputerFacade` coordinates the different startup operations.

**3. Subsystem Classes**

The individual classes that perform the actual operations.

Examples:

- `PowerSupply`
- `CoolingSystem`
- `CPU`
- `BIOS`
- `Memory`
- `HardDrive`
- `OperatingSystem`

Each subsystem class has its own responsibility.

---

## 4. Implementation in Java

### Step 1: Create the Subsystem Classes

First, create separate classes for the different computer components.

Each class handles one specific operation.

**Power Supply**

```java
class PowerSupply {

    public void providePower() {
        System.out.println("Power supply started...");
    }
}
```

**Explanation:**

- `PowerSupply` represents the computer's power supply.
- `providePower()` supplies power to the computer components.

**Cooling System**

```java
class CoolingSystem {

    public void startCooling() {
        System.out.println("Cooling system started...");
    }
}
```

**Explanation:**

- `CoolingSystem` handles the cooling operation.
- `startCooling()` starts the cooling system.

**CPU**

```java
class CPU {

    public void initialize() {
        System.out.println("CPU initialized...");
    }
}
```

**Explanation:**

- `CPU` represents the processor.
- `initialize()` initializes the processor.

**BIOS**

```java
class BIOS {

    public void boot() {
        System.out.println("BIOS boot process completed...");
    }
}
```

**Explanation:**

- `BIOS` handles the initial boot process.
- `boot()` performs the BIOS boot operation.

**Memory**

```java
class Memory {

    public void performSelfTest() {
        System.out.println("Memory self-test completed...");
    }

    public void loadOS() {
        System.out.println("Operating system loaded into memory...");
    }
}
```

**Explanation:**

- `Memory` represents the computer's memory.
- `performSelfTest()` checks whether memory is working properly.
- `loadOS()` represents loading the operating system into memory.

**Hard Drive**

```java
class HardDrive {

    public void start() {
        System.out.println("Hard drive started...");
    }
}
```

**Explanation:**

- `HardDrive` represents the computer's storage device.
- `start()` initializes the hard drive.

**Operating System**

```java
class OperatingSystem {

    public void load() {
        System.out.println("Operating system started...");
    }
}
```

**Explanation:**

- `OperatingSystem` handles operating system startup.
- `load()` starts the operating system.

Now, we have multiple subsystem classes, each responsible for one operation.

The problem is that the client should not have to coordinate all these classes.

### Step 2: Create the Facade Class

Now, introduce the `ComputerFacade` class.

It holds references to the subsystem objects and provides one simplified method to start the computer.

```java
class ComputerFacade {

    private PowerSupply powerSupply;
    private CoolingSystem cooling;
    private CPU cpu;
    private BIOS bios;
    private Memory memory;
    private HardDrive hardDrive;
    private OperatingSystem os;

    public ComputerFacade(
        PowerSupply powerSupply,
        CoolingSystem cooling,
        CPU cpu,
        BIOS bios,
        Memory memory,
        HardDrive hardDrive,
        OperatingSystem os
    ) {

        this.powerSupply = powerSupply;
        this.cooling = cooling;
        this.cpu = cpu;
        this.bios = bios;
        this.memory = memory;
        this.hardDrive = hardDrive;
        this.os = os;
    }

    public void startComputer() {

        powerSupply.providePower();

        cooling.startCooling();

        cpu.initialize();

        bios.boot();

        memory.performSelfTest();

        hardDrive.start();

        memory.loadOS();

        os.load();

        System.out.println("Computer started successfully!");
    }
}
```

**Explanation:**

- `ComputerFacade` acts as the Facade.
- It holds references to all the required subsystem objects.
- The constructor receives these objects through dependency injection.
- `startComputer()` coordinates all the startup operations.
- It calls the appropriate methods in the required order.
- The client only needs to call this single method.

Notice that the Facade does not perform the actual CPU initialization or memory testing.

It simply coordinates the subsystem classes.

### Step 3: Create the Client

Now, create a client that interacts only with the Facade.

```java
class ComputerClient {

    public static void main(String[] args) {

        ComputerFacade computer = new ComputerFacade(
            new PowerSupply(),
            new CoolingSystem(),
            new CPU(),
            new BIOS(),
            new Memory(),
            new HardDrive(),
            new OperatingSystem()
        );

        computer.startComputer();
    }
}
```

**Explanation:**

- The client creates the required subsystem objects.
- It passes them to the `ComputerFacade`.
- It calls only `startComputer()`.
- The Facade internally coordinates all the operations.

The client does not need to call each subsystem method individually.

### Step 4: Execute the Application

**Expected Output:**

```text
Power supply started...
Cooling system started...
CPU initialized...
BIOS boot process completed...
Memory self-test completed...
Hard drive started...
Operating system loaded into memory...
Operating system started...
Computer started successfully!
```

**What happened here?**

The client called just one method:

`computer.startComputer()`

Internally, the Facade coordinated all the subsystem operations.

This is the main advantage of the Facade Design Pattern.

---

## 5. Implementation in Python

Python does not require a separate interface for implementing the Facade Pattern.

We can create ordinary classes for the subsystem components and a Facade class to coordinate them.

### Step 1: Create the Subsystem Classes

**Power Supply**

```python
class PowerSupply:

    def provide_power(self):
        print("Power supply started...")
```

**Cooling System**

```python
class CoolingSystem:

    def start_cooling(self):
        print("Cooling system started...")
```

**CPU**

```python
class CPU:

    def initialize(self):
        print("CPU initialized...")
```

**BIOS**

```python
class BIOS:

    def boot(self):
        print("BIOS boot process completed...")
```

**Memory**

```python
class Memory:

    def perform_self_test(self):
        print("Memory self-test completed...")

    def load_os(self):
        print("Operating system loaded into memory...")
```

**Hard Drive**

```python
class HardDrive:

    def start(self):
        print("Hard drive started...")
```

**Operating System**

```python
class OperatingSystem:

    def load(self):
        print("Operating system started...")
```

**Explanation:**

Each class is responsible for a specific computer operation.

We keep these responsibilities separate instead of placing all the functionality inside one large class.

### Step 2: Create the Facade Class

Now, create a `ComputerFacade` class that coordinates all the subsystem classes.

```python
class ComputerFacade:

    def __init__(
        self,
        power_supply,
        cooling,
        cpu,
        bios,
        memory,
        hard_drive,
        os
    ):

        self.power_supply = power_supply
        self.cooling = cooling
        self.cpu = cpu
        self.bios = bios
        self.memory = memory
        self.hard_drive = hard_drive
        self.os = os

    def start_computer(self):

        self.power_supply.provide_power()

        self.cooling.start_cooling()

        self.cpu.initialize()

        self.bios.boot()

        self.memory.perform_self_test()

        self.hard_drive.start()

        self.memory.load_os()

        self.os.load()

        print("Computer started successfully!")
```

**Explanation:**

- `ComputerFacade` holds references to all subsystem objects.
- The constructor receives these objects.
- `start_computer()` coordinates the entire startup process.
- Each subsystem performs its own operation.
- The Facade controls the sequence in which the operations are performed.

The client does not need to know the internal startup process.

### Step 3: Create the Client

```python
power_supply = PowerSupply()
cooling = CoolingSystem()
cpu = CPU()
bios = BIOS()
memory = Memory()
hard_drive = HardDrive()
os = OperatingSystem()

computer = ComputerFacade(
    power_supply,
    cooling,
    cpu,
    bios,
    memory,
    hard_drive,
    os
)

computer.start_computer()
```

**Explanation:**

- We create the required subsystem objects.
- We pass them to the Facade.
- The client calls only `start_computer()`.
- The Facade handles the remaining operations.

### Step 4: Execute the Application

**Expected Output:**

```text
Power supply started...
Cooling system started...
CPU initialized...
BIOS boot process completed...
Memory self-test completed...
Hard drive started...
Operating system loaded into memory...
Operating system started...
Computer started successfully!
```

Again, the client performs the entire computer startup process through one simplified method.

---

## 6. Principle of Least Knowledge

The **Principle of Least Knowledge**, also known as the **Law of Demeter**, is a design guideline that encourages classes to interact only with objects they directly know about.

In simple words:

A class should communicate with its immediate friends instead of directly accessing objects that are several relationships away.

### Understanding the Problem

Imagine three classes:

- Class A has a reference to Class B.
- Class B has a reference to Class C.

Now, suppose Class A directly accesses a method of Class C through Class B.

```text
Class A → Class B → Class C
```

Class A should not need to know about the internal structure of Class C.

If Class C changes, Class A may also be affected.

This creates unnecessary dependencies.

### Example

Consider the following code:

```java
class Engine {
    public void start() {
        System.out.println("Engine started...");
    }
}

class Car {
    private Engine engine = new Engine();

    public Engine getEngine() {
        return engine;
    }
}

class Driver {
    public void startCar(Car car) {
        car.getEngine().start();
    }
}
```

Here, the Driver interacts with the Car and then directly accesses the Engine through the Car.

The Driver needs to know that the Car contains an Engine.

This creates unnecessary knowledge of the Car's internal structure.

### Better Approach

Instead, let the Car handle its own Engine.

```java
class Engine {
    public void start() {
        System.out.println("Engine started...");
    }
}

class Car {
    private Engine engine = new Engine();

    public void start() {
        engine.start();
    }
}

class Driver {
    public void startCar(Car car) {
        car.start();
    }
}
```

Now:

- Driver communicates with Car.
- Car communicates with Engine.
- Driver does not directly access Engine.

The responsibility of starting the engine belongs to the Car.

This reduces unnecessary dependencies.

### How Does Facade Support the Principle of Least Knowledge?

In our computer example:

Without Facade:

```text
Client → CPU
       → Memory
       → BIOS
       → HardDrive
       → OperatingSystem
```

The client needs to know about every subsystem.

With Facade:

```text
Client → ComputerFacade → Subsystems
```

The client communicates only with the Facade.

The Facade handles communication with the subsystem classes.

This reduces the number of direct relationships the client needs to maintain and supports the Principle of Least Knowledge.

**Important:** The Principle of Least Knowledge is a design guideline, not a strict rule that a class can interact with only one object.

---

## 7. Facade vs Adapter Design Pattern

Both Facade and Adapter are structural design patterns.

Their UML structures can look similar because both may contain a class that communicates with other classes.

However, their intentions are different.

| Adapter Pattern | Facade Pattern |
|---|---|
| Makes incompatible interfaces work together | Simplifies access to a complex subsystem |
| Converts one interface into another | Provides a unified interface |
| Mainly focuses on compatibility | Mainly focuses on simplicity |
| Wraps an existing incompatible class | Coordinates multiple subsystem classes |
| Example: Connecting PayPal to a common payment interface | Example: Starting a computer through one method |

### Remember the Difference

**Adapter:** I have an existing class, but its interface does not match what my application expects. I need to convert it.

**Facade:** I have multiple classes working together, but I want to provide a simpler way to access them.

---

## 8. Other Real-World Applications of Facade

The Facade Pattern is useful in many applications.

### 1. Game Engines

A game engine such as Unity provides simplified interfaces for operations such as loading a scene or starting a game.

Internally, multiple subsystems handle:

- Asset loading.
- Memory management.
- Physics calculations.
- Rendering.
- Audio processing.

The developer does not need to manually coordinate every internal subsystem for each high-level operation.

### 2. Payment Systems

Consider a payment operation.

A single payment request may internally involve:

- Checking the account balance.
- Validating the PIN.
- Performing fraud detection.
- Processing the transaction.
- Sending a notification.

A Facade can provide a simplified payment operation that coordinates these services.

### 3. Home Automation

A smart home application may contain:

- Lights.
- Fans.
- Air conditioners.
- Security systems.
- Entertainment systems.

Instead of controlling each device separately, a HomeFacade can provide methods such as `startMovieMode()` or `leaveHome()`.

### 4. Computer Startup

Our main example demonstrates how one method can coordinate CPU, memory, BIOS, storage, and operating system operations.

---

## 9. Advantages of the Facade Design Pattern

1. **Simplicity:** Provides a simple interface to a complex subsystem.
2. **Loose Coupling:** Reduces direct dependencies between clients and subsystem classes.
3. **Maintainability:** Internal subsystem changes can often be handled without modifying client code.
4. **Encapsulation:** Hides the internal coordination and complexity of subsystem operations.
5. **Readability:** Makes client code easier to understand.
6. **Principle of Least Knowledge:** Encourages clients to interact with a simplified interface rather than many internal components.

## 10. When Should We Use the Facade Pattern?

Use the Facade Pattern when:

- A subsystem contains many interdependent classes.
- Clients should not know the internal implementation details.
- A complex operation requires coordination between multiple components.
- You want to provide a simplified entry point to an existing system.
- You want to reduce direct dependencies between clients and subsystem classes.

---

## 11. Key Takeaways

- Facade is a **structural design pattern**.
- It provides a simplified, unified interface to a complex subsystem.
- It hides internal subsystem complexity from the client.
- The Facade coordinates multiple subsystem classes.
- The client interacts with the Facade instead of directly accessing every subsystem.
- It reduces unnecessary dependencies and supports loose coupling.
- It supports the Principle of Least Knowledge (Law of Demeter).
- It makes applications easier to use, understand, and maintain.

### Remember

**Facade Pattern = Hide complexity behind a simple interface.**

Instead of making the client communicate with multiple classes, provide one unified gateway that handles the internal coordination.

Just like a hotel reception coordinates different departments, a Facade coordinates different subsystem classes so the client can get the work done through one simple interface.