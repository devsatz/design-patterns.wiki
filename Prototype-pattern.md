# Prototype Pattern

## Overview
The **Prototype pattern** is a creational design pattern that allows copying existing objects without making the code dependent on their classes. Instead of instantiating new objects from scratch, we clone existing instances.

### Key Concepts:
- **Prototype Interface:** Defines a method for cloning objects.
- **Concrete Prototypes:** Implement cloning logic.
- **Client:** Calls the cloning method instead of creating new objects.

## Real-Life Analogies
### 1. **Resume Template for Job Applications**
- A candidate creates a resume template.
- Instead of making a new resume from scratch, they duplicate the template and modify details.
- This saves time while maintaining a standard format.

### 2. **Video Game Character Creation**
- A player selects a predefined character model.
- They customize its attributes without modifying the original model.
- The game clones the base character template and applies modifications.

---

## Java Implementation

### Step 1: Define the Prototype Interface
```java
interface Prototype extends Cloneable {
    Prototype clone();
}
```

### Step 2: Implement Concrete Prototypes
```java
class Resume implements Prototype {
    private String name;
    private String education;
    private String experience;

    public Resume(String name, String education, String experience) {
        this.name = name;
        this.education = education;
        this.experience = experience;
    }

    @Override
    public Prototype clone() {
        return new Resume(this.name, this.education, this.experience);
    }

    public void setExperience(String experience) {
        this.experience = experience;
    }

    @Override
    public String toString() {
        return "Resume [Name=" + name + ", Education=" + education + ", Experience=" + experience + "]";
    }
}
```

### Step 3: Using the Prototype Pattern
```java
public class PrototypePatternDemo {
    public static void main(String[] args) {
        Resume originalResume = new Resume("John Doe", "BSc Computer Science", "2 years at XYZ Corp");
        
        // Cloning the resume and modifying experience
        Resume clonedResume = (Resume) originalResume.clone();
        clonedResume.setExperience("5 years at ABC Ltd");
        
        System.out.println("Original: " + originalResume);
        System.out.println("Cloned: " + clonedResume);
    }
}
```

### Output:
```
Original: Resume [Name=John Doe, Education=BSc Computer Science, Experience=2 years at XYZ Corp]
Cloned: Resume [Name=John Doe, Education=BSc Computer Science, Experience=5 years at ABC Ltd]
```

---

## Benefits
✅ **Reduces object creation cost**, especially for complex objects.
✅ **Encapsulates object cloning logic**, keeping it separate from client code.
✅ **Improves performance** when object creation is expensive.

## When to Use
✅ When object creation is **expensive** and needs to be optimized.
✅ When objects need to be **copied with minor modifications**.
✅ When working with **complex structures** like trees and graphs.

## Drawbacks
❌ Requires **explicit cloning logic** in each class.
❌ Deep cloning can be **challenging** if objects have nested references.

## Variations
- **Shallow Copy:** Clones only the top-level fields.
- **Deep Copy:** Recursively clones nested objects.

## Conclusion
The **Prototype pattern** is useful for cloning objects efficiently while preserving encapsulation. It is commonly used in **game development, document processing, and UI frameworks.**

