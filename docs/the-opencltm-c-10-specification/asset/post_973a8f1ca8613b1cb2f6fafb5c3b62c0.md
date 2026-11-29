
## 3.19.2. Trigonometric functions

### acos
```c
gentype acos(gentype x);
```

Arc cosine function. Returns an angle in radians.

### acosh
```c
gentype acosh(gentype x);
```

Inverse hyperbolic cosine. Returns an angle in radians.

### acospi
```c
gentype acospi(gentype x);
```

Compute acos(x) / π.

### asin
```c
gentype asin(gentype x);
```

Arc sine function. Returns an angle in radians.

### asinh
```c
gentype asinh(gentype x);
```

Inverse hyperbolic sine. Returns an angle in radians.

### asinpi
```c
gentype asinpi(gentype x);
```

Compute asin(x) / π.

### atan
```c
gentype atan(gentype y_over_x);
```

Arc tangent function. Returns an angle in radians.

### atan2
```c
gentype atan2(gentype y, gentype x);
```

Arc tangent of y / x. Returns an angle in radians.

### atanh
```c
gentype atanh(gentype x);
```

Hyperbolic arc tangent. Returns an angle in radians.

### atanpi
```c
gentype atanpi(gentype x);
```

Compute atan(x) / π.

### atan2pi
```c
gentype atan2pi(gentype y, gentype x);
```

Compute atan2(y, x) / π.

### cos
```c
gentype cos(gentype x);
```

Compute cosine, where x is an angle in radians.

### cosh
```c
gentype cosh(gentype x);
```

Compute hyperbolic cosine, where x is an angle in radians.

### cospi
```c
gentype cospi(gentype x);
```

Compute cos(π x).

### sin
```c
gentype sin(gentype x);
```

Compute sine, where x is an angle in radians.

### sincos
```c
gentype sincos(gentype x, gentype *cosval);
```

Compute sine and cosine of x. The computed sine is the return value and computed cosine is returned in cosval, where x is an angle in radians.

### sinh
```c
gentype sinh(gentype x);
```

Compute hyperbolic sine, where x is an angle in radians.

### sinpi
```c
gentype sinpi(gentype x);
```

Compute sin(π x).

### tan
```c
gentype tan(gentype x);
```

Compute tangent, where x is an angle in radians.

### tanh
```c
gentype tanh(gentype x);
```

Compute hyperbolic tangent, where x is an angle in radians.

### tanpi
```c
gentype tanpi(gentype x);
```

Compute tan(π x).

## 3.19.3. Power function

### cbrt
```c
gentype cbrt(gentype x);
```

Compute cube-root.

### pow
```c
gentype pow(gentype x, gentype y);
```

Compute x to the power y.

### pown
```c
floatn pown(gentype x, intn y);
```

Compute x to the power y, where y is an integer.

### powr
```c
gentype powr(gentype x, gentype y);
```

Compute x to the power y, where x is >= 0.

### root
```c
gentype powr(gentype x, gentype y);
```

Compute x to the power 1/y.

### rsqr
```c
gentype rsqr(gentype x);
```

Compute inverse square root.

### sqrt
```c
gentype sqrt(gentype x);
```

Compute square root.

## 3.19.4. Logarithmic functions

### ilogb
```c
intn ilogb(gentype x);
```

Return the exponent as an integer value.

### lgamma
```c
gentype lgamma(gentype x);
gentype lgamma_r(gentype x, intn *signp);
```

Log gamma function. Returns the natural logarithm of the absolute value of the gamma function. The sign of the gamma function is returned in the signp argument of lgamma_r.

### log
```c
gentype log(gentype x);
```

Compute natural logarithm.

### log2
```c
gentype log2(gentype x);
```

Compute a base 2 logarithm.

### log10
```c
gentype log10(gentype x);
```

Compute a base 10 logarithm.

### log1p
```c
gentype log1p(gentype x);
```

Compute logₑ(1.0 + x).

### logb
```c
gentype logb(gentype x);
```

Compute the exponent of x, which is the integral part of log₂|x|.

## 3.19.5. Exponential functions

### exp
```c
gentype exp(gentype x);
```

Compute the base e exponential of x.

### exp2
```c
gentype exp2(gentype x);
```

Exponential base 2 function.

### exp10
```c
gentype exp10(gentype x);
```

Exponential base 10 function.

### expm1
```c
gentype expm1(gentype x);
```

Compute e^x - 1.0.

### ldexp
```c
gentype ldexp(gentype x, intn k);
```

Multiply x by 2 to the power k.

## 3.19.6. Floating-point functions

### ceil
```c
gentype ceil(gentype x);
```

Round to integral value using the round to positive infinity rounding mode.

### copysign
```c
gentype copysign(gentype x, gentype y);
```

Returns x with its sign changed to match the sign of y.

### floor
```c
gentype floor(gentype x);
```

Round to integral value using the round to negative infinity rounding mode.

### fma
```c
gentype fma(gentype a, gentype b, gentype c);
```

Returns the correctly rounded floating-point representation of the sum of c with the infinitely precise product of a and b. Rounding of intermediate products shall not occur. Edge case behavior is per the IEEE 754-2008 standard.

### fmod
```c
gentype fmod(gentype x, gentype y);
```

Modulus. Returns x - y * trunc(x/y).

### fract
```c
gentype fract(gentype x, gentype *iptr);
```

Returns fmin(x - floor(x), 0x1.ffffeep-1f).

floor(x) is returned in iptr.

### frexp
```c
gentype frexp(gentype x, int *exp);
```

Extract mantissa and exponent from x. For each component the mantissa returned is a half with magnitude in the interval [1/2, 1) or 0. Each component of x equals mantissa returned * 2^expo.

### modf
```c
gentype modf(gentype x, gentype *iptr);
```

Decompose a floating-point number. The modf function breaks the argument x into integral and fractional parts, each of which has the same sign as the argument. It stores the integral part in the object pointed to by iptr.

### nan
```c
float nan(uint nancode);
double nan(ulong nancode);
half nan(ushort nancode);
```

Returns a quiet NaN. The nancode may be placed in the significand of the resulting NaN.

### nextafter
```c
gentype nextafter(gentype x, gentype y);
```

Computes the next representable single-precision floating-point value following x in the direction of y. Thus, if y is less than x, nextafter() returns the largest representable floating-point number less than x.

### remainder
```c
gentype remainder(gentype x, gentype y);
```

Compute the value r such that r = x - n*y, where n is the integer nearest the exact value of x/y. If there are two integers closest to x/y, n shall be the even one. If r is zero, it is given the same sign as x.

### remquo
```c
gentype remquo(gentype x, gentype y, intn *quo);
```

The remquo function computes the value r such that r = x - k*y, where k is the integer nearest the exact value of x/y. If there are two integers closest to x/y, k shall be the even one. If r is zero, it is given the same sign as x. This is the same value that is returned by the remainder function. remquo also calculates at least the seven lower bits of the integral quotient x/y, and gives that value the same sign as x/y. It stores this signed value in the object pointed to by quo.

### rint
```c
gentype rint(gentype x);
```

Round to integral value (using round to nearest even rounding mode) in floating-point format. Refer to the Rounding Modes section for description of rounding modes.

### round
```c
gentype round(gentype x);
```

Return the integral value nearest to x rounding halfway cases away from zero, regardless of the current rounding direction.
