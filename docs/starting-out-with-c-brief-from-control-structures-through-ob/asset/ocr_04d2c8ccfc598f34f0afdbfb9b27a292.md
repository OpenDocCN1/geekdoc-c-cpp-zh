value-returning function will use int, double, bool, or any other valid data type in its header. Here is an example of a function that returns an int value:

```
```cpp
int sum(int num1, int num2)
{
   int result;
   result = num1 + num2;
   return result;
}
```
```

The name of this function is sum. Notice in the function header that the return type is int, as illustrated in Figure 6-10.

# Figure 6-10

![](bbox=[0.35, 0.33, 0.65, 0.4])

This code defines a function named sum that accepts two int arguments. The arguments are passed into the parameter variables num1 and num2. Inside the function, a variable, result, is defined. Variables that are defined inside a function are called local variables. After the variable definition, the parameter variables num1 and num2 are added, and their sum is assigned to the result variable. The last statement in the function is

```
```cpp
return result;
```
```

This statement causes the function to end, and it sends the value of the result variable back to the statement that called the function. A value-returning function must have a return statement written in the following general format:

```
```cpp
return expression;
```
```

In the general format, expression is the value to be returned. It can be any expression that has a value, such as a variable, literal, or mathematical expression. The value of the expression is converted to the data type that the function returns, and is sent back to the statement that called the function. In this case, the sum function returns the value in the result variable.

However, we could have eliminated the result variable and returned the expression num1 + num2, as shown in the following code:

```
```cpp
int sum(int num1, int num2)
{
   return num1 + num2;
}
```
```

When writing the prototype for a value-returning function, follow the same conventions that we have covered earlier. Here is the prototype for the sum function:

```
```cpp
int sum(int, int);
```
```