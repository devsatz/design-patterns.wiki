# Decorator Pattern

## Overview
The **Decorator pattern** is a structural design pattern that allows behavior to be dynamically added to individual objects without affecting the behavior of other objects of the same class. It provides an alternative to subclassing for extending functionality.

### Key Concepts:
- **Component:** The base interface or abstract class defining the core functionality.
- **Concrete Component:** The class that implements the component interface.
- **Decorator:** A class that extends functionality by wrapping the component.
- **Concrete Decorators:** Implementations of decorators that add additional behavior.

## Real-Life Analogies
### 1. **Text Formatting in Editors**
- A plain text editor supports basic text input (Component).
- You can add **bold**, **italic**, or **underline** (Decorators) dynamically.
- Each formatting style wraps the original text input component.

### 2. **Coffee Customization**
- A basic coffee (Component) can be enhanced by adding milk, sugar, or flavors (Decorators) without modifying the base coffee class.

---

## Java Implementation

### Step 1: Define the Component Interface
```java
interface Beverage {
    String getDescription();
    double cost();
}
```

### Step 2: Create Concrete Component
```java
class PlainCoffee implements Beverage {
    @Override
    public String getDescription() {
        return "Plain Coffee";
    }
    
    @Override
    public double cost() {
        return 2.0;
    }
}
```

### Step 3: Create the Abstract Decorator
```java
abstract class BeverageDecorator implements Beverage {
    protected Beverage beverage;
    
    public BeverageDecorator(Beverage beverage) {
        this.beverage = beverage;
    }
    
    @Override
    public String getDescription() {
        return beverage.getDescription();
    }
    
    @Override
    public double cost() {
        return beverage.cost();
    }
}
```

### Step 4: Create Concrete Decorators
```java
class MilkDecorator extends BeverageDecorator {
    public MilkDecorator(Beverage beverage) {
        super(beverage);
    }
    
    @Override
    public String getDescription() {
        return beverage.getDescription() + ", Milk";
    }
    
    @Override
    public double cost() {
        return beverage.cost() + 0.5;
    }
}

class SugarDecorator extends BeverageDecorator {
    public SugarDecorator(Beverage beverage) {
        super(beverage);
    }
    
    @Override
    public String getDescription() {
        return beverage.getDescription() + ", Sugar";
    }
    
    @Override
    public double cost() {
        return beverage.cost() + 0.2;
    }
}
```

### Step 5: Using the Decorator Pattern
```java
public class DecoratorPatternDemo {
    public static void main(String[] args) {
        Beverage coffee = new PlainCoffee();
        System.out.println(coffee.getDescription() + " -> $" + coffee.cost());
        
        coffee = new MilkDecorator(coffee);
        System.out.println(coffee.getDescription() + " -> $" + coffee.cost());
        
        coffee = new SugarDecorator(coffee);
        System.out.println(coffee.getDescription() + " -> $" + coffee.cost());
    }
}
```

### Output:
```
Plain Coffee -> $2.0
Plain Coffee, Milk -> $2.5
Plain Coffee, Milk, Sugar -> $2.7
```

---

## Benefits
✅ **Extends behavior dynamically** without modifying existing code.
✅ **Follows Open/Closed Principle**, allowing new features without altering existing classes.
✅ **Promotes Single Responsibility Principle** by separating concerns.

## When to Use
✅ When you need to **add features dynamically** to an object at runtime.
✅ When you want to **avoid subclassing** to extend behavior.
✅ When different combinations of behaviors are required.

## Drawbacks
❌ **Complexity increases** with multiple decorators.
❌ **Debugging can be difficult** since multiple wrappers may exist.

## Variations
- **Transparent Decorator:** Ensures the client does not need to be aware of decoration.
- **Semi-Transparent Decorator:** Exposes additional methods beyond the base interface.

## Conclusion
The **Decorator pattern** is a powerful design pattern that allows flexible and dynamic behavior extension **without modifying existing code**, making it ideal for UI com