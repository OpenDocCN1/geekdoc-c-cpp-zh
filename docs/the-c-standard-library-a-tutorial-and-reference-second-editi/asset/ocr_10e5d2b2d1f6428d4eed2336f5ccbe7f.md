```
complex binary-op (const complex& cmplx1, const complex& cmplx2)
complex binary-op (const complex& cmplx, const T& value)
complex binary-op (const T& value, const complex& cmplx)
```

All forms return a complex number with the result of **binary-op**.

+   • **binary-op** may be any of the following:
+     • operator +
+     • operator -
+     • operator *
+     • operator /

If a scalar value of the element type is passed, it is interpreted as the real part, with the imaginary part having the default value of its type, which is 0 for fundamental types.

```
bool comparison (const complex& cmplx1, const complex& cmplx2)
bool comparison (const complex& cmplx, const T& value)
bool comparison (const T& value, const complex& cmplx)
```

Returns the result of the comparison of two complex numbers or the result of the comparison of a complex number with a scalar value.

+   • **comparison** may be any of the following:
+     • operator ==
+     • operator !=

If a scalar value of the element type is passed, it is interpreted as the real part, with the imaginary part having the default value of its type, which is 0 for fundamental types.

Note that no operators <, <=, >, and >= are provided.

# Transcendental Functions

```
complex pow (const complex& base, const T& exp)
complex pow (const complex& base, const complex& exp)
complex pow (const T& base, const complex& exp)
```

All forms return the complex power of base raised to the expth power, defined as: exp(exp*log(base))

+   • The branch cuts are along the negative real axis.
+   • The value returned for pow(0, 0) is implementation defined.

```
complex exp (const complex& cmplx)
```

+   • Returns the complex base e exponential of cmplx.

```
complex sqrt (const complex& cmplx)
```

+   • Returns the complex square root of cmplx in the range of the right-half plane.
+   • If the argument is a negative real number, the value returned lies on the positive imaginary axis.
+   • The branch cuts are along the negative real axis.