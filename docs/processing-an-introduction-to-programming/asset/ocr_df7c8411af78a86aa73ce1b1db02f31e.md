consider the following concatenation operations:

```
food + "cake" produces "fruitcake"
"grape" + food produces "grapefruit"
food + 365 produces "fruit365"
365 + food produces "365fruit"
```

We can verify these results using the println() function:

```
String food;
food = "fruit";
println(food + "cake") ;
println("grape" + food) ;
println(food + 365) ;
println(365 + food) ;
```

When we run the above program, we see the following output to the console:

```
fruitcake
grapefruit
fruit365
365fruit
```

Save and close the Concatenate program.

# Summary

This chapter supplied us with some very important foundations that we will use throughout this book.

+   - We learned about two *numeric types*, `int` and `float`.
+   - We explored *values* and *variables* of these two types.
+   - We looked at *arithmetic operators*, *expressions*, and the *order of operations*.
+   - We learned about how to *assign* values to variables using *assignment statements* containing the assignment operator (=).
+   - We examined the use of *nonnumeric types* of information, individual characters and strings of multiple characters, using specific values and variables of both the `char` and `String` types.
+   - We learned about how the `+` operator is interpreted as the *concatenation* operation when one or both of the operands is of type String.