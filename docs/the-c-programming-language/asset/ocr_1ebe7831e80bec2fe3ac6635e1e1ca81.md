Similarly, `<cfloat>` and `<float.h>` define macros describing properties of floating-point numbers:

| Floating-Limit Macros ( `_iso_off_library_ ,` abbreviated) |
|---|
| **FLT_MIN** | Smallest positive `float` value (e.g., `1.175494351e-38F`) |
| **FLT_MAX** | Largest `float` value (e.g., `3.402823466e+38F`) |
| **FLT_DIG** | Number of decimal digits of precision of a `float` (e.g., `6`) |
| **FLT_MAX_10_EXP** | Largest decimal exponent of a `float` (e.g., `38`) |
| **DBL_MIN** | Smallest `double` value |
| **DBL_MAX** | Largest `double` value (e.g., `1.7976931348623158e+308`) |
| **DBL_EPSILON** | Smallest `double` such that `1.0+DBL_EPSILON!=1.0` |

Analogously named macros for `long double` are also provided.

# 40.3 Standard Mathematical Functions

In `<cmath>` we find what are commonly called the *standard mathematical functions*:

| Standard Mathematical Functions |
|---|
| `abs(x)` | Absolute value |
| `ceil(x)` | Smallest integer >= `x` |
| `floor(x)` | Largest integer <= `x` |
| `sqrt(x)` | Square root; `x` must be non-negative |
| `cos(x)` | Cosine |
| `sin(x)` | Sine |
| `tan(x)` | Tangent |
| `acos(x)` | Arccosine; the result is non-negative |
| `asin(x)` | Arcsine; the result nearest to 0 is returned |
| `atan(x)` | Arctangent |
| `sinh(x)` | Hyperbolic sine |
| `cosh(x)` | Hyperbolic cosine |
| `tanh(x)` | Hyperbolic tangent |
| `exp(x)` | Base `e` exponential |
| `log(x)` | Natural logarithm, base `e`; `x` must be positive |
| `log10(x)` | Base 10 logarithm |

There are versions taking `float`, `double`, `long double`, and `complex` (§40.4) arguments. For each function, the return type is the same as the argument type.

Errors are reported by setting `errno` from `<cerrno>` to `EDOM` for a domain error and to `ERANGE` for a range error. For example:

```
```
void f() 
{
    errno = 0; // clear old error state
    sqrt(-1);
    if (errno==EDOM) cerr << "sqrt() not defined for negative argument";
```
```