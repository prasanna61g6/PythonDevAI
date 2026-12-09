# Observer Design Pattern

## 1. What is the Observer Design Pattern?

The **Observer Design Pattern** is a behavioral design pattern in which one object automatically notifies multiple other objects whenever its state changes or an event occurs.

It establishes a **one-to-many relationship** between objects.

- **Subject:** The object whose state changes or whose events need to be observed.
- **Observers:** The objects interested in receiving updates from the subject.

Whenever something happens in the subject, all its registered observers are automatically notified.

### Real-World Example: YouTube Channel

Consider a YouTube channel named *The Curious Coder*.

- The YouTube channel acts as the **Subject**.
- People who subscribe to the channel act as **Observers**.
- Whenever the channel uploads a new video, all its subscribers receive a notification.

Instead of manually notifying every subscriber, the channel automatically notifies everyone registered with it.

This is exactly how the Observer Design Pattern works.

---

## 2. What Problem Does It Solve?

Imagine an application where multiple objects need to know whenever another object changes.

For example, consider a YouTube channel with thousands of subscribers.

Whenever a new video is uploaded:

1. The channel should identify all registered subscribers.
2. It should notify each subscriber.
3. Each subscriber should receive information about the newly uploaded video.

Without the Observer Pattern, we might end up writing separate notification logic for every subscriber or tightly coupling the subject with different subscriber implementations.

The Observer Pattern provides a structured way to manage these relationships.

It allows the subject to notify multiple observers without knowing their specific implementation details.

---

## 3. Basic Structure

The Observer Pattern consists of two main components.

**1. Subject**
- Maintains a list of observers.
- Provides methods to subscribe and unsubscribe observers.
- Notifies all registered observers whenever an event occurs.

**2. Observer**
- Defines an `update()` method.
- Receives notifications from the subject.
- Implements its own behavior whenever an update is received.

### Relationship

```text
                 Subject
            (YouTube Channel)
                    |
             Observer List
                    |
        -------------------------
        |           |           |
    Observer 1  Observer 2  Observer 3
        |           |           |
      Update      Update      Update
```

The subject maintains a one-to-many relationship with observers.

Whenever the subject triggers a notification, it loops through the observer list and invokes the `update()` method of each observer.

---

## 4. Implementation Using Java

Let's implement the Observer Pattern using the YouTube channel example.

### Step 1: Create the Observer Class

First, create a `YouTubeSubscriber` class.

Each subscriber has a name and a unique ID.

```java
class YouTubeSubscriber {
    private String name;
    private int id;

    public YouTubeSubscriber(String name, int id) {
        this.name = name;
        this.id = id;
    }

    public void update() {
        System.out.println("Received notification");
    }
}
```

**Explanation:**

- `name` and `id` represent subscriber information.
- `update()` represents the action performed whenever a subscriber receives a notification.

### Step 2: Create the Subject Class

Create a class called `TheCuriousCoderChannel`.

Since a channel can have multiple subscribers, we maintain a list of subscribers.

```java
class TheCuriousCoderChannel {

    private List<YouTubeSubscriber> subscribers = new ArrayList<>();

    public void subscribe(YouTubeSubscriber subscriber) {
        subscribers.add(subscriber);
    }

    public void notifySubscribers() {
        for (YouTubeSubscriber subscriber : subscribers) {
            subscriber.update();
        }
    }
}
```

**Explanation:**

- `subscribers`: Maintains a list of registered subscribers.
- `subscribe()`: Adds a new subscriber to the list.
- `notifySubscribers()`: Iterates through the list and calls the `update()` method of every subscriber.

### Step 3: Trigger Notifications When an Event Occurs

In our example, the event is uploading a new video.

```java
public void uploadVideo() {
    System.out.println("Video has been uploaded");
    notifySubscribers();
}
```

This method belongs inside the subject class.

Whenever a video is uploaded:

1. The upload message is displayed.
2. `notifySubscribers()` is called.
3. Every registered subscriber receives a notification.

### Step 4: Create Subscribers and Test the Implementation

Create subscriber objects and register them with the channel.

```java
YouTubeSubscriber s1 = new YouTubeSubscriber("Naman", 1);
YouTubeSubscriber s2 = new YouTubeSubscriber("Harshit", 2);
YouTubeSubscriber s3 = new YouTubeSubscriber("Manvi", 3);
YouTubeSubscriber s4 = new YouTubeSubscriber("Chahat", 4);

TheCuriousCoderChannel channel = new TheCuriousCoderChannel();

channel.subscribe(s1);
channel.subscribe(s2);
channel.subscribe(s3);
channel.subscribe(s4);

channel.uploadVideo();
```

**Output:**

```text
Video has been uploaded
Received notification
Received notification
Received notification
Received notification
```

All four subscribers receive notifications when the channel uploads a video.

This completes the basic implementation.

---

## 5. Passing Additional Information to Observers

So far, our subscribers only receive a generic notification.

But in a real application, subscribers should know which video was uploaded.

For example:
- Video title.
- Video file name.
- Video description.
- Thumbnail.
- Upload timestamp.

