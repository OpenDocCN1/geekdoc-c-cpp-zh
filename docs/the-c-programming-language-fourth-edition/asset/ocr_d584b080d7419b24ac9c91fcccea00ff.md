their durations.

# 35.3 Compile-Time Rational Arithmetic

In <ratio>, we find class ratio, which provides compile-time rational arithmetic. The standard library uses ratio to provide a compile-time representation of time duration and time points (§35.2):
template<intmax_t N, intmax_t D = 1>

```
struct ratio {

static constexpr intmax_t num;

static constexpr intmax_t den;

using type = ratio<num,den>;

};
```

The basic idea is to encode the numerator and denominator of a rational number as (value) template arguments. The denominator must always be nonzero.

# ratio Arithmetic Operations (§iso.20.10.4)

```
z=ratio_add<x,y> z.num=x::num*y::den+y::num*x::den;
z.den=x::den*y::den z=ratio_subtract<x,y> z.num=x::num

ptg10564057

*y::den-y::num*x::den; z.den=x::den*y::den

z=ratio_multiply<x,y> z.num=x::num*y::num; z.den=x::den*y::den
z=ratio_divide<x,y> z.num=x::num*y::den; z.den=x::den*y::num
ratio_equal<x,y>

x::num==y::num && x::den==y::den

ratio_not_equal<x,y> !ratio_equal<x,y>::value
```