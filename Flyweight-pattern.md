# Flyweight Pattern

## Overview
The **Flyweight pattern** is a structural design pattern that reduces memory usage by sharing common data among multiple objects. It is useful when many objects contain the same data and can share it instead of duplicating it.

### Key Concepts:
- **Flyweight:** A shared object that contains intrinsic (common) state.
- **Intrinsic State:** The immutable, shared part of the object.
- **Extrinsic State:** The unique, contextual part of the object, passed by the client at runtime.
- **Flyweight Factory:** Manages shared instances and ensures object reuse.

## Real-Life Analogies
### 1. **Text Editors (Character Objects)**
- A text editor does not store a separate object for each letter in a document.
- Instead, it stores a shared object for each character and tracks extrinsic properties like font and color.

### 2. **Game Development (Tree Objects in a Forest)**
- A game displaying thousands of trees uses the same model (intrinsic state) for all trees.
- Only position and size (extrinsic state) are unique for each tree.

---

## Java Implementation

### Step 1: Create the Flyweight Interface
```java
interface Shape {
    void draw(int x, int y, String color);
}
```

### Step 2: Create the Concrete Flyweight Class
```java
class Circle implements Shape {
    private final String shapeType = "Circle"; // Intrinsic state
    
    @Override
    public void draw(int x, int y, String color) {
        System.out.println("Drawing a " + shapeType + " at (" + x + ", " + y + ") with color " + color);
    }
}
```

### Step 3: Create the Flyweight Factory
```java
import java.util.HashMap;
import java.util.Map;

class ShapeFactory {
    private static final Map<String, Shape> shapeCache = new HashMap<>();
    
    public static Shape getCircle() {
        String key = "circle";
        if (!shapeCache.containsKey(key)) {
            shapeCache.put(key, new Circle());
            System.out.println("Creating a new Circle object.");
        }
        return shapeCache.get(key);
    }
}
```

### Step 4: Using the Flyweight Pattern
```java
public class FlyweightPatternDemo {
    public static void main(String[] args) {
        Shape circle1 = ShapeFactory.getCircle();
        circle1.draw(10, 20, "Red");
        
        Shape circle2 = ShapeFactory.getCircle();
        circle2.draw(30, 40, "Blue");
        
        Shape circle3 = ShapeFactory.getCircle();
        circle3.draw(50, 60, "Green");
    }
}
```

### Output:
```
Creating a new Circle object.
Drawing a Circle at (10, 20) with color Red
Drawing a Circle at (30, 40) with color Blue
Drawing a Circle at (50, 60) with color Green
```

---

## Benefits
✅ **Reduces memory consumption** by reusing shared objects.
✅ **Improves performance** when working with a large number of similar objects.
✅ **Encapsulates shared state**, improving maintainability.

## When to Use
✅ When there are **a large number of similar objects**, such as in rendering, UI components, or caching.
✅ When storing **shared, immutable states** can significantly **reduce memory footprint**.
✅ When objects are **expensive to create and destroy**, and **reuse is beneficial**.

## Drawbacks
❌ **Complexity increases** due to managing shared and unique state separately.
❌ **Not suitable for objects with highly varying states**, as state management can become cumbersome.

## Variations
- **Immutable Flyweight:** Ensures intrinsic state remains unchanged.
- **Composite Flyweight:** Groups multiple flyweights to form more complex structures.

## Conclusion
The **Flyweight pattern** is a powerful technique for optimizing memory usage and performance in applications with a large number of similar objects. It is commonly used in **game development, UI frameworks, caching, and document editors** to reduce redundant object creation.

