# Facade Pattern

## Overview
The **Facade pattern** is a structural design pattern that provides a simplified, unified interface to a set of interfaces in a subsystem. It helps reduce dependencies between clients and complex subsystems by acting as a wrapper that simplifies interactions.

### Key Concepts:
- **Facade:** A simple interface that delegates requests to appropriate subsystem components.
- **Subsystem Components:** The complex classes that perform the actual work.
- **Client:** Uses the facade instead of interacting with subsystems directly.

## Real-Life Analogies
### 1. **Home Theater System**
- Instead of turning on the TV, speakers, DVD player, and adjusting settings separately, a **universal remote (Facade)** allows a single-button operation.

### 2. **Banking System**
- A **banking facade** provides a simplified API for transactions, while internally handling account verification, balance checks, and fund transfers.

---

## Java Implementation

### Step 1: Create Subsystem Components
```java
class CPU {
    void start() {
        System.out.println("CPU started");
    }
}

class Memory {
    void load() {
        System.out.println("Memory loaded");
    }
}

class HardDrive {
    void read() {
        System.out.println("Hard drive reading data");
    }
}
```

### Step 2: Create the Facade
```java
class ComputerFacade {
    private CPU cpu;
    private Memory memory;
    private HardDrive hardDrive;
    
    public ComputerFacade() {
        this.cpu = new CPU();
        this.memory = new Memory();
        this.hardDrive = new HardDrive();
    }
    
    public void startComputer() {
        System.out.println("Starting computer...");
        cpu.start();
        memory.load();
        hardDrive.read();
        System.out.println("Computer started successfully");
    }
}
```

### Step 3: Using the Facade Pattern
```java
public class FacadePatternDemo {
    public static void main(String[] args) {
        ComputerFacade computer = new ComputerFacade();
        computer.startComputer();
    }
}
```

### Output:
```
Starting computer...
CPU started
Memory loaded
Hard drive reading data
Computer started successfully
```

---

## Benefits
✅ **Simplifies client interaction** by providing a single entry point.
✅ **Reduces dependencies** on complex subsystems.
✅ **Follows the Principle of Least Knowledge** by exposing only what is necessary.

## When to Use
✅ When dealing with **complex subsystems** that need a unified, simpler interface.
✅ When you need to **decouple clients** from subsystem implementations.
✅ When **refactoring a legacy system** to improve maintainability.

## Drawbacks
❌ **Can become a god object** if too much responsibility is placed on the facade.
❌ **Limits flexibility** by restricting access to specific functionalities of subsystems.

## Variations
- **Abstract Facade:** Uses an interface for different facades in multiple systems.
- **Layered Facade:** Multiple facades for different modules in a large system.

## Conclusion
The **Facade pattern** is a powerful structural pattern that helps simplify complex subsystems, making them easier to use and maintain. It is widely used in **API design, frameworks, and large-scale applications** to enhance modularity and reduce system coupling.