Initially, we might modify the `update()` method to accept additional arguments.

```java
public void update(String title, String fileName) {
    System.out.println("Uploaded video: " + title);
    System.out.println("File name: " + fileName);
}
```

However, there is a problem with this approach.

### Problem: Too Many Method Arguments

Imagine that the channel starts storing more information about every video.

If we keep adding parameters to the `update()` method, it becomes lengthy and difficult to maintain.

For example:

```java
update(title, fileName, description, thumbnail, timestamp);
```

Every time we introduce a new field, we need to modify the method signature and its implementations.

### Solution: Pass the Subject Reference

Instead of passing every individual field, we can pass the reference of the entire subject object.

Modify the notification method:

```java
public void notifySubscribers() {
    for (YouTubeSubscriber subscriber : subscribers) {
        subscriber.update(this);
    }
}
```

Here, `this` represents the current `TheCuriousCoderChannel` object.

Now modify the observer's update method:

```java
public void update(TheCuriousCoderChannel channel) {
    System.out.println(channel.getVideoTitle());
    System.out.println(channel.getVideoFileName());
}
```

We also provide getter methods inside the subject:

```java
public String getVideoTitle() {
    return videoTitle;
}

public String getVideoFileName() {
    return videoFileName;
}
```

Now, whenever the subject notifies its observers, it passes its own reference.

The observers can access whatever information they need through the getter methods.

**Why is this better?**

- We don't need to keep adding parameters.
- Observers can access different subject information.
- The update method remains simpler.
- Adding new fields does not require changing the update method signature.

An important point: The observer receives a reference to the subject, not a separate copy of the subject.

---

## 6. Making the Design Generic Using an Interface

There is still one limitation in our current implementation.

Our subject maintains a list of `YouTubeSubscriber` objects.

This means it only supports YouTube subscribers.

But imagine that the channel wants to notify followers on different platforms:

- YouTube subscribers.
- Instagram followers.
- Telegram followers.
- LinkedIn followers.

Creating separate notification logic for every platform would make the design tightly coupled.

### Solution: Introduce an Observer Interface

Instead of depending on a specific subscriber class, we introduce an interface called `Subscriber`.

```java
interface Subscriber {
    void update(TheCuriousCoderChannel channel);
}
```

This interface defines a common contract.

Any class that wants to receive notifications must implement the `Subscriber` interface and provide its own implementation of `update()`.

### Implement the Interface

**YouTube Subscriber:**

```java
class YouTubeSubscriber implements Subscriber {

    @Override
    public void update(TheCuriousCoderChannel channel) {
        System.out.println(
            "YouTube notification: " + channel.getVideoTitle()
        );
    }
}
```

**Instagram Subscriber:**

```java
class InstagramSubscriber implements Subscriber {

    @Override
    public void update(TheCuriousCoderChannel channel) {
        System.out.println(
            "Instagram notification: " + channel.getVideoTitle()
        );
    }
}
```

Both classes implement the same interface but have different notification behaviors.

### Modify the Subject

Instead of maintaining a list of `YouTubeSubscriber` objects, we maintain a list of the generic `Subscriber` interface.

Previously:

```java
List<YouTubeSubscriber> subscribers;
```

Now:

```java
List<Subscriber> subscribers;
```

The subscribe method also accepts the interface:

```java
public void subscribe(Subscriber subscriber) {
    subscribers.add(subscriber);
}
```

The notification method becomes:

```java
public void notifySubscribers() {
    for (Subscriber subscriber : subscribers) {
        subscriber.update(this);
    }
}
```

The subject no longer depends on a specific subscriber implementation.

Any class implementing the `Subscriber` interface can register itself with the channel.

This makes the design flexible, extensible, and loosely coupled.

---

## 7. Implementation Using Python

Python provides the same Observer Pattern functionality as Java. However, instead of Java interfaces, we can use abstract base classes (`ABC`) to define the observer contract.

### 1. Observer Abstraction

Use `ABC` and `@abstractmethod` to define a common contract for all observers.

```python
from abc import ABC, abstractmethod

class Subscriber(ABC):

    @abstractmethod
    def update(self, channel):
        pass
```

Every subscriber class must implement the `update()` method.

### 2. Concrete Observers

Create different subscriber classes that implement the `Subscriber` abstraction.

```python
class YouTubeSubscriber(Subscriber):

    def update(self, channel):
        print("New video:", channel.video_title)


class InstagramSubscriber(Subscriber):

    def update(self, channel):
        print("Instagram notification:", channel.video_title)
```

Both classes implement the same method but have different notification behaviors.

### 3. Subject

The subject maintains a list of observers and provides methods to manage and notify them.

```python
class TheCuriousCoderChannel:

    def __init__(self):
        self.subscribers = []
        self.video_title = None

    def subscribe(self, subscriber):
        self.subscribers.append(subscriber)

    def unsubscribe(self, subscriber):
        self.subscribers.remove(subscriber)

    def notify_subscribers(self):
        for subscriber in self.subscribers:
            subscriber.update(self)
```

**Important points:**

