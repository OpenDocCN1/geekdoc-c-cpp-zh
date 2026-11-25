When the program is compiled and run, it produces the following output:

```
How wide is your yard? 15
How long is your yard? 19
Your yard is 285 square feet
```

The function prototype for the findArea() function is on line 3. The code for the function is contained on lines 25–28. Compare the prototype’s name, return type and parameter types: They are the same, but the names of the parameters are length and width in the prototype and 1 and w in the function. This distinction does not matter because the parameter types match.

> If the definition of the function in lines 25–28 were to be moved above its invocation, no prototype would be needed. Although this is a workable solution in small programs like the ones created in this book, on larger programming projects it will be more cumbersome to ensure that all functions are defined before they are used. Declaring all functions with prototypes frees you from having to think about this issue.

# Using Variables with Functions

A function works with variables in several different ways. Variables can be specified as arguments when calling a function. Variables can be created in a function and cease to exist when the function completes. Variables also can be shared by the function and the rest of a program.

# Local Variables

A variable created in a function is called a local variable because it exists only locally within the function itself. When the function returns, all of its local variables are no longer available for use in the program.

Local variables are created like any other variable. The parameters received by the function are also considered local variables. The Temperature program in Listing 5.2 uses local variables to convert a temperature value expressed in Fahrenheit scale to one using Celsius.

# LISTING 5.2 The Full Text of Temperature.cpp

```
1: #include <iostream>
2:
3: float convert(float);
4:
5: int main()
```