# Bridge Pattern

## Overview
The **Bridge pattern** is a structural design pattern that **decouples an abstraction from its implementation** so that both can evolve independently. It allows you to create a **flexible architecture** by separating high-level logic from platform-specific details.

### Key Concepts:
- **Abstraction:** The high-level control layer (interface or abstract class).
- **Implementation:** The low-level details (another interface or abstract class).
- **Concrete Implementations:** Specific implementations of the low-level details.
- **Bridge:** The link between abstraction and implementation.

## Real-Life Analogies
### 1. **Remote Control and Devices**
- A **remote control** (abstraction) can work with multiple devices like **TV, Sound System, or Projector** (implementations).
- The bridge allows adding new devices without modifying the remote control.

### 2. **Payment Systems**
- A **Payment Processor** (abstraction) can work with different **Payment Gateways** (implementations like PayPal, Stripe, or Razorpay).
- The bridge allows adding new payment gateways without changing the payment processor.

---

## Java Implementation

### Step 1: Define the Implementation Interface
```java
interface Device {
    void turnOn();
    void turnOff();
    void setVolume(int volume);
}
```

### Step 2: Create Concrete Implementations
```java
class TV implements Device {
    @Override
    public void turnOn() {
        System.out.println("TV is turned ON");
    }
    
    @Override
    public void turnOff() {
        System.out.println("TV is turned OFF");
    }
    
    @Override
    public void setVolume(int volume) {
        System.out.println("TV volume set to " + volume);
    }
}

class Radio implements Device {
    @Override
    public void turnOn() {
        System.out.println("Radio is turned ON");
    }
    
    @Override
    public void turnOff() {
        System.out.println("Radio is turned OFF");
    }
    
    @Override
    public void setVolume(int volume) {
        System.out.println("Radio volume set to " + volume);
    }
}
```

### Step 3: Define the Abstraction
```java
abstract class RemoteControl {
    protected Device device;
    
    protected RemoteControl(Device device) {
        this.device = device;
    }
    
    abstract void powerOn();
    abstract void powerOff();
    abstract void volumeUp();
}
```

### Step 4: Create Refined Abstractions
```java
class BasicRemote extends RemoteControl {
    public BasicRemote(Device device) {
        super(device);
    }
    
    @Override
    void powerOn() {
        device.turnOn();
    }
    
    @Override
    void powerOff() {
        device.turnOff();
    }
    
    @Override
    void volumeUp() {
        device.setVolume(10);
    }
}

class AdvancedRemote extends RemoteControl {
    public AdvancedRemote(Device device) {
        super(device);
    }
    
    @Override
    void powerOn() {
        System.out.println("Advanced Remote: Turning device ON");
        device.turnOn();
    }
    
    @Override
    void powerOff() {
        System.out.println("Advanced Remote: Turning device OFF");
        device.turnOff();
    }
    
    @Override
    void volumeUp() {
        System.out.println("Advanced Remote: Increasing volume");
        device.setVolume(20);
    }
}
```

### Step 5: Using the Bridge Pattern
```java
public class BridgePatternDemo {
    public static void main(String[] args) {
        Device tv = new TV();
        Device radio = new Radio();
        
        RemoteControl basicRemote = new BasicRemote(tv);
        RemoteControl advancedRemote = new AdvancedRemote(radio);
        
        basicRemote.powerOn();
        basicRemote.volumeUp();
        basicRemote.powerOff();
        
        System.out.println("-------------------");
        
        advancedRemote.powerOn();
        advancedRemote.volumeUp();
        advancedRemote.powerOff();
    }
}
```

### Output:
```
TV is turned ON
TV volume set to 10
TV is turned OFF
-------------------
Advanced Remote: Turning device ON
Radio is turned ON
Advanced Remote: Increasing volume
Radio volume set to 20
Advanced Remote: Turning device OFF
Radio is turned OFF
```

---

## Benefits
✅ **Decouples abstraction from implementation**, allowing independent changes.
✅ **Increases flexibility** in adding new abstractions or implementations.
✅ **Follows Open/Closed Principle**, making it easy to extend.

## When to Use
✅ When you need to **decouple abstraction from implementation**.
✅ When you expect **frequent changes** in both abstraction and implementation.
✅ When designing **cross-platform applications**.

## Drawbacks
❌ **Adds complexity** due to multiple layers of abstraction.
❌ **Overhead** in managing separate interfaces.

## Variations
- **Double Bridge:** Uses two layers of abstraction (e.g., UI frameworks with different renderers).
- **Messaging Bridge:** Used in message broker integrations.

## Conclusion
The **Bridge pattern** is an essential tool for creating flexible architectures that support **multiple variations of abstractions and implementations** independently. It is commonly used in **UI frameworks, payment systems, and device control systems**.