- `subscribers` stores all registered observers.
- `subscribe()` adds an observer.
- `unsubscribe()` removes an observer.
- `notify_subscribers()` calls the `update()` method of every observer.
- `self` passes the current subject object to the observers.

### 4. Triggering an Event

Whenever a new video is uploaded, the subject updates its state and notifies all observers.

```python
def upload_video(self, title):
    self.video_title = title
    print("Video uploaded:", title)
    self.notify_subscribers()
```

This method belongs inside the subject class.

Here, `self` represents the current object, just like Java's `this` keyword.

### 5. Usage

Create different observers, register them with the subject, and trigger an event.

```python
channel = TheCuriousCoderChannel()

youtube = YouTubeSubscriber()
instagram = InstagramSubscriber()

channel.subscribe(youtube)
channel.subscribe(instagram)

channel.upload_video("Observer Pattern")
```

**Output:**

```text
Video uploaded: Observer Pattern
New video: Observer Pattern
Instagram notification: Observer Pattern
```

The same subject successfully notifies different types of observers.

### Java vs Python

| Concept | Java | Python |
|---|---|---|
| Observer abstraction | Interface | ABC |
| Abstract method | Interface method | `@abstractmethod` |
| Current object reference | `this` | `self` |
| Observer collection | ArrayList | List |
| Add observer | `add()` | `append()` |
| Remove observer | `remove()` | `remove()` |

The underlying design remains the same in both languages. Python uses `ABC` for abstraction, while Java uses interfaces.

---

## 8. Final Structure of the Observer Pattern

```text
                Subscriber Interface
                  + update(channel)
                         |
             -------------------------
             |                       |
      YouTubeSubscriber      InstagramSubscriber
             |                       |
             -------------------------
                         |
                  Subject/Channel
                         |
                 List<Subscriber>
                         |
                  notifySubscribers()
                         |
                 Calls update(this)
                         |
             All registered observers
                  receive updates
```

### Execution Flow

1. Different observer objects are created.
2. Observers register themselves with the subject using `subscribe()`.
3. The subject maintains all registered observers in a list.
4. An event occurs, such as uploading a video.
5. The subject updates its own state.
6. The subject calls `notifySubscribers()`.
7. It iterates through the observer list.
8. It invokes the `update()` method on every observer.
9. Each observer receives the subject reference and accesses the information it needs.
10. Every observer performs its own notification behavior.

---

## 9. Key Characteristics

- **Behavioral Design Pattern:** Focuses on communication and interaction between objects.
- **One-to-Many Relationship:** One subject can notify multiple observers.
- **Loose Coupling:** The subject depends on an observer abstraction rather than concrete observer classes.
- **Automatic Notification:** Observers receive updates whenever the subject triggers a notification.
- **Dynamic Subscription:** Observers can be added or removed at runtime.
- **Extensibility:** New observer implementations can be introduced without modifying the subject's notification logic.

---

## 10. Advantages

1. **Loose Coupling:** The subject does not need to know the internal implementation of its observers.
2. **Easy Extensibility:** New observer types can be introduced by implementing the observer interface.
3. **Automatic Updates:** All registered observers receive notifications whenever an event occurs.
4. **Separation of Responsibilities:** The subject manages events, while observers handle their own responses.
5. **Reusability:** The same subject-observer communication structure can be reused in different applications.

## 11. Disadvantages

1. **Notification Overhead:** Notifying a large number of observers can affect performance.
2. **Notification Order:** The order in which observers receive updates may depend on the implementation.
3. **Memory Management:** If observers are not properly unsubscribed, the subject may continue holding references to them.
4. **Debugging Complexity:** When one event triggers multiple observers, tracing the complete execution flow can become difficult.

---

## 12. Real-World Applications

The Observer Pattern is commonly used in:

- **YouTube Notifications:** Subscribers receive updates whenever a new video is uploaded.
- **Social Media:** Followers receive notifications when someone posts new content.
- **Stock Market Applications:** Investors receive updates whenever stock prices change.
- **Weather Applications:** Different displays receive updates whenever weather conditions change.
- **Event Handling:** UI components respond to button clicks, mouse movements, and other events.
- **Notification Systems:** Email, SMS, and push notification services respond to application events.

---

## 13. Important Points to Remember

| Component | Responsibility |
|---|---|
| Subject | Maintains the observer list |
| Observer Interface | Defines the update contract |
| Concrete Observer | Implements notification behavior |
| `subscribe()` | Registers an observer |
| `unsubscribe()` | Removes an observer |
| `notifySubscribers()` | Notifies all registered observers |
| `update()` | Receives notifications |
| `this` / `self` | Passes the current subject reference |

### Interview Takeaway

The Observer Design Pattern establishes a one-to-many dependency between objects. When the subject changes its state or an event occurs, all registered observers are automatically notified through a common update interface.

The most important implementation concepts are:

1. Maintain a list of observers inside the subject.
2. Use an observer interface or abstraction to achieve loose coupling.
3. Notify all observers using a loop.
4. Pass the subject reference when observers need access to its state.

**In simple words:** One object changes, and all the objects interested in that change are automatically informed.