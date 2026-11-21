# Assignment operators

| Operator | Name | Description |
|---|---|---|
| = | Assignment | Assigns a new value to the variable. |
| += | Addition | Adds the right operand to the value stored in the variable and assigns the result to the variable. |
| -= | Subtraction | Subtracts the right operand from the value stored in the variable and assigns the result to the variable. |
| *= | Multiplication | Multiplies the variable by the right operand and assigns the result to the variable. |
| /= | Division | Divides the variable by the right operand and assigns the result to the variable. If the variable and the operand are both integers, then the result is an integer. |
| %= | Modulus | Divides the variable by the right operand and assigns the remainder to the variable. |

# The syntax for a simple assignment statement

```
variableName = expression;
```

# Typical assignment statements

```
counter = 7;
newCounter = counter;
discountAmount = subtotal * .2;
total = subtotal - discountAmount;
```

# Statements that use the same variable on both sides of the equals sign

```
total = total + 100;
total = total - 100;
price = price * .8;
```

# Statements that use the shortcut assignment operators

```
total += 100;
total -= 100;
price *= .8;
```

# Description

+   • A simple assignment statement consists of a variable, an equals sign, and an expression. When the assignment statement is executed, the expression is evaluated and the result is stored in the variable.
+   • Besides the equals sign, C++ provides the five other assignment operators shown above. These operators provide a shortcut way to code common assignment operations.