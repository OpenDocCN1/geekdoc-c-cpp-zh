# Title

# [M-5] st_store() — Modify values stored in current Stata dataset

# Syntax

```
void _st_store(real scalar i, real scalar j, real scalar x)
void _st_store(real matrix i, rowvector j, real matrix X) (1,2)
void _st_store(real matrix i, rowvector j, scalar selectvar, real matrix X) (1,2,3)
void _st_store(real scalar i, real scalar j, string scalar s)
void _st_store(real matrix i, rowvector j, string matrix X) (1,2)
void _st_store(real matrix i, rowvector j, scalar selectvar, string matrix X) (1,2,3)
```

where

+   1. i may be specified in the same way as with st_data().
+   2. j may be specified in the same way as with st_data(), except that time-series operators may not be specified.
+   3. selectvar may be specified in the same way as with st_data().
+   See [M-5] st_data().

# Description

These functions mirror _st_data(), st_data(), and st_sdata(). Rather than returning the contents from the Stata dataset, these commands change those contents to be as given by the last argument.

# Remarks

See [M-5] st_data().

# Conformability

```
_st_store(i, j, x), _st_store(i, j, ...):
 i: 1 x 1
 j: 1 x 1
 x: 1 x 1
 result: void

st_store(i, j, X), st_store(i, j, X):
 i: n x 1 or n2 x 2
 j: 1 x k
 X: n x k
 result: void
```