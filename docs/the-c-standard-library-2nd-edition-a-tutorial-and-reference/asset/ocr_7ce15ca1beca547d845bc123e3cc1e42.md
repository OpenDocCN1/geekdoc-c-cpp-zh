# # 17.3 Global Numeric Functions

The header files `<cmath>` and `<cstdlib>` provide the global numeric functions that are inherited from C. Tables 17.11 and 17.12 list these functions.⁹

| Function | Effect |
|---|---|
| pow() | Power function |
| exp() | Exponential function |
| sqrt() | Square root |
| log() | Natural logarithm |
| log10() | Base 10 logarithm |
| sin() | Sine |
| cos() | Cosine |
| tan() | Tangent |
| sinh() | Hyperbolic sine |
| cosh() | Hyperbolic cosine |
| tanh() | Hyperbolic tangent |
| asin() | Arcs sine |
| acos() | Arcs cosine |
| atan() | Arctus tangent |
| atan2() | Arctus tangent of a quotient |
| asinh() | Arcus hyperbolic sine (since C++11) |
| acosh() | Arcus hyperbolic cosine (since C++11) |
| atanh() | Arcus hyperbolic tangent (since C++11) |
| ceil() | Floating-point value rounded up to the next integral value |
| floor() | Floating-point value rounded down to the next integral value |
| fabs() | Absolute value of a floating-point value |
| fmod() | Remainder after division for floating-point value (modulo) |
| frexp() | Converts floating-point value to fractional and integral components |
| ldexp() | Multiplies floating-point value by integral power of 2 |
| modf() | Extracts signed integral and fractional values from floating-point value |

Table 17.11. Functions of the Header File `<cmath>`

In contrast to C, C++ overloads some operations for different types, which makes some numeric functions of C obsolete. For example, C provides `abs()`, `labs()`, `llaabs()`, `fabs()`, `fabsl()`, and `fabs1()` to process the absolute value of `int`, `long`, `long long`, `double`, `float()`, and `long double`, respectively. In C++, `abs()` is overloaded so that you can use `abs()` for all these data types.

⁹ For historical reasons, some numeric functions are defined in `<cstdlib>` rather than in `<cmath>`.