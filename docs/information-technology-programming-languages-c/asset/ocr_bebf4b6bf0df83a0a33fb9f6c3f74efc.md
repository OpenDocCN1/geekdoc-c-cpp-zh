```
template<class T> complex<T> sin(const complex<T>& x);
Returns: The complex sine of x.
template<class T> complex<T> sinh(const complex<T>& x);
Returns: The complex hyperbolic sine of x.
template<class T> complex<T> sqrt(const complex<T>& x);
Returns: The complex square root of x, in the range of the right half-plane. If the argument is a negative real number, the value returned lies on the positive imaginary axis.
Remarks: The branch cuts are along the negative real axis.
template<class T> complex<T> tan(const complex<T>& x);
Returns: The complex tangent of x.
template<class T> complex<T> tanh(const complex<T>& x);
Returns: The complex hyperbolic tangent of x.
```

# 29.5.9 Additional overloads [cplx.over]

+   1 The following function templates shall have additional overloads:
+   arg       norm
+   conj      proj
+   imag      real

+   2 The additional overloads shall be sufficient to ensure:
+   1. If the argument has type long double, then it is effectively cast to complex<long double>.
+   2. Otherwise, if the argument has type double or an integer type, then it is effectively cast to complex<double>.
+   3. Otherwise, if the argument has type float, then it is effectively cast to complex<float>.

+   3 Function template pow shall have additional overloads sufficient to ensure, for a call with at least one argument of type complex<T>:
+   1. If either argument has type complex<long double> or type long double, then both arguments are effectively cast to complex<long double>.
+   2. Otherwise, if either argument has type complex<double>, double, or an integer type, then both arguments are effectively cast to complex<double>.
+   3. Otherwise, if either argument has type complex<float> or float, then both arguments are effectively cast to complex<float>.

# 29.5.10 Suffixes for complex number literals [complex.literals]

1 This section describes literal suffixes for constructing complex number literals. The suffixes i, il, and if create complex numbers of the types complex<double>, complex<long double>, and complex<float> respectively, with their imaginary part denoted by the given literal number and the real part being zero.

```
constexpr complex<long double> operator""i(long double d);
constexpr complex<long double> operator""il(unsigned long long d);
```

+   2 Returns: complex<long double>{0.0L, static_cast<long double>(d)}.
+   constexpr complex<double> operator""i(long double d);
+   constexpr complex<double> operator""i(unsigned long long d);