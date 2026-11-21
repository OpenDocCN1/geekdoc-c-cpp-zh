
![](img/2f28ef3b4818de10a3784331b7d186ff_111_0.png)

![](img/2f28ef3b4818de10a3784331b7d186ff_111_1.png)

![](img/2f28ef3b4818de10a3784331b7d186ff_111_2.png)

FIGURE 4.1 At a plane stagnation point of first-degree both components of the velocity have a simple zero, leading to seven possible trajectories in its neighborhood: (i) a simple point through which passes only one trajectory; (ii) a tangent node; (iii) a point through which pass an infinite number of trajectories with the same tangent direction without (with) inflexion; (iv) a center through which pass trajectories in all directions; (v) an asymptotic point (g) where all its trajectories start (end); (vi) a center through which no trajectories pass with closed paths around it; (vii) a saddle point (e) through which no trajectories pass, corresponding to the intersection of two asymptotic lines, separating four regions with open paths.

![](img/2f28ef3b4818de10a3784331b7d186ff_112_0.png)

FIGURE 4.1 (CONTINUED)

that is, the position (4.2c, d) at all times $t$, given the initial position (4.2a, b). Eliminating time between (4.1a, b) leads to the equation of the path (4.3a):

```
\frac{dy}{dx} = \frac{u(x,y)}{v(x,y)} = \tan \theta: \quad F(x,y) = \text{const} = F(x_0, y_0), \quad (4.3a, b)
```

whose solution (4.3b) is the curve described by a particle, or streamline of the flow. The trajectory (4.2c, d) indicates the location of the particle along the path (4.3a) at each instant. The path (4.3c) indicates the tendency to the direction to the direction of the motion at any point, that is, it makes an angle $\theta$ in (4.3a) with the x-axis; but it tells nothing about the modulus of the velocity, that is, multiplying (4.1a, b) by $\lambda$ does not change (4.3a); thus the path does not indicate the position of the particle at any time. The path (trajectory) near a stagnation point will be considered first (second) in the section 4.1 (4.2).

### 4.1.2 Stagnation Point and Degree of the Singularity

The differential equation (4.3a) is regular at a point $(x_0, y_0)$ if the derivative is uniquely defined there; the point $(x_0, y_0)$ is a **singularity** of the differential equation (4.3a) if the derivative is indeterminate or infinite, for example $y' = 0/0$. The singularity of the differential equation (4.3a) for a steady flow corresponds to a **stagnation point** where both components of velocity vanish; taking the origin as the stagnation point, if the velocity is a differentiable function of position (4.4a), its components are linear functions (4.4b) in the neighborhood of the stagnation point:

```
$$ u, v \in D^1(\mathbb{R}^2): \begin{bmatrix} u(x,y) \\ v(x,y) \end{bmatrix} = \begin{bmatrix} \frac{\partial u}{\partial x} & \frac{\partial u}{\partial y} \\ \frac{\partial v}{\partial x} & \frac{\partial v}{\partial y} \end{bmatrix}_{x=0,y=0} \begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} a & b \\ c & d \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix}, $$
```

where terms of $O(x^2, xy, y^2)$ have been neglected, assuming that the origin is a simple zero. In this case (4.4b), the origin is a **singular point of degree one** of the differential equation (4.3a) $\equiv$ (4.5b):

```
$$ \frac{c}{a} \neq \frac{d}{b}: \quad \frac{dy}{dx} = \frac{cx + dy}{ax + by}, $$
```

that is non-trivial if the condition (4.5a) is met. In the more general case of the first order differential equation (4.6b):

```
$$ N = \max(m, n, p, q): \quad \frac{dy}{dx} = \frac{cx^n + dy^n}{ax^m + by^q}, $$
```

the origin would be a singularity of degree (4.6a) equal to the largest of the numbers $m, n, p, q$. First-order differential equations with singularities of degree higher than the first are considered in the EXAMPLE 10.9; the first-order singularity is addressed next (subsections 4.1.3–4.1.9).

### 4.1.3 Singularity of First Degree and Homogeneous O.D.E.

The first-order differential equation (4.5a, b) is of the homogeneous type (3.127) since the r.h.s. is a function of the ratio of variables (3.131a) $\equiv$ (4.7a) alone. Using the latter variable (4.7a), the first-order singular differential equation of degree one (4.5b) becomes (4.7b):

```
$$ z = \frac{y}{x}: \quad x \frac{dz}{dx} = \frac{d}{dx}(zx) - z = \frac{c + dz}{a + bz} - z = -\frac{bz^2 + (a - d)z - c}{a + bz}. $$
```

It is clear that a particular solution of (4.7b) is (4.8a); that is, a straight line (4.8b):

$z = k = const; \quad y = kx, \quad 0 = g(k) \equiv bk^2 + (a-d)k - c, \quad (4.8a-c)$

whose slope $k$ is a root of (4.8c); the binomial (4.8c) is related to the characteristic polynomial of the system of two coupled first-order linear differential equations with constant coefficients:

