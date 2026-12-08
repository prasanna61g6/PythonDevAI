# Prototype Design Pattern

## 1. What is Prototype Design Pattern?

The Prototype Design Pattern is a **Creational Design Pattern** that creates new objects by copying an already existing object instead of creating every object from scratch.

Normally, whenever we create an object, its constructor initializes all the required properties. However, in some applications, object creation can be expensive because it involves database calls, loading large files, fetching configurations, or performing complex initialization.

If we need multiple objects with almost identical properties, repeating all these operations for every object wastes time and resources.

The Prototype Pattern solves this problem by creating one original object, called the **Prototype**, and using it as a template to create copies whenever needed.

These copies can then be modified independently according to our requirements.

**In simple words:** Instead of building the same object repeatedly, create it once, make copies of it, and customize those copies.

## 2. Real-World Problem

Imagine developing a multiplayer shooting game where we need to create multiple game bots.

Every bot has similar properties:

- Name
- Health
- Attack Power
- Weapons

Creating each bot from scratch requires loading configurations, initializing properties, and fetching resources.

For example, whenever a new bot is created, the application might need to:

1. Fetch the bot's configuration from a database.
2. Load its weapon details.
3. Initialize its health and attack power.
4. Load other required game resources.

Now imagine that we need five bots.

If creating one bot takes approximately 2 seconds, creating five bots individually could take around 10 seconds.

The problem is that all five bots have almost identical configurations, yet we are repeating the same expensive initialization process for every object.

**Problem:** Repeatedly creating similar objects from scratch wastes time and resources.

**Solution:** Create the first bot with the normal constructor and use it as a prototype. Clone this bot whenever we need another bot.

## 3. How Prototype Solves the Problem

The Prototype Pattern avoids repeated initialization by creating new objects from an existing, already initialized object.

The process works as follows:

1. **Create the original object:** Use the normal constructor to create the first game bot. This performs all the required expensive initialization.
2. **Use it as a prototype:** The original bot now contains all the initialized properties that other bots require.
3. **Clone the object:** Instead of calling the normal constructor again, create copies of the original bot.
4. **Customize the copies:** Change individual properties such as name, health, or attack power without affecting other copies.

The important point is that cloning copies the existing object's data rather than repeating the original initialization process.

This makes object creation faster when multiple objects share similar configurations.

## 4. Implementation

We will implement the Prototype Pattern using our GameBot example in both Java and Python.

### Step 1: Create the GameBot Class

First, create a class containing the properties required for a game bot.

The GameBot class contains three basic properties:

- `name`: Stores the bot's name.
- `health`: Represents the bot's health.
- `attackPower`: Represents the bot's attacking strength.

The constructor initializes these properties when the first bot is created.

In a real application, this constructor could also perform expensive operations such as database calls or resource loading.

**Java:**

```java
class GameBot {
    String name;
    int health;
    int attackPower;

    GameBot() {
        // Expensive initialization
        this.name = "Bot One";
        this.health = 100;
        this.attackPower = 50;
    }
}
```

**Python:**

```python
class GameBot:
    def __init__(self):
        # Expensive initialization
        self.name = "Bot One"
        self.health = 100
        self.attack_power = 50
```

In Java, `GameBot()` is the constructor, whereas in Python, `__init__()` initializes the object's properties.

At this stage, whenever we create a GameBot object, the constructor executes and initializes its properties.

### Step 2: Create a Copy Constructor

A copy constructor is a special constructor that accepts an existing object of the same class and copies its properties into a newly created object.

Unlike the normal constructor, which initializes properties with predefined values or performs expensive operations, the copy constructor uses the values of an already existing object.

For example, if the original bot has:

- Name: Bot One
- Health: 100
- Attack Power: 50

The copy constructor copies these same values into a new GameBot object.

**Java:**

```java
private GameBot(GameBot original) {
    this.name = original.name;
    this.health = original.health;
    this.attackPower = original.attackPower;
}
```

**Understanding the code:**

