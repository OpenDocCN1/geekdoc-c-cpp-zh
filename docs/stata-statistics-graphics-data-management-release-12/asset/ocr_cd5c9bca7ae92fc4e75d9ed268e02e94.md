# Title

# [M-5] solve_tol() — Tolerance used by solvers and inverters

# Syntax

```
real scalar solve_tol(numeric matrix Z, real scalar usertol)
```

# Description

solve_tol(Z, usertol) returns the tolerance used by many Mata solvers to solve AX = B and by many Mata inverters to obtain A<sup>-1</sup>. usertol is the tolerance specified by the user or is missing value if the user did not specify a tolerance.

# Remarks

The tolerance used by many Mata solvers to solve AX = B and by many Mata inverters to obtain A<sup>-1</sup> is

```
eta = s * trace(abs(Z)) / n (1)
```

where s = 1e-13 or a value specified by the user, n is the min(rows(Z), cols(Z)), and Z is a matrix related to A, usually by some form of decomposition, but could be A itself (for instance, if A were triangular). See, for instance, [M-5] solve**lver**() and [M-5] **cholsolve**().

When usertol > 0 and usertol < . is specified, solve_tol() returns eta calculated with s = usertol.

When usertol <= 0 is specified, solve_tol() returns -usertol.

When usertol >= . is specified, solve_tol() returns a default result, calculated as

+   1. If external real scalar solvetolerance does not exist, as is usually the case, the value of eta is returned using s = 1e-13.

+   2. If external real scalar solvetolerance does exist,

+   a. If _solvetolerance > 0, the value of eta is returned using s = solvetolerance.

+   b. If _solvetolerance <= 0, -_solvetolerance is returned.

# Conformability

```
solve_tol(Z, usertol):
    Z:   r × c
usertol: 1 × 1
result:  1 × 1
```