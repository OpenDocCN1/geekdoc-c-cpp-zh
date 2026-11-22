```
FUNCTION Fixpt(x0, es, imax, iter, ea)
xr = x0
iter = 0
DO
xrold = xr
xr = g(xrold)
iter = iter + 1
IF xr ~= 0 THEN
ea = | (xr - xrold) / xr | * 100
END IF
IF ea < es OR iter >= imax EXIT
DO 0
Fixpt = xr
END Fixpt
```

FIGURE 6.4
Pseudocode for fixed-point iteration. Note that other open methods can be cast in this general format.

![](bbox=[0.3, 0.45, 0.68, 0.73])

FIGURE 6.5
Graphical depiction of the Newton-Raphson method. A tangent to the function of x [that is, f(x)] is extrapolated down to the x axis to provide an estimate of the root at x(i+1).

# 6.2 THE NEWTON-RAPHSON METHOD

Perhaps the most widely used of all root-locating formulas is the Newton-Raphson equation (Fig. 6.5). If the initial guess at the root is xi, a tangent can be extended from the point [xi, f(xi)]. The point where this tangent crosses the x axis usually represents an improved estimate of the root.