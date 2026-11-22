# Understanding Expressions and Operators

An expression is a combination of variables and values that the JavaScript interpreter can evaluate to a single value, like 2 + 2 = 4. The characters that are used to combine these values, such as + and /, are called operators.

TIP
Along with variables and constant values, expressions can also include function calls that return results.

# Using JavaScript Operators

In the basic JavaScript examples so far in this book, you’ve already used some operators, such as the + sign (addition) and the increment and decrement operators. Table 7.1 lists some of the most important (and common) operators used in JavaScript expressions.

| Operator | Description | Example |
|---|---|---|
| + | Concatenate (combine) strings | message="this is " + " a test"; |
| + | Add | result = 5 + 7; |
| - | Subtract | score = score - 1; |
| * | Multiply | total = quantity * price; |
| / | Divide | average = sum / 4; |
| % | Modulo (remainder) | remainder = sum % 4; |
| ++ | Increment | tries++; |
| -- | Decrement | total--; |

Along with these, there are also many other operators used in conditional statements—you’ll learn about these in Chapter 8, “JavaScript Fundamentals: Functions, Objects, and Flow Control.”

# Operator Precedence

When you use more than one operator in an expression, JavaScript uses rules of operator precedence to decide how to calculate the value. Table 7.1 lists the operators from lowest to highest precedence, and operators with highest precedence are evaluated first. For example, consider this statement:

```
result = 4 + 5 * 3;
```