Note that unless the interest rate $r$ is extremely high,

$$rac{\sigma^2}{\Delta x^2} > \frac{\nu}{\Delta x}$$

for any meaningful refinement of the grid, so the first of these two inequalities will hold. For the second inequality, we have

$$\Delta t \sqrt{\left(\frac{\sigma^2}{\Delta x^2}\right)^2 - \frac{\nu^2}{\Delta x^2}} - 2 < \Delta t \frac{\sigma^2}{\Delta x^2} \Leftrightarrow \frac{\sigma^2}{\Delta x^2} \le \frac{1}{\Delta t} \Leftrightarrow \Delta x \ge \sigma \sqrt{\Delta t}$$

Therefore, refining the state space grid by halving $\Delta x$ requires refining the timeline by a factor of four, which increases the computational effort substantially. For this reason, one may prefer unconditionally stable methods such as the implicit finite difference and Crank/Nicolson schemes described below. The constructor of `FiniteDifference` follows Clewlow and Strickland (1998) and sets

$$\Delta x = \sigma \sqrt{3 \Delta t}$$

Consider Listing 5.5. The constructor arguments are, respectively, the underlying `BlackScholesAsset`, the (constant) continuously compounded risk-free rate of interest $r$, the time horizon $T$, the number of time steps $N$ and the number $n$ of $\Delta x$ space steps to either side of the initial price of the underlying asset. Thus $\Delta t = T/N$ and $M$ (the number of states in the grid at each time point) is equal to $2n+1$. When rolling back through the grid, these states will be held in the `Array` gridslice.

The constructor of `FiniteDifference` also sets the `boundary_condition` to linear extrapolation. A boundary condition is necessary for calculating the values in the outermost states of the grid when rolling backwards, i.e. (5.7) is not used to calculate these outermost states (see the inner **for** loop in Listing 5.4), because this would require values of $C$ on the right hand side of the equation, which are beyond the edge of the grid. Instead, these are calculated by applying the `boundary_condition` to the `gridslice`, i.e. in the present case of linear extrapolation,

$$C_{i,0} = C_{i,1} + (C_{i,1} - C_{i,2}) \\ C_{i,2n} = C_{i,2n-1} + (C_{i,2n-1} - C_{i,2n-2})$$

# 5.3 The implicit finite difference method

This method replaces the finite differences with respect to the state variable $x$ at time $i+1$ in (5.6) by the corresponding finite differences at time $i$, i.e.

$$- \frac{C_{i+1,j} - C_{i,j}}{\Delta t} = \frac{1}{2} \sigma^2 \frac{C_{i,j+1} - 2C_{i,j} + C_{i,j-1}}{\Delta x^2} + \nu \frac{C_{i,j+1} - C_{i,j-1}}{2\Delta x} - r C_{i,j} \quad (5.11)$$