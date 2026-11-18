

```
template<class T, class charT, class traits>
basic_ostream<charT, traits>&
operator<<(basic_ostream<charT, traits>& o, const complex<T>& x);
```

Effects: inserts the complex number x onto the stream o as if it were implemented as follows:

```
template<class T, class charT, class traits>
basic_ostream<charT, traits>&
operator<<(basic_ostream<charT, traits>& o, const complex<T>& x) {
	basic_ostringstream<charT, traits> s;
	s.flags(o.flags());
	s.imbue(o.getloc());
	s.precision(o.precision());
	s << '(' << x.real() << ',' << x.imag() << ')'; 
	return o << s.str();
	}
```

Note: In a locale in which comma is used as a decimal point character, the use of comma as a field separator can be ambiguous. Inserting std::showpoint into the output stream forces all outputs to show an explicit decimal point character; as a result, all inserted sequences of complex numbers can be extracted unambiguously.

## 26.4.7 complex value operations [complex.value.ops]

- 1. `template<class T> T real(const complex<T>& x);`
  Returns: x.real().
- 2. `template<class T> T imag(const complex<T>& x);`
  Returns: x.imag().
- 3. `template<class T> T abs(const complex<T>& x);`
  Returns: The magnitude of x.
- 4. `template<class T> T arg(const complex<T>& x);`
  Returns: The phase angle of x, or atan2(imag(x), real(x)).
- 5. `template<class T> T norm(const complex<T>& x);`
  Returns: The squared magnitude of x.
- 6. `template<class T> complex<T> conj(const complex<T>& x);`
  Returns: The complex conjugate of x.
- 7. `template<class T> complex<T> proj(const complex<T>& x);`
  Returns: The projection of x onto the Riemann sphere.
- 8. Remarks: Behaves the same as the C function cproj, defined in 7.3.9.4.
- 9. `template<class T> complex<T> polar(const T& rho, const T& theta = 0);`
  Returns: The complex value corresponding to a complex number whose magnitude is rho and whose phase angle is theta.

## 26.4.8 complex transcendentals [complex.transcendentals]

`template<class T> complex<T> acos(const complex<T>& x);`
- 1 Returns: The complex arc cosine of x.
- 2 Remarks: Behaves the same as C function cacos, defined in 7.3.5.1.

`template<class T> complex<T> asin(const complex<T>& x);`
- 3 Returns: The complex arc sine of x.
- 4 Remarks: Behaves the same as C function casin, defined in 7.3.5.2.

`template<class T> complex<T> atan(const complex<T>& x);`
- 5 Returns: The complex arc tangent of x.
- 6 Remarks: Behaves the same as C function catan, defined in 7.3.5.3.

`template<class T> complex<T> acosh(const complex<T>& x);`
- 7 Returns: The complex arc hyperbolic cosine of x.
- 8 Remarks: Behaves the same as C function cacosh, defined in 7.3.6.1.

`template<class T> complex<T> asinh(const complex<T>& x);`
- 9 Returns: The complex arc hyperbolic sine of x.
- 10 Remarks: Behaves the same as C function casinh, defined in 7.3.6.2.

`template<class T> complex<T> atanh(const complex<T>& x);`
- 11 Returns: The complex arc hyperbolic tangent of x.
- 12 Remarks: Behaves the same as C function catanh, defined in 7.3.6.3.

`template<class T> complex<T> cos(const complex<T>& x);`
- 13 Returns: The complex cosine of x.

`template<class T> complex<T> cosh(const complex<T>& x);`
- 14 Returns: The complex hyperbolic cosine of x.

`template<class T> complex<T> exp(const complex<T>& x);`
- 15 Returns: The complex base e exponential of x.

`template<class T> complex<T> log(const complex<T>& x);`
- 16 Remarks: the branch cuts are along the negative real axis.
- 17 Returns: The complex natural (base e) logarithm of x, in the range of a strip mathematically unbounded along the real axis and in the interval [-i times pi, i times pi] along the imaginary axis. When x is a negative real number, imag(log(x)) is pi.

`template<class T> complex<T> log10(const complex<T>& x);`
- 18 Remarks: the branch cuts are along the negative real axis.
- 19 Returns: The complex common (base 10) logarithm of x, defined as log(x)/log(10).