- `GameBot(GameBot original)` is the copy constructor.
- `original` represents the existing GameBot object whose properties are copied.
- `this.name = original.name` copies the original object's name into the new object.
- The same process happens for health and attack power.
- `private` restricts direct access to this constructor from outside the GameBot class. The cloning method inside the class can still call it.

The important difference is that this constructor does not repeat the expensive initialization. It simply copies the already available property values.

**Python:**

Python does not have a built-in copy constructor like Java. Instead, it provides the `copy` module, which allows us to create copies of existing objects.

```python
import copy

bot2 = copy.deepcopy(bot1)
```

**Understanding the code:**

- `import copy` imports Python's built-in copy module.
- `copy.deepcopy(bot1)` creates a new object by copying the original bot.
- `bot1` is the existing object.
- `bot2` is the newly created independent copy.

Python provides two important copying methods:

- `copy.copy()`: Performs a shallow copy.
- `copy.deepcopy()`: Performs a deep copy.

We will understand the difference between them in the upcoming sections.

### Step 3: Create a Cloning Method

Now that we have a copy constructor, we need a method that allows us to clone an existing object.

In Java, we create a custom method called `customizeClone()`.

**Java:**

```java
public GameBot customizeClone() {
    return new GameBot(this);
}
```

**Understanding the code:**

- `customizeClone()` is the method responsible for creating a copy of the current object.
- `this` refers to the current GameBot object on which the method is called.
- `new GameBot(this)` passes the current object to the copy constructor.
- The copy constructor copies its properties into a newly created GameBot object.
- Finally, the method returns that new object.

For example, if we call `bot1.customizeClone()`, the method passes `bot1` to the copy constructor and returns a new GameBot containing the same property values.

We use a custom method name instead of directly overriding Java's built-in `clone()` method to keep the implementation simple and avoid dealing with Java's additional cloning requirements.

**Python:**

Python does not require us to write a separate cloning method for this example because its copy module already provides the required functionality.

```python
bot2 = copy.deepcopy(bot1)
```

Here, `deepcopy()` performs the copying operation directly.

### Step 4: Create and Customize Cloned Objects

Now we can use the original bot as a prototype and create multiple copies.

The first object is created using the normal constructor. The remaining objects are created by cloning the first object.

**Java:**

```java
GameBot bot1 = new GameBot();

GameBot bot2 = bot1.customizeClone();
GameBot bot3 = bot1.customizeClone();

bot2.name = "Bot Two";
bot3.name = "Bot Three";
```

**Python:**

```python
bot1 = GameBot()

bot2 = copy.deepcopy(bot1)
bot3 = copy.deepcopy(bot1)

bot2.name = "Bot Two"
bot3.name = "Bot Three"
```

**Understanding what happens:**

1. `bot1` is created using the normal constructor. Its properties are initialized.
2. `bot2` is created by cloning `bot1`.
3. `bot3` is also created by cloning `bot1`.
4. Both cloned objects initially contain the same property values as the original bot.
5. We customize their names to distinguish them.

The important thing is that the expensive initialization happens only when `bot1` is created. The remaining bots are created by copying its existing data.

This is how the Prototype Pattern reduces object creation time.

**Performance comparison from the demonstration:**

| Without Prototype | With Prototype |
|---|---|
| Creates five bots from scratch | Creates one bot and clones four |
| Expensive initialization runs repeatedly | Expensive initialization runs once |
| Approximately 10 seconds | Approximately 2 seconds |

The actual performance improvement depends on the complexity of the object and the cost of its initialization.

## 5. Prototype Registry

Until now, we have created a prototype and cloned it directly whenever we needed another object.

But imagine our game has different types of bots:

- Sniper Bot
- Defender Bot
- Attack Bot
- Support Bot

Each bot has different configurations, such as health, attack power, and weapons.

As the number of prototypes increases, managing and accessing each prototype individually can become difficult.

We would need to remember which object represents each bot type and access the correct object whenever we want to clone it.

