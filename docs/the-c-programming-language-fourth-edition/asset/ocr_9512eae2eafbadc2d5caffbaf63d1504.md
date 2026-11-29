These three clocks need not be different; a standard-library clock name may be an alias.

We can determine the basic properties of the clocks like this:

cout << "min " << system_clock::duration::min().count()
<< ", max " << system_clock::duration::max().count()
<< ", " << (treat_as_floating_point<system_clock::duration>::value ? "FP" : "integral") << '\n'; cout << (system_clock::is_steady?"steady\n": "not steady\n"); When I ran it on one of my systems, this produced:

min –9223372036854775808, max 9223372036854775807, integral

not steady

Different systems and different clocks can give different results.

# 35.2.4 Time Traits

Implementations of the chrono facilities depend on a few standard facilities, collectively known as time traits.

The conversion rules for duration and time_point depend on whether their representation is floating-point (so that rounding is acceptable) or integral:

ptg10564057

```
template<typename Rep>
```

```
struct treat_as_floating_point : is_floating<Rep> {}; 
```

A few standard values are provided:

```
duration_values<Rep> (§iso.20.11.4.2)
```

```
r=zero() r=Rep(0); static; constexpr
```