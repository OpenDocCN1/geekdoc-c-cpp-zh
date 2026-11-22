
## EXAMPLE 30.1: Explicit Solution of the One-Dimensional Heat-Conduction Equation

Problem Statement. Use the explicit method to solve for the temperature distribution of a long, thin rod with a length of 10 cm and the following values: k' = 0.49 cal/(s · cm · °C), Δx = 2 cm, and Δt = 0.1 s. At t = 0, the temperature of the rod is zero and the boundary conditions are fixed for all times at T(0) = 100 °C and T(10) = 50°C. Note that the rod is aluminum with C = 0.2174 cal/(g · °C) and ρ = 2.7 g/cm³. Therefore, k = 0.49/(2.7 · 0.2174) = 0.835 cm²/s and λ = k Δt / (Δx)² = 0.020875.

Solution. Applying Eq. (30.5) gives the following value at t = 0.1 s for the node at x = 2 cm:

$T_1^1 = 0 + 0.020875[0 - 2(0) + 100] = 2.0875$

At the other interior points, x = 4, 6, and 8 cm, the results are

- $T_1^2 = 0 + 0.020875[0 - 2(0) + 0] = 0$
- $T_1^3 = 0 + 0.020875[0 - 2(0) + 0] = 0$
- $T_1^4 = 0 + 0.020875[50 - 2(0) + 0] = 1.0438$

At t = 0.2 s, the values at the four interior nodes are computed as

- $T_2^1 = 2.0875 + 0.020875[0 - 2(2.0875) + 100] = 4.0878$
- $T_2^2 = 0 + 0.020875[0 - 2(0) + 2.0875] = 0.043577$
- $T_2^3 = 0 + 0.020875[1.0438 - 2(0) + 0] = 0.021788$
- $T_2^4 = 1.0438 + 0.020875[50 - 2(1.0438) + 0] = 2.0439$

The computation is continued, and the results at 3-s intervals are depicted in Fig. 30.4. The general rise in temperature with time indicates that the computation captures the diffusion of heat from the boundaries into the bar.

FIGURE 30.4 Temperature distribution in a long, thin rod as computed with the explicit method described in Sec. 30.2.

![](img/fc7b42e05f5134f23c6670046af93d32_895_0.png)

## 30.2.1 Convergence and Stability

Convergence means that as Δx and Δt approach zero, the results of the finite-difference technique approach the true solution. Stability means that errors at any stage of the computation are not amplified but are attenuated as the computation progresses. It can be shown (Carnahan et al., 1969) that the explicit method is both convergent and stable if λ ≤ 1/2, or

$\Delta t \le \frac{1}{2} \frac{\Delta x^2}{k}$ (30.6)

In addition, it should be noted that setting λ ≤ 1/2 could result in a solution in which errors do not grow, but oscillate. Setting λ ≤ 1/4 ensures that the solution will not oscillate. It is also known that setting λ = 1/6 tends to minimize truncation error (Carnahan et al., 1969).

Figure 30.5 is an example of instability caused by violating Eq. (30.6). This plot is for the same case as in Example 30.1 but with λ = 0.735, which is considerably greater than 0.5. As in Fig. 30.5, the solution undergoes progressively increasing oscillations. This situation will continue to deteriorate as the computation continues.

Although satisfaction of Eq. (30.6) will alleviate the instabilities of the sort manifested in Fig. 30.5, it also places a strong limitation on the explicit method. For example, suppose that Δx is halved to improve the approximation of the spatial second derivative. According to Eq. (30.6), the time step must be quartered to maintain convergence and stability. Thus, to perform comparable computations, the time steps must be increased by a factor of 4. Furthermore, the computation for each of these time steps will take twice as long because halving Δx doubles the total number of nodes for which equations must be written. Consequently, for the one-dimensional case, halving Δx results in an eightfold increase in the number of calculations. Thus, the computational burden may be large to attain acceptable accuracy. As will be described shortly, other techniques are available that do not suffer from such severe limitations.

## 30.2.2 Derivative Boundary Conditions

As was the case for elliptic PDEs (recall Sec. 29.3.1), derivative boundary conditions can be readily incorporated into parabolic equations. For a one-dimensional rod, this necessitates adding two equations to characterize the heat balance at the end nodes. For example, the node at the left end (i = 0) would be represented by

$T_0^{t+1} = T_0^t + \lambda(T_1^t - 2T_0^t + T_{-1}^t)$

Thus, an imaginary point is introduced at i = -1 (recall Fig. 29.7). However, as with the elliptic case, this point provides a vehicle for incorporating the derivative boundary condition into the analysis. Problem 30.2 at the end of the chapter deals with this exercise.

## 30.2.3 Higher-Order Temporal Approximations

