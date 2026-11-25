# B.9 Numerics

The C++ standard library provides the most basic building blocks for mathematical (scientific, engineering, etc.) calculations.

# B.9.1 Numerical limits

Each C++ implementation specifies properties of the built-in types, so that programmers can use those properties to check against limits, set sentinels, etc.

From <limits>, we get numeric_limits<T> for each built-in or library type T.

In addition, a programmer can define numeric_limits<X> for a user-defined numeric type X. For example:

```
class numeric_limits<float> {
public:
    static const bool is_specialized = true;

    static constexpr int radix = 2; // base of exponent (in this case, binary)
    static constexpr int digits = 24; // number of radix digits in mantissa
    static constexpr int digits10 = 6; // number of base-10 digits in mantissa

    static constexpr bool is_signed = true;
    static constexpr bool is_integer = false;
    static constexpr bool is_exact = false;

    static constexpr float min() { return 1.17549435E-38F; } // example value
    static constexpr float max() { return 3.40282347E+38F; } // example value
    static constexpr float lowest() { return -3.40282347E+38F; } // example value

    static constexpr float epsilon() { return 1.19209290E-07F; } // example value
    static constexpr float round_error() { return 0.5F; } // example value

    static constexpr float infinity() { return /* some value */; }
    static constexpr float quiet_NaN() { return /* some value */; }
    static constexpr float signaling_NaN() { return /* some value */; }
    static constexpr float denorm_min() { return min(); }

    static constexpr int min_exponent = -125; // example value
    static constexpr int min_exponent10 = -37; // example value
    static constexpr int max_exponent = +128; // example value
    static constexpr int max_exponent10 = +38; // example value
};
```