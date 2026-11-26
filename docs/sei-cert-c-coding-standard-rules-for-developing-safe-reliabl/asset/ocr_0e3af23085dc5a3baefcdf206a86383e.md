# ## 6.2.1 Domain and Pole Checking

The most reliable way to handle domain and pole errors is to prevent them by checking arguments beforehand, as in the following exemplar:

```
```c
double safe_sqrt(double x) {
if (x < 0) {
fprintf(stderr, "sqrt requires a nonnegative argument");
/* Handle domain or pole error */
}
return sqrt(x);
}
```
```

# ## 6.2.2 Range Checking

Programmers usually cannot prevent range errors, so the most reliable way to handle them is to detect when they have occurred and act accordingly.

The exact treatment of error conditions from math functions is tedious. The C Standard, 7.12.1 [ISO/IEC 9899:2011], defines the following behavior for floating-point overflow:

> A floating result overflows if the magnitude of the mathematical result is finite but so large that the mathematical result cannot be represented without extraordinary roundoff error in an object of the specified type. If a floating result overflows and default rounding is in effect, then the function returns the value of the macro `HUGE_VAL`, `HUGE_VALF`, or `HUGE_VALL` according to the return type, with the same sign as the correct value of the function; if the integer expression `math_errhandling & MATH_ERRNO` is nonzero, the integer expression `errno` acquires the value `ERANGE`; if the integer expression `math_errhandling & MATH_ERREXCEPT` is nonzero, the “overflow” floating-point exception is raised.

It is preferable not to check for errors by comparing the returned value against `HUGE_VAL` or 0 for several reasons:

+   - These are, in general, valid (albeit unlikely) data values.
+   - Making such tests requires detailed knowledge of the various error returns for each math function.
+   - Multiple results aside from `HUGE_VAL` and 0 are possible, and programmers must know which is possible in each case.
+   - Different versions of the library have varied in their error-return behavior.

It can be unreliable to check for math errors using `errno` because an implementation might not set `errno`. For real functions, the programmer determines if the implementation sets `errno` by checking whether `math_errhandling & MATH_ERRNO` is nonzero. For complex functions, the