The general idea of reexpressing the PDE as a system of ODEs is sometimes called the method of lines. Obviously, one way to improve on the Euler approach used above would be to employ a more accurate integration scheme for solving the ODEs. For example, the Heun method can be employed to obtain second-order temporal accuracy. An example of

![](img/fc7b42e05f5134f23c6670046af93d32_897_0.png)

FIGURE 30.5 An illustration of instability. Solution of Example 30.1 but with λ = 0.735.

this approach is called MacCormack's method. This and other improved explicit methods are discussed elsewhere (for example, Hoffman, 1992).

## 30.3 A SIMPLE IMPLICIT METHOD

As noted previously, explicit finite-difference formulations have problems related to stability. In addition, as depicted in Fig. 30.6, they exclude information that has a bearing on the solution. Implicit methods overcome both these difficulties at the expense of somewhat more complicated algorithms.

FIGURE 30.6 Representation of the effect of other nodes on the finite-difference approximation at node (i, I) using an explicit finite-difference scheme. The shaded nodes have an influence on [i, I], whereas the unshaded nodes, which in reality affect [i, I], are excluded.

FIGURE 30.7 Computational molecules demonstrating the fundamental differences between (a) explicit and (b) implicit methods.

The fundamental difference between explicit and implicit approximations is depicted in Fig. 30.7. For the explicit form, we approximate the spatial derivative at time level l (Fig. 30.7a). Recall that when we substituted this approximation into the partial differential equation, we obtained a difference equation (30.4) with a single unknown \(T_i^{l+1}\). Thus, we can solve "explicitly" for this unknown as in Eq. (30.5).

In implicit methods, the spatial derivative is approximated at an advanced time level l + 1. For example, the second derivative would be approximated by (Fig. 30.7b)

\(\frac{\partial^2 T}{\partial x^2} \cong \frac{T_{i-1}^{l+1} - 2T_i^{l+1} + T_{i+1}^{l+1}}{(\Delta x)^2}\) (30.7)

which is second-order accurate. When this relationship is substituted into the original PDE, the resulting difference equation contains several unknowns. Thus, it cannot be solved

explicitly by simple algebraic rearrangement as was done in going from Eq. (30.4) to (30.5). Instead, the entire system of equations must be solved simultaneously. This is possible because, along with the boundary conditions, the implicit formulations result in a set of linear algebraic equations with the same number of unknowns. Thus, the method reduces to the solution of a set of simultaneous equations at each point in time.

To illustrate how this is done, substitute Eqs. (30.3) and (30.7) into Eq. (30.1) to give

$k \frac{T_{r-1}^{i+1} - 2T_{r}^{i+1} + T_{r+1}^{i+1}}{(\Delta x)^2} = \frac{T_{r}^{i+1} - T_{r}^{i}}{\Delta t}$

which can be expressed as

$-\lambda T_{r-1}^{i+1} + (1 + 2\lambda)T_{r}^{i+1} - \lambda T_{r+1}^{i+1} = T_{r}^{i}$ (30.8)

where λ = k Δt / (Δx)². This equation applies to all but the first and the last interior nodes, which must be modified to reflect the boundary conditions. For the case where the temperature levels at the ends of the rod are given, the boundary condition at the left end of the rod (i = 0) can be expressed as

$T_{0}^{i+1} = f_0(t^{i+1})$ (30.9)

where f_0(t^{i+1}) = a function describing how the boundary temperature changes with time. Substituting Eq. (30.9) into Eq. (30.8) gives the difference equation for the first interior node (i = 1):

$(1 + 2\lambda)T_1^{i+1} - \lambda T_2^{i+1} = T_1^{i} + \lambda f_0(t^{i+1})$ (30.10)

Similarly, for the last interior node (i = m),

$-\lambda T_{m-1}^{i+1} + (1 + 2\lambda)T_m^{i+1} = T_m^{i} + \lambda f_{m+1}(t^{i+1})$ (30.11)

where f_{m+1}(t^{i+1}) describes the specified temperature changes at the right end of the rod (i = m + 1).

When Eqs. (30.8), (30.10), and (30.11) are written for all the interior nodes, the resulting set of m linear algebraic equations has m unknowns. In addition, the method has the added bonus that the system is tridiagonal. Thus, we can utilize the extremely efficient solution algorithms (recall Sec. 11.11) that are available for tridiagonal systems.

## EXAMPLE 30.2 Simple Implicit Solution of the Heat-Conduction Equation

Problem Statement. Use the simple implicit finite-difference approximation to solve the same problem as in Example 30.1.

Solution. For the rod from Example 30.1, λ = 0.020875. Therefore, at t = 0, Eq. (30.10) can be written for the first interior node as

$1.04175T_1^1 - 0.020875T_2^1 = 0 + 0.020875(100)$

or

$1.04175T_1^1 - 0.020875T_2^1 = 2.0875$
