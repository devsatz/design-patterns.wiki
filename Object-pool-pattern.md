# Object Pool Pattern

## Overview
The **Object Pool pattern** is a creational design pattern that manages a pool of reusable objects instead of creating and destroying them repeatedly. This pattern is useful for resource-intensive objects like database connections, threads, and network sockets.

### Key Concepts:
- **Pool Manager:** Manages the lifecycle of objects.
- **Reusable Objects:** Objects that can be checked out, used, and returned to the pool.
- **Client:** Requests and returns objects from the pool.

## Real-Life Analogies
### 1. **Database Connection Pooling**
- Instead of creating a new database connection every time, a pool of connections is maintained.
- When a connection is needed, an available one is provided from the pool.
- When the client is done, the connection is returned to the pool.

### 2. **Rental Car System**
- Instead of buying a new car for every customer, a car rental service reuses cars.
- When a customer returns a car, it is made available for others.
- This optimizes resource usage and reduces costs.

---

## Java Implementation

### Step 1: Define the Reusable Object
```java
class DatabaseConnection {
    private String connectionName;

    public DatabaseConnection(String name) {
        this.connectionName = name;
        System.out.println("Creating new connection: " + name);
    }

    public void connect() {
        System.out.println("Using connection: " + connectionName);
    }
}
```

### Step 2: Implement the Object Pool
```java
import java.util.Queue;
import java.util.LinkedList;

class ConnectionPool {
    private Queue<DatabaseConnection> availableConnections = new LinkedList<>();
    private int maxSize;
    private int currentSize = 0;

    public ConnectionPool(int maxSize) {
        this.maxSize = maxSize;
    }

    public synchronized DatabaseConnection getConnection() {
        if (!availableConnections.isEmpty()) {
            return availableConnections.poll();
        } else if (currentSize < maxSize) {
            currentSize++;
            return new DatabaseConnection("Conn-" + currentSize);
        } else {
            throw new RuntimeException("No available connections in pool");
        }
    }

    public synchronized void releaseConnection(DatabaseConnection connection) {
        availableConnections.offer(connection);
    }
}
```

### Step 3: Using the Object Pool Pattern
```java
public class ObjectPoolDemo {
    public static void main(String[] args) {
        ConnectionPool pool = new ConnectionPool(2);

        // Acquiring connections
        DatabaseConnection conn1 = pool.getConnection();
        DatabaseConnection conn2 = pool.getConnection();
        
        conn1.connect();
        conn2.connect();
        
        // Releasing a connection
        pool.releaseConnection(conn1);
        
        // Acquiring a new connection (reusing previous one)
        DatabaseConnection conn3 = pool.getConnection();
        conn3.connect();
    }
}
```

### Output:
```
Creating new connection: Conn-1
Creating new connection: Conn-2
Using connection: Conn-1
Using connection: Conn-2
Using connection: Conn-1
```

---

## Benefits
✅ **Improves performance** by reusing objects.
✅ **Reduces object creation cost** by avoiding frequent instantiation.
✅ **Optimizes resource usage** in systems with expensive objects.

## When to Use
✅ When object **creation is costly** and **reuse is beneficial** (e.g., database connections, threads).
✅ When the system requires **limited resources** to be managed efficiently.
✅ When frequent object **instantiation and destruction cause performance issues**.

## Drawbacks
❌ Requires **careful management** to prevent memory leaks.
❌ Can lead to **contention** if multiple clients request objects simultaneously.
❌ May **increase complexity** when handling object lifecycle.

## Variations
- **Thread Pool:** Manages a pool of reusable threads.
- **Memory Pool:** Manages memory blocks efficiently.
- **Resource Pool:** Manages external resources like network sockets.

## Conclusion
The **Object Pool pattern** is useful for optimizing performance in resource-heavy applications. It is widely used in **database connection pooling, thread management, and network resource management.**

