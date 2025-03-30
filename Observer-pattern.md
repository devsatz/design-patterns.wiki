# Observer Pattern

## Overview
The **Observer pattern** is a behavioral design pattern that defines a one-to-many dependency between objects so that when one object (subject) changes its state, all its dependents (observers) are notified automatically. This pattern is widely used in event-driven systems.

### Key Concepts:
- **Subject:** Maintains a list of observers and notifies them of state changes.
- **Observer:** Receives updates when the subject changes.
- **Concrete Subject:** Implements the subject and manages observers.
- **Concrete Observer:** Implements the observer and updates based on subject changes.

## Real-Life Analogies
### 1. **YouTube Subscriptions**
- Users (observers) subscribe to a channel (subject).
- When the channel uploads a new video, all subscribers get notified.

### 2. **Stock Market Updates**
- Investors subscribe to stock price updates.
- When the stock price changes, all investors are notified.

---

## Java Implementation

### Step 1: Define the Observer Interface
```java
interface Observer {
    void update(String message);
}
```

### Step 2: Implement Concrete Observers
```java
class Subscriber implements Observer {
    private String name;
    
    public Subscriber(String name) {
        this.name = name;
    }
    
    @Override
    public void update(String message) {
        System.out.println(name + " received update: " + message);
    }
}
```

### Step 3: Define the Subject Interface
```java
import java.util.ArrayList;
import java.util.List;

interface Subject {
    void subscribe(Observer observer);
    void unsubscribe(Observer observer);
    void notifyObservers(String message);
}
```

### Step 4: Implement the Concrete Subject
```java
class YouTubeChannel implements Subject {
    private List<Observer> subscribers = new ArrayList<>();
    
    @Override
    public void subscribe(Observer observer) {
        subscribers.add(observer);
    }
    
    @Override
    public void unsubscribe(Observer observer) {
        subscribers.remove(observer);
    }
    
    @Override
    public void notifyObservers(String message) {
        for (Observer observer : subscribers) {
            observer.update(message);
        }
    }
    
    public void uploadVideo(String title) {
        System.out.println("New video uploaded: " + title);
        notifyObservers("New video available: " + title);
    }
}
```

### Step 5: Using the Observer Pattern
```java
public class ObserverPatternDemo {
    public static void main(String[] args) {
        YouTubeChannel channel = new YouTubeChannel();
        Observer subscriber1 = new Subscriber("Alice");
        Observer subscriber2 = new Subscriber("Bob");
        
        channel.subscribe(subscriber1);
        channel.subscribe(subscriber2);
        
        channel.uploadVideo("Observer Pattern Explained");
        
        channel.unsubscribe(subscriber1);
        channel.uploadVideo("Factory Pattern in Java");
    }
}
```

### Output:
```
New video uploaded: Observer Pattern Explained
Alice received update: New video available: Observer Pattern Explained
Bob received update: New video available: Observer Pattern Explained
New video uploaded: Factory Pattern in Java
Bob received update: New video available: Factory Pattern in Java
```

---

## Benefits
✅ **Decouples subjects and observers**.
✅ **Provides a dynamic subscription mechanism**.
✅ **Supports real-time event-driven communication**.

## When to Use
✅ When multiple objects need to listen to changes in another object.
✅ When implementing **event-driven systems**.
✅ When designing **publish-subscribe messaging systems**.

## Drawbacks
❌ **Can lead to memory leaks** if observers are not properly removed.
❌ **Can result in unexpected behavior** due to cascading notifications.

## Variations
- **Push Model:** The subject sends data along with the update notification.
- **Pull Model:** The observer requests data from the subject upon notification.

## Conclusion
The **Observer pattern** is essential for event-driven programming and real-time data updates. It is widely used in **GUI frameworks, notification systems, and messaging services**.

