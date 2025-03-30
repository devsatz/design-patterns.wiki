# Memento Pattern

## Overview
The **Memento pattern** is a behavioral design pattern that allows an object's state to be saved and restored at a later time without exposing its internal structure. It is commonly used for undo/redo operations in applications.

### Key Concepts:
- **Memento:** Stores the state of an object.
- **Originator:** Creates and restores mementos.
- **Caretaker:** Manages mementos without modifying their contents.

## Real-Life Analogies
### 1. **Undo in a Text Editor**
- A text editor saves states as snapshots.
- Users can revert to previous states using undo.

### 2. **Game Save and Load**
- A game allows players to save progress.
- Players can load saved states to resume gameplay.

---

## Java Implementation

### Step 1: Define the Memento Class
```java
class Memento {
    private final String state;
    
    public Memento(String state) {
        this.state = state;
    }
    
    public String getState() {
        return state;
    }
}
```

### Step 2: Implement the Originator
```java
class Originator {
    private String state;
    
    public void setState(String state) {
        this.state = state;
        System.out.println("State set to: " + state);
    }
    
    public Memento saveStateToMemento() {
        return new Memento(state);
    }
    
    public void restoreStateFromMemento(Memento memento) {
        state = memento.getState();
        System.out.println("State restored to: " + state);
    }
}
```

### Step 3: Implement the Caretaker
```java
import java.util.ArrayList;
import java.util.List;

class Caretaker {
    private List<Memento> mementoList = new ArrayList<>();
    
    public void addMemento(Memento memento) {
        mementoList.add(memento);
    }
    
    public Memento getMemento(int index) {
        return mementoList.get(index);
    }
}
```

### Step 4: Using the Memento Pattern
```java
public class MementoPatternDemo {
    public static void main(String[] args) {
        Originator originator = new Originator();
        Caretaker caretaker = new Caretaker();
        
        originator.setState("State 1");
        caretaker.addMemento(originator.saveStateToMemento());
        
        originator.setState("State 2");
        caretaker.addMemento(originator.saveStateToMemento());
        
        originator.setState("State 3");
        System.out.println("Current State: " + originator.saveStateToMemento().getState());
        
        originator.restoreStateFromMemento(caretaker.getMemento(0));
        originator.restoreStateFromMemento(caretaker.getMemento(1));
    }
}
```

### Output:
```
State set to: State 1
State set to: State 2
State set to: State 3
Current State: State 3
State restored to: State 1
State restored to: State 2
```

---

## Benefits
✅ **Encapsulates state saving and restoration**.
✅ **Supports undo/redo functionality**.
✅ **Decouples state management from the main object**.

## When to Use
✅ When an application requires **undo/redo functionality**.
✅ When saving the **state history of an object is needed**.
✅ When implementing **checkpoint-based recovery mechanisms**.

## Drawbacks
❌ **Memory consumption** increases with multiple saved states.
❌ May require **careful state management** to avoid performance issues.

## Variations
- **Command History Memento:** Stores commands in history for undo operations.
- **Database Snapshot Memento:** Saves application state in a database for rollback.
- **Game State Memento:** Stores player progress to reload later.

## Conclusion
The **Memento pattern** is useful when an application requires **state saving and restoration**. It is commonly used in **text editors, games, and configuration settings** to enable undo/redo functionality and checkpoint-based recovery.

