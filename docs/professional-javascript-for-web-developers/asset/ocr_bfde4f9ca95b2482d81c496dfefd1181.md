```
var found = true;
var result = (found && someUndeclaredVariable); //error occurs here
alert(result); //this line never executes
```

This code causes an error when the logical AND is evaluated, because the variable someUndeclaredVariable isn't declared. The value of the variable found is true, so the logical AND operator continued to evaluate the variable someUndeclaredVariable. When it did, an error occurred because someUndeclaredVariable is not declared and therefore cannot be used in a logical AND operation. If found is instead set to false, as in the following example, the error won't occur:

```
var found = false;
var result = (found && someUndeclaredVariable); //no error
alert(result); //works
```

In this code, the alert is displayed successfully. Even though the variable someUndeclaredVariable is undefined, it is never evaluated, because the first operand is false. This means that the result of the operation must be false, so there is no reason to evaluate what's to the right of the &&. Always keep in mind short-circuiting when using logical AND.

# Logical OR

The logical OR operator is represented by the double pipe (||) in ECMAScript, like this:

```
var result = true || false;
```

Logical OR behaves as described in the following truth table:

| OPERAND 1 | OPERAND 2 | RESULT |
|---|---|---|
| true | true | true |
| true | false | true |
| false | true | true |
| false | false | false |

Just like logical AND, if either operand is not a Boolean, logical OR will not always return a Boolean value; instead, it does one of the following:

+   - If the first operand is an object, then the first operand is returned.
+   - If the first operand evaluates to false, then the second operand is returned.
+   - If both operands are objects, then the first operand is returned.
+   - If both operands are null, then null is returned.