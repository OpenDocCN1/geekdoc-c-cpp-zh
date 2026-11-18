True if the type is modulo.219 A type is modulo if, for any operation involving +, -, or * on values of that type whose result would fall outside the range [min(), max()], the value returned differs from the true value by an integer multiple of max() - min() + 1.

On most machines, this is false for floating types, true for unsigned integers, and true for signed integers.

Meaningful for all specializations.

```
static constexpr bool traps;
```

true if, at program startup, there exists a value of the type that would cause an arithmetic operation using that value to trap.220

Meaningful for all specializations.

```
static constexpr bool tinyness_before;
```

true if tinyness is detected before rounding.221

Meaningful for all floating point types.

```
static constexpr float_round_style round_style;
```

The rounding style for the type.222

Meaningful for all floating point types. Specializations for integer types shall return round_toward_zero.

# 18.3.2.5 Type float_round_style [round.style]

```
namespace std {
enum class float_round_style {
  round_indeterminate = -1,
  round_toward_zero = 0,
  round_to_nearest = 1,
  round_toward_infinity = 2,
  round_toward_neg_infinity = 3
};
};
```

1 The rounding mode for floating point arithmetic is characterized by the values:

+   — round_indeterminate if the rounding style is indeterminable

+   — round_toward_zero if the rounding style is toward zero

+   — round_to_nearest if the rounding style is to the nearest representable value

+   — round_toward_infinity if the rounding style is toward infinity

+   — round_toward_neg_infinity if the rounding style is toward negative infinity

219) Required by LIA-1.
220) Required by LIA-1.
221) Refer to IEC 559. Required by LIA-1.
222) Equivalent to FLT_ROUNDS. Required by LIA-1.