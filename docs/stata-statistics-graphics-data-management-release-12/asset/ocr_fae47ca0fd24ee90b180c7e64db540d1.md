# [M-5] editint0() — Edit matrix for roundoff error (integers)

# Syntax

```
numeric matrix  editint0(numeric matrix Z, real scalar amt)
void            _editint0(numeric matrix Z, real scalar amt)

numeric matrix  editint0tol(numeric matrix Z, real scalar tol)
void            _editint0tol(numeric matrix Z, real scalar tol)
```

# Description

These edit functions set elements of matrices to integers that are close to integers.
editint0(Z, amt) and _editint0(Z, amt) set

$Z_{ij} = round(Z_{ij})$ if $|Z_{ij} - round(Z_{ij})| \le |tol|$

for Z real and set

Re(Z_{ij}) = round(Re(Z_{ij})) if |Re(Z_{ij}) - round(Re(Z_{ij}))| \le |tol|
Im(Z_{ij}) = round(Im(Z_{ij})) if |Im(Z_{ij}) - round(Im(Z_{ij}))| \le |tol|

for Z complex, where in both cases

tol = abs(amt)*epsilon(sum(abs(Z))/(rows(Z)*cols(Z)))

editint0() leaves Z unchanged and returns the edited matrix. _editint0() edits Z in place.
editint0tol(Z, tol) and _editint0tol(Z, tol) do the same thing, except that tol is specified directly.

# Remarks

These functions mirror the edittozero() functions documented in [M-5] edittozero(), except that rather than solely resetting to zero values close to zero, they reset to integer values close to integers.

See [M-5] edittozero(). Whereas use of the functions documented there is recommended, use of the functions documented here generally is not. Although zeros commonly arise in real problems so that there is reason to suspect small numbers would be zero but for roundoff error, integers arise more rarely.

If you have reason to believe that integer values are likely, then by all means use these functions.