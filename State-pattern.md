# State Pattern

## Overview
The **State pattern** is a behavioral design pattern that allows an object to change its behavior when its internal state changes. The pattern encapsulates state-specific logic into separate classes and delegates state transitions to these classes.

### Key Concepts:
- **Context:** Maintains a reference to the current state and allows state transitions.
- **State Interface:** Defines common behavior for all concrete states.
- **Concrete States:** Implement specific behaviors based on the current state.

## Real-Life Analogies
### 1. **Traffic Light System**
- A traffic light transitions between **Red, Yellow, and Green** states.
- Each state dictates different behavior for vehicles.

### 2. **Document Workflow (Draft, Review, Approved)**
- A document can be in **Draft, Review, or Approved** state.
- Each state defines different actions a user can perform.

---

## Java Implementation

### Step 1: Define the State Interface
```java
interface State {
    void handleRequest();
}
```

### Step 2: Implement Concrete States
```java
class RedState implements State {
    @Override
    public void handleRequest() {
        System.out.println("Red Light - STOP");
    }
}

class GreenState implements State {
    @Override
    public void handleRequest() {
        System.out.println("Green Light - GO");
    }
}

class YellowState implements State {
    @Override
    public void handleRequest() {
        System.out.println("Yellow Light - SLOW DOWN");
    }
}
```

### Step 3: Implement the Context Class
```java
class TrafficLight {
    private State currentState;
    
    public void setState(State state) {
        this.currentState = state;
    }
    
    public void applyState() {
        currentState.handleRequest();
    }
}
```

### Step 4: Using the State Pattern
```java
public class StatePatternDemo {
    public static void main(String[] args) {
        TrafficLight trafficLight = new TrafficLight();
        
        trafficLight.setState(new RedState());
        trafficLight.applyState();
        
        trafficLight.setState(new GreenState());
        trafficLight.applyState();
        
        trafficLight.setState(new YellowState());
        trafficLight.applyState();
    }
}
```

### Output:
```
Red Light - STOP
Green Light - GO
Yellow Light - SLOW DOWN
```

---

## Benefits
✅ **Encapsulates state-specific behavior**.
✅ **Simplifies context logic by delegating behavior to state classes**.
✅ **Improves maintainability by reducing conditional statements**.

## When to Use
✅ When an object’s behavior depends on its state.
✅ When multiple conditional statements control state-dependent behavior.
✅ When implementing **finite state machines (FSMs)**.

## Drawbacks
❌ **Increases complexity** by introducing multiple state classes.
❌ **May require additional memory** due to multiple state objects.

## Variations
- **State Transition Table:** Uses a table to define transitions instead of separate classes.
- **Singleton State Instances:** Uses shared instances of state objects instead of creating new ones.

## Conclusion
The **State pattern** helps manage state-based behaviors effectively and is widely used in **workflow management systems, vending machines, and game development**.

