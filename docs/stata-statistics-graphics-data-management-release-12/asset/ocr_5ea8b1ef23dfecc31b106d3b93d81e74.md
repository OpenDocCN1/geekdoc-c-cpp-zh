# [M-5] strofeal() — Convert real to string

# Syntax

```
string matrix  strofeal(real matrix R)
string matrix  strofeal(real matrix R, string matrix format)
```

# Description

strofeal(R) returns R as a string using Stata's %9.0g format. strofeal(R) is equivalent to strofeal(R, "%9.0g").

strofeal(R, format) returns R as a string formatted using format.

Leading blanks are trimmed from the result.

When arguments are not scalar, strofeal() returns element-by-element results.

# Conformability

+   strofeal(R, format):
+   R: r1 × c1
+   format: r2 × c2, R and format r-conformable (optional)
+   result: max(r1,r2) × max(c1,c2)

# Diagnostics

strofeal(R, format) returns "." if format is invalid.

# Also see

+   [M-5] strtoreal() — Convert string to real
+   [M-4] string — String manipulation functions