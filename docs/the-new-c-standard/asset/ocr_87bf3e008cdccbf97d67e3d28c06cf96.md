# Coding Guidelines

How many calculations ever produce a value that is anywhere near as small as `FLT_MIN`? The hydrogen atom weighs 10^-28 Kg and has an approximate radius of 5x10^-11 meters, well within limits. But current theories on the origin of the Universe start at approximately 10^-36 seconds, a very small number. However, writers of third-party libraries might not know whether their users are simulating the Big Bang, or weighing groceries. They need to ensure that all cases are handled.

Given everyday physical measurements, which don't have very small values, where can very small numbers originate? Subtracting two floating-point quantities that differ by 1 ULP, for instance, produces a value that is approximately 10^-5 smaller. Such a difference can result from random fluctuations in the values input to a program, or because of rounding errors in calculations. Producing a value that is close to `FLT_MIN` invariably requires either a very complex calculation, or an iterative algorithm using values from previous iterations. Intermediate results that are expected to produce a value of zero may in fact deliver a very small value. Subsequent tests against zero fail and the very small value is passed through into further calculations. One solution to this problem is to have a relatively wide test of zero. In many physical systems a value that is a factor of 10^6 smaller than the smallest measurable quantity would be considered to be zero.

**Rev 378.1** Floating-point comparisons against zero shall take into account the physical properties or engineering tolerances of the system being controlled or simulated.

There might be some uncertainty in the interpretation of the test `(abs(x) < FLT_MIN)`; is it an approximate test against zero, or a test for a subnormal value? The C Standard now includes the `fpclassify` macro for obtaining the classification of its argument, including subnormal.

# Example

```
```c
#include <math.h>

#define MIN_TOLERANCE (1e-9)

_Bool inline effectively_zero(float value)
{
    return (abs(value) < MIN_TOLERANCE);
}
```
```

# Recommended practice

379 Conversion from (at least) **double** to decimal with `DECIMAL_DIG` digits and back should be the identity function.

`DECIMAL_DIG` ... recommended practice

# Commentary

Why is this a recommended practice? Unfortunately many existing implementations of `printf` and `scanf` do a poor job of base conversions, and they are not the identity functions.

To claim conformance to both C99 and IEC 60559 (Annex F in force), the requirements of F.5 Binary-decimal conversion must be met. Just making use of IEC 60559 floating-point hardware is not sufficient. The I/O library can still be implemented incorrectly and the conversions be wrong.

When the radix b is not a power of 10, it can be difficult to find a case where a decimal number with p x log10 b digits fails. Consider a four-bit mantissa system (that is, base b = 2 and precision p = 4) used to represent one-digit numbers. While four bits are enough to represent one-digit numbers, they are not enough to support the conversions of decimal to binary and back to decimal in all cases (but they are enough for most cases). Consider a power of 2 that is just under 9.5e21, for example, 2^73 = 9.44e21. For this number, the three consecutive one-digit numbers near that special value and their round-to-nearest representations are: