# Builder Pattern

## Overview
The **Builder pattern** is a creational design pattern that allows for the step-by-step creation of complex objects. It provides a clear separation between the object’s construction and representation, making it easier to create immutable and readable objects.

### Key Concepts:
- **Builder:** Defines the steps to construct an object.
- **Concrete Builder:** Implements the builder interface.
- **Director (Optional):** Orchestrates the building process.
- **Product:** The final complex object.

## Real-Life Analogy
A real-world example of the **Builder pattern** is **ordering a burger at a restaurant**:
- The customer specifies the ingredients (bun, patty, toppings, sauce, etc.).
- The chef prepares the burger step by step according to the customer's preference.
- The finished burger is delivered as a complete product.

## Java Implementation
### Step 1: Define the Product (Immutable Object)
```java
class Burger {
    private final String bun;
    private final String patty;
    private final boolean cheese;
    private final boolean lettuce;
    private final boolean tomato;

    private Burger(BurgerBuilder builder) {
        this.bun = builder.bun;
        this.patty = builder.patty;
        this.cheese = builder.cheese;
        this.lettuce = builder.lettuce;
        this.tomato = builder.tomato;
    }

    @Override
    public String toString() {
        return "Burger [bun=" + bun + ", patty=" + patty + ", cheese=" + cheese +
                ", lettuce=" + lettuce + ", tomato=" + tomato + "]";
    }

    // Builder Class
    public static class BurgerBuilder {
        private String bun;
        private String patty;
        private boolean cheese;
        private boolean lettuce;
        private boolean tomato;

        public BurgerBuilder(String bun, String patty) {
            this.bun = bun;
            this.patty = patty;
        }

        public BurgerBuilder addCheese(boolean cheese) {
            this.cheese = cheese;
            return this;
        }

        public BurgerBuilder addLettuce(boolean lettuce) {
            this.lettuce = lettuce;
            return this;
        }

        public BurgerBuilder addTomato(boolean tomato) {
            this.tomato = tomato;
            return this;
        }

        public Burger build() {
            return new Burger(this);
        }
    }
}
```

### Step 2: Using the Builder
```java
public class BuilderPatternDemo {
    public static void main(String[] args) {
        // Creating a custom burger
        Burger burger = new Burger.BurgerBuilder("Sesame Bun", "Beef Patty")
                .addCheese(true)
                .addLettuce(true)
                .addTomato(false)
                .build();
        
        System.out.println(burger);
    }
}
```

### Output:
```
Burger [bun=Sesame Bun, patty=Beef Patty, cheese=true, lettuce=true, tomato=false]
```

## Benefits
- Makes object creation **more readable** and **manageable**.
- Supports **immutable objects** by ensuring controlled instantiation.
- Improves code **maintainability** and **scalability**.

## When to Use
✅ When an object requires **multiple parameters** and possible **default values**.
✅ When object construction **requires multiple steps**.
✅ When the same object creation logic should support **different configurations**.

## Drawbacks
❌ Can introduce **code complexity** if the object is simple.
❌ Requires **more boilerplate code** than telescoping constructors.

## Variations
- **Inner Static Builder (Fluent API):** As shown in the example.
- **Separate Builder Class:** Used when the builder logic is complex.
- **Director-Based Builder:** When multiple variations of an object need predefined construction logic.

## Conclusion
The **Builder pattern** is an elegant way to construct complex objects in a step-by-step manner while keeping the code clean and flexible. It is commonly used in APIs, UI builders, and frameworks like Lombok (`@Builder`).

