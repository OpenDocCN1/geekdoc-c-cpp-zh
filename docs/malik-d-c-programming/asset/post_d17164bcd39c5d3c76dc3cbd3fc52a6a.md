
five properties form, what is called, the definition of the function. For example, for the function abs, the heading might look like:

```cpp
int abs(int number)
```

Similarly, the function abs might have the following definition:

```cpp
int abs(int number)
{
    if (number < 0)
        number = -number;
    return number;
}
```

The variable declared in the heading of the function abs is called a formal parameter of the function abs. Thus, the formal parameter of abs is number.

The program in Example 6-1 contains several statements that use the function pow. That is, in C++ terminology, the function pow is called several times. Later in this chapter, we discuss what happens when a function is called.

Suppose that the heading of the function pow is:

```cpp
double pow(double base, double exponent)
```

From the heading of the function pow, it follows that the formal parameters of pow are base and exponent. Consider the following statements:

```cpp
double u = 2.5;
double v = 3.0;
double x, y;
```

```cpp
x = pow(u, v);        //Line 1
y = pow(2.0, 3.2 + 5.1); //Line 2
cout << u << " to the power of 7 = " << pow(u, 7) << endl; //Line 3
```

In Line 1, the function pow is called with the parameters u and v. In this case, the values of u and v are passed to the function pow. In fact, the value of u is copied into base, and the value of v is copied into exponent. The variables u and v that appear in the call to the function pow in Line 1 are called the actual parameters of that call. In Line 2, the function pow is called with the parameters 2.0 and 3.2. In this call, the value 2.0 is copied into base, and 3.2 is copied into exponent. Moreover, in this call of the function pow, the actual parameters are 2.0 and 3.2, respectively. Similarly, in Line 3, the actual parameters of the function pow are u and 7; the value of u is copied into base, and 7.0 is copied into exponent.

We can now formally present two definitions:

Formal Parameter: A variable declared in the function heading.

Actual Parameter: A variable or expression listed in a call to a function.

For predefined functions, you only need to be concerned with the first four properties. Software companies, typically, do not give out the actual source code, which is the body of the function.

## Syntax: Value-Returning Function

The syntax of a value-returning function is:

```
functionType functionName(formal parameter list)
{
 statements
}
```

in which statements are usually declaration statements and/or executable statements. In this syntax, functionType is the type of the value that the function returns. The functionType is also called the data type or the return type of the value-returning function. Moreover, statements enclosed between curly braces form the body of the function.

## Syntax: Formal Parameter List

The syntax of the formal parameter list is:

```
dataType identifier, dataType identifier, ...
```

Consider the definition of the function abs given earlier in this chapter. Figure 6-1 identifies various parts of this function.

![](img/aa84ba351d82a9d82a66bc1df372151c_403_0.png)

FIGURE 6-1 Various parts of the function abs

## Function Call

The syntax to call a value-returning function is:

```
functionName(actual parameter list)
```

For example, in the expression x = abs(-5), the function abs is called.

## Syntax: Actual Parameter List

The syntax of the actual parameter list is:

```
expression or variable, expression or variable, ...
```

(In this syntax, expression can be a single constant value.) Thus, to call a value-returning function, you use its name, with the actual parameters (if any) in parentheses.

A function's formal parameter list can be empty. However, if the formal parameter list is empty, the parentheses are still needed. The function heading of the value-returning function thus takes, if the formal parameter list is empty, the following form:

```
functionType functionName()
```

If the formal parameter list of a value-returning function is empty, the actual parameter is also empty in a function call. In this case (that is, an empty formal parameter list), in a function call, the empty parentheses are still needed. Thus, a call to a value-returning function with an empty formal parameter list is:

```
functionName()
```

In a function call, the number of actual parameters, together with their data types, must match with the formal parameters in the order given. That is, actual and formal parameters have a one-to-one correspondence. (Later in this chapter, we discuss functions with default parameters.)

As stated previously, a value-returning function is called in an expression. The expression can be part of either an assignment statement or an output statement, or a parameter in a function call. A function call in a program causes the body of the called function to execute.

## return Statement

Once a value-returning function computes the value, the function returns this value via the return statement. In other words, it passes this value outside the function via the return statement.

## Syntax: return Statement

The return statement has the following syntax:

```
return expr;
```

in which expr is a variable, constant value, or expression. The expr is evaluated, and its value is returned. The data type of the value that expr computes must match the function type.

In C++, `return` is a reserved word.

When a `return` statement executes in a function, the function immediately terminates and the control goes back to the calling function. Moreover, the function call statement is replaced by the value returned by the `return` statement. When a `return` statement executes in the function `main`, the program terminates.

To put the ideas in this discussion to work, let us write a function that determines the larger of two numbers. Because the function compares two numbers, it follows that this function has two parameters and that both parameters are numbers. Let us assume that the data type of these numbers is floating-point (decimal)—say, `double`. Because the larger number is of type `double`, the function’s data type is also `double`. Let us name this function `larger`. The only thing you need to complete this function is the body of the function. Thus, following the syntax of a function, you can write this function as follows:

```cpp
double larger(double x, double y)
{
    double max;

    if (x >= y)
        max = x;
    else
        max = y;

    return max;
}
```

Note that the function `larger` uses an additional variable `max` (called a **local declaration**, in which `max` is a variable local to the function `larger`). Figure 6-2 describes various parts of the function `larger`.

![](img/aa84ba351d82a9d82a66bc1df372151c_405_0.png)

FIGURE 6-2 Various parts of the function `larger`

Suppose that num, num1, and num2 are double variables. Also suppose that num1 = 45.75 and num2 = 35.50. Figure 6-3 shows various ways the function larger can be called.

![](img/aa84ba351d82a9d82a66bc1df372151c_406_0.png)

FIGURE 6-3 Function calls

In Figure 6-3, in the first statement, the function larger determines the larger of 23.50 and 37.80, and the assignment statement stores the result in num. The meaning of the other two statements is similar.

You can also write the definition of the function larger as follows:

```cpp
double larger (double x, double y)
{
   if (x >= y)
      return x;
   else
      return y;
}
```

Because the execution of a return statement in a function terminates the function, the preceding function larger can also be written (without the word else) as:

```cpp
double larger (double x, double y)
{
   if (x >= y)
      return x;

   return y;
}
```

Note that these forms of the function larger do not require you to declare any local variable.

- 1. In the definition of the function larger, x and y are formal parameters.
- 2. The return statement can appear anywhere in the function. Recall that once a return statement executes, all subsequent statements are skipped. Thus, it’s a good idea to return the value as soon as it is computed.
