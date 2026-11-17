# # Defining Functions

Just like users can define their own variables, so too can they define their own functions. Creating custom functions can reduce the need for repetitive typing or copying and pasting, and also allows users to package a series of calculations that can be invoked with a single command.

Preceding examples have shown how to assign values to symbols. This type of assignment uses an equal sign and is known as immediate assignment, since the current value on the right-hand side of the equation is immediately assigned to the symbol on the left-hand side of the equation.

There is another type of assignment, known as delayed assignment. Delayed assignments are created by using the := symbol, which is entered as a colon followed by an equal sign. With delayed assignment, a pattern is defined on the left-hand side, and values that match the pattern are substituted into the right-hand side, but only at the time that the variables are passed to the function in question. Delayed assignment is recommended for user-defined functions, and it is the convention that this book will follow in all of its examples.

> If you are really curious about the details of immediate versus delayed assignment, then you can read the entire tutorial devoted to this very topic in the documentation. We will explain how to use the documentation before this first set of chapters is over.

To define a function, a function name (or symbol) has to be given, along with square brackets to surround its arguments. Function arguments need to be denoted with symbols that end with underscore characters, like this: x_. Then the delayed assignment symbol is given, and finally, the operation (or operations) the function needs to perform is placed on the right-hand side. For example, to define a function f that takes a single argument x and returns the result of squaring that argument, the function definition is as follows.

```
f[x_] := x^2
```

The underscore character represents a pattern and allows Mathematica to match any expression that is given as x. This allows f to be used with any type of value; there is no need to specify a type for this argument as is the case with some other languages.

Now that it is defined, the function f can be used with specific values, and the syntax is comparable to any built-in Mathematica function. For example, an integer value can be passed to calculate its square.