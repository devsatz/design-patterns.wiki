# Visitor Pattern

## Overview
The **Visitor pattern** is a behavioral design pattern that allows you to add further operations to objects without modifying their structures. It achieves this by **separating algorithms from object structures**.

### Key Concepts:
- **Visitor Interface:** Declares operations to be performed on elements.
- **Concrete Visitor:** Implements the operations.
- **Element Interface:** Declares an `accept` method to allow visitors.
- **Concrete Elements:** Implement `accept` to call the visitor method.
- **Object Structure:** A collection of elements that visitors can traverse.

## Real-Life Analogies
### 1. **Tax Calculation System**
- Different types of products (Books, Electronics, Clothes) have different tax rates.
- A visitor calculates tax for each product without modifying their classes.

### 2. **Shopping Cart with Discounts**
- Different items in a cart require different discount calculations.
- A visitor applies appropriate discounts to each item type.

---

## Java Implementation

### Step 1: Define the Visitor Interface
```java
interface Visitor {
    void visit(Book book);
    void visit(Electronic electronic);
}
```

### Step 2: Implement Concrete Visitors
```java
class TaxVisitor implements Visitor {
    @Override
    public void visit(Book book) {
        System.out.println("Tax for book: " + (book.getPrice() * 0.05));
    }
    
    @Override
    public void visit(Electronic electronic) {
        System.out.println("Tax for electronic: " + (electronic.getPrice() * 0.18));
    }
}
```

### Step 3: Define the Element Interface
```java
interface Item {
    void accept(Visitor visitor);
    double getPrice();
}
```

### Step 4: Implement Concrete Elements
```java
class Book implements Item {
    private double price;
    
    public Book(double price) {
        this.price = price;
    }
    
    @Override
    public void accept(Visitor visitor) {
        visitor.visit(this);
    }
    
    @Override
    public double getPrice() {
        return price;
    }
}

class Electronic implements Item {
    private double price;
    
    public Electronic(double price) {
        this.price = price;
    }
    
    @Override
    public void accept(Visitor visitor) {
        visitor.visit(this);
    }
    
    @Override
    public double getPrice() {
        return price;
    }
}
```

### Step 5: Using the Visitor Pattern
```java
public class VisitorPatternDemo {
    public static void main(String[] args) {
        Item book = new Book(100);
        Item laptop = new Electronic(500);
        
        Visitor taxCalculator = new TaxVisitor();
        
        book.accept(taxCalculator);
        laptop.accept(taxCalculator);
    }
}
```

### Output:
```
Tax for book: 5.0
Tax for electronic: 90.0
```

---

## Benefits
✅ **Encapsulates operations** separately from object structure.
✅ **Follows the Open/Closed Principle**, allowing new operations without modifying elements.
✅ **Simplifies adding new behaviors** across multiple object types.

## When to Use
✅ When you need to perform multiple distinct operations on elements of an object structure.
✅ When elements are unlikely to change, but new operations need to be added frequently.
✅ When implementing **syntax trees, compilers, or report generation**.

## Drawbacks
❌ **Adding new elements requires modifying all visitors**, breaking the Open/Closed Principle.
❌ **Can lead to tight coupling** between visitors and elements.

## Variations
- **Double Dispatch:** Allows operations to be determined dynamically based on both visitor and element type.
- **Reflective Visitor:** Uses reflection to reduce dependencies on concrete element types.

## Conclusion
The **Visitor pattern** is powerful when **operations on object structures change frequently**. It is commonly used in **compilers, tax calculations, and reporting systems**.

