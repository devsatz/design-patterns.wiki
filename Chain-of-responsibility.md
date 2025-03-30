# Chain of Responsibility Pattern

## Overview
The **Chain of Responsibility (CoR) pattern** is a behavioral design pattern that allows multiple objects to handle a request in a chain. If one object cannot handle the request, it forwards it to the next handler in the chain.

### Key Concepts:
- **Handler:** Defines an interface for handling requests and optionally forwarding them to the next handler.
- **Concrete Handlers:** Implement the handler interface and decide whether to process or pass the request.
- **Client:** Creates and configures the chain of handlers.

## Real-Life Analogy
A common real-world example is **customer support request handling**:
- A customer submits a complaint.
- A **Tier 1 support agent** tries to handle it.
- If it's too complex, it escalates to **Tier 2**.
- If still unresolved, it escalates to **Tier 3** or a **manager**.
- This continues until someone resolves the issue or the request is rejected.

## Java Implementation
### Step 1: Define the Handler Interface
```java
abstract class SupportHandler {
    protected SupportHandler nextHandler;
    
    public void setNextHandler(SupportHandler nextHandler) {
        this.nextHandler = nextHandler;
    }
    
    public abstract void handleRequest(String request);
}
```

### Step 2: Create Concrete Handlers
```java
class Tier1Support extends SupportHandler {
    @Override
    public void handleRequest(String request) {
        if (request.equals("Basic Issue")) {
            System.out.println("Tier 1: Resolved the issue.");
        } else {
            System.out.println("Tier 1: Escalating to Tier 2.");
            if (nextHandler != null) {
                nextHandler.handleRequest(request);
            }
        }
    }
}

class Tier2Support extends SupportHandler {
    @Override
    public void handleRequest(String request) {
        if (request.equals("Intermediate Issue")) {
            System.out.println("Tier 2: Resolved the issue.");
        } else {
            System.out.println("Tier 2: Escalating to Manager.");
            if (nextHandler != null) {
                nextHandler.handleRequest(request);
            }
        }
    }
}

class ManagerSupport extends SupportHandler {
    @Override
    public void handleRequest(String request) {
        System.out.println("Manager: Handling all remaining issues.");
    }
}
```

### Step 3: Set Up the Chain
```java
public class ChainOfResponsibilityDemo {
    public static void main(String[] args) {
        // Create handlers
        SupportHandler tier1 = new Tier1Support();
        SupportHandler tier2 = new Tier2Support();
        SupportHandler manager = new ManagerSupport();
        
        // Set up the chain
        tier1.setNextHandler(tier2);
        tier2.setNextHandler(manager);
        
        // Send requests
        System.out.println("Request: Basic Issue");
        tier1.handleRequest("Basic Issue");
        
        System.out.println("\nRequest: Intermediate Issue");
        tier1.handleRequest("Intermediate Issue");
        
        System.out.println("\nRequest: Complex Issue");
        tier1.handleRequest("Complex Issue");
    }
}
```

### Output:
```
Request: Basic Issue
Tier 1: Resolved the issue.

Request: Intermediate Issue
Tier 1: Escalating to Tier 2.
Tier 2: Resolved the issue.

Request: Complex Issue
Tier 1: Escalating to Tier 2.
Tier 2: Escalating to Manager.
Manager: Handling all remaining issues.
```

## Benefits
- Reduces coupling between sender and receiver.
- Improves flexibility by allowing dynamic chaining of handlers.
- Follows the **Open/Closed Principle** by enabling easy extension of handlers.

## When to Use
✅ When multiple objects can handle a request, but the handler isn't predetermined.
✅ When requests should be processed **sequentially** until one handles it.
✅ When dynamically changing handlers at runtime is needed.

## Drawbacks
❌ Can be inefficient if the chain grows too long.
❌ May be difficult to debug due to request propagation through multiple handlers.

## Variations
- **Pure CoR:** Every handler processes or forwards the request.
- **Impure CoR:** A handler can stop the processing chain early.

## Conclusion
The Chain of Responsibility pattern provides a flexible way to delegate request handling without tightly coupling objects. It is widely used in logging frameworks, middleware, UI event processing, and authentication filters.

