```
template<class T>
complex<T> pow(const complex<T>& x, const complex<T>& y);
template<class T> complex<T> pow (const complex<T>& x, const T& y);
template<class T> complex<T> pow (const T& x, const complex<T>& y);
```

+   20 Remarks: The branch cuts are along the negative real axis.

+   21 Returns: The complex power of base x raised to the y-th power, defined as exp(y*log(x)). The value returned for pow(0,0) is implementation-defined.

+   template<class T> complex<T> sin (const complex<T>& x);
+   22 Returns: The complex sine of x.

+   template<class T> complex<T> sinh (const complex<T>& x);
+   23 Returns: The complex hyperbolic sine of x.

+   template<class T> complex<T> sqrt (const complex<T>& x);
+   24 Remarks: the branch cuts are along the negative real axis.

+   25 Returns: The complex square root of x, in the range of the right half-plane. If the argument is a negative real number, the value returned lies on the positive imaginary axis.

+   template<class T> complex<T> tan (const complex<T>& x);
+   26 Returns: The complex tangent of x.

+   template<class T> complex<T> tanh (const complex<T>& x);
+   27 Returns: The complex hyperbolic tangent of x.

# 26.4.9 Additional overloads [cmplx.over]

1 The following function templates shall have additional overloads:

+   arg conj imag norm proj real

2 The additional overloads shall be sufficient to ensure:

+   1. If the argument has type `long double`, then it is effectively cast to `complex<long double>`.
+   2. Otherwise, if the argument has type `double` or an integer type, then it is effectively cast to `complex<double>`.
+   3. Otherwise, if the argument has type `float`, then it is effectively cast to `complex<float>`.

3 Function template pow shall have additional overloads sufficient to ensure, for a call with at least one argument of type complex<T>:

+   1. If either argument has type `complex<long double>` or type `long double`, then both arguments are effectively cast to `complex<long double>`.
+   2. Otherwise, if either argument has type `complex<double>`, `double`, or an integer type, then both arguments are effectively cast to `complex<double>`.
+   3. Otherwise, if either argument has type `complex<float>` or float, then both arguments are effectively cast to `complex<float>`.

§ 26.4.9