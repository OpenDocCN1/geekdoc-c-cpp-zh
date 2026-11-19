The parameter for sin, cos, and tan is an angle in radians. The return value for asin, acos, and atan is an angle in radians in the range between —π/2 and π/2. One degree is equal to π/180 in radians, 90 degrees is equal to π/2 in radians, and 30 degrees is equal to π/6 in radians.

Assume PI is a constant with value 3.14159. Here are some examples of using these functions:

```
sin(0) returns 0.0
sin(270 * PI / 180) returns -1.0
sin(PI / 6) returns 0.5
sin(PI / 2) returns 1.0
cos(0) returns 1.0
cos(PI / 6) returns 0.866
cos(PI / 2) returns 0
asin(0.5) returns 0.523599 (same as π/6)
acos(0.5) returns 1.0472 (same as π/3)
atan(1.0) returns 0.785398 (same as π/4)
```

# ## 4.2.2 Exponent Functions

There are five functions related to exponents in the cmath header as shown in Table 4.2.

| Function | Description |
|---|---|
| exp(x) | Returns e raised to power of x (e^x). |
| log(x) | Returns the natural logarithm of x (ln(x) == log_e(x)). |
| log10(x) | Returns the base 10 logarithm of x (log_10(x)). |
| pow(a, b) | Returns a raised to the power of b (a^b). |
| sqrt(x) | Returns the square root of x (√x) for x >= 0. |

Assume E is a constant with value 2.71828. Here are some examples of using these functions:

```
exp(1.0) returns 2.71828
log(E) returns 1.0
log10(10.0) returns 1.0
pow(2.0, 3) returns 8.0
sqrt(4.0) returns 2.0
sqrt(10.5) returns 3.24
```

# ## 4.2.3 Rounding Functions

The cmath header contains the functions for obtaining rounding as shown in Table 4.3.

| Function | Description |
|---|---|
| ceil(x) | x is rounded up to its nearest integer. This integer is returned as a double value. |
| floor(x) | x is rounded down to its nearest integer. This integer is returned as a double value. |