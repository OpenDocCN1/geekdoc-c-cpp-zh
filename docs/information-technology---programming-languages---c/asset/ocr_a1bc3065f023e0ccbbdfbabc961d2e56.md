Meaningful for all specializations in which is_bounded != false.

```
static constexpr int digits;
```

Number of radix digits that can be represented without change.
For integer types, the number of non-sign bits in the representation.
For floating point types, the number of radix digits in the mantissa.199

```
static constexpr int digits10;
```

Number of base 10 digits that can be represented without change.200
Meaningful for all specializations in which is_bounded != false.

```
static constexpr int max_digits10;
```

Number of base 10 digits required to ensure that values which differ are always differentiated.
Meaningful for all floating point types.

```
static constexpr bool is_signed;
```

True if the type is signed.
Meaningful for all specializations.

```
static constexpr bool is_integer;
```

True if the type is integer.
Meaningful for all specializations.

```
static constexpr bool is_exact;
```

True if the type uses an exact representation. All integer types are exact, but not all exact types are integer. For example, rational and fixed-exponent representations are exact but not integer.
Meaningful for all specializations.

```
static constexpr int radix;
```

For floating types, specifies the base or radix of the exponent representation (often 2).201
For integer types, specifies the base of the representation.202
Meaningful for all specializations.

```
static constexpr T epsilon() noexcept;
```

Machine epsilon: the difference between 1 and the least value greater than 1 that is representable.203
Meaningful for all floating point types.

```
static constexpr T round_error() noexcept;
```

+   [199] Equivalent to FLT_MANT_DIG, DBL_MANT_DIG, LDBL_MANT_DIG.
+   [200] Equivalent to FLT_DIG, DBL_DIG, LDBL_DIG.
+   [201] Equivalent to FLT_RADIX.
+   [202] Distinguishes types with bases other than 2 (e.g. BCD).
+   [203] Equivalent to FLT_EPSILON, DBL_EPSILON, LDBL_EPSILON.

# § 18.3.2.4