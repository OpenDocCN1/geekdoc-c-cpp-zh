# [M-5] _fillmissing() — Fill matrix with missing values

# Syntax

```
void _fillmissing(transmorphic matrix A)
```

# Description

_fillmissing(transmorphic matrix A) changes the contents of A to missing values.

# Remarks

The definition of missing depends on the storage type of A:

| Storage type | Contents |
|---|---|
| real | . |
| complex | C(.) |
| string | "" |
| pointer | NULL |

# Conformability

+   _fillmissing(A):
+   input: A: r × c
+   output: A: r × c

# Diagnostics

None.

# Also see

[M-4] manipulation — Matrix manipulation