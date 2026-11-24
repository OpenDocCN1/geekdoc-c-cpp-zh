```
static float min() { return 1.17549435E-38F; } // example value
static float max() { return 3.40282347E+38F; } // example value
```

```
static float epsilon() { return 1.19209290E-07F; } // example value
static float round_error() { return 0.5F; } // example value
```

```
static float infinity() { return /* some value */; }
static float quiet_NaN() { return /* some value */; }
static float signaling_NaN() { return /* some value */; }
static float denorm_min() { return min(); }
```

```
static const int min_exponent = -125; // example value
static const int min_exponent10 = -37; // example value
static const int max_exponent = +128; // example value
static const int max_exponent10 = +38; // example value
```

```
static const bool has_infinity = true;
static const bool has_quiet_NaN = true;
static const bool has_signaling_NaN = true;
static const float_denorm_style has_denorm = denorm_absent;
static const bool has_denorm_loss = false;
```

```
static const bool is_iec559 = true; // conforms to IEC-559
static const bool is_bounded = true;
static const bool is_modulo = false;
static const bool traps = true;
static const bool tinyness_before = true;
```

```
static const float_round_style round_style = round_to_nearest;
};
```

From <limits.h> and <float.h>, we get macros specifying key properties of integers and floating-point numbers, including:

| Limit macros | |
|---|---|
| CHAR_BIT | number of bits in a char (usually 8) |
| CHAR_MIN | minimum char value |
| CHAR_MAX | maximum char value (usually 127 if char is signed and 255 if char is unsigned) |
| INT_MIN | smallest int value |
| INT_MAX | largest int value |