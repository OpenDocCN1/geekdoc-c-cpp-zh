There are versions taking float, double, long double, and complex arguments.
For each function, the return type is the same as the argument type.
If a standard mathematical function cannot produce a mathematically valid
result, it sets the variable errno.

# B.9.3 Complex

The standard library provides complex number types complex<float>, com-
plex<double>, and complex<long double>. A complex<Scaler> where Scaler is
some other type supporting the usual arithmetic operations usually works but is
not guaranteed to be portable.

```
template<class Scalr> class complex {
    // a complex is a pair of scalar values, basically a coordinate pair
    Scalr re, im;
public:
    complex(const Scalr & r, const Scalr & i ) :re(r), im(i) { }
    complex(const Scalr & r ) : re(r),im(Scalr ()Scalr () { }
    complex() :re(Scalr ()), im(Scalr () ) { }
    Scalr real() { return re; } // real part
    Scalr imag() { return im; } // imaginary part
    // operators: == += -= *= /=
};
```

In addition to the members of complex, <complex> offers a host of useful operations:

| Complex operators |
|---|
| z1+z2 | addition |
| z1-z2 | subtraction |
| z1*z2 | multiplication |
| z1/z2 | division |
| z1==z2 | equality |
| z1!=z2 | inequality |
| norm(z) | the square of abs(z) |
| conj(z) | conjugate: if z is (re,im) then conj(z) is (re,-im) |
| polar(x,y) | make a complex given polar coordinates (rho,theta) |
| real(z) | real part |