**Solution:** We can introduce a Prototype Registry.

### What is a Prototype Registry?

A Prototype Registry is a centralized collection that stores and manages prototype objects.

Instead of accessing each prototype directly, we register prototypes using unique keys. Whenever we need an object, we request it from the registry using its key.

The registry finds the corresponding prototype, clones it, and returns the newly created object.

**In simple words:** A Registry stores prototypes with names, finds the required prototype, and returns its clone whenever requested.

### How Does It Work?

1. Create different prototype objects with their required configurations.
2. Register each prototype in the registry using a unique key.
3. Request a particular prototype using its registered key.
4. The registry finds the corresponding prototype.
5. It creates and returns a clone of that prototype.
6. The client can customize the returned object without modifying the registered prototype.

### Implementation in Java

#### Step 1: Create Different Prototypes

We can use our existing GameBot class and create different bot configurations.

```java
GameBot sniper = new GameBot();
sniper.name = "Sniper";
sniper.health = 80;
sniper.attackPower = 100;

GameBot defender = new GameBot();
defender.name = "Defender";
defender.health = 150;
defender.attackPower = 40;
```

Here, we create two different prototype objects.

- The Sniper prototype has lower health but higher attack power.
- The Defender prototype has higher health but lower attack power.

These objects act as templates for creating more bots of their respective types.

#### Step 2: Create the Prototype Registry

We use a `HashMap` to store the prototypes.

```java
import java.util.HashMap;
import java.util.Map;

class BotRegistry {

    private Map<String, GameBot> prototypes = new HashMap<>();

    public void register(String key, GameBot bot) {
        prototypes.put(key, bot);
    }

    public GameBot getBot(String key) {
        return prototypes.get(key).customizeClone();
    }
}
```

**Understanding the code:**

- `HashMap` stores prototype objects as key-value pairs.
- `prototypes` is the collection that maintains all registered bot prototypes.
- `register()` accepts a key and a GameBot object.
- `prototypes.put(key, bot)` stores the given prototype using its key.
- `getBot()` searches for the prototype associated with the requested key.
- `customizeClone()` creates a new copy of the retrieved prototype.
- Finally, the registry returns the cloned object instead of exposing the original prototype.

For example, when we request the key `"sniper"`, the registry finds the Sniper prototype and returns its clone.

#### Step 3: Register and Retrieve Prototypes

```java
BotRegistry registry = new BotRegistry();

registry.register("sniper", sniper);
registry.register("defender", defender);

GameBot bot1 = registry.getBot("sniper");
GameBot bot2 = registry.getBot("defender");
```

**Understanding what happens:**

1. We create a `BotRegistry` object to manage our prototypes.
2. `register("sniper", sniper)` stores the Sniper prototype with the key `"sniper"`.
3. `register("defender", defender)` stores the Defender prototype with the key `"defender"`.
4. `getBot("sniper")` retrieves and clones the Sniper prototype.
5. `getBot("defender")` retrieves and clones the Defender prototype.

Now we can create different types of bots simply by providing their keys.

The client does not need to directly manage or remember the original prototype objects.

**Important:** In a production implementation, we should also check whether the requested key exists before cloning. Otherwise, an invalid key could result in a `NullPointerException`.

### Implementation in Python

Python dictionaries can be used to maintain a collection of prototypes.

#### Step 1: Create the Prototype Registry

```python
import copy

class BotRegistry:

    def __init__(self):
        self.prototypes = {}

    def register(self, key, bot):
        self.prototypes[key] = bot

    def get_bot(self, key):
        return copy.deepcopy(self.prototypes[key])
```

**Understanding the code:**

- `BotRegistry` is responsible for managing all registered prototypes.
- `self.prototypes = {}` creates an empty dictionary.
- `register()` stores a prototype using its corresponding key.
- `self.prototypes[key] = bot` adds the bot to the dictionary.
- `get_bot()` retrieves the prototype associated with the requested key.
- `copy.deepcopy()` creates an independent copy of the retrieved prototype.
- The copied object is returned to the client.

