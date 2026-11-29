# Commentary

In Figure 64.1 the value b is midway between the representable values x and y. The representable value it will round to depends on the sign of its value, whether the rounding mode is round-to-even (least significant bit not set), round-to-zero, or round-to±infinity. The values a and c have a nearest value to round to, if that rounding mode is in effect.

FLT_ROUNDS

DBL_MAXα (1+DBL_EPSILON) is nearest to DBL_MAX (in the Euclidean sense) but it is rounded to infinity.

The result referred to here is the result of a single arithmetic operation, not the result of an expression containing more than one operation. For instance, the expression a+b-c consists of the operation a+b, whose result then has c subtracted from it. If a=1, b=1E-25, and c=1, the correctly rounded result (assuming IEC 60559 single-precision) of a+b is 1, and after the subtraction operation the final result of the complete expression is 0 (the expression can be rewritten to return the result 1E-25).

The notation used to indicate rounded arithmetic operations is to place a circle around the operator; for instance:

$$x \oplus y = round(x + y) \tag{64.1}$$

where x + y denotes the exact mathematical result. Based on the preceding example it is obvious that, in general:

$$a \oplus b \oplus c \neq a \ominus c \oplus b \tag{64.2}$$

The issue of correctly rounded results for some of the functions defined in the header `<math.h>` is discussed by Lefèvre and Muller [840].

The wording was changed by the response to DR #286.

# C++

This term is not defined in the C++ Standard (the term *rounded* only appears once, when discussing rounding toward zero).

# Common Implementations

Implementations that don't always round correctly include some Cray processors and the IBM S/360 (truncates).

Some implementations use a different rounding process when performing I/O than when performing floating-point operations. For instance, should the call `printf("%.0E", 2.5)` produce the same correctly rounded result (as output on `stdout`) as the value stored in an equivalent assignment expression?

Parks [107] discusses methods for generating test cases that stress various boundary conditions that occur when rounding floating-point values.

# Coding Guidelines

The fact that the term *correctly rounded result* can denote different values under different circumstances is something that should be included in the training of developers' who write code that uses floating-point types.

Obtaining the correctly rounded result of an addition or subtraction operation requires an additional bit in the significand (as provided by the IEC 60559 guard digit) to hold the intermediate result [510] When

53 guard digit

![](bbox=[0.22, 0.8, 0.78, 0.94])