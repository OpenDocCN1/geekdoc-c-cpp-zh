Similarly, this statement subtracts one from the value of lines:

```
lines--;
```

You can alternately use the ++ or -- operators before a variable name, as in +++lines. However, these are not identical. The difference is when the increment or decrement happens:

+   - If the operator is after the variable name, the increment or decrement happens after the current expression is evaluated.
+   - If the operator is before the variable name, the increment or decrement happens before the current expression is evaluated.

> **NOTE**
> These operators are strictly for your convenience. If it makes more sense to you to stick to lines = lines + 1, do it—your script won't suffer.

This difference is only an issue when you use the variable in an expression and increment or decrement it in the same statement. As an example, suppose you have assigned the lines variable the value 40. The following two statements have different effects:

```
alert(++lines);
alert(lines++);
```

The first statement displays an alert with the value 40, and then increments lines to 41. The second statement first increments lines to 41, then displays an alert with the value 41.

# Understanding Expressions and Operators

> **TIP**
> Along with variables and constant values, you can also use calls to functions that return results within an expression.

An expression is a combination of variables and values that the JavaScript interpreter can evaluate to a single value. The characters that are used to combine these values, such as + and /, are called operators.

# Using JavaScript Operators

You've already used some operators, such as the + sign (addition) and the increment and decrement operators. Table 16.1 lists some of the most important operators you can use in JavaScript expressions.