```
template<class T>
complex<T> pow(const complex<T>& x, const complex<T>& y);
template<class T> complex<T> pow (const complex<T>& x, const T& y);
template<class T> complex<T> pow (const T& x, const complex<T>& y);
```

- 20 Remarks: The branch cuts are along the negative real axis.
- 21 Returns: The complex power of base x raised to the y-th power, defined as exp(y*log(x)). The value returned for pow(0,0) is implementation-defined.
- `template<class T> complex<T> sin (const complex<T>& x);`
- 22 Returns: The complex sine of x.

- `template<class T> complex<T> sinh (const complex<T>& x);`
- 23 Returns: The complex hyperbolic sine of x.

- `template<class T> complex<T> sqrt (const complex<T>& x);`
- 24 Remarks: the branch cuts are along the negative real axis.
- 25 Returns: The complex square root of x, in the range of the right half-plane. If the argument is a negative real number, the value returned lies on the positive imaginary axis.

- `template<class T> complex<T> tan (const complex<T>& x);`
- 26 Returns: The complex tangent of x.

- `template<class T> complex<T> tanh (const complex<T>& x);`
- 27 Returns: The complex hyperbolic tangent of x.

## 26.4.9 Additional overloads [cmplx.over]

1 The following function templates shall have additional overloads:

- arg conj imag norm proj real

2 The additional overloads shall be sufficient to ensure:

- 1. If the argument has type `long double`, then it is effectively cast to `complex<long double>`.
- 2. Otherwise, if the argument has type `double` or an integer type, then it is effectively cast to `complex<double>`.
- 3. Otherwise, if the argument has type `float`, then it is effectively cast to `complex<float>`.

3 Function template pow shall have additional overloads sufficient to ensure, for a call with at least one argument of type complex<T>:

- 1. If either argument has type `complex<long double>` or type `long double`, then both arguments are effectively cast to `complex<long double>`.
- 2. Otherwise, if either argument has type `complex<double>`, `double`, or an integer type, then both arguments are effectively cast to `complex<double>`.
- 3. Otherwise, if either argument has type `complex<float>` or float, then both arguments are effectively cast to `complex<float>`.

## 26.4.10 Header <ccomplex>

The header behaves as if it simply includes the header <complex>.

## 26.5 Random number generation

This subclause defines a facility for generating (pseudo)-random numbers.

In addition to a few utilities, four categories of entities are described: uniform random number generators, random number engines, random number engine adaptors, and random number distributions. These categorizations are applicable to types that satisfy the corresponding requirements, to objects instantiated from such types, and to templates producing such types when instantiated. [Note: These entities are specified in such a way as to permit the binding of any uniform random number generator object e as the argument to any random number distribution object d, thus producing a zero-argument function object such as given by bind(d,e). — end note]

Each of the entities specified via this subclause has an associated arithmetic type (3.9.1) identified as result_type. With T as the result_type thus associated with such an entity, that entity is characterized:

- a) as boolean or equivalently as boolean-valued, if T is bool;
- b) otherwise as integral or equivalently as integer-valued, if numeric_limits<T>::is_integer is true;
- c) otherwise as floating or equivalently as real-valued.

If integer-valued, an entity may optionally be further characterized as signed or unsigned, according to numeric_limits<T>::is_signed.

Unless otherwise specified, all descriptions of calculations in this subclause use mathematical real numbers.

Throughout this subclause, the operators bitand, bitor, and xor denote the respective conventional bitwise operations. Further:

- a) the operator rshift denotes a bitwise right shift with zero-valued bits appearing in the high bits of the result, and
- b) the operator lshift denotes a bitwise left shift with zero-valued bits appearing in the low bits of the result, and whose result is always taken modulo 2^n.

### 26.5.1 Requirements

### 26.5.1.1 General requirements

Throughout this subclause 26.5, the effect of instantiating a template:

- a) that has a template type parameter named Sseq is undefined unless the corresponding template argument is cv-unqualified and satisfies the requirements of seed sequence (26.5.1.2).
- b) that has a template type parameter named URNG is undefined unless the corresponding template argument is cv-unqualified and satisfies the requirements of uniform random number generator (26.5.1.3).
- c) that has a template type parameter named Engine is undefined unless the corresponding template argument is cv-unqualified and satisfies the requirements of random number engine (26.5.1.4).
- d) that has a template type parameter named RealType is undefined unless the corresponding template argument is cv-unqualified and is one of float, double, or long double.

