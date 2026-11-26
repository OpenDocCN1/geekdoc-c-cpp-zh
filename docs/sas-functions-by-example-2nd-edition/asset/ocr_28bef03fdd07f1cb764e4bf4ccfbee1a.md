# Explanation

For each of the values between 0 and 1, this program computes the angle in radians and degrees, corresponding to the arccosine and arcsine values. Here is the listing:

```
Listing of data set ARC_D_TRIUMPH

Value       Cos_radian   Cos_angle   Sin_radian   Sin_angle
0.0         1.57080      90.0000     0.00000      0.0000
0.1         1.47063      84.2608     0.10017      5.7392
0.2         1.36944      78.4630     0.20136      11.5370
0.3         1.26610      72.5424     0.30469      17.4576
0.4         1.15928      66.4218     0.41152      23.5782
0.5         1.04720      60.0000     0.52360      30.0000
0.6         0.92730      53.1301     0.64350      36.8699
0.7         0.79540      45.5730     0.77540      44.4270
0.8         0.64350      36.8699     0.92730      53.1301
0.9         0.45103      25.8419     1.11977      64.1581
1.0         0.00000      0.0000      1.57080      90.0000
```

# Function: ATAN

Purpose: To compute the inverse tangent or arctangent. The resulting angle is in radians. To convert from radians to degrees, multiply by the fraction (180/π). For example, the arctangent of .5 is .4646.

Syntax: ATAN (value)
value is a numeric value.

# Examples

| Function | Returns |
|---|---|
| ATAN(99999) | 1.5708 (89.9999 degrees) |
| ATAN(1) | .7854 (45 degrees) |
| ATAN(10) | 1.47113 (84.2842 degrees) |