> > The words "argument" and "parameter" are closely related. An argument is the expression used within the parentheses when you call a function, while a parameter is an object or reference that is declared in a function declaration or header. In other words, arguments are sent to functions, and objects accept parameters.

You can write the declaration, or prototype, for the `computeTax()` function that requires a `double` parameter and returns nothing in one of two ways:

```
void computeTax(double);
```

or

```
void computeTax(double price);
```

The prototype's parentheses enclose a list of the variable types that are passed to the function; in this case the `computeTax()` function receives just one type of variable, a `double`. You can choose to list just the type, or you can give the variable a descriptive name, such as `price`. If you use a name such as `price`, you do so to provide **documentation**—that is, to help someone reading the function prototype understand the function's purpose. The name `price` is simply descriptive; it does not have to match any variable name used anywhere else in the program. In a prototype, variable names actually play the same role as comments.

> > It makes sense that the names in a function declaration, if any, need not match anything else. You might call the function multiple times using many different variables, and at most, just one could have the same identifier. In other words, a function that adds two images should work for any two images. Thus, `void addImages(int a, int b);` can be used with variables named `a` and `b`, `c` and `d`, `first` and `second`, or `JanuaryPhoto` and `FebruaryPhoto`.

You write the function header for the `computeTax()` function as follows:

```
void computeTax(double price)
```

The function header requires a return type (in this case, `void`), an identifier (in this case, `computeTax`), and a parameter list, including a data type and an identifier for each parameter (in this case, `double price`). Unlike with the declaration, or prototype, the function header requires an identifier for each parameter.

If more than one argument is to be passed into a function, you provide a list of arguments and separate them with commas. A type must be listed for each variable that is passed, even if two or more variables have the same type. For example, a function that computes the sum of four integers can have the prototype:

```
void computeSumOfFourIntegers(int, int, int, int);
```

or

```
void computeSumOfFourIntegers(int firstVal, int secondVal, int thirdVal, int lastVal);
```