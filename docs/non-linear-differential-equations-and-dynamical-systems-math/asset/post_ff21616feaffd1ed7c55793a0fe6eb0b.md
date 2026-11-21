
From (3.292c) it follows that (3.293b) can be solved (3.294a–c) for the differentials $(dx_3, ..., dx_N)$ in terms of $(dx_1, dx_2)$:

$n=1, ..., N; s=3, ..., N: \quad dx_s = A_s dx_1 + B_s dx_2. \quad (3.294a–c)$

Substitution of (3.294c) in (3.291b) leads to a differential in two variables (3.295a, b):

$0 = \sum_{n=1}^N X_n dx_n = \left( X_1 + \sum_{n=3}^N A_n \right) dx_1 + \left( X_2 + \sum_{n=3}^N B_n \right) dx_2 \equiv Y_1 dx_1 + Y_2 dx_2. \quad (3.295a, b)$

The latter (3.295b) has an integrating factor (3.296a) leading to the general integral (3.296b):

$\lambda(Y_1 dx_1 + Y_2 dx_2) = d\Phi, \quad \Phi(x_i) = C. \quad (3.296a, b)$

The geometric interpretation is: (i) the N-2 regular (3.293a) hypersurfaces (3.292a, b) intersect (3.292c) in a surface or sub-surface of dimension M = 2; and (ii) on this surface there are curves, namely the intersection with the general integral (3.296b), that are orthogonal to the vector field (3.291a) of coefficients.

## NOTE 3.7: Inexact Differential in Four Variables without Integrating Factor

The first-order differential in four variables:

$0 = x_2 dx_1 + x_1 dx_2 + x_4 dx_3 - x_3 dx_4, \quad (3.297)$

has no integrating factor, because the: (i) first two terms are an exact differential (3.298):

$x_2 dx_1 + x_1 dx_2 = d(x_1 x_2); \quad (3.298)$

(ii) the last two terms (3.299b) have an integrating factor (3.299a):

$\lambda = \frac{1}{x_3 x_4}: \quad \frac{x_4 dx_3 - x_3 dx_4}{x_3 x_4} = \frac{dx_3}{x_3} - \frac{dx_4}{x_4} = d \left[ \log \left( \frac{x_3}{x_4} \right) \right]; \quad (3.299a, b)$

and (iii) there is no common overall integrating factor because the exact differential (3.297) multiplied by (3.299a) becomes inexact. It can be checked that the vector of coefficients (3.300a):

$\mathbb{X} = \{x_2, x_1, x_4, -x_3\}: \quad \{\Omega_{12}, \Omega_{13}, \Omega_{14}, \Omega_{23}, \Omega_{24}, \Omega_{34}\} = \{0, 0, 0, 0, 0, -2\}, \quad (3.300a, b)$

has curl (3.300b) with one non-zero component, arising from the last two terms in (3.297). The Beltrami conditions (3.282) are not met because of the same term; that is, (3.287a, b) hold but not (3.287c, d), that are replaced by:

$$\Omega_{13}X_4 + \Omega_{34}X_1 + \Omega_{41}X_3 = -2X_2, \quad \Omega_{23}X_4 + \Omega_{34}X_2 + \Omega_{42}X_3 = -2X_1; \quad (3.301a, b)$$

this confirms that the helicity trivector is not zero, and hence an integrating factor does not exist. Imposing two conditions (3.302a, b):

$$0 = \Psi_1(x_1, x_2, x_3) = x_3 - x_1 - x_2, \quad 0 = \Psi_2(x_1, x_2, x_4) = x_4 - x_1 + x_2, \quad (3.302a, b)$$

reduces the differential from four (3.297) to two (3.303) variables:

$$0 = x_2 dx_1 + x_1 dx_2 + (x_1 - x_2)d(x_1 + x_2) - (x_1 + x_2)d(x_1 - x_2) = -x_2 dx_1 + 3x_1 dx_2; \quad (3.303)$$

the differential equation (3.303) is separable (3.304a):

$$0 = 3 \frac{dx_2}{x_2} - \frac{dx_1}{x_1} = d(3 \log x_2 - \log x_1), \quad x_1 = C(x_2)^3, \quad (3.304a, b)$$

leading to the integral (3.304b). Thus the first-order differential in four variables (3.297) is inexact (3.300b) and has no integrating factor (3.287a, b; 3.301a, b); imposing two conditions (3.302a, b) the general integral is (3.304b). Thus the family of curves (3.304b) on the surface that is the intersection of the two hypersurfaces (3.302a, b) is orthogonal to the vector field (3.300a).

## NOTE 3.8: Independent Components of the Curl and Helicity

Given a first-order differential (3.276a, b) in \(N\) variables associated (note III.946) with the vector of coefficients (3.283a) may be considered: (i) the curl (3.283b); that is, a skew symmetric covariant tensor or bivector, with \(N^2\) components (3.305a) of which are independent (3.305b), as for the triangle below the diagonal of an \(N \times N\) matrix:

