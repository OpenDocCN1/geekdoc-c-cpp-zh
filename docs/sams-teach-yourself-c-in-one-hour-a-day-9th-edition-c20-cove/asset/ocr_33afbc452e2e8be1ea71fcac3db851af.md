Template instantiation works like this:

```
double pi = DivideNums(22.0, 7.0); // for float, float
```

It's clear that DivideNums() returns the result of the division of two numbers. Say that you try to instantiate this template function for two elements of type string:

```
std::string str1, str2;
double crazyCompileTimeError = DivideNums(str1, str2);
```

You end up getting a compiler error, indicating that the type string does not support the operator /. However, what you ideally need is for the compiler to deny compilation at the outset and indicate that the function DivideNums() can be used only with numeric types. That is, you want to limit the template instantiation of DivideNums() to numeric types, preferably floating point, and you want the compiler to validate that for you. C++20 introduces concepts, which help you do exactly that.

You use concepts to define constraints governing the types that a template class or function can be instantiated with. The compiler validates concepts for you and enforces them. Furthermore, the Standard Library supplies basic concepts such as std::floating_point, which helps you constrain the template instantiation in this particular case:

```
template <std::floating_point T> // concept constraining T
double DivideNums(T dividend, T divisor)
{
    return (dividend / divisor);
}
```

If you were to now use the function DivideNums() for a non-numeric type such as std::string, the compiler wouldn't even start by seeking the operator / in the class std::string. It would supply a simpler error message, telling you at the outset that the concepts defined for DivideNums() haven't been met. Trivial as this feature may seem at first, concepts represent a massive improvement because they enable easy and safe use of template classes.

# Tip

To use C++20 concepts, include this header:

```
#include<concepts>
```

# Using Concepts Provided by the Standard Library

Listing 29.1 presents a full-fledged program using the concept std::floating_point to constrain the parameters used in DivideNums to floating-point types (namely float and double).