Here, the dictionary acts as our centralized prototype storage, just like the HashMap in Java.

#### Step 2: Register and Retrieve Prototypes

```python
registry = BotRegistry()

registry.register("sniper", sniper)
registry.register("defender", defender)

bot1 = registry.get_bot("sniper")
bot2 = registry.get_bot("defender")
```

**Understanding what happens:**

1. We create a BotRegistry object.
2. We register the Sniper and Defender prototypes using unique keys.
3. `get_bot("sniper")` retrieves and clones the Sniper prototype.
4. `get_bot("defender")` retrieves and clones the Defender prototype.

Now we can retrieve different bot types without directly accessing their original prototype objects.

### Prototype Without Registry vs. Prototype With Registry

| Without Registry | With Registry |
|---|---|
| Access prototypes directly | Access prototypes using keys |
| Client manages prototype references | Registry manages prototype references |
| Can become difficult with many prototypes | Centralized prototype management |
| Cloning is performed directly | Registry retrieves and clones |

### Advantages of Prototype Registry

1. **Centralized Management:** All prototypes are maintained in one place.
2. **Easy Retrieval:** Objects can be requested using simple keys.
3. **Reduced Coupling:** Clients do not need to know how prototypes are stored or created.
4. **Easy Extension:** New prototypes can be registered without changing the client-side retrieval logic.
5. **Reusability:** The same registered prototype can be cloned multiple times.

**Important Points:**

- Registry is an optional addition to the Prototype Pattern.
- Prototype works perfectly without a registry.
- Registry becomes useful when an application manages multiple prototype objects.
- The registry should return clones instead of the original stored objects.
- Shallow copy and deep copy considerations still apply to registered prototypes.

## 6. Shallow Copy vs. Deep Copy

Until now, our GameBot class contained simple properties such as strings and integers.

However, real-world objects can also contain other objects and mutable fields such as lists, dictionaries, and arrays.

Let's understand what happens when we add a `weapons` list to our GameBot class.

**Java:**

```java
ArrayList<String> weapons =
    new ArrayList<>(Arrays.asList("Pistol", "Rifle"));
```

**Python:**

```python
self.weapons = ["Pistol", "Rifle"]
```

Now imagine cloning a bot that already contains a weapons list.

The important question is: When we clone the bot, will the new bot receive a completely separate weapons list, or will it share the original list?

This is where shallow copy and deep copy become important.

### A. Shallow Copy

A shallow copy creates a new outer object but copies references to its nested objects instead of creating separate copies of those objects.

Let's understand this using our GameBot example.

Suppose `bot1` contains a weapons list with two weapons: Pistol and Rifle.

When we create a shallow copy, a new GameBot object is created, but its weapons property points to the same list as the original bot.

**Java:**

```java
private GameBot(GameBot original) {
    this.name = original.name;
    this.health = original.health;
    this.attackPower = original.attackPower;

    this.weapons = original.weapons;
}
```

**Python:**

```python
bot2 = copy.copy(bot1)
```

**Understanding the code:**

- A new GameBot object is created.
- Its basic properties are copied from the original object.
- The weapons list reference is also copied.
- Both objects now point to the same weapons list in memory.

Consider what happens when we add a new weapon to `bot2`.

```java
bot2.weapons.add("Sniper");
```

We intended to add the Sniper only to Bot Two.

However, because both bots share the same list, the original bot also gets the Sniper.

This happens because we did not create a new weapons list. We only copied the reference to the existing list.

**Problem:** Changes made to a shared mutable object through one clone can also affect the original object and other clones.

### B. Deep Copy

A deep copy creates a new outer object and also creates separate copies of its nested mutable objects.

Unlike shallow copying, deep copying ensures that each cloned object has its own independent nested objects.

Let's apply this to our GameBot example.

When we clone `bot1`, the new bot receives its own weapons list containing the same initial weapons.

**Java:**

