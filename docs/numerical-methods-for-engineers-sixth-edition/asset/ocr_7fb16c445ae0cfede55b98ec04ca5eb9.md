# 6.4 BRENT'S METHOD

```
Function fzerosimp(x1, xu)
eps = 2.220446049250313e-16
tol = 0.00001
a = x1; b = xu; fa = f(a); fb = f(b)
c = a; fc = fa; d = b - c; e = d
DD
IF fb = 0 EXIT
IF fa > fb THEN (If necessary, rearrange points)
    a = b; b = c; c = b; e = d
ENDIF
IF |f[c]| < |fb| THEN
    c = b; b = a; a = c
    fc = fb; fb = fa; fa = fc
ENDIF
m = 0.5 * (a - b) (Termination test and possible exit)
tol = 2 * eps * max(|b|, 1)
IF |m| <= tol Or fb = 0, THEN
    EXIT
ENDIF
(Choose open methods or bisection)
IF |e| >= tol And |fc| > |fb| THEN
    s = fb / fc (Secant method)
    IF a = c THEN
        p = 2 * m * s
        q = 1 - s
    ELSE
        q = fc / fa; r = fb / fa (Inverse quadratic interpolation)
        p = s * (2 * m * q * (q - r) - (b - c) * (r - 1))
        q = (q - 1) * (r - 1) * (s - 1)
    ENDIF
    IF p > 0 THEN q = -q ELSE p = -p
    IF 2 * p < 3 * m * q - abs(tol * q) AND p < |0.5 * e * q| THEN
        e = d; d = p / q
    ELSE
        d = m; e = m
    ENDIF
ELSE (Bisection)
    d = m; e = m
ENDIF
c = b; fc = fb
IF |d| > tol THEN b = b + d Else b = b - Sgn(b - a) * tol
fb = f(b)
ENDDO
fzerosimp = b
End fzerosimp
```

FIGURE 6.12
Pseudocode for Brent's root finding algorithm based on a MATLAB mfile developed by Cleve Moler (2005).