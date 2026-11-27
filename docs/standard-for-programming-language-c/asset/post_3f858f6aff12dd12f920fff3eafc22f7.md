
## 26.9.5.12 Incomplete elliptic integral of the second kind

```
double ellint_2(double k, double phi);
float ellint_2f(float k, float phi);
long double ellint_2l(long double k, long double phi);
```

Effects: These functions compute the incomplete elliptic integral of the second kind of their respective arguments k and phi (phi measured in radians).

Returns:

```
E(k, \phi) = \int_0^\phi \sqrt{1 - k^2 \sin^2 \theta} d\theta, \text{ for } |k| \le 1
```

where k is k and phi is phi.

## 26.9.5.13 Incomplete elliptic integral of the third kind

```
double ellint_3(double k, double nu, double phi);
float ellint_3f(float k, float nu, float phi);
long double ellint_3l(long double k, long double nu, long double phi);
```

Effects: These functions compute the incomplete elliptic integral of the third kind of their respective arguments k, nu, and phi (phi measured in radians).

Returns:

```
\Pi(\nu, k, \phi) = \int_0^\phi \frac{d\theta}{(1 - \nu \sin^2 \theta) \sqrt{1 - k^2 \sin^2 \theta}}, \text{ for } |k| \le 1
```

where nu is nu, k is k, and phi is phi.

## 26.9.5.14 Exponential integral

```
double expint(double x);
float expintf(float x);
long double expintl(long double x);
```

Effects: These functions compute the exponential integral of their respective arguments x.

Returns:

```
Ei(x) = - \int_{-x}^\infty \frac{e^{-t}}{t} dt
```

where x is x.

## 26.9.5.15 Hermite polynomials

```
double hermite(unsigned n, double x);
float hermitef(unsigned n, float x);
long double hermitel(unsigned n, long double x);
```

Effects: These functions compute the Hermite polynomials of their respective arguments n and x.

Returns:

```
H_n(x) = (-1)^n e^{x^2} \frac{d^n}{dx^n} e^{-x^2}
```

where n is n and x is x.

Remarks: The effect of calling each of these functions is implementation-defined if n >= 128.

## 26.9.5.16 Laguerre polynomials

```
double   laguerre(unsigned n, double x);
float    laguerref(unsigned n, float x);
long double laguerrel(unsigned n, long double x);
```

1 Effects: These functions compute the Laguerre polynomials of their respective arguments n and x.

2 Returns:

$L_n(x) = \frac{e^x x^{-n}}{n!} \frac{d^n}{dx^n} (x^n e^{-x}), \quad \text{for } x \ge 0$

where n is n and x is x.

3 Remarks: The effect of calling each of these functions is implementation-defined if n >= 128.

## 26.9.5.17 Legendre polynomials

```
double   legendre(unsigned l, double x);
float    legendref(unsigned l, float x);
long double legendrel(unsigned l, long double x);
```

1 Effects: These functions compute the Legendre polynomials of their respective arguments l and x.

2 Returns:

$P_l(x) = \frac{1}{2^l l!} \frac{d^l}{dx^l} (x^2 - 1)^l, \quad \text{for } |x| \le 1$

where l is l and x is x.

3 Remarks: The effect of calling each of these functions is implementation-defined if l >= 128.

## 26.9.5.18 Riemann zeta function

```
double   riemann_zeta(double x);
float    riemann_zetaf(float x);
long double riemann_zetal(long double x);
```

1 Effects: These functions compute the Riemann zeta function of their respective arguments x.

2 Returns:

$\zeta(x) = \begin{cases} \sum_{k=1}^{\infty} k^{-x}, & \text{for } x > 1 \\ \frac{1}{1-2^{1-x}} \sum_{k=1}^{\infty} (-1)^{k-1} k^{-x}, & \text{for } 0 \le x \le 1 \\ 2^r \pi^{r-1} \sin(\frac{\pi x}{2}) \Gamma(1-x) \zeta(1-x), & \text{for } x < 0 \end{cases}$

where x is x.

## 26.9.5.19 Spherical Bessel functions of the first kind

```
double   sph_bessel(unsigned n, double x);
float    sph_besself(unsigned n, float x);
long double sph_bessell(unsigned n, long double x);
```

1 Effects: These functions compute the spherical Bessel functions of the first kind of their respective arguments n and x.

2 Returns:

$j_n(x) = (\pi/2x)^{1/2} J_{n+1/2}(x), \quad \text{for } x \ge 0$

where n is n and x is x.

Remarks: The effect of calling each of these functions is implementation-defined if n >= 128.

See also 26.9.5.8.

## 26.9.5.20 Spherical associated Legendre functions

```
double sph_legendre(unsigned l, unsigned m, double theta);
float sph_legendref(unsigned l, unsigned m, float theta);
long double sph_legendrel(unsigned l, unsigned m, long double theta);
```

Effects: These functions compute the spherical associated Legendre functions of their respective arguments l, m, and theta (theta measured in radians).

Returns:
Y_l^m(theta, 0)

