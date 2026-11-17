

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_298_0.png)

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_298_1.png)

图 6.29 杆（板）在 [图 6.1–6.6 (6.19–6.24)] 轴向压缩（面内应力）下可能发生屈曲。对于受力板（图 6.26），在单轴压缩 (b) 或以压缩为主的双轴应力 (a) 下均可能发生屈曲。

The plate is supported (6.460c, d) at all edges (6.611a, b, e, f); namely, (6.475a, c): (i) the displacement is zero at all edges (6.611c, g):

```
x = 0, a: \quad \zeta = 0 = \delta_{yy}\zeta = -\frac{M_y}{D}; \quad y = 0, b: \quad \zeta = 0 = \delta_{xx}\zeta = -\frac{M_x}{D}; \quad (6.611a-h)
```

(ii–iii) the stress couples (6.422a–c; 6.423a–c) $\equiv$ (6.612a–c):

```
\{M_x, M_y, M_{xy}\} = -D \left\{ \delta_{xx}\zeta + \sigma \delta_{yy}\zeta, \delta_{yy}\zeta + \sigma \delta_{xx}\zeta, (1-\sigma)\delta_{xy}\zeta \right\}, \quad (6.612a-c)
```

normal (6.612a, b) to the sides vanish (6.611d, h) in agreement with (6.471a, b) ≡ (6.611d, h); (iii) the boundary conditions (6.611a–c) ≡ (6.613a–c) [(6.611e–g) ≡ (6.614a–c)];

```
x = 0, a: \quad \zeta = 0 \Rightarrow \partial_x \zeta = 0 \Rightarrow 0 = M_y = -D \partial_{yy} \zeta, \quad (6.613a–f)
y = 0, b: \quad \zeta = 0 \Rightarrow \partial_y \zeta = 0 \Rightarrow 0 = M_x = -D \partial_{xx} \zeta, \quad (6.614a–f)
```

imply (6.613d) [(6.614d)], simplifying the zero (6.613e) [(6.614e)] stress couples (6.612b) [(6.612a)] to (6.613f) ≡ (6.611d)[(6.614f)] ≡ (6.611h)]; (iv) the stress couples (6.612a, b) apply to an isotropic plate and in the case of a pseudo-isotropic orthotropic plate (6.607c) the Poisson ratio \(\sigma = 1 - \chi\) is replaced by the stiffness ratio; (v) since \(\sigma\) does not appear in the boundary conditions (6.611a–b), \(\chi\) also does not appear, and the same boundary conditions apply to an isotropic and to a pseudo-isotropic orthotropic plate; and (vi) the balance equation (6.610d) is also the same for pseudo-isotropic orthotropic (isotropic plates with different bending stiffness (6.597a, b) [(6.413c, d)] so the analysis that follows applies to both cases using \(1 - \chi(\sigma).

The displacement (6.615a) where \((m, n)\) are arbitrary positive integers (6.615a, b):

```
m, n \in \mathbb{N}: \quad \zeta_{m,n}(x, y) = A_{m,n} \sin\left(\frac{m \pi x}{a}\right) \sin\left(\frac{n \pi y}{b}\right);
\{\partial_{xx}, \zeta_{yy}, \zeta\} = -\kappa^2 \left\{ \frac{m^2}{a^2} + \frac{n^2}{b^2} \right\} \zeta(x, y), \quad (6.615a–e)
```

leads to (6.615d, e), that imply that: (i) the boundary conditions (6.611a–h) are satisfied; and (ii) the balance equation (6.610d) leads to the algebraic buckling condition (6.616a):

```
\left( P \frac{m^2}{a^2} + Q \frac{n^2}{b^2} \right) - \frac{D}{h} \kappa^2 \left( \frac{m^2}{a^2} + \frac{n^2}{b^2} \right)^2 = - \frac{\pi^2 E h^2}{12(1 - \sigma^2)} \left( \frac{m^2}{a^2} + \frac{n^2}{b^2} \right)^2, \quad (6.616a, b)
```

where: (i) was substituted the bending stiffness (6.413d) of an isotropic plate yielding (6.616b), for the mode \((m, n)\) in the \((x, y)\)-direction; and (ii) for a pseudo-isotropic orthotropic plate the Poisson ratio \(\sigma\) is replaced (6.607b) by \(1 - \chi\) where \(\chi\) is the stiffness ratio parameter (6.606a–c). For the fundamental mode (6.617a, b), the buckling ratio occurs for (6.617c):

```
m = 1 = n: \quad \frac{P}{a^2} + \frac{Q}{b^2} = - \frac{\pi^2 E h^2}{12(1 - \sigma^2)} \left( \frac{1}{a^2} + \frac{1}{b^2} \right)^2, \quad \frac{\zeta_{1,1}(x, y)}{A_{11}} > 0, \quad (6.617a–d)
```

and the whole plate deflects (6.615c) in the same direction (6.617d) specified by the sign of $A_{11}$. Thus, (problem 307) an isotropic or pseudo-isotropic orthotropic rectangular plate of sides $(a, b)$ under stresses $P(Q)$ in the $x(y)$-direction has a displacement (6.618) consisting of a superposition of **normal modes** (6.615a-c) with amplitudes $A_{m,n}:

$$\zeta(x, y) = \sum_{m,n=1}^{\infty} A_{m,n} \zeta_{m,n}(x, y) = \sum_{m,n=1}^{\infty} A_{mn} \sin \left( \frac{m \pi x}{a} \right) \sin \left( \frac{n \pi y}{b} \right). \quad (6.618)$$

The mode $(m, n)$ buckles (problem 308) if the condition (6.616a) is met, implying that: (i) there can be no buckling under tractions $P > 0 < Q$, because the r.h.s. and l.h.s. of (6.616) have opposite signs, and the equality is impossible; (ii) buckling is possible only if the r.h.s. of (6.616a) is negative, implying a predomination of compressions $P < 0$ and/or $Q < 0$. The condition (6.616b) is met for example (6.619e) [(6.620c)] for equal biaxial (6.619a, b) [a uniaxial (6.620a, b)] compression:

$$Q = P_2 < 0: \quad -P_2 = \frac{\pi^2 E h^2}{12(1-\sigma^2)} \left( \frac{m^2}{a^2} + \frac{n^2}{b^2} \right), \quad (6.619a-c)$$ $$Q = 0 > P_1: \quad -P_1 = \frac{\pi^2 E h^2 a^2}{12(1-\sigma^2) m^2} \left( \frac{m^2}{a^2} + \frac{n^2}{b^2} \right)^2 = -P_2 \left( 1 + \frac{a^2 n^2}{b^2 m^2} \right) \ge -P_2, \quad (6.620a-e)$$

leading (6.619d) to a larger buckling load in the latter case (6.620e). In the case of one compression (6.621a) and one traction (6.621b) buckling is possible if (6.621c) the former predominates:

$$P < 0 < Q: \quad -P > Q \frac{n^2 a^2}{m^2 b^2}, \quad \left\{ F_x, F_y \right\} = \left\{ b P, a Q \right\}: \quad F_x > -F_y \frac{n^2 a}{m^2 b}, \quad (6.621a-e)$$

thus the forces on the two sides, that equal (6.621d) the stresses times the length of the sides, must satisfy (6.621e). This option is not available for (problem 309) a beam (6.622a, b) of length (6.622c) whose m-th mode satisfies (6.616b) the buckling condition (6.622d):

$$n = 0 = \sigma, a = L: \quad -P = \frac{\pi^2 E h^2 \pi^2}{12 a^2} = \frac{\pi^2 E I M^2}{L^2} = -T_{3,m}, \quad (6.622a-g)$$

where: (i) in (6.622e) was used the moment of inertia of the cross-section (6.412a); (ii) the critical buckling tension (6.622f) simplifies to (6.39d) for the fundamental mode m = 1 of a pinned beam; and (iii) the stress P for a plate is multiplied by the thickness h leading to P h for the tangential tension along a beam.

## 6.8.18 Mixed Supported and Free Boundary Conditions

The plate (Figure 6.29a) of sides a(b) can be used (Figure 6.29b) as a strut by: (i) applying uniaxial loads in the x-direction, so that (6.610d) is replaced by (6.623):

```
P \partial_{xx} \zeta = \frac{E h^2}{12(1-\sigma^2)} \left( \partial_{xxxx} \zeta + 2 \partial_{xxyy} \zeta + \partial_{yyyy} \zeta \right); \quad (6.623)
```

(ii) the boundary conditions are unchanged (6.611a–d) along the sides x = 0, a, whereas along the sides (6.624a) the plate is free so that the stress couple (6.422b; 6.423a, b) ≡ (6.624b) ≡ (6.478c) and turning moment (6.430b) ≡ (6.624c) ≡ (6.478d) vanish:

```
y = \pm \frac{b}{2}: \quad -\frac{M_y}{D} = \partial_{yy} \zeta + \sigma \partial_{xx} \zeta = 0 = \partial_y \left( \partial_{xx} \zeta + \partial_{yy} \zeta \right) = \frac{N_y}{D}; \quad (6.624a-c)
```

in (6.624b) the Poisson ratio \(\sigma\) from (6.478d) for an isotropic plate can be replaced (6.607e) by \(\sigma = 1 - \chi\) to apply also to a pseudo-isotropic orthotropic plate with stiffness ratio \(\chi\). The boundary conditions (6.611a–d) at the supported edge are satisfied by the displacement (6.625b):

```
\Phi_m \in C^4 \left( -\frac{b}{2} + \frac{b}{2} \right); \quad \zeta_m(x, y) = \Phi_m(y) \sin \left( \frac{m \pi x}{a} \right), \quad (6.625a, b)
```

where the function (6.625a) is four times differentiable and (6.623) implies that it satisfies for each mode (6.626a):

```
m \in \mathbb{N}: \Phi_m'''' - \frac{2 m^2 \pi^2}{a^2} \Phi_m'' + \frac{m^2 \pi^2}{a^2} \left[ \frac{m^2 \pi^2}{a^2} + \frac{12(1-\sigma^2)P}{E h^2} \right] \Phi_m = 0, \quad (6.626a, b)
```

the linear fourth-order differential equation with constant coefficients (6.626b).

The differential equation (6.626b) has exponential solutions (1.56a) ≡ (6.627a) with coefficients specified by the roots of the characteristic polynomial (6.627b):

```
\Phi_m(y) = e^{ky}; P_1(\vartheta) = \left( \vartheta^2 - \frac{m^2 \pi^2}{a^2} \right)^2 - \frac{m^2 \pi^2 k^4}{a^2} = 0, \quad k^4 \equiv -\frac{12(1-\sigma^2)P}{E h^2}, \quad (6.627a-c)
```