$$\# \Omega_{mn} = N^2, \quad \# \Omega_{mn} = \frac{N^2}{2} - \frac{N}{2} = \frac{N(N-1)}{2} = \binom{N}{2}; \quad (3.305a, b)$$

and (ii) the helicity (3.282); that is, a covariant skew-symmetric tensor with three indices or **trivector** that has (3.306a) components of which (3.306b) are independent:

$$\# H_{mns} = N^3, \quad \# H'_{mns} = \binom{N}{3} = \frac{N(N-1)(N-2)}{6}. \quad (3.306a, b)$$

In both cases of the bivector (3.305a, b) [trivector (3.306a, b)]: (i) repeated indices lead to zero, by skew-symmetry; and (ii) the same set of indices in any order gives the same values with plus (minus) sign for even (odd) permutations. Thus for a bivector (3.305a) the first index takes N values, the second index n takes N-1 values, and the product is divided by permutations of 2, leading to (3.305b). For a trivector (3.306a) the third index takes N-2 values and the product is divided by permutations of 3! = 6 leading to (3.306b). Thus an N-dimensional differentiable vector field has a curl bivector (3.291c) [helicity trivector (3.291d)] with (3.305a) [(3.306a)] components of which (3.305b) [(3.306b)] are independent, that are indicated in the Table 3.2 for N = 1,...10 together with the number s of hypersurfaces (3.292a, b) with linearly independent normal vectors (3.292c) that appear in the Pfaff problem (standard LXXXIV).

### TABLE 3.2 Number of Independent Components of the Curl and Helicity

| Space | Field | Curl | Helicity | Constraints |
| :--- | :--- | :--- | :--- | :--- |
| Coordinates | Vector | Bivector | Trivector | Hypersurfaces |
| $x_u$ | $X_u$ | $\Omega_{uv} = \partial_u X_v - \partial_v X_u$ | $H_{uvw} = \sum_{cyc} X_u (\partial_v X_w - \partial_w X_v)$ | $\Psi_u(x_u) = 0$ |
| $N$ | $N$ | $N(N-1)/2$ | $N(N-1)(N-2)/6$ | $N-2$ |
| $N=1$ | 1 | 0 | 0 | - |
| $N=2$ | 1 | 1 | 0 | - |
| $N=3$ | 3 | 3 | 1 | 1 |
| $N=4$ | 4 | 6 | 4 | 2 |
| $N=5$ | 5 | 10 | 10 | 3 |
| $N=6$ | 6 | 15 | 20 | 4 |
| $N=7$ | 7 | 21 | 35 | 5 |
| $N=8$ | 8 | 28 | 56 | 6 |
| $N=9$ | 9 | 36 | 84 | 7 |
| $N=10$ | 10 | 45 | 120 | 8 |

Note: Total number of components and number of independent components of the bivector curl and trivector helicity of a vector field in N dimensions.

## NOTE 3.9: Necessary and Sufficient Condition of Integrability

With respect to a first-order differential with any number of variables (3.278a, b), the necessary condition of immediate integrability (3.278c) (existence of an integrating factor (3.282)) have already been proven. Next are proven (note (3.9, 3.10–3.11)) the sufficient condition for immediate integrability (existence of an integrating factor). The latter proof is based on the reduction of the number of variables of a differential of first order (note 3.10), which may also be used as a method of integration (note 3.11). Next will be proven that the conditions of integrability that were shown to be necessary are also sufficient and apply to differentials of first order with any number of variables; the conditions of immediate integrability (3.278c) [integrability (3.282)] requiring the vanishing of the curl bivector (helicity trivector) are both necessary and sufficient for the differential first-order differential in N variables to be an exact differential (3.276b) ≡ (3.307a) [to have an integrating factor \(\lambda\) in (3.281b)], so that upon multiplication by it the form becomes an exact differential (3.284b) ≡ (3.307b):

$\sum_{n=1}^N X_n \, dx_n = \sum_{n=1}^N \frac{\partial \Phi}{\partial x_n} dx_n = d\Phi, \quad \lambda^{-1} d\Phi. \quad (3.307a, b)$

With respect to immediate integrability (3.278c; 3.307a), the necessary condition is proved by the sequence (3.276a–d; 3.277a–c); for the sufficient condition, the starting point is the Stokes theorem (III.3.99a–d) for a surface (3.308a):

$\int_{D_2} \sum_{n,m=1}^N (\partial X_n / \partial x_m - \partial X_m / \partial x_n) \, dS_{nm} = \int_{D_1} \sum_{n=1}^N X_n \, dx_n,$ (3.308a)

where \(D_2\) is (Figure 3.10) a regular surface with the area element specified by the bivector \(dS_{nm}\) supported on the closed regular curve that is its boundary \(D_1 \equiv \partial D_2\) along which the displacement is \(dx_n\). Substituting (3.278c) in (3.308a), it follows that the first-order differential, integrated along any closed regular loop, is zero (3.308b):

$0 = \int_{D_1} \sum_{n=1}^N X_n \, dx_n, \quad d\Phi = \sum_{n=1}^N X_n \, dx_n,$ (3.308b, c)

and hence it must be the differential of a function (3.308c).