```java
private GameBot(GameBot original) {
    this.name = original.name;
    this.health = original.health;
    this.attackPower = original.attackPower;

    this.weapons = new ArrayList<>(original.weapons);
}
```

**Python:**

```python
bot2 = copy.deepcopy(bot1)
```

**Understanding the code:**

- A new GameBot object is created.
- Its basic properties are copied from the original object.
- In Java, `new ArrayList<>(original.weapons)` creates a new list containing the original list's elements.
- In Python, `copy.deepcopy()` recursively copies nested objects as well.
- Each cloned bot now has its own weapons list.

Now consider adding a Sniper to Bot Two.

```java
bot2.weapons.add("Sniper");
```

This time, only Bot Two receives the new weapon.

The original bot remains unchanged because both objects have separate weapons lists.

**Important:** The Java example uses a new ArrayList to copy a list of strings. If the list contains mutable objects, those elements may also need to be copied individually or recursively to achieve a true deep copy.

### Difference Between Shallow Copy and Deep Copy

| Shallow Copy | Deep Copy |
|---|---|
| Creates a new outer object | Creates a new outer object |
| Shares nested mutable objects | Creates independent nested copies |
| Changes to shared objects may affect other clones | Changes remain independent |
| Generally faster | May require more time and memory |

**Remember:**

- Immutable values such as integers and strings can generally be copied directly.
- Mutable objects such as lists and dictionaries need special attention.
- Shallow copying shares references to nested objects.
- Deep copying creates independent copies of nested objects.

## 7. When to Use Prototype Pattern?

The Prototype Pattern is useful in situations where creating objects from scratch is expensive and multiple objects share similar properties.

Some practical examples include:

1. **Game Development:** Creating multiple game characters with similar health, attack power, and configurations.
2. **Vehicle Simulations:** Creating multiple vehicles with similar predefined properties.
3. **Document Templates:** Creating new documents by copying an existing template and modifying specific details.
4. **Graphical Applications:** Duplicating shapes, components, or objects with similar configurations.
5. **Complex Objects:** Creating copies of objects that require expensive initialization.

A Prototype Registry is particularly useful when we have many different prototype types and want to manage them centrally.

However, if objects have completely different properties and configurations, cloning may not provide any meaningful benefit.

## 8. Advantages

1. **Improved Performance:** Avoids repeating expensive initialization operations when creating similar objects.
2. **Reduced Code Duplication:** Reuses the existing object's configuration instead of writing initialization logic repeatedly.
3. **Flexibility:** Allows us to customize cloned objects after creation.
4. **Simplified Object Creation:** Makes it easier to create multiple objects from an existing prototype.
5. **Centralized Management:** A Prototype Registry makes it easier to store and retrieve multiple prototype types.

## 9. Disadvantages

1. **Copying Complexity:** Deep copying objects with complicated nested structures can be difficult.
2. **Reference Issues:** Shallow copying can cause unexpected changes because multiple objects may share the same mutable data.
3. **Memory Consumption:** Deep copying creates additional objects and may consume more memory.
4. **Not Always Suitable:** When objects are completely different, cloning and modifying them can become more complicated than creating them normally.
5. **Registry Management:** A registry requires proper key management and handling of missing prototypes.

## 10. Key Takeaways

- Prototype is a Creational Design Pattern.
- It creates new objects by cloning existing objects.
- It avoids repeating expensive initialization.
- A copy constructor can be used to implement cloning in Java.
- Python provides `copy.copy()` and `copy.deepcopy()`.
- Shallow copies share references to nested mutable objects.
- Deep copies create independent copies of nested mutable objects.
- A Prototype Registry centrally stores and manages prototypes.
- Registry allows clients to retrieve cloned objects using unique keys.
- Registry is optional and is useful when managing multiple prototype types.

**One-line Revision:** Prototype Design Pattern creates new objects by cloning an existing object instead of initializing every object from scratch, while a Prototype Registry centrally manages and retrieves those prototypes.