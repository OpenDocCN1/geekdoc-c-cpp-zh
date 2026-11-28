# Use of the functions

These functions are used mainly for teaching, especially on the sources and avoidance of roundoff error; see Gould (2006).

The functions can have a use in data processing, however, when used with integer arguments. You have a dataset with 10-digit identification numbers. You wish to record the 10-digit number, but more densely. You could convert the number to base 62. The largest 10-digit ID number possible is 9999999999, or 9t8KYOz base 62. You can record the 10 numbers in a six-character string by using inbase(). If you needed the original numbers back, you could use frombase().

In a similar way, Stata internally uses base 36 for naming temporary files and that was important when filenames were limited to eight characters. Base 36 allows Stata to generate up to 2,821,109,907,455 filenames before wrapping of filenames occurs.

# Conformability

```
inbase(base, x, fdigits, err):

input:
    base:    1 × 1
    x:       r × c
    fdigits: 1 × 1   (optional)
output:
    err:     r × c   (optional)
result:
    r × c
```

```
frombase(base, s):
base:    1 × 1
s:       r × c
result:  r × c
```

# Diagnostics

The digits used by inbase()/frombase() to encode/decode results are

| 0 0 | 10 a | 20 k | 30 u | 40 E | 50 O | 60 Y |
| 1 1 | 11 b | 21 l | 31 v | 41 F | 51 P | 61 Z |
| 2 2 | 12 c | 22 m | 32 w | 42 G | 52 Q | |
| 3 3 | 13 d | 23 n | 33 x | 43 H | 53 R | |
| 4 4 | 14 e | 24 o | 34 y | 44 I | 54 S | |
| 5 5 | 15 f | 25 p | 35 z | 45 J | 55 T | |
| 6 6 | 16 g | 26 q | 36 A | 46 K | 56 U | |
| 7 7 | 17 h | 27 r | 37 B | 47 L | 57 V | |
| 8 8 | 18 i | 28 s | 38 C | 48 M | 58 W | |
| 9 9 | 19 j | 29 t | 39 D | 49 N | 59 X | |

When base <= 36, frombase() treats A, B, C, ...., as if they were a, b, c, ....

inbase(base, x, fdigits, err) returns . (missing) if base < 2, base > 62, base is not an integer, or x is missing. If fdigits is less than 1 or fdigits is missing, results are as if fdigits = 8 were specified.

frombase(base, s) returns . (missing) if base < 2, base > 62, base is not an integer, or s is missing; if s is not a valid base number, or if the converted value of s is greater than 8.988e+307 in absolute value.