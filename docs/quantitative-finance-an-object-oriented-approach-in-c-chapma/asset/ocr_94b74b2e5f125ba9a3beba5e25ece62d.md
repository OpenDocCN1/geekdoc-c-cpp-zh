```
void FiniteDifference::rollback(int from,int to)
{
    int i,j;
    for (i=from-1;i>=to;i--) {
        for (j=1;j<2*Nj-1;j++) {
            tmp(j) = pu * gridslice(j+1) + pm * gridslice(j)
                + pd * gridslice(j-1);
            gridslice = tmp;
        }
        // boundary conditions
        boundary_condition(gridslice); }
}
```

Listing 5.4: “Rolling back” through the explicit finite difference grid.

approximates \(rC(t,x(t))\) in (5.3) by \(rC_{i,j}\) instead of \(rC_{i+1,j}\) as in (5.4), i.e.

\(-\frac{C_{i+1,j} - C_{i,j}}{\Delta t} = \frac{1}{2}\sigma^2 \frac{C_{i+1,j+1} - 2C_{i+1,j} + C_{i+1,j-1}}{\Delta x^2} + \nu \frac{C_{i+1,j+1} - C_{i+1,j-1}}{2\Delta x} - rC_{i,j}\) (5.6)

which yields

\(C_{i,j} = \frac{1}{1+r\Delta t}(p_u C_{i+1,j+1} + p_m C_{i+1,j} + p_d C_{i+1,j-1})\) (5.7)

\(p_u = \frac{1}{2}\Delta t \left( \frac{\sigma^2}{\Delta x^2} + \frac{\nu}{\Delta x} \right)\)

\(p_m = 1 - \Delta t \frac{\sigma^2}{\Delta x^2}\)

\(p_d = \frac{1}{2}\Delta t \left( \frac{\sigma^2}{\Delta x^2} - \frac{\nu}{x} \right)\)

The implementation in the class `FiniteDifference`, however, uses the representation (5.5), for which \(p_u\), \(p_m\) and \(p_d\) are initialised in the constructor. Furthermore, the constructor sets up the \((\Delta t, \Delta x)\) grid on which the finite difference scheme operates.

This is where some care must be taken to ensure that the scheme converges. For the purpose of the present argument, set \(C_{i,j}\) to zero for any \(j\) beyond the grid boundary. Then (5.7) can be written in matrix form as

\(C_{i,:} = A C_{i+1,:}.\) (5.8)