
complex binary-op (const complex& cmplx1, const complex& cmplx2)
complex binary-op (const complex& cmplx, const T& value)
complex binary-op (const complex& cmplx, const T& value)

- All forms return a complex number with the result of binary-op.

- binary-op may be any of the following:
  - operator +
  - operator -
  - operator *
  - operator /

- If a scalar value of the element type is passed, it is interpreted as the real part, with the imaginary part having the default value of its type, which is 0 for fundamental types.

bool comparison (const complex& cmplx1, const complex& cmplx2)
bool comparison (const complex& cmplx, const T& value)
bool comparison (const T& value, const complex& cmplx)

- Returns the result of the comparison of two complex numbers or the result of the comparison of a complex number with a scalar value.

- comparison may be any of the following:
  - operator ==
  - operator !=

- If a scalar value of the element type is passed, it is interpreted as the real part, with the imaginary part having the default value of its type, which is 0 for fundamental types.

- Note that no operators <, <=, >, and >= are provided.

## Transcendental Functions

complex pow (const complex& base, const T& exp)
complex pow (const complex& base, const complex& exp)
complex pow (const T& base, const complex& exp)

- All forms return the complex power of base raised to the expth power, defined as:
  - exp(exp*Log(base))

- The branch cuts are along the negative real axis.

- The value returned for pow(0, 0) is implementation defined.

complex exp (const complex& cmplx)

- Returns the complex base e exponential of cmplx.

complex sqrt (const complex& cmplx)

- Returns the complex square root of cmplx in the range of the right-half plane.

- If the argument is a negative real number, the value returned lies on the positive imaginary axis.

- The branch cuts are along the negative real axis.

complex log (const complex& cmplx)

- Returns the complex natural base e logarithm of cmplx.
- When cmplx is a negative real number, imag(log(cmplx)) is pi.
- The branch cuts are along the negative real axis.

complex log10 (const complex& cmplx)

- Returns the complex base 10 logarithm of cmplx.
- It is equivalent to log(cmplx)/log(10).
- The branch cuts are along the negative real axis.

- complex sin (const complex& cmplx)
- complex cos (const complex& cmplx)
- complex tan (const complex& cmplx)
- complex sinh (const complex& cmplx)
- complex cosh (const complex& cmplx)
- complex tanh (const complex& cmplx)
- complex asin (const complex& cmplx)
- complex acos (const complex& cmplx)
- complex atan (const complex& cmplx)
- complex asinh (const complex& cmplx)
- complex acosh (const complex& cmplx)
- complex atanh (const complex& cmplx)

- These operations return the corresponding complex trigonometric operation on cmplx.
- The arcus (inverse) operations (those that start with a) are available since C++11.

## 17.3 Global Numeric Functions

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

In contrast to C, C++ overloads some operations for different types, which makes some numeric functions of C obsolete. For example, C provides `abs()`, `labs()`, `llabs()`, `fabs()`, `fabsl()`, and `fabs1()` to process the absolute value of `int`, `long`, `long long`, `double`, `float`, and `long double`, respectively. In C++, `abs()` is overloaded so that you can use `abs()` for all these data types.

⁹ For historical reasons, some numeric functions are defined in `<cstdlib>` rather than in `<cmath>`.

| Function | Effect |
|---|---|
| abs() | Absolute value of an int value |
| labs() | Absolute value of a long |
| llabs() | Absolute value of a long long (since C++11) |
| div() | Quotient and remainder of int division |
| ldiv() | Quotient and remainder of long division |
| lldiv() | Quotient and remainder of long long division (since C++11) |
| rand() | Random-value generator (seed new sequence) |
| srand() | Random-value generator (next number of sequence) |

Table 17.12. Numeric Functions of the Header File <cstdlib>

In particular, all numeric functions for integral values are overloaded for types int, long, and long long, whereas all numeric functions for floating-point values are overloaded for types float, double, and long double.

However, this has an important side effect: When you pass an integral value where only multiple floating-point overloads exist, the expression is ambiguous:¹⁰

```
std::sqrt(7)        //AMBIGUOUS: sqrt( float), sqrt( double), or
                        //      sqrt( long double)?
```

Instead, you have to write

```
std::sqrt( 7.0)     // OK
```

or, if you use a variable, you must write

```
int x;
...
std::sqrt( float(x)) // OK
```

Library vendors handle this problem completely differently: Some don't provide the overloading, some provide standard conforming behavior (overload for all floating-point types), some overload for all numeric types, and some allow you to switch between different policies by using the preprocessor. Thus, in practice, the ambiguity might or might not occur. To write portable code, you should always write the code in a way that the arguments match exactly.

¹⁰ Thanks to David Vandevoorde for pointing this out.

## 17.4 Valarrays

Since C++98, the C++ standard library has provided the class valarray for the processing of arrays of numeric values.

### Purpose of Valarrays

A valarray is a representation of the mathematical concept of a linear sequence of values. It has one dimension, but you can get the illusion of higher dimensionality by special techniques of computed indices and powerful subsetting capabilities. Therefore, a valarray can be used as a base for both vector and matrix operations, as well as for the processing of mathematical systems of polynomial equations with good performance.

Technically, valarrays are one-dimensional arrays with elements numbered sequentially from zero. They provide the ability to do some numeric processing for all or a subset of the values in one or more value arrays. For example, you can process the statement

```
z = a***x + b**x + c
```

with a, b, c, x, and z being arrays that contain hundreds of numeric values. In doing this, you have the advantage of a simple notation.

Also, the processing is done with good performance because the classes provide some optimizations that avoid the creation of temporary objects while processing the whole statement. These are based on the fact that valarrays are guaranteed to be alias free. That is, any value of a nonconstant valarray is accessed through a unique path. Thus, operations on these values can get optimized better because the compiler does not have to take into account that the data could be accessed through another path.

In addition, special interfaces and auxiliary classes provide the ability to process only a certain subset of value arrays or to do some multidimensional processing. In this way, the valarray concept also helps to implement vector and matrix operations and classes.

### The Problem of Valarrays

The valarray classes were not designed very well. In fact, nobody tried to determine whether the final specification worked. This happened because nobody felt “responsible” for these classes. The people who introduced valarrays to the C++ standard library left the committee long before the standard was finished. As a consequence, valarrays are rarely used.

For this reason and due to the thickness of this book, the section that presents class valarray is provided as a supplementary chapter at http://www.cppstdlib.com.
