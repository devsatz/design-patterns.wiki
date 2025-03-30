# Strategy Pattern

## Overview
The **Strategy pattern** is a behavioral design pattern that allows you to define a family of algorithms, encapsulate them in separate classes, and make them interchangeable at runtime. This promotes flexibility and adherence to the **Open/Closed Principle**.

### Key Concepts:
- **Strategy Interface:** Defines a common interface for all strategies.
- **Concrete Strategies:** Implement different variations of the algorithm.
- **Context:** Maintains a reference to a strategy and delegates execution to it.

## Real-Life Analogies
### 1. **Payment Processing**
- A customer checks out on an e-commerce website.
- They choose to pay via **Credit Card**, **PayPal**, or **Crypto**.
- The payment processor applies the selected payment strategy dynamically.

### 2. **Route Planning in a Navigation App**
- A user enters a destination in a maps application.
- The app provides options: **Fastest Route**, **Shortest Route**, or **Scenic Route**.
- The appropriate route calculation strategy is selected based on user preference.

---

## Java Implementation

### Step 1: Define the Strategy Interface
```java
interface PaymentStrategy {
    void pay(int amount);
}
```

### Step 2: Implement Concrete Strategies
```java
class CreditCardPayment implements PaymentStrategy {
    @Override
    public void pay(int amount) {
        System.out.println("Paid $" + amount + " using Credit Card.");
    }
}

class PayPalPayment implements PaymentStrategy {
    @Override
    public void pay(int amount) {
        System.out.println("Paid $" + amount + " using PayPal.");
    }
}

class CryptoPayment implements PaymentStrategy {
    @Override
    public void pay(int amount) {
        System.out.println("Paid $" + amount + " using Cryptocurrency.");
    }
}
```

### Step 3: Implement the Context Class
```java
class PaymentContext {
    private PaymentStrategy paymentStrategy;

    public void setPaymentStrategy(PaymentStrategy paymentStrategy) {
        this.paymentStrategy = paymentStrategy;
    }

    public void executePayment(int amount) {
        if (paymentStrategy == null) {
            throw new IllegalStateException("Payment strategy is not set!");
        }
        paymentStrategy.pay(amount);
    }
}
```

### Step 4: Using the Strategy Pattern
```java
public class StrategyPatternDemo {
    public static void main(String[] args) {
        PaymentContext context = new PaymentContext();
        
        // Paying with Credit Card
        context.setPaymentStrategy(new CreditCardPayment());
        context.executePayment(100);

        // Paying with PayPal
        context.setPaymentStrategy(new PayPalPayment());
        context.executePayment(200);

        // Paying with Cryptocurrency
        context.setPaymentStrategy(new CryptoPayment());
        context.executePayment(300);
    }
}
```

### Output:
```
Paid $100 using Credit Card.
Paid $200 using PayPal.
Paid $300 using Cryptocurrency.
```

---

## Benefits
✅ **Encapsulation of algorithms**: Each strategy is in its own class.
✅ **Open/Closed Principle**: New strategies can be added without modifying existing code.
✅ **Runtime flexibility**: Strategies can be changed dynamically.

## When to Use
✅ When multiple algorithms exist for a task, and switching between them dynamically is required.
✅ When you want to avoid **if-else** or **switch-case** statements in business logic.
✅ When behavior needs to be selected at runtime.

## Drawbacks
❌ Can introduce **extra complexity** with multiple strategy classes.
❌ Requires **client awareness** of available strategies.

## Variations
- **Parameterized Strategy:** Passing parameters to strategies to modify behavior dynamically.
- **Factory-based Strategy Selection:** Selecting strategies via a factory pattern.

## Conclusion
The **Strategy pattern** is an excellent way to **decouple algorithms** from clients, enabling runtime flexibility. It is widely used in **payment systems, navigation apps, sorting algorithms, and game AI.**

