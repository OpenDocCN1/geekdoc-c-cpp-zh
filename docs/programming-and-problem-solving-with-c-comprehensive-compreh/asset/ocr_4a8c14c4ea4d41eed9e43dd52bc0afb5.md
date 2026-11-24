Then the following function calls are all valid:

```
DoThis(someFloat, someInt);
DoThis(9.83, intCounter);
DoThis(4.9 * sqrt(y), myInt);
```

In the DoThis function, the first parameter is a value parameter, so any expression is allowed as the argument. The second parameter is a reference parameter, so the argument *must* be a variable name. The statement DoThis(y, 3); generates a compile-time error because the second argument isn't a variable name. Earlier we said the syntax template for an argument list is

# ArgumentList

![](bbox=[0.4, 0.39, 0.6, 0.44])

Keep in mind, however, that Expression is restricted to a variable name if the corresponding parameter is a reference parameter.

The following table summarizes the appropriate forms of arguments.

| Parameter | Argument |
|---|---|
| Value parameter | A variable, constant, or arbitrary expression (type coercion may take place) |
| Reference parameter (&) | A variable *only*, of exactly the same data type as the parameter |

# A Last Word of Caution About Argument and Parameter Lists

It is the programmer's responsibility to make sure that the argument list and parameter list match up semantically as well as syntactically. For example, suppose we had written the modification to the **LoanCalculator** program as follows. Can you spot the error?