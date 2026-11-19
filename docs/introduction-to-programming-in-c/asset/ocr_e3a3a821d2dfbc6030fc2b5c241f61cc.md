```
*y = temp;
}
```

When this program is executed, it produces the following display output.

```
Sum of array elements is 8.463
Array elements in ascending order are 0.301 0.693 1.609 2.718 3.142
```

# 9.3.4 Function Overloading

As stated in Section 9.1 above, the combination of return-type, function-name, and parameter list is known as the signature of the function. The concept of function signature in C++ is much more specific than in many other programming languages, where the signature is generally provided solely by the name of the function . In C++, the specific nature of the function signature allows multiple functions to have the same name and return-type as well as similar parameter lists. Also, functions with the same name may have dissimilar return-types and parameter lists. As an example of two functions that have dissimilar return-types, consider the following two functions, which add two double-precision parameters. One function returns an integer value that is the greatest integer in the sum, and the other returns a double-precision value that is the sum of the two parameters. When two or more functions have the same function name but different signatures, the functions are said to be “overloaded.” The compiler will select the first function whose parameter list matches that of the call.

```
int addTwoNumbers (int a, int b)
{ return (a + b); }
double addTwoNumbers (double a, double b)
{ return (a + b); }
```