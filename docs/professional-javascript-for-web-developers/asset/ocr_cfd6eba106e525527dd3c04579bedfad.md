![](bbox=[0.105, 0.105, 0.185, 0.185])

```
alert(!!"blue"); //true
alert(!!0); //false
alert(!!NaN); //false
alert(!!""); //false
alert(!!12345); //true
```

# # Logical AND

The logical AND operator is represented by the double ampersand (&&) and is applied to two values, such as in this example:

```
var result = true && false;
```

Logical AND behaves as described in the following truth table:

| OPERAND 1 | OPERAND 2 | RESULT |
|---|---|---|
| true | true | true |
| true | false | false |
| false | true | false |
| false | false | false |

Logical AND can be used with any type of operand, not just Boolean values. When either operand is not a primitive Boolean, logical AND does not always return a Boolean value; instead, it does one of the following:

+   - If the first operand is an object, then the second operand is always returned.
+   - If the second operand is an object, then the object is returned only if the first operand evaluates to true.
+   - If both operands are objects, then the second operand is returned.
+   - If either operand is null, then null is returned.
+   - If either operand is NaN, then NaN is returned.
+   - If either operand is undefined, then undefined is returned.

The logical AND operator is a short-circuited operation, meaning that if the first operand determines the result, the second operand is never evaluated. In the case of logical AND, if the first operand is false, no matter what the value of the second operand, the result can't be equal to true.

Consider the following example: