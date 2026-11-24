
```
int atoi (s)
```

Converts the string pointed to by s into an int, returning the result.

```
int atol (s)
```

Converts the string pointed to by s into a long int, returning the result.

```
int atoll (s)
```

Converts the string pointed to by s into a long long int, returning the result.

```
double strtod (s, end)
```

Converts s to double, returning the result. A pointer to the character that terminated the scan is stored inside the character pointer pointed to by end, provided end is not a null pointer.

As an example, the code

Click here to view code image

```
#include <stdlib.h>
...
char   buffer[] = " 123.456xyz", *end;
double value;
...
value = strtod (buffer, &end);
```

has the effect of storing the value 123.456 inside value. The character pointer variable end is set by strtod to point to the character in buffer that terminated the scan. In this case, it is set pointing to the character 'x'.

```
float strtof (s, end)
```

Is like strtod, except converts its argument to float.

Click here to view code image

```
long int strtol (s, end, base)
```

Converts s to long int, returning the result. base is an integer base number between 2 and 36, inclusive. The integer is interpreted according to the specified base. If base is 0, the integer can be expressed in either base 10, octal (leading 0), or hexadecimal (leading 0x or 0X). If base is 16, the value can optionally be preceded by a leading 0x or 0X.

A pointer to the character that terminated the scan is stored inside the character pointer pointed to by end, provided end is not a null pointer.

```
long double strtold (s, end)
```

Is like strtod, except converts its argument to long double.

Click here to view code image

```
long long int strtoll (s, end, base)
```

Is like strtol, except a long long int is returned.

Click here to view code image

```
unsigned long int strtoul (s, end, base)
```

Converts s to unsigned long int, returning the result. The remaining arguments are interpreted as for strtol.

Click here to view code image

```
unsigned long long int strtoull (s, end, base)
```

Converts s to unsigned long long int, returning the result. The remaining arguments are interpreted as for strtol.

## Dynamic Memory Allocation Functions

The following functions are available for allocating and freeing memory dynamically. For each of these functions, n and size represent integers of type size_t, and pointer represents a void pointer. To use these functions, include the following line in your program:

```
#include <stdlib.h>
```

```
void *calloc (n, size)
```

Allocates contiguous space for n items of data, where each item is size bytes in length. The allocated space is initially set to all zeroes. On success, a pointer to the allocated space is returned; on failure, the null pointer is returned.

```
void free (pointer)
```

Returns a block of memory pointed to by pointer that was previously allocated by a calloc(), malloc(), or realloc() call.

```
void *malloc (size)
```

Allocates contiguous space of size bytes, returning a pointer to the beginning of the allocated block if successful, and the null pointer otherwise.

Click here to view code image

```
void *realloc (pointer, size)
```

Changes the size of a previously allocated block to size bytes, returning a pointer to the new block (which might have moved), or a null pointer if an error occurs.

## Math Functions

The following list identifies the math functions. To use these routines, include the following statement in your program:

```
#include <math.h>
```

The standard header file <tgmath.h> defines type-generic macros that can be used to call a function from the math or complex math libraries without worrying about the argument type. For example, you can use six different square root functions based upon the argument type and return type:

- double sqrt (double x)
- float sqrtf (float x)
- long double sqrtl (long double x)
- double complex csqrt (double complex x)
- float complex csqrtf (float complex f)
- long double complex csqrtl (long double complex)

Instead of having to worry about all six functions, you can include <tgmath.h> instead of <math.h> and <complex.h> and just use the “generic” version of the function under the name sqrt. The corresponding macro defined in <tgmath.h> ensures that the correct function gets called.

Returning to <math.h>, the following macros can be used to test specific properties of floating-point values given as argument(s):

```
int fpclassify (x)
```

Classifies x as NaN (FP_NAN), infinite (FP_INFINITE), normal (FP_NORMAL), subnormal (FP_SUBNORMAL), zero (FP_ZERO), or in some other implementation-defined category; each FP_... value is defined in math.h.

```
int isfinite (x)
```

Does x represent a finite value?

```
int isinf (x)
```

Does x represent an infinite value?

```
int isgreater (x, y)
```

Is x > y?

```
int isgreaterequal (x, y)
```

Is x >= y?

```
int islessequal (x, y)
```

Is x <= y?

```
int islessgreater (x, y)
```

Is x < y or is x > y?

```
int isnan (x)
```

Is x a NaN (that is, not a number)?

```
int isnormal (x)
```

Is x a normal value?

```
int isunordered (x, y)
```

Are x and y unordered (for example, one or both might be NaNs)?

```
int signbit (x)
```

Is the sign of x negative?

In the list of functions that follows, x, y, and z are of type double, r is an angle expressed in radians and is of type double, and n is an int.

For more information about how errors are reported by these functions, consult your documentation.

- The math library contains float, double, and long double versions of the math functions that take and return float, double, and long double values. The double versions are summarized here. The float versions have the same name with an f on the end (e.g. acosf). The long double versions have an l on the end instead (e.g. acosl).

```
double acos (x)
```

Returns the arccosine of x, as an angle expressed in radians in the range [0, π]. x is in the range [-1, 1].

```
double acosh (x)
```

Returns the hyperbolic arccosine of x, x >= 1.

```
double asin (x)
```

Returns the arcsine of x as an angle expressed in radians in the range [-π/2, π/2]. x is in the range [-1, 1].

```
double asinh (x)
```

Returns the hyperbolic arcsine of x.

```
double atan (x)
```

Returns the arctangent of x as an angle expressed in radians in the range [-π/2, π/2].

```
double atanh (x)
```

Returns the hyperbolic arctangent of x, |x| ≤ 1.

```
double atan2 (y, x)
```

Returns the arctangent of y/x as an angle expressed in radians in the range [-π, π].

```
double ceil (x)
```

Returns the smallest integer value greater than or equal to x. Note that the value is returned as a double.

```
double copysign (x, y)
```

Returns a value whose magnitude is that of x and whose sign is that of y.

```
double cos (r)
```

Returns the cosine of r.

```
double cosh (x)
```

Returns the hyperbolic cosine of x.

```
double erf (x)
```

Computes and returns the error function of x.

```
double erfc (x)
```

Computes and returns the complementary error function of x.

```
double exp (x)
```

Returns e^x.

```
double expm1 (x)
```

Returns e^x - 1.

```
double fabs (x)
```

Returns the absolute value of x.

```
double fdim (x, y)
```

Returns x - y if x > y; otherwise, it returns 0.

```
double floor (x)
```

Returns the largest integer value less than or equal to x. Note that the value is returned as a double.

```
double fma (x, y, z)
```

Returns (x * y) + z.

```
double fmax (x, y)
```

Returns the maximum of x and y.

```
double fmin (x, y)
```

Returns the minimum of x and y.

```
double fmod (x, y)
```

Returns the floating-point remainder of dividing x by y. The sign of the result is that of x.

```
double frexp (x, exp)
```

Divides x into a normalized fraction and a power of two. Returns the fraction in the range [1/2, 1] and stores the exponent in the integer pointed to by exp. If x is zero, both the value returned and the exponent stored are zero.

```
double hypot (x, y)
```

Returns the square root of the sum of x² + y².

```
int ilogb (x)
```

Extracts the exponent of x as a signed integer.

```
double ldexp (x, n)
```

Returns x × 2ⁿ.

```
double lgamma (x)
```

Returns the natural logarithm of the absolute value of the gamma of x.

```
double log (x)
```

Returns the natural logarithm of x, x ≥ 0.

```
double logb (x)
