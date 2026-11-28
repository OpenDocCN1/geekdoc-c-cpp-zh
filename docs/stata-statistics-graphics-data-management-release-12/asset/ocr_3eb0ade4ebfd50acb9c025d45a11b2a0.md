# [M-5] blockdiag() — Block-diagonal matrix

# Syntax

numeric matrix blockdiag(numeric matrix Z1, numeric matrix Z2)

# Description

blockdiag(Z1, Z2) returns a block-diagonal matrix with Z1 in the upper-left corner and Z2 in the lower right, that is,

[Z1 0; 0 Z2]

Z1 and Z2 may be either real or complex and need not be of the same type.

# Remarks

To create a block diagonal matrix of Z1, Z2, Z3, code

```
: blockdiag(Z1, blockdiag(Z2,Z3))
```

# Conformability

blockdiag(Z1, Z2):
Z1: r1 x c1
Z2: r2 x c2
result: r1 + r2 x c1 + c2

# Diagnostics

None. Either or both Z1 and Z2 may be void.

# Also see

[M-4] standard — Functions to create standard matrices