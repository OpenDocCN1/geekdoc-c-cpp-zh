Once the value of x is cleared, it evaluates strictly as a symbol.

```
2 x
2 x
```

There are several ways to create local variables, and use of the function Module is the most common. Module takes two arguments: the first is a list of variables that are local to that statement, and the second is a calculation or list of operations. In this case, x is given a value of 5 for the multiplication calculation within the Module statement.

```
Module[{x = 5}, x*5]
```

```
25
```

However, this assignment of value to x does not travel outside of the Module command. To the rest of the Mathematica session, x appears as just a symbol, so multiplying 2 x will return the same value as the input.

```
2 x
2 x
```

This means that x can continue to be used for other purposes, such as the variable for an integration command, without triggering the clashing problems that were seen earlier.

```
∫Sin[x] dx
```

```
-Cos[x]
```

> Using unique variable names is always a good idea, but it is likely that you will use words like data, steps, time or other common words in several programs. In such cases, using Module to localize variables can serve as extra protection to prevent two programs from inadvertently interacting with each other and causing undesired results.

The use of Module and similar approaches to create local variables is a good habit. One distinction that is important to note is that it is not necessary to define a local variable when defining a user-defined function. When using delayed assignment and pattern matching, the symbol used for pattern matching does not need to be declared as a local variable.