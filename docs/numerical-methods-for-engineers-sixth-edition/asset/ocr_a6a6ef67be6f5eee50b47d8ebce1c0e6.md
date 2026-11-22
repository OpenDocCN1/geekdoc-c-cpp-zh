We can use the heated rod model to demonstrate how derivative boundary condition can be incorporated into the finite-difference approach,

```
0 = \frac{d^2T}{dx^2} + h'(T_\infty - T)
```

However, in contrast to our previous discussions, we will prescribe a derivative boundary condition at one end of the rod,

```
\frac{dT}{dx}(0) = T'_0
```

```
T(L) = T_b
```

Thus, we have a derivative boundary condition at one end of the solution domain and a fixed boundary condition at the other.

As was done in Example 27.3, the rod is divided into a series of nodes and a finite-difference version of the differential equation (Eq. 27.3) is applied to each interior node. However, because its temperature is not specified, the node at the left end must also be included. Writing Eq. (27.3) for this node gives

```
-T_{-1} + (2 + h'\Delta x^2)T_0 - T_1 = h'\Delta x^2T_\infty \quad (27.3a)
```

Notice that an imaginary node (-1) lying to the left of the rod's end is required for this equation. Although this exterior point might seem to represent a difficulty, it actually serves as the vehicle for incorporating the derivative boundary condition into the problem. This is done by representing the first derivative in the x dimension at (0) by the centered difference

```
\frac{dT}{dx} = \frac{T_1 - T_{-1}}{2\Delta x}
```

which can be solved for

```
T_{-1} = T_1 - 2\Delta x \frac{dT}{dx}
```

Now we have a formula for T_{-1} that actually reflects the impact of the derivative. It can be substituted into Eq. (27.3a) to give

```
(2 + h'\Delta x^2)T_0 - 2T_1 = h'\Delta x^2T_\infty - 2\Delta x \frac{dT}{dx} \quad (27.3b)
```

Consequently, we have incorporated the derivative derivative into the balance.

A common example of a derivative boundary condition is the situation where the end of the rod is insulated. In this case, the derivative is set to zero. This conclusion follows directly from Fourier's law, which states that the heat flux is directly proportional to the temperature gradient. Thus, insulating a boundary means that the heat flux (and consequently the gradient) must be zero.

Aside from the shooting and finite-difference methods, there are other techniques available for solving boundary-value problems. Some of these will be described in Part Eight. These include steady-state (Chap. 29) and transient (Chap. 30) solution of two-dimensional