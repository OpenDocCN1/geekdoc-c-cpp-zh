# Commentary

If the radix is 2 (as specified by IEC 60559), possible values for this quantity are 0 and 1.

# Common Implementations

Most implementations now follow IEC 60559. The IBM 360 originally used a radix of 16; possible values of $f$ range from 0 to 15 for this implementation. Its successor, the IBM 390, also includes support for the IEC 60559 Standard.[1230]

# floating-point model

A *floating-point number* ($x$) is defined by the following model:

```
$x = s \times b^e \sum_{k=1} f_k b^{-k}, \quad e_{min} \leq e \leq e_{max}$
```

# Commentary

This defines the term *floating-point number*. This model applies to a broad range of floating-point implementations. It differs from the model for signed magnitude integer types in that it contains an exponent part (which enables the decimal point to *float*) and offers support for a radix other than two.

The presence of a decimal point is not unique to floating-point numbers. Both fixed-point and logarithmic representations provide support for a decimal point. In the fixed-point representation the position of the decimal point in the number is fixed (i.e., only two digits after the decimal point are supported). Support for fixed-point types in C is one of the constructs specified in the embedded C TR. In a logarithmic number system a numeric value is represented by its logarithm. This means that operations, such as multiply and divide, are very fast; however, addition and subtraction are much slower. Recent research,[257] using base 2 logarithms, has shown a factor of two speed improvement (over comparable floating-point implementations) when the ratio of floating-point add to multiple operations was 40% to 60%. A processor using this logarithmic number system has also been built.[258]

# C90

A *normalized floating-point number* $x$ ($f_1 > 0$ if $x \neq 0$) is defined by the following model:

```
$x = s \times b^e \times \sum_{k=1} f_k \times b^{-k}, \quad e_{min} \leq e \leq e_{max}$
```

The C90 Standard did not explicitly deal with subnormal or unnormalized floating-point numbers.

# C++

The C++ document does not contain any description of a floating-point model. But, Clause 18.2.2 explicitly refers the reader to ISO C90 subclause 5.2.4.2.2

# Coding Guidelines

This model specifies the maximum range of values and precision of a floating-point type. These, and other quantities, are exposed to the developer via macros defined in the header `<float.h>`. The relevant guidelines are covered where these identifiers are discussed.

# floating types can represent

In addition to normalized floating-point numbers ($f_1 > 0$ if $x \neq 0$), *floating types may be able* to contain other kinds of floating-point numbers, such as *subnormal floating-point numbers* ($x \neq 0$, $e = e_{min}$, $f_1 = 0$) and *unnormalized floating-point numbers* ($x \neq 0$, $e > e_{min}$, $f_1 = 0$), and *values that are not floating-point numbers*, such as *infinities* and *NaNs*.

# Commentary

This terminology and choice of values of $x$, $f_1$, and $e$ originates with IEC 60559 (or to be exact IEEE-754 and IEEE-854 standards that eventually became the ISO/IEC Standard). The ability to support subnormal