# THEORETICAL FOUNDATIONS
More About Functions and Arguments

![](bbox=[0.72, 0.06, 0.97, 0.2])

When your `main` function tells the computer to go off and follow the instructions in another function, `SomeFunc`, the `main` function is calling `SomeFunc`. In the call to `SomeFunc`, the arguments in the argument list are passed to the function. When `SomeFunc` finishes, the computer returns to the `main` function.

With some functions you have seen, such as `sqrt` and `abs`, you can pass constants, variables, and arbitrary expressions to the function. The `get` function for reading character data, however, accepts only a variable as an argument. The `get` function stores a value into its argument when it returns, and only variables can have values stored into them while a program is running. Even though `get` is called as a void function--not a value-returning function--it returns or passes back a value through its argument list. The point to remember is that you can use arguments both to send data into a function and to get results back out.

# Skipping Characters with the ignore Function

Most of us have a specialized tool lying in a kitchen drawer or in a toolbox. It gathers dust and cobwebs because we almost never use it. Of course, when we suddenly need it, we'd glad we have it. The `ignore` function associated with the `istream` type is like this specialized tool. You rarely have occasion to use `ignore`; but when you need it, you're glad it's available.

The `ignore` function is used to skip (read and discard) characters in the input stream. It is a function with two arguments, called like this:

```
cin.ignore(200, '\n');
```

The first argument is an `int` expression; the second, a `char` value. This particular function call tells the computer to skip the next 200 input characters or to skip characters until a newline character is read, whichever comes first.

Here are some examples that use a `char` variable `ch` and three `int` variables, `i`, `j`, and `k`:

| Statements | Contents After Input | Marker Position in the Input Stream |
| :--- | :--- | :--- |
| | | 957 34 1235\n |
| | | 128 96\n |
| `cin >> i >> j;` | i = 957, j = 34 | 957 34 1235\n |
| | | 128 96\n |
| | | 957 34 1235\n |
| `cin.ignore(100, '\n');` | | 128 96\n |
| | | 957 34 1235\n |
| `cin >> k;` | k = 128 | 957 34 1235\n |
| | | 128 96\n |