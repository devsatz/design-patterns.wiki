# Iterator Pattern

## Overview
The **Iterator pattern** is a behavioral design pattern that provides a way to access elements of a collection sequentially without exposing its underlying implementation. It abstracts the iteration logic and promotes uniform access to different data structures.

### Key Concepts:
- **Iterator Interface:** Defines methods for traversing elements.
- **Concrete Iterator:** Implements the traversal logic.
- **Aggregate Interface:** Defines a method to create an iterator.
- **Concrete Aggregate:** Implements the aggregate interface and returns an iterator.

## Real-Life Analogies
### 1. **Playlist Navigation**
- A music player allows users to navigate through songs sequentially.
- The iterator controls song selection without exposing the playlist structure.

### 2. **Book Library Catalog**
- A library provides books through a catalog.
- The iterator enables browsing books one by one without exposing the catalog's internal storage.

---

## Java Implementation

### Step 1: Define the Iterator Interface
```java
interface Iterator<T> {
    boolean hasNext();
    T next();
}
```

### Step 2: Implement the Concrete Iterator
```java
import java.util.List;

class BookIterator implements Iterator<Book> {
    private List<Book> books;
    private int index = 0;
    
    public BookIterator(List<Book> books) {
        this.books = books;
    }
    
    @Override
    public boolean hasNext() {
        return index < books.size();
    }
    
    @Override
    public Book next() {
        return books.get(index++);
    }
}
```

### Step 3: Define the Aggregate Interface
```java
interface BookCollection {
    Iterator<Book> createIterator();
}
```

### Step 4: Implement the Concrete Aggregate
```java
import java.util.ArrayList;
import java.util.List;

class Library implements BookCollection {
    private List<Book> books = new ArrayList<>();
    
    public void addBook(Book book) {
        books.add(book);
    }
    
    @Override
    public Iterator<Book> createIterator() {
        return new BookIterator(books);
    }
}
```

### Step 5: Create a Book Class
```java
class Book {
    private String title;
    
    public Book(String title) {
        this.title = title;
    }
    
    public String getTitle() {
        return title;
    }
}
```

### Step 6: Using the Iterator Pattern
```java
public class IteratorPatternDemo {
    public static void main(String[] args) {
        Library library = new Library();
        library.addBook(new Book("Design Patterns"));
        library.addBook(new Book("Clean Code"));
        library.addBook(new Book("Effective Java"));
        
        Iterator<Book> iterator = library.createIterator();
        
        while (iterator.hasNext()) {
            System.out.println("Reading: " + iterator.next().getTitle());
        }
    }
}
```

### Output:
```
Reading: Design Patterns
Reading: Clean Code
Reading: Effective Java
```

---

## Benefits
✅ **Encapsulates iteration logic** separately from collections.
✅ **Supports different traversal strategies** without modifying collections.
✅ **Promotes code reusability** by providing a common interface for iteration.

## When to Use
✅ When you need to iterate over a **collection without exposing its internal details**.
✅ When you want to provide **multiple ways to traverse a collection**.
✅ When working with **complex data structures (trees, graphs, etc.)**.

## Drawbacks
❌ Can **increase complexity** by adding multiple iterator classes.
❌ May require **extra memory** to maintain iterator state.

## Variations
- **Reverse Iterator:** Iterates elements in reverse order.
- **Filter Iterator:** Returns only elements that match a condition.
- **Composite Iterator:** Iterates over hierarchical structures.

## Conclusion
The **Iterator pattern** simplifies data structure traversal by providing a uniform way to access elements. It is commonly used in **collections, databases, and streaming APIs** to enhance flexibility and maintainability.

