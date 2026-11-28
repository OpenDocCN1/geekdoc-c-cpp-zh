As a matter of fact, the _perhasequilib()* family returns a vector of 1s when equilibration is not performed, so you could code

```
(void) _perhasequirlc(A, r, c)
x = c:*lusolve(A, r:*b)
```

but that would be inefficient.

# rowscalefactors() and colscalefactors()

rowscalefactors(A) and colscalefactors(A) return the scale factors (reciprocals of row and column maximums) to perform row and column equilibration. These functions are used by the other functions above and are provided for those who wish to write their own equilibration routines.

# Conformability

+   _equilrc(A, r, c):
+   input:
+       A: m x n
+   output:
+       r: m x n
+       c: 1 x n

+   _equilr(A, r):
+   input:
+       A: m x n
+   output:
+       A: m x n
+       r: m x 1

+   _equilc(A, c):
+   input:
+       A: m x n
+   output:
+       A: m x n
+       c: 1 x n

+   _perhasequirlc(A, r, c):
+   input:
+       A: m x n
+   output:
+       A: m x n
+       r: m x n (unmodified if result = 0)
+       c: 1 x n
+       result: 1 x 1