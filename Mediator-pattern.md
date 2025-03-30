# Mediator Pattern

## Overview
The **Mediator pattern** is a behavioral design pattern that promotes loose coupling by centralizing communication between objects. Instead of objects communicating directly, they interact through a **mediator**, reducing dependencies and making the system easier to maintain.

### Key Concepts:
- **Mediator:** Defines communication between objects.
- **Colleagues:** The components that communicate via the mediator.
- **Concrete Mediator:** Implements communication logic.
- **Concrete Colleague:** Objects that rely on the mediator for interaction.

## Real-Life Analogies
### 1. **Air Traffic Control (ATC)**
- Planes do not communicate directly but use an ATC tower (Mediator) to coordinate landings and take-offs.
- Ensures a smooth, collision-free operation.

### 2. **Customer Support Chat System**
- Customers and agents communicate via a chat server (Mediator) rather than direct messages.
- Enables logging, filtering, and routing of messages.

---

## Java Implementation

### Step 1: Define the Mediator Interface
```java
interface Mediator {
    void sendMessage(String message, Colleague colleague);
}
```

### Step 2: Implement the Concrete Mediator
```java
import java.util.ArrayList;
import java.util.List;

class ChatMediator implements Mediator {
    private List<Colleague> users = new ArrayList<>();
    
    public void addUser(Colleague user) {
        users.add(user);
    }
    
    @Override
    public void sendMessage(String message, Colleague sender) {
        for (Colleague user : users) {
            if (user != sender) {
                user.receive(message);
            }
        }
    }
}
```

### Step 3: Define the Colleague Interface
```java
abstract class Colleague {
    protected Mediator mediator;
    protected String name;
    
    public Colleague(Mediator mediator, String name) {
        this.mediator = mediator;
        this.name = name;
    }
    
    public abstract void send(String message);
    public abstract void receive(String message);
}
```

### Step 4: Implement Concrete Colleagues
```java
class User extends Colleague {
    public User(Mediator mediator, String name) {
        super(mediator, name);
    }
    
    @Override
    public void send(String message) {
        System.out.println(name + " sends: " + message);
        mediator.sendMessage(message, this);
    }
    
    @Override
    public void receive(String message) {
        System.out.println(name + " receives: " + message);
    }
}
```

### Step 5: Using the Mediator Pattern
```java
public class MediatorPatternDemo {
    public static void main(String[] args) {
        ChatMediator mediator = new ChatMediator();
        
        Colleague user1 = new User(mediator, "Alice");
        Colleague user2 = new User(mediator, "Bob");
        Colleague user3 = new User(mediator, "Charlie");
        
        mediator.addUser(user1);
        mediator.addUser(user2);
        mediator.addUser(user3);
        
        user1.send("Hello everyone!");
    }
}
```

### Output:
```
Alice sends: Hello everyone!
Bob receives: Hello everyone!
Charlie receives: Hello everyone!
```

---

## Benefits
✅ **Reduces direct dependencies** between objects.
✅ **Simplifies object communication** by centralizing it.
✅ **Enhances maintainability** by decoupling objects.

## When to Use
✅ When a system has **many interacting objects** leading to complex dependencies.
✅ When interactions need to be **centralized and managed efficiently**.
✅ When improving **scalability** by reducing tight coupling.

## Drawbacks
❌ The mediator can become a **bottleneck** if it handles too many responsibilities.
❌ Overuse may **lead to a complex central mediator**.

## Variations
- **GUI Mediator:** Manages interactions between UI components.
- **Messaging Broker:** Centralizes communication in distributed systems.
- **Event Dispatcher:** Routes events to appropriate handlers.

## Conclusion
The **Mediator pattern** is useful for reducing tight coupling and centralizing communication. It is commonly used in **GUIs, messaging systems, and collaborative applications** where multiple objects need a structured way to interact.

