# Command Pattern

## Overview
The **Command pattern** is a behavioral design pattern that turns a request into a stand-alone object, containing all the information about the request. This allows requests to be parameterized, delayed, logged, or even undone.

### Key Concepts:
- **Command:** Encapsulates the request as an object.
- **Invoker:** Triggers the command execution.
- **Receiver:** The actual business logic that processes the request.
- **Client:** Creates command objects and associates them with receivers.

## Real-Life Analogies
### 1. **Remote Control for a TV**
- Each button on the remote acts as a command (e.g., turn on, turn off, change channel).
- The remote (Invoker) triggers commands.
- The TV (Receiver) processes the commands and performs actions.

### 2. **Text Editor (Undo/Redo Functionality)**
- Each user action (typing, deleting, formatting) is encapsulated as a command.
- Commands can be executed, stored, and undone if needed.
- The history of commands enables redo functionality.

---

## Java Implementation

### Step 1: Define the Command Interface
```java
interface Command {
    void execute();
}
```

### Step 2: Implement Concrete Commands
```java
class LightOnCommand implements Command {
    private Light light;
    
    public LightOnCommand(Light light) {
        this.light = light;
    }
    
    @Override
    public void execute() {
        light.turnOn();
    }
}

class LightOffCommand implements Command {
    private Light light;
    
    public LightOffCommand(Light light) {
        this.light = light;
    }
    
    @Override
    public void execute() {
        light.turnOff();
    }
}
```

### Step 3: Define the Receiver
```java
class Light {
    public void turnOn() {
        System.out.println("Light is ON");
    }
    
    public void turnOff() {
        System.out.println("Light is OFF");
    }
}
```

### Step 4: Implement the Invoker
```java
class RemoteControl {
    private Command command;
    
    public void setCommand(Command command) {
        this.command = command;
    }
    
    public void pressButton() {
        command.execute();
    }
}
```

### Step 5: Using the Command Pattern
```java
public class CommandPatternDemo {
    public static void main(String[] args) {
        Light light = new Light();
        Command lightOn = new LightOnCommand(light);
        Command lightOff = new LightOffCommand(light);
        
        RemoteControl remote = new RemoteControl();
        
        remote.setCommand(lightOn);
        remote.pressButton();
        
        remote.setCommand(lightOff);
        remote.pressButton();
    }
}
```

### Output:
```
Light is ON
Light is OFF
```

---

## Benefits
✅ **Decouples sender and receiver**, making the system more flexible.
✅ **Supports undo/redo functionality** by maintaining command history.
✅ **Encapsulates requests**, allowing them to be logged or queued.

## When to Use
✅ When you need **decoupling** between objects that send and process requests.
✅ When commands need to be **stored, logged, or executed later**.
✅ When implementing **undo/redo mechanisms**.

## Drawbacks
❌ Can lead to **increased complexity** with many concrete command classes.
❌ Requires **additional memory** to store command history.

## Variations
- **Macro Command:** Combines multiple commands into a single command.
- **Queue-based Commands:** Useful for job scheduling.
- **Undoable Commands:** Enables reversing executed commands.

## Conclusion
The **Command pattern** is widely used in UI frameworks, transaction-based systems, and macro recording functionalities. It enhances flexibility by encapsulating requests as objects, making it easier to manage and extend commands dynamically.