$\frac{dx}{dt} = ax + by, \quad \frac{dy}{dt} = cx + dy, \quad (4.9a, b)$

obtained from (4.1a, b) by linearization (4.4b) about the stagnation point of degree unity at the origin; the characteristic polynomial appears in connection with the trajectory (subsection 4.2.1). Since (4.8c) is a quadratic equation with real coefficients, three cases arise, namely: (i) a real double root (subsection 4.1.4); (ii) two real distinct roots (subsections 4.1.5–4.1.7); and (iii) a pair of complex conjugate roots (subsections 4.1.8–4.1.9).

### 4.1.4 One Principal Line and Contact Point

The differential equation (4.7b), involving the quadratic expression (4.8c), is separable (4.10a):

$\frac{dx}{x} = \frac{-(a+bz)}{g(z)} dz, \quad \log x = \log C - \int \frac{a+bz}{g(z)} dz, \quad (4.10a, b)$

and has solution (4.10b) where $C$ is an arbitrary constant of integration. The integration in (4.10b) depends on the form of the quadratic function (4.8c); in the case (i) of a double real root the discriminant (4.11a) is zero:

$\Delta \equiv (a-d)^2 + 4bc = 0: \quad g(z) = b(z-\alpha)^2, \quad \alpha = \frac{d-a}{2b}, \quad y = \alpha x, \quad (4.11a-d)$

and the double root (4.11b) of (4.8c) is (4.11c) and specifies one **principal line** (4.11d) that is a straight line, satisfying the differential equation (4.5b). The complete set of integral curves are solutions of (4.10b; 4.11b):

$$\begin{aligned} x &= C \exp \left\{ - \int \frac{z+a/b}{(z-\alpha)^2} dz \right\} \\ &= C \exp \left\{ - \int \left[ \frac{1}{z-\alpha} + \frac{\alpha+a/b}{(z-\alpha)^2} \right] dz \right\} \\ &= \frac{C}{y/x - \alpha} \exp \left( \frac{\alpha+a/b}{y/x - \alpha} \right); \end{aligned} \quad (4.12)$$

thus the general integral of the differential equation (4.5b) in the case (4.11a) is (4.13c):

```
\(\gamma = \alpha + \frac{a}{b} = \frac{a+d}{2b} : \quad \log \left( \frac{y - \alpha x}{C} \right) = \frac{\gamma x}{y - \alpha x}, \quad (4.13a-c)\)
```

involving the constant (4.13a), where (4.11c) was used leading to (4.13b). The principal line (4.11d) is the particular integral obtained from (4.13c), setting the arbitrary constant of integration equal to zero: C = 0. In order to interpret the integral curves (4.13c) for general C \neq 0, note that: (i) as x \to 0 then y \to 0 with y = \alpha x; that is, all integral curves are tangent to the principal line at the origin; and (ii) if the sign of x changes, then (4.13c) implies that the sign of y also changes; that is, there is a point of inflexion. Thus is the case (i), sub-case I of a double root (4.11a) of the binomial (4.8c; 4.11b), the singular point of the differential equation (4.5b) is (problem 70) a contact point; that is, it is an inflexion point of all paths (4.13a-c) that are tangent to the principal line (4.11d) at the origin (Figure 4.1a).

### 4.1.5 Two Real And Distinct Principal Lines

In the case (ii) of positive discriminant (4.14a), the binomial (4.8c) has two real distinct roots v, mu (4.14b):

```
\(\Delta \equiv (a-d)^2 + 4bc > 0: \quad g(z) = b(z-v)(z-\mu), \quad (4.14a, b)\)
```

given by (4.15a) in terms of (4.11c; 4.15b):

```
\(v, \mu = \alpha \pm \beta: \quad \beta \equiv \frac{\sqrt{\Delta}}{2b} = \alpha \left| \frac{\Delta}{d-a} \right|^{1/2} = \alpha \left| 1 + \frac{4bc}{(d-a)^2} \right|^{1/2}; \quad (4.15a, b)\)
```

in (4.15b) where (4.11c) and (4.14a) were used. In this case (ii) in (4.14a) there are two principal lines (4.16a):

```
\(\frac{y}{x} = \alpha \pm \beta = \tan \theta_{\pm}, \quad \theta \equiv \theta_+ - \theta_- = \arctan \left\{ \frac{\sqrt{\Delta}}{b-c} \right\}, \quad (4.16a, b)\)
```

with inclinations \(\theta_{\pm}\) cutting each other at an angle (4.16b) determined by:

```
\(\tan \theta_{\pm} = \tan(\theta_+ - \theta_-) = \frac{\tan \theta_+ - \tan \theta_-}{1 + \tan \theta_+ \tan \theta_-} = \frac{2\beta}{1 + \alpha^2 - \beta^2} = \frac{\sqrt{\Delta}}{b-c}; \quad (4.17)\)
```
