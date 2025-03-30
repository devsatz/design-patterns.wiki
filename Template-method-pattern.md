# Template Method Pattern

## Overview
The **Template Method pattern** is a behavioral design pattern that defines the **skeleton of an algorithm** in a base class and allows subclasses to provide specific implementations for some steps. This pattern promotes **code reuse and inversion of control**.

### Key Concepts:
- **Abstract Class:** Defines the template method and the overall algorithm structure.
- **Concrete Class:** Implements the variable steps of the algorithm.
- **Template Method:** Defines the sequence of steps, some of which are implemented in subclasses.

## Real-Life Analogies
### 1. **Coffee Brewing Process**
- The process of making coffee follows a **fixed sequence** (boil water, brew coffee, pour, add sugar/milk).
- Different coffee types (Espresso, Cappuccino) modify only certain steps.

### 2. **Document Generation**
- Generating documents follows a template (header, body, footer).
- Different document types (PDF, Word) implement specific rendering steps.

---

## Java Implementation

### Step 1: Define the Abstract Class with the Template Method
```java
abstract class Beverage {
    // Template method
    public final void prepareBeverage() {
        boilWater();
        brew();
        pourInCup();
        addCondiments();
    }
    
    protected abstract void brew();
    protected abstract void addCondiments();
    
    private void boilWater() {
        System.out.println("Boiling water");
    }
    
    private void pourInCup() {
        System.out.println("Pouring into cup");
    }
}
```

### Step 2: Implement Concrete Subclasses
```java
class Tea extends Beverage {
    @Override
    protected void brew() {
        System.out.println("Steeping the tea");
    }
    
    @Override
    protected void addCondiments() {
        System.out.println("Adding lemon");
    }
}

class Coffee extends Beverage {
    @Override
    protected void brew() {
        System.out.println("Dripping coffee through filter");
    }
    
    @Override
    protected void addCondiments() {
        System.out.println("Adding sugar and milk");
    }
}
```

### Step 3: Using the Template Method Pattern
```java
public class TemplateMethodPatternDemo {
    public static void main(String[] args) {
        System.out.println("Making Tea:");
        Beverage tea = new Tea();
        tea.prepareBeverage();
        
        System.out.println("\nMaking Coffee:");
        Beverage coffee = new Coffee();
        coffee.prepareBeverage();
    }
}
```

### Output:
```
Making Tea:
Boiling water
Steeping the tea
Pouring into cup
Adding lemon

Making Coffee:
Boiling water
Dripping coffee through filter
Pouring into cup
Adding sugar and milk
```

---

## Benefits
✅ **Promotes code reuse** by defining a common algorithm structure.
✅ **Encapsulates algorithm variations** in subclasses.
✅ **Simplifies maintenance** by centralizing algorithm structure.

## When to Use
✅ When multiple classes share a common algorithm with slight variations.
✅ When enforcing a standard process across multiple implementations.
✅ When reducing **code duplication** in subclasses.

## Drawbacks
❌ **Can lead to rigidity** if too many steps are fixed.
❌ **May require subclassing for every variation**, leading to class explosion.

## Variations
- **Hooks:** Allow subclasses to override certain steps optionally.
- **Strategy + Template Method:** Combines runtime behavior selection with reusable algorithm structures.

## Conclusion
The **Template Method pattern** helps define a reusable algorithm structure while allowing customization in certain steps. It is widely used in **frameworks, data parsers, and UI rendering systems**.

