# Proxy Pattern

## Overview
The **Proxy pattern** is a structural design pattern that provides a surrogate or placeholder for another object to control access to it. It is used to introduce an additional layer of control, such as **lazy initialization, access control, logging, or remote communication**.

### Key Concepts:
- **Proxy:** An intermediary object that controls access to the real object.
- **Real Subject:** The actual object that does the real work.
- **Client:** The entity that interacts with the proxy instead of the real subject.

## Real-Life Analogies
### 1. **ATM Machine (Bank Proxy)**
- When withdrawing money, you don’t interact directly with the bank’s vault.
- The **ATM acts as a proxy**, handling authentication, security, and transaction control.

### 2. **Virtual Proxy for Image Loading**
- A **photo viewer application** doesn’t load all images immediately.
- Instead, it uses a **proxy object** to load images lazily when needed.

---

## Java Implementation

### Step 1: Create the Subject Interface
```java
interface Image {
    void display();
}
```

### Step 2: Create the Real Subject
```java
class RealImage implements Image {
    private String filename;
    
    public RealImage(String filename) {
        this.filename = filename;
        loadFromDisk();
    }
    
    private void loadFromDisk() {
        System.out.println("Loading image: " + filename);
    }
    
    @Override
    public void display() {
        System.out.println("Displaying image: " + filename);
    }
}
```

### Step 3: Create the Proxy Class
```java
class ImageProxy implements Image {
    private RealImage realImage;
    private String filename;
    
    public ImageProxy(String filename) {
        this.filename = filename;
    }
    
    @Override
    public void display() {
        if (realImage == null) {
            realImage = new RealImage(filename);
        }
        realImage.display();
    }
}
```

### Step 4: Using the Proxy Pattern
```java
public class ProxyPatternDemo {
    public static void main(String[] args) {
        Image image1 = new ImageProxy("photo1.jpg");
        Image image2 = new ImageProxy("photo2.jpg");
        
        // First time: Loads from disk
        image1.display();
        
        // Second time: Uses cached version
        image1.display();
        
        // Loading another image
        image2.display();
    }
}
```

### Output:
```
Loading image: photo1.jpg
Displaying image: photo1.jpg
Displaying image: photo1.jpg
Loading image: photo2.jpg
Displaying image: photo2.jpg
```

---

## Benefits
✅ **Lazy Initialization:** Defers expensive object creation until needed.
✅ **Access Control:** Restricts access based on permissions.
✅ **Logging & Monitoring:** Intercepts calls to track object usage.
✅ **Improves Performance:** Useful for large or remotely accessed objects.

## When to Use
✅ When **object creation is expensive**, and **lazy loading** can optimize performance.
✅ When you need to **control access** to an object based on user roles.
✅ When working with **remote objects** (e.g., RMI, web services, database connections).
✅ When adding **caching or security checks** without modifying existing code.

## Drawbacks
❌ **Adds complexity** by introducing an extra layer.
❌ **May introduce latency** if proxy operations are expensive.

## Variations
- **Virtual Proxy:** Delays object creation until needed (e.g., image loading).
- **Protection Proxy:** Controls access based on authentication.
- **Remote Proxy:** Acts as a local representative for a remote object.

## Conclusion
The **Proxy pattern** is a powerful technique for **controlling access** to objects while improving **performance, security, and logging**. It is widely used in **lazy loading, security