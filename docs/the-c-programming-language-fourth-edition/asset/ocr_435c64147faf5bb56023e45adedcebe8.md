```
constexpr Point p1 {10,20,30};
// the default constructor is constexpr
constexpr p2 {p1.up(20)};
// Point::up() is constexpr
constexpr int dist = radial_distance(p2);
```

I used int rather than double just because I didn't have a constexpr floating-point square root function handy.

For a member function constexpr implies const, so I did not have to write: constexpr Point move(int dx, int dy) const { return {x+dx,y+dy}; }

# 10.4.4 Reference Arguments

When working with constexpr, the key thing to remember is that constexpr is all about values.

There are no objects that can change values or side effects here: constexpr provides a miniature compile-time functional programming language. That said, you might guess that constexpr cannot deal with references, but that's only partially true because const references refer to values and can therefore be used. Consider the specialization of the general complex<T> to a complex<double> from the standard library:

```
template<> class complex<double> {

public:

constexpr complex(double re = 0.0, double im = 0.0);

constexpr complex(const complex<float>&);

explicit constexpr complex(const complex<long double>&);

constexpr double real();
```