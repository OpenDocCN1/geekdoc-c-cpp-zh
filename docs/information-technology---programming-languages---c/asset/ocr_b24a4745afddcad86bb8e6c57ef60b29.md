Returns: complex<T>(lhs) += rhs.

```
template<class T>
complex<T> operator-(const complex<T>& lhs);
```

Remarks: unary operator.

Returns: complex<T>(-lhs.real(), -lhs.imag()).

```
template<class T>
complex<T> operator-(const complex<T>& lhs, const complex<T>& rhs);
template<class T> complex<T> operator-(const complex<T>& lhs, const complex<T>& rhs);
template<class T> complex<T> operator-(const T& lhs, const complex<T>& rhs);
template<class T> complex<T> operator-(const complex<T>& lhs, const T& rhs);
```

Returns: complex<T>(lhs) -= rhs.

```
template<class T>
complex<T>& operator-=(const complex<T>& lhs, const complex<T>& rhs);
template<class T> complex<T>& operator-=(const complex<T>& lhs, const complex<T>& rhs);
template<class T> complex<T>& operator-=(const T& lhs, const complex<T>& rhs);
template<class T> complex<T>& operator-=(const complex<T>& lhs, const T& rhs);
```

Returns: complex<T>(lhs) *= rhs.

```
template<class T>
complex<T>& operator*=(const complex<T>& lhs, const complex<T>& rhs);
template<class T> complex<T>& operator*=(const complex<T>& lhs, const complex<T>& rhs);
template<class T> complex<T>& operator*=(const T& lhs, const complex<T>& rhs);
template<class T> complex<T>& operator*=(const complex<T>& lhs, const T& rhs);
```

Returns: complex<T>(lhs) /= rhs.

```
template<class T>
complex<T>& operator/=(const complex<T>& lhs, const complex<T>& rhs);
template<class T> complex<T>& operator/=(const complex<T>& lhs, const complex<T>& rhs);
template<class T> complex<T>& operator/=(const T& lhs, const complex<T>& rhs);
template<class T> complex<T>& operator/=(const complex<T>& lhs, const T& rhs);
```

Returns: lhs.real() == rhs.real() && lhs.imag() == rhs.imag().

Remarks: The imaginary part is assumed to be T(), or 0.0, for the T arguments.

```
template<class T>
bool operator!=(const complex<T>& lhs, const complex<T>& rhs);
template<class T> bool operator!=(const complex<T>& lhs, const complex<T>& rhs);
template<class T> bool operator!=(const T& lhs, const complex<T>& rhs);
template<class T> bool operator!=(const complex<T>& lhs, const T& rhs);
```

Returns: rhs.real() != lhs.real() || rhs.imag() != lhs.imag().

```
template<class T, class charT, class traits>
basic_istream<charT, traits>& operator>>(basic_istream<charT, traits>& is, complex<T>& x);
```

Effects: Extracts a complex number x of the form: u, (u), or (u,v), where u is the real part and v is the imaginary part (27.7.2.2).

Requires: The input values shall be convertible to T.
If bad input is encountered, calls is.setstate(ios_base::failbit) (which may throw ios::failure (27.5.5.4)).

Returns: is.

Remarks: This extraction is performed as a series of simpler extractions. Therefore, the skipping of whitespace is specified to be the same for each of the simpler extractions.

# § 26.4.6