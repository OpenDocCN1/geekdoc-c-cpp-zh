```
template <class R1, class R2> struct ratio_less_equal;
template <class R1, class R2> struct ratio_greater;
template <class R1, class R2> struct ratio_greater_equal;

// 20.10.6, convenience SI typedefs
typedef ratio<1, 1000000000000000000000000000000000000000> yocto; // see below
typedef ratio<1, 100000000000000000000000000000000000000> zepto; // see below
typedef ratio<1, 1000000000000000000000000000000> atto; // see below
typedef ratio<1, 1000000000000000000000000000> femto;
typedef ratio<1, 1000000000000000000000000000> pico;
typedef ratio<1, 1000000000000000000000000> nano;
typedef ratio<1, 1000000000000000000000> micro;
typedef ratio<1, 1000000000000000000> milli;
typedef ratio<1, 1000000000000000> centi;
typedef ratio<1, 1000000000000> deci;
typedef ratio<10, 1> deca;
typedef ratio<100, 1> hecto;
typedef ratio<1000, 1> kilo;
typedef ratio<1000000, 1> mega;
typedef ratio<1000000000, 1> giga;
typedef ratio<1000000000000, 1> tera;
typedef ratio<1000000000000000, 1> peta;
typedef ratio<1000000000000000000, 1> exa;
typedef ratio<1000000000000000000000, 1> zetta; // see below
typedef ratio<10000000000000000000000000000000000000, 1> yotta; // see below
}
```

# 20.10.3 Class template ratio

```
namespace std {
template <intmax_t N, intmax_t D = 1>
class ratio {
public:
typedef ratio<num, den> type;
static constexpr intmax_t num;
static constexpr intmax_t den;
};
};
```

1 If the template argument D is zero or the absolute values of either of the template arguments N and D is not representable by type intmax_t, the program is ill-formed. [Note: These rules ensure that infinite ratios are avoided and that for any negative input, there exists a representative value of its absolute value which is positive. In a two's complement representation, this excludes the most negative value. —end note]

2 The static data members num and den shall have the following values, where gcd represents the greatest common divisor of the absolute values of N and B: — num shall have the value sign(N) * sign(D) * abs(N) / gcd. — den shall have the value abs(D) / gcd.

# 20.10.4 Arithmetic on ratios

1 Each of the alias templates ratio_add, ratio_subtract, ratio_multiply, and ratio_divide denotes the result of an arithmetic computation on two ratios R1 and R2. With X and Y computed (in the absence of § 20.10.4