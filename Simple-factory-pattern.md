# Simple Factory Pattern

## Overview
The **Simple Factory pattern** is a creational design pattern that provides a single method to create instances of different types based on input parameters. It encapsulates object creation logic, improving maintainability and flexibility.

### Key Concepts:
- **Factory Class:** Contains a method to create objects.
- **Product Interface:** Defines common behavior for all objects.
- **Concrete Products:** Different implementations of the product interface.

## Real-Life Analogies
### 1. **Pizza Store Order System**
- A customer orders a pizza (**Margherita**, **Pepperoni**, or **Veggie**).
- The kitchen (factory) prepares the requested pizza type.
- The customer gets the desired pizza without knowing the preparation details.

### 2. **Vehicle Rental Service**
- A customer requests a vehicle (**Car**, **Bike**, or **Truck**).
- The rental service (factory) provides the requested vehicle type.
- The customer only specifies the type and doesn’t deal with instantiation details.

---

## Java Implementation

### Step 1: Define the Product Interface
```java
interface Pizza {
    void prepare();
}
```

### Step 2: Implement Concrete Products
```java
class MargheritaPizza implements Pizza {
    @Override
    public void prepare() {
        System.out.println("Preparing Margherita Pizza");
    }
}

class PepperoniPizza implements Pizza {
    @Override
    public void prepare() {
        System.out.println("Preparing Pepperoni Pizza");
    }
}

class VeggiePizza implements Pizza {
    @Override
    public void prepare() {
        System.out.println("Preparing Veggie Pizza");
    }
}
```

### Step 3: Implement the Simple Factory
```java
class PizzaFactory {
    public static Pizza createPizza(String type) {
        switch (type.toLowerCase()) {
            case "margherita": return new MargheritaPizza();
            case "pepperoni": return new PepperoniPizza();
            case "veggie": return new VeggiePizza();
            default: throw new IllegalArgumentException("Invalid pizza type: " + type);
        }
    }
}
```

### Step 4: Using the Factory
```java
public class SimpleFactoryDemo {
    public static void main(String[] args) {
        Pizza pizza1 = PizzaFactory.createPizza("Margherita");
        pizza1.prepare();
        
        Pizza pizza2 = PizzaFactory.createPizza("Pepperoni");
        pizza2.prepare();
    }
}
```

### Output:
```
Preparing Margherita Pizza
Preparing Pepperoni Pizza
```

---

## Benefits
✅ **Encapsulates object creation logic**, reducing code duplication.
✅ **Easier maintenance** as changes only affect the factory.
✅ **Enhances readability** by abstracting complex instantiation logic.

## When to Use
✅ When a class requires **centralized object creation**.
✅ When you want to **decouple clients from specific implementations**.
✅ When object creation involves **conditional logic**.

## Drawbacks
❌ Can **violate the Open/Closed Principle** (adding a new product requires modifying the factory).
❌ Introduces **tight coupling between factory and product classes**.

## Variations
- **Parameterized Factory:** Uses configurations or dependency injection.
- **Abstract Factory Pattern:** Extends the simple factory to create families of related objects.

## Conclusion
The **Simple Factory pattern** provides a convenient way to manage object creation, improving maintainability and reducing direct dependencies. It is commonly used in **loggers, parsers, and UI component factories.**

