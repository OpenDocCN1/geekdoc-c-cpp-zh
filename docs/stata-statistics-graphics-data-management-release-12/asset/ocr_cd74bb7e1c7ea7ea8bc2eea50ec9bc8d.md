Listing the moduli of the eigenvalues reveals that they are grouped into stable and explosive groups.

```
: abs(w)
          1          2          3          4
1   .4005757984  .4005757984  .4658398402   2.10742167
```

m contains the number of stable solutions

```
: m
  3
```

# Conformability

```
schurd(X, T, Q):
input:
  X:  n x n
output:
  T:  n x n
  Q:  n x n
```

```
_schurd(X, Q):
input:
  X:  n x n
output:
  X:  n x n
  Q:  n x n
```

```
schurdgroupy(X, f, T, Q, w, m):
input:
  X:  n x n
  f:  1 x 1
output:
  T:  n x n
  Q:  n x n
  w:  1 x n
  m:  1 x 1
```

```
_schurdgroupy(X, f, Q, w, m):
input:
  X:  n x n
  f:  1 x 1
output:
  X:  n x n
  Q:  n x n
  w:  1 x n
  m:  1 x 1
```

# Diagnostics

._schurd() and _schurdgroupy() abort with error if X is a view.