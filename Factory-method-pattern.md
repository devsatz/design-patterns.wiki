# Factory Method Pattern

## Overview
The **Factory Method pattern** is a creational design pattern that defines an interface for creating objects but allows subclasses to alter the type of objects created. Unlike the **Simple Factory pattern**, this pattern delegates the responsibility of object instantiation to subclasses.

### Key Concepts:
- **Product Interface:** Defines the common behavior for all products.
- **Concrete Products:** Different implementations of the product interface.
- **Creator (Abstract Class):** Declares the factory method.
- **Concrete Creators:** Override the factory method to create specific product types.

## Real-Life Analogies
### 1. **Document Creation in an Office Suite**
- A user wants to create a new document (Word, Excel, or PowerPoint).
- The software provides a factory method that delegates creation to specific document types.
- The user receives the correct document type without worrying about instantiation.

### 2. **Online Food Delivery System**
- A restaurant receives an order for **Pizza**, **Burger**, or **Sushi**.
- Each restaurant type has a specialized way of preparing food.
- The system uses a factory method to instantiate the correct restaurant’s preparation process.

---

## Java Implementation

### Step 1: Define the Product Interface
```java
interface Document {
    void open();
}
```

### Step 2: Implement Concrete Products
```java
class WordDocument implements Document {
    @Override
    public void open() {
        System.out.println("Opening Word Document");
    }
}

class ExcelDocument implements Document {
    @Override
    public void open() {
        System.out.println("Opening Excel Document");
    }
}
```

### Step 3: Define the Creator (Factory Method)
```java
abstract class DocumentCreator {
    public abstract Document createDocument();
}
```

### Step 4: Implement Concrete Creators
```java
class WordDocumentCreator extends DocumentCreator {
    @Override
    public Document createDocument() {
        return new WordDocument();
    }
}

class ExcelDocumentCreator extends DocumentCreator {
    @Override
    public Document createDocument() {
        return new ExcelDocument();
    }
}
```

### Step 5: Using the Factory Method Pattern
```java
public class FactoryMethodDemo {
    public static void main(String[] args) {
        DocumentCreator creator;
        
        // Creating a Word Document
        creator = new WordDocumentCreator();
        Document wordDoc = creator.createDocument();
        wordDoc.open();

        // Creating an Excel Document
        creator = new ExcelDocumentCreator();
        Document excelDoc = creator.createDocument();
        excelDoc.open();
    }
}
```

### Output:
```
Opening Word Document
Opening Excel Document
```

---

## Benefits
✅ **Encapsulates object creation**, reducing dependencies.
✅ **Open/Closed Principle**: New product types can be introduced without modifying existing code.
✅ **Improves scalability** in large applications.

## When to Use
✅ When you want to **delegate object creation** to subclasses.
✅ When different object types require **specific instantiation logic**.
✅ When a system should be **open for extension but closed for modification**.

## Drawbacks
❌ Can introduce **extra complexity** due to subclassing.
❌ Requires **more classes** compared to the Simple Factory pattern.

## Variations
- **Parameterized Factory Method:** Passes parameters to decide which object to create.
- **Lazy Initialization Factory:** Delays object creation until needed.

## Conclusion
The **Factory Method pattern** provides flexibility and extensibility by allowing subclasses to decide object instantiation. It is commonly used in **frameworks, UI toolkits, and logging libraries.**

