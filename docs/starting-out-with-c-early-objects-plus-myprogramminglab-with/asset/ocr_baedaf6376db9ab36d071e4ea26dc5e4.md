> NOTE: In order to return multiple values from a function, they must be “packaged” in such a way that they are treated as a single value. You will learn to do this in Chapter 7.

# Defining a Value-Returning Function

When you are writing a value-returning function, you must decide what type of value the function will return. This is because you must specify the data type of the return value in the function header and function prototype. Up until now all the functions we have written have been void functions. This means they do not return a value. These functions use the key word void as the return type in their function header and function prototype. A value-returning function, on the other hand, uses int, double, bool, or any other valid data type in its header. Here is an example of a function that returns an int value:

```
int sum(int num1, int num2)
{
   int result;
   result = num1 + num2;
   return result;
}
```

The name of this function is sum. Notice in the function header that the return type is int, as illustrated in Figure 6-10.

# Figure 6-10

![](bbox=[0.35, 0.53, 0.65, 0.595])

This code defines a function named sum that accepts two int arguments. The arguments are passed into the parameter variables num1 and num2. Inside the function, the variable result is defined. Variables that are defined inside a function are called local variables. After the variable definition, the values of the parameter variables num1 and num2 are added, and their sum is assigned to the result variable. The last statement in the function is:

```
return result;
```

This statement causes the function to end, and it sends the value of the result variable back to the statement that called the function. A value-returning function must have a return statement written in the following general format:

```
return expression;
```

In the general format, expression is the value to be returned. It can be any expression that has a value, such as a variable, literal, or mathematical expression. The value of the expression is converted to the data type that the function returns and is sent back to the statement that called the function. In this case, the sum function returns the value in the result variable.