If this code were to be executed, the last line would cause an error since the definition of `i` is removed as soon as the `for` loop completes. The result is an error, because you cannot perform any operations on an undeclared variable.

There are other ways to use `let` as well. You can create a `let` statement that specifically defines variables that should be used only with the next block of code, as in this example:

```
var num = 5;
let (num=10, multiplier=2) {
  alert(num * multiplier); //20
}
alert(num); //5
```

In this code, the `let` statement defines an area within which the `num` variable is equal to 10 and the `multiplier` variable is equal to 2. This definition of `num` overrides the previously declared value using `var`, so within the `let` statement the result of multiplying by the `multiplier` is 20. Outside the `let` statement, the value of `num` remains 5. Since each `let` statement creates its own scope, the variable values inside it have no bearing on the values outside.

You can use a similar syntax to create a `let` expression where variable values are set only for a single expression. Here is an example:

```
var result = let(num=10, multiplier=2) num * multiplier;
alert(result); //20
```

Here, a `let` expression is used to calculate a value using two variables. The value is then stored in the `result` variable. After that point, the variables `num` and `multiplier` no longer exist.

Using block-level scopes in JavaScript gives you more control over which variables exist at what point during code execution.

# FUNCTIONS

Most code is written in functions, so Harmony focuses on ways to improve functions and make them easier to use. As with other parts of Harmony, these changes focus on pain points for developers and implementers.

# Rest and Spread Arguments

In Harmony, the `arguments` object is no more; you can’t access undeclared arguments in it at all. There is, however, a way to indicate that you are expecting a variable number of arguments to be passed in through the use of _rest arguments_. Rest arguments are indicated by three dots followed by an identifier. This allows you to define the arguments that you know will be passed in and then collect the rest into an array. Here is an example: