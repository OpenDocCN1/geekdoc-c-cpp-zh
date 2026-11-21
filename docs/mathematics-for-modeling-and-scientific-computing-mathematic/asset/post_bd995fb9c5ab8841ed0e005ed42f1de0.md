
$u_j$ for the positive part. We will see a bit later another interpretation of this scheme. For Burgers' equation, we have

$\bar{F}_{j+1/2}^{\text{Burgers}} = \rho_j + \frac{|\rho_j|}{4} + \frac{\rho_{j+1} - |\rho_{j+1}|}{4}$

and for the LWR equation, we have

$F_{j+1/2}^{\text{LWR}} = (3u_j(1-u_j)) \times \mathbf{1}_{(3-6u_j) \ge 0} + 3/4 \times \mathbf{1}_{(3-6u_j) < 0} + (3u_{j+1}(1-u_{j+1}) - 3/4) \times \mathbf{1}_{(3-6u_{j+1}) < 0}$

- Upwind:

$F_{j+1/2} = \mathbb{F}(u_{j+1}, u_j) = \begin{cases} f(u_j) & \text{if } f'\left(\frac{u_{j+1}+u_j}{2}\right) \ge 0, \\ f(u_{j+1}) & \text{if } f'\left(\frac{u_{j+1}+u_j}{2}\right) < 0. \end{cases}$

- Non-conservative upwind:

$F_{j+1/2} = \mathbb{F}(u_{j+1}, u_j) = (u_{j+1} - u_j) \frac{f'(u_j) - |f'(u_j)|}{2}$.

This scheme is based on the non-conservative formulation of the equation $\partial_t \rho + f'(\rho)\partial_x \rho = 0$ and the approximation of the spatial derivative $\partial_x \rho$ is decentered according to the sign of $f'(\rho_j)$.

- Roe:

$F_{j+1/2} = \mathbb{F}(u_{j+1}, u_j) = \begin{cases} f(u_j) & \text{if } \frac{f(u_{j+1}) - f(u_j)}{u_{j+1} - u_j} \ge 0, \\ f(u_{j+1}) & \text{if } \frac{f(u_{j+1}) - f(u_j)}{u_{j+1} - u_j} < 0. \end{cases}$

The idea here is the same as for the upwind scheme, but with $f'$ replaced by a discrete evaluation.

We start by conducting the simulations for Burgers' equation: the higher the $\rho$, the higher the velocity $f'(\rho) = \rho$. Here, the domain of calculation is the interval $[0, 5]$, discretized with a uniform step size $\Delta x = 1/100$. The time interval is fixed by $\Delta t = 0.95 \times \Delta x$. The results obtained for Gaussian data, centered on $x = 2$, are given in Figure 3.45. We do indeed observe the formation of a singularity: the solution becomes discontinuous and this discontinuity propagates from the left to the right. The Engquist-Osher, upwind and Roe schemes are identical in this particular case. The effect of numerical diffusion is more sensitive with the Lax-Friedrichs scheme.

The Lax–Wendroff scheme overestimates the value of \(\rho\) at the point of discontinuity (it exceeds the limit \(\rho_{Max} = 1\)). The non-conservative upwind scheme produces a solution whose speed of propagation of the singularity is incorrect.

![](img/37e215dcb7e89ca3a6f4fef860ad1174_388_0.png)

Figure 3.46 displays the solutions obtained with the data \(1_{[-2.5, 1]}\). The data are discontinuous, but the discontinuity does not satisfy the Lax criterion: the stationary solution is not admissible. However, it is the solution produced by the Lax–Wendroff, Roe and upwind schemes which are thus not entropic. The non-conservative scheme also gives an erroneous solution. The other schemes yield the anticipated solution.

![](img/37e215dcb7e89ca3a6f4fef860ad1174_388_1.png)

Figure 3.47 displays the solutions obtained with a step function as initial data. We recover the same conclusions. The non-conservative scheme does not propagate the singularity at the correct speed. The Lax-Wendroff scheme overestimates the value of the solution at the discontinuity. It also produces oscillations and constructs an artificial discontinuity, with a negative value in the solution. The Lax-Friedrichs scheme entails stronger numerical diffusion (spreading of the discontinuity, smoother solutions). For these data, the upwind and Roe schemes overlap with the Engquist-Osher scheme (but we bear in mind that this is a specific case, the previous example demonstrating that these schemes can produce an inadmissible solution.)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_389_0.png)

### Figure 3.47. Simulation of Burgers' equation by several schemes. For the color version of this figure, see www.iste.co.uk/goudon/mathmodel.zip

We next test the LWR model over the domain [0, 5] with a maximum speed V = 3. The (uniform) step size in space is Δx = 1/100. We set Δt = 0.95 × Δx/3. The numerical results are shown in Figure 3.48. The initial data are formed of a double step: the one on the left, of density 0.3, moves quicker than the one on the right, held up with a density of 0.9. The behaviors of different schemes, as already showcased with Burgers' equation, stand out even more. The non-conservative scheme does not yield the correct speeds of propagation. The Lax-Wendroff scheme produces incorrect profiles (inadmissible discontinuities, negative values of density, overestimation of the extrema). The solutions of the Roe and upwind schemes are practically indistinguishable; they also display inadmissible discontinuities. Finally, the profile of the Lax-Friedrichs scheme is affected by a stronger numerical diffusion. As for the behavior of the solutions, we can present the following elements. The fronts, in front of the discontinuities, relax and the block on the left-hand side catches that on the right-hand side. At time T = 0.8, the two blocks have merged. We also see that the blocks leave the domain of calculation. As we have set periodic conditions, we thus see these blocks re-appearing at x = 0.

![](img/37e215dcb7e89ca3a6f4fef860ad1174_390_0.png)

## 3.4.1.4. Propagation of a forest fire

The example which will now be studied is inspired by [LE 99]. We seek to describe the evolution of a forest fire. The forest is represented by the entire $\mathbb{R}^2$ plane, in order to overlook any difficulties related to the boundary conditions. We describe the phenomenon of combustion by the evolution of the flame front which separates the already-burnt part from the part not yet consumed. This front is described by a curve

$$y = p(t, x).$$

We shall exploit a certain number of simple modeling rules to establish an equation of evolution satisfied by p. Specifically, at time $t \ge 0$, the front of the fire is given by

$$C(t) = \{(x, y) \in \mathbb{R}^2, y = p(t, x)\},$$

and the domain

$$\{(x, y) \in \mathbb{R}^2, y < p(t, x)\}$$

represents the part of the forest already consumed at time \( t > 0 \). The combustion phenomenon is characterized by a speed of propagation \( c \), which we will assume to be constant (even though this hypothesis is not very realistic: with the distribution of different types of vegetation, the soil humidity, etc., not being homogeneous, the speed of propagation should be locally defined). Thus, over the time interval \( [t, t + \Delta t] \), all points of \( \mathbb{R}^2 \) situated beyond \( C(t) \) and at a distance less than \( c\Delta t \) from a point of \( C(t) \) are burnt. If we consider any two points \( M \) and \( M' \) situated, respectively, on the flame fronts \( \mathscr{C}'(t + \Delta t) \) and \( \mathscr{C}'(t) \) (see Figure 3.49), then the distance between these two points must be greater than or equal to \( c\Delta t \), otherwise \( M \) would be situated in the burnt zone surrounding \( M' \) in time \( \Delta t \).

![](img/37e215dcb7e89ca3a6f4fef860ad1174_391_0.png)

**Figure 3.49.** Evolution of a flame front. The circle centered on M' and of radius cΔt represents the zone around this point burnt during the time Δt. The length of the segment MM' is \(\sqrt{(x - x')^2 + (p(t + \Delta t, x) - p(t, x'))^2}\). This length thus must be \(\ge c\Delta t\)

From a mathematical point of view, this is translated into the following property:

\(\forall (x, x') \in \mathbb{R}^2, \quad |x - x'|^2 + |p(t + \Delta t, x) - p(t, x')|^2 \ge c^2 \Delta t^2.\) [3.54]

Furthermore, for all \(x \in \mathbb{R}\), we show that

\(\inf_{x' \in \mathbb{R}} \{ |x - x'|^2 + |p(t + \Delta t, x) - p(t, x')|^2 \} = c^2 \Delta t^2.\) [3.55]

Indeed, we deduce immediately from [3.54] that the infimum over \(x'\) present in [3.55] is greater than or equal to \(c \Delta t\). Assuming that the infimum is strictly greater than \(c \Delta t\) implies that, for all \(x'\), the points \((x', p(t, x'))\) of the front \(\mathscr{C}(t)\) are such that \(|x - x'|^2 + |p(t + \Delta t, x) - p(t, x')|^2 > c^2 \Delta t^2\). We can hence find points of coordinates \((x - y)\) with \(y < p(t + \Delta t, x)\) and such that the distance to \((x, p(t, x))\) — that is to say \((y - p(t, x))\) — remains strictly greater than \(c \Delta t\). These points, being under the curve \(\mathscr{C}'(t + \Delta t)\), should be burnt. Now, these are points of abscissa \(x\), which cannot be affected from \((x, p(t, x))\) in time \(\Delta t\) by moving at speed \(c\) (in Figure 3.49, these points are outside the gray circle). We thus arrive at a contradiction.

We seek to make use of (3.55) to obtain a partial differential equation describing the evolution of the front. We can again write [3.55] in the form

\(\sup_{x' \in \mathbb{R}} \{ c^2 \Delta t^2 - |x - x'|^2 - |p(t + \Delta t, x) - p(t, x')|^2 \} = 0.\)

In fact, we can restrict the set over which we take this supremum

\(\sup_{|x - x'| \le c \Delta t} \{ c^2 \Delta t^2 - |x - x'|^2 - |p(t + \Delta t, x) - p(t, x')|^2 \} = 0.\) [3.56]

(since when \(|x - x'| > c \Delta t\), the evaluated quantity \(\{...\}\) is strictly negative). We can continue to make use of this observation. A point with coordinates \((x, y) = (x, p(t + \Delta t, x))\) is situated on the front \(\mathscr{C}(t + \Delta t)\) if it originates from a point on \(\mathscr{C}(t)\). As the discs of center \((x', p(t, x'))\) and radius \(c \Delta t\) are burnt between \(t\) and \(t + \Delta t\), it follows that \((x, p(t + \Delta t, x)) \in \bigcup_{x'} C((x', p(t, x')), c \Delta t)\), the union of the circles centered on \((x', p(t, x'))\), of radius \(c \Delta t\). In this discussion, the property of propagation at a finite speed is fundamental: the position of the front at abscissa \(x\) at time \(t + \Delta t\) depends only on the state of the front at \(t\) for abscissa \(x' \in [x - c \Delta t, x + c \Delta t]\) (see Figure 3.50). The points whose abscissa \(x'\) is further than \(c \Delta t\) from \(x\) cannot influence the front at \(x\) at time \(t + \Delta t\). We thus have \((x, p(t + \Delta t, x)) \in \bigcup_{|x - x'| \le c \Delta t} C((x', p(t, x')), c \Delta t)\); furthermore, since the front propagates in the direction of increasing ordinates, we have

\(p(t + \Delta t, x) \ge p(t, x') \quad \text{for all } |x - x'| \le c \Delta t.\)