where
Y_l^m(theta, phi) = (-1)^m [ (2l+1)/(4pi) * ((l-m)! / (l+m)!) ]^(1/2) P_l^m(cos theta) e^(im phi), for |m| <= l

and l is l, m is m, and theta is theta.

Remarks: The effect of calling each of these functions is implementation-defined if l >= 128.

See also 26.9.5.2.

## 26.9.5.21 Spherical Neumann functions

```
double sph_neumann(unsigned n, double x);
float sph_neumannf(unsigned n, float x);
long double sph_neumannl(unsigned n, long double x);
```

Effects: These functions compute the spherical Neumann functions, also known as the spherical Bessel functions of the second kind, of their respective arguments n and x.

Returns:
n_n(x) = (pi/2x)^(1/2) N_{n+1/2}(x), for x >= 0

where n is n and x is x.

Remarks: The effect of calling each of these functions is implementation-defined if n >= 128.

See also 26.9.5.10.

## 26.9.6 Header <ctgmath> synopsis

```
#include <complex>
#include <cmath>
```

The header <ctgmath> simply includes the headers <complex> and <cmath>.

[Note: The overloads provided in C by type-generic macros are already provided in <complex> and <cmath> by "sufficient" additional overloads. -- end note]

## 27 Input/output library [input.output]

### 27.1 General [input.output.general]

1 This Clause describes components that C++ programs may use to perform input/output operations.

2 The following subclauses describe requirements for stream parameters, and components for forward declarations of iostreams, predefined iostreams objects, base iostreams classes, stream buffering, stream formatting and manipulators, string streams, and file streams, as summarized in Table 106.

Table 106 — Input/output library summary

| Subclause | Header(s) |
|---|---|
| 27.2 Requirements | |
| 27.3 Forward declarations | `<iosfwd>` |
| 27.4 Standard iostream objects | `<iostream>` |
| 27.5 Iostreams base classes | `<ios>` |
| 27.6 Stream buffers | `<streambuf>` |
| 27.7 Formatting and manipulators | `<istream>`<br>`<ostream>`<br>`<iomanip>` |
| 27.8 String streams | `<sstream>` |
| 27.9 File streams | `<fstream>` |
| 27.10 File systems | `<filesystem>` |
| 27.11 C library files | `<cstdio>`<br>`<cinttypes>` |

3 Figure 7 illustrates relationships among various types described in this clause. A line from **A** to **B** indicates that **A** is an alias (e.g. a typedef) for **B** or that **A** is defined in terms of **B**.

![](img/522edbc4a3e0e1dac4095c36c8743371_1155_0.png)

Figure 7 — Stream position, offset, and size types [non-normative]

## 27.2 Iostreams requirements [iostreams.requirements]

### 27.2.1 Imbue limitations [iostreams.limits.imbue]

1 No function described in Clause 27 except for ios_base::imbue and basic_filebuf::pubimbue causes any instance of basic_ios::imbue or basic_streambuf::imbue to be called. If any user function called from a function declared in Clause 27 or as an overriding virtual function of any class declared in Clause 27 calls imbue, the behavior is undefined.

### 27.2.2 Positioning type limitations [iostreams.limits.pos]

1 The classes of Clause 27 with template arguments charT and traits behave as described if traits::pos_type and traits::off_type are streampos and streamoff respectively. Except as noted explicitly below, their behavior when traits::pos_type and traits::off_type are other types is implementation-defined.

2 In the classes of Clause 27, a template parameter with name charT represents a member of the set of types containing char, wchar_t, and any other implementation-defined character types that satisfy the requirements for a character on which any of the iostream components can be instantiated.

### 27.2.3 Thread safety [iostreams.threadsafety]

1 Concurrent access to a stream object (27.8, 27.9), stream buffer object (27.6), or C Library stream (27.11) by multiple threads may result in a data race (1.10) unless otherwise specified (27.4). [Note: Data races result in undefined behavior (1.10). — end note]

2 If one thread makes a library call a that writes a value to a stream and, as a result, another thread reads this value from the stream through a library call b such that this does not result in a data race, then a’s write synchronizes with b’s read.

### 27.3 Forward declarations [iostream.forward]

### 27.3.1 Header <iosfwd> synopsis [iosfwd.syn]

```
namespace std {
template<class charT> class char_traits;
template<> class char_traits<char>;
template<> class char_traits<char16_t>;
template<> class char_traits<char32_t>;
template<> class char_traits<wchar_t>;

template<class T> class allocator;

template <class charT, class traits = char_traits<charT>>
class basic_ios;
template <class charT, class traits = char_traits<charT>>
class basic_streambuf;
template <class charT, class traits = char_traits<charT>>
class basic_istream;
template <class charT, class traits = char_traits<charT>>
class basic_ostream;
template <class charT, class traits = char_traits<charT>>
class basic_iostream;

template <class charT, class traits = char_traits<charT>,
class Allocator = allocator<charT>>
class basic_stringbuf;
template <class charT, class traits = char_traits<charT>,
class Allocator = allocator<charT>>
class basic_istringstream;
}
```
