# Composite Pattern

## Overview
The **Composite pattern** is a structural design pattern that allows individual objects and compositions of objects to be treated uniformly. It is particularly useful when working with hierarchical structures like trees.

### Key Concepts:
- **Component:** A common interface for both leaf and composite objects.
- **Leaf:** Represents individual objects that do not have children.
- **Composite:** A container that can hold both leaf objects and other composites.

## Real-Life Analogies
### 1. **File System (Folders & Files)**
- A **folder** (Composite) can contain multiple **files** (Leaf) or other folders (Composite).
- Operations like **size calculation, deletion, and copy** apply to both files and folders.

### 2. **Organizational Hierarchy**
- A **manager** (Composite) can have multiple **employees** (Leaf) under them.
- Each employee or manager can be treated uniformly for reporting purposes.

---

## Java Implementation

### Step 1: Define the Component Interface
```java
interface Employee {
    void showDetails();
}
```

### Step 2: Create Leaf Objects
```java
class Developer implements Employee {
    private String name;
    private String role;
    
    public Developer(String name, String role) {
        this.name = name;
        this.role = role;
    }
    
    @Override
    public void showDetails() {
        System.out.println("Developer: " + name + " - Role: " + role);
    }
}

class Designer implements Employee {
    private String name;
    private String expertise;
    
    public Designer(String name, String expertise) {
        this.name = name;
        this.expertise = expertise;
    }
    
    @Override
    public void showDetails() {
        System.out.println("Designer: " + name + " - Expertise: " + expertise);
    }
}
```

### Step 3: Create Composite Object
```java
import java.util.ArrayList;
import java.util.List;

class Team implements Employee {
    private List<Employee> employees = new ArrayList<>();
    
    public void addEmployee(Employee employee) {
        employees.add(employee);
    }
    
    public void removeEmployee(Employee employee) {
        employees.remove(employee);
    }
    
    @Override
    public void showDetails() {
        for (Employee employee : employees) {
            employee.showDetails();
        }
    }
}
```

### Step 4: Using the Composite Pattern
```java
public class CompositePatternDemo {
    public static void main(String[] args) {
        Employee dev1 = new Developer("Alice", "Backend Developer");
        Employee dev2 = new Developer("Bob", "Frontend Developer");
        Employee designer = new Designer("Charlie", "UI/UX");
        
        Team developmentTeam = new Team();
        developmentTeam.addEmployee(dev1);
        developmentTeam.addEmployee(dev2);
        
        Team designTeam = new Team();
        designTeam.addEmployee(designer);
        
        Team company = new Team();
        company.addEmployee(developmentTeam);
        company.addEmployee(designTeam);
        
        System.out.println("Company Team Structure:");
        company.showDetails();
    }
}
```

### Output:
```
Company Team Structure:
Developer: Alice - Role: Backend Developer
Developer: Bob - Role: Frontend Developer
Designer: Charlie - Expertise: UI/UX
```

---

## Benefits
✅ **Simplifies client code** by treating individual and composite objects uniformly.
✅ **Supports recursive structures** like trees, making it ideal for hierarchical data.
✅ **Encapsulates complex structures** within a common interface.

## When to Use
✅ When dealing with **tree structures**, such as UI components, file systems, or organization charts.
✅ When you need to **treat individual and composite objects the same way**.
✅ When **modifications to structure should be easy**.

## Drawbacks
❌ **Can make system overly general** if not used properly.
❌ **Difficult to restrict certain components** from containing specific elements.

## Variations
- **Safe Composite:** Ensures only composites can have children.
- **Transparent Composite:** Allows all components to define child management operations.

## Conclusion
The **Composite pattern** is an essential design pattern when working with tree structures, allowing objects and groups of objects to be treated in a uniform manner. It is widely used in **UI f