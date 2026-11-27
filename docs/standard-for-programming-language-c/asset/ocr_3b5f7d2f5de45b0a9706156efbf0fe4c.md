```
constepr T real() const;
void real(T);
constepr T imag() const;
void imag(T);
complex<T>& operator=(const T&);
complex<T>& operator+=(const T&);
complex<T>& operator-=(const T&);
complex<T>& operator*=(const T&);
complex<T>& operator/=(const T&);
complex& operator=(const complex&);
template<class X> complex<T>& operator+=(const complex<X>&);
template<class X> complex<T>& operator-=(const complex<X>&);
template<class X> complex<T>& operator*=(const complex<X>&);
template<class X> complex<T>& operator/=(const complex<X>&);
};
```

1 The class complex describes an object that can store the Cartesian components, real() and imag(), of a complex number.

# 26.5.3 complex specializations [complex.special]

```
namespace std {
template<class complex<float> {
public:
using value_type = float;
constepr complex(float re = 0.0f, float im = 0.0f);
constepr explicit complex(const complex<double>&);
constepr explicit complex(const complex<long double>&);
constepr float real() const;
void real(float);
constepr float imag() const;
void imag(float);
complex<float>& operator= (float);
complex<float>& operator+=(float);
complex<float>& operator-=(float);
complex<float>& operator*=(float);
complex<float>& operator/=(float);
complex<float>& operator=(const complex<float>&);
template<class X> complex<float>& operator+=(const complex<X>&);
template<class X> complex<float>& operator-=(const complex<X>&);
template<class X> complex<float>& operator*=(const complex<X>&);
template<class X> complex<float>& operator/=(const complex<X>&);
};
```

```
template<> class complex<double> {
public:
using value_type = double;
```