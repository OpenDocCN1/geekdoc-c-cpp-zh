# [M-5] floorround() — Round to float precision

# Syntax

```
real matrix floorround(real matrix x)
```

# Description

floorround(x) returns x rounded to IEEE 4-byte real (float) precision. floorround() is the element-by-element equivalent of Stata's float() function. The Mata function could not be named float() because the word float is reserved in Mata.

# Remarks

```
: printf("% 21x\n", .1)
+1.999999999999aX-004
: printf("% 21x\n", floorround(.1))
+1.9999a00000000X-004
```

# Conformability

floorround(x):
x:  r x c
result:  r x c

# Diagnostics

floorround(x) returns missing (.) if x < -1.fffeX+7e (approximately -1.70141173319e+38) or x > 1.fffeX+7e (approximately 1.70141173319e+38).

In contrast with most functions, floorround() returns the same kind of missing value as x if x contains missing: . if x == ., a if x == .a, b if x == .b, ..., and z if x == .z.

# Also see

[M-4] utility — Matrix utility functions