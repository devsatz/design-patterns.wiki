# Interpreter Pattern

## Overview
The **Interpreter pattern** is a behavioral design pattern that defines a grammar for interpreting expressions within a given language. It is used to process structured text or data by defining a set of rules and an interpreter that evaluates them.

### Key Concepts:
- **Abstract Expression:** Defines an interface for interpreting expressions.
- **Terminal Expression:** Represents atomic elements of the grammar.
- **Non-Terminal Expression:** Represents composite elements composed of other expressions.
- **Context:** Stores information for interpretation.
- **Interpreter:** Parses and evaluates expressions.

## Real-Life Analogies
### 1. **Mathematical Expression Evaluator**
- A calculator interprets mathematical expressions like `5 + 3 * 2`.
- The interpreter processes operators and numbers according to precedence.

### 2. **Regular Expression Engine**
- Regex interpreters process patterns like `\d+` to match numbers in text.
- The pattern is parsed, and rules are applied for matching.

---

## Java Implementation

### Step 1: Define the Expression Interface
```java
interface Expression {
    int interpret();
}
```

### Step 2: Implement Terminal Expressions
```java
class NumberExpression implements Expression {
    private int number;
    
    public NumberExpression(int number) {
        this.number = number;
    }
    
    @Override
    public int interpret() {
        return number;
    }
}
```

### Step 3: Implement Non-Terminal Expressions
```java
class AddExpression implements Expression {
    private Expression left, right;
    
    public AddExpression(Expression left, Expression right) {
        this.left = left;
        this.right = right;
    }
    
    @Override
    public int interpret() {
        return left.interpret() + right.interpret();
    }
}

class MultiplyExpression implements Expression {
    private Expression left, right;
    
    public MultiplyExpression(Expression left, Expression right) {
        this.left = left;
        this.right = right;
    }
    
    @Override
    public int interpret() {
        return left.interpret() * right.interpret();
    }
}
```

### Step 4: Using the Interpreter Pattern
```java
public class InterpreterPatternDemo {
    public static void main(String[] args) {
        Expression num1 = new NumberExpression(5);
        Expression num2 = new NumberExpression(3);
        Expression num3 = new NumberExpression(2);
        
        Expression addition = new AddExpression(num1, num2);
        Expression multiplication = new MultiplyExpression(addition, num3);
        
        System.out.println("Result: " + multiplication.interpret());
    }
}
```

### Output:
```
Result: 16
```

---

## Benefits
✅ **Easier to modify and extend** grammar rules.
✅ **Encapsulates grammar logic** into separate classes.
✅ **Decouples parsing logic** from main application logic.

## When to Use
✅ When processing **structured data** (e.g., mathematical expressions, SQL parsing, regex matching).
✅ When defining **domain-specific languages (DSLs)**.
✅ When implementing **rule engines or language interpreters**.

## Drawbacks
❌ Can lead to **complex hierarchies** with many expression classes.
❌ **Performance issues** when handling large expressions.

## Variations
- **Postfix Notation Interpreters:** Used in stack-based calculators.
- **Boolean Expression Evaluators:** Used in filtering systems.
- **Custom Script Interpreters:** Used in game engines.

## Conclusion
The **Interpreter pattern** is useful for evaluating structured expressions and implementing DSLs. It provides flexibility in defining and modifying grammars but can become complex with large-scale implementations.

