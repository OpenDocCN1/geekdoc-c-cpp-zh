# Note

It is good programming practice to define variables that are not supposed to change their values as const. The usage of the const keyword indicates that the programmer had thought about ensuring the constant-ness of data where required and protects the application from inadvertent changes to this constant.

This is particularly useful in a multi-programmer environment.

Constants are useful when declaring the length of a static array, which is fixed at compile time. Listing 4.2 in Lesson 4, “Managing Arrays and Strings,” includes an example that demonstrates the use of a const int to define the length of an array.

# Constant Expressions Using constexpr

The keyword constexpr instructs the compiler to compute the expression, if possible. For example, a simple function that divides two numbers may be declared as a constexpr:

```
constexpr double Div_Expr(double a, double b)
{
    return a / b;
}
```

The function can be used by a variable that is also declared as a constexpr:

```
constexpr double pi = Div_Expr(22, 7);
// Div_Expr() is executed by compiler, pi assigned at compile time
```

Thus, constexpr allows for optimization possibilities where some simple computation might be performed by the compiler. In the example above, Div_Expr() is invoked with arguments that are integral constants 22 and 7. Hence, the compiler is able to compute pi. If the arguments were not constants but plain integers, then you would still be able to use Div_Expr(), but the division would be performed at runtime, and you would not be able to assign it to a constexpr:

```
int a = 22, b = 7;
const double pi = Div_Expr(a, b);
// Div_Expr() executed at runtime because arguments are not constants
```

# C++20 Immediate Functions Using consteval

In the previous section, you saw how Div_Expr() is treated by the compiler as a constant expression when invoked with constants, and you saw how the result of this constant expression is evaluated by the compiler. However, when Div_Expr() is invoked with plain integer variables, the compiler treats it as an ordinary function that is executed at runtime. C++20 introduces immediate functions that are required to be executed by the compiler. You