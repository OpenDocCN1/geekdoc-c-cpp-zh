Changes the size of a previously allocated block to size bytes, returning a pointer to the new block (which might have moved), or a null pointer if an error occurs.

# Math Functions

The following list identifies the math functions. To use these routines, include the following statement in your program:

```
#include <math.h>
```

The standard header file <tgmath.h> defines type-generic macros that can be used to call a function from the math or complex math libraries without worrying about the argument type. For example, you can use six different square root functions based upon the argument type and return type:

+   - double sqrt (double x)
+   - float sqrtf (float x)
+   - long double sqrtl (long double x)
+   - double complex csqrt (double complex x)
+   - float complex csqrtf (float complex f)
+   - long double complex csqrtl (long double complex)

Instead of having to worry about all six functions, you can include <tgmath.h> instead of <math.h> and <complex.h> and just use the “generic” version of the function under the name sqrt. The corresponding macro defined in <tgmath.h> ensures that the correct function gets called.

Returning to <math.h>, the following macros can be used to test specific properties of floating-point values given as argument(s):

```
int fpclassify (x)
```

Classifies x as NaN (FP_NAN), infinite (FP_INFINITE), normal (FP_NORMAL), subnormal (FP_SUBNORMAL), zero (FP_ZERO), or in some other implementation-defined category; each FP_... value is defined in math.h.

```
int isfin (x)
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