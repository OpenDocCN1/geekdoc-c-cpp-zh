
substitution of (3.200b, c) in (3.176b) leads to (3.200d), implying:

\frac{\Omega}{Xx-Yy} = \frac{\partial Y/\partial x - \partial X/\partial y}{Xx-Yy} = j(xy): \quad \lambda(xy) = \exp\left\{ \int^{xy} j(u) du \right\}. \quad (3.201a, b)

It has been shown that if (standard LXXI) the inexact (3.177c) differential (3.177a, b) has coefficients satisfying (3.201a), then there exists an integrating factor (3.174b) depending only on the product of variables (3.201b). As an example, the differential (3.202a) has coefficients (3.202b, c) and hence is inexact (3.202d):

y(1+xy)dx + xdy = 0: \quad \{X, Y\} = \left\{ y + xy^2, x \right\}, \quad \Omega = -2xy; \quad (3.202a-d)

since (3.201a) is satisfied by (3.203a) there is (3.201b) an integrating factor (3.203b):

\frac{\Omega}{Xx-Yy} = -\frac{2}{xy} = j(xy): \quad \lambda(xy) = \exp\left\{ -2 \int^{xy} \frac{du}{u} \right\} = \frac{1}{x^2 y^2}. \quad (3.203a, b)

Multiplying the inexact differential (3.202a) by the integrating factor (3.203b) leads to the exact differential (3.204a):

0 = \frac{y(1+xy)dx + xdy}{x^2 y^2} = \frac{dx}{x} + \frac{dx}{x^2 y} + \frac{dy}{xy^2} = d\left( \log x - \frac{1}{xy} \right); \quad C = \log x - \frac{1}{xy}, \quad (3.204a, b)

thus (3.204b) is the general integral of the inexact differential (3.202a).

### 3.8.10 Integrating Factor a Homogeneous Function

Analogous with the first-order homogeneous differential equation, (3.127) is considered an integrating factor depending on the ratio of variables (3.205a) leading to (3.205b, c):

v = \frac{y}{x}: \quad \left\{ \frac{\partial}{\partial x}, \frac{\partial}{\partial y} \right\} = \left\{ \frac{\partial v}{\partial x}, \frac{\partial v}{\partial y} \right\} \frac{d}{dv} = \left\{ -\frac{y}{x^2}, \frac{1}{x} \right\} \frac{d}{dv}; \quad \Omega = \left( \frac{X}{x} + \frac{Yy}{x^2} \right) \frac{d}{dv} [\log[\lambda(v)]]; \quad (3.205a-d)

substituting (3.205b, c) in (3.176b) leads to (3.205d); it follows that if (standard LXXII) the inexact (3.177c) differential (3.177a, b) has coefficients satisfying (3.206a):

\frac{x^2 \Omega}{Xx + Yy} = \frac{x^2}{Xx + Yy} (\frac{\partial Y}{\partial x} - \frac{\partial X}{\partial y}) = k(\frac{y}{x}); \quad \lambda(\frac{y}{x}) = \exp \{ \int^{y/x} k(v) dv \}, (3.206a, b)

there is an integrating factor (3.174) depending only on the ratio of variables (3.206b). As an example, the differential (3.207a) with coefficients (3.207b, c) is inexact (3.207d):

0 = (2x + y) dx + (2y - x) dy: \quad \{X, Y\} = \{2x + y, 2y - x\}, \quad \Omega = -2; (3.207a-d)

the condition (3.206a) is satisfied (3.208a):

\frac{\Omega x^2}{Xx + Yy} = -\frac{x^2}{x^2 + y^2} = -\frac{1}{1 + y^2/x^2} = k(\frac{y}{x}), (3.208a)

\lambda(\frac{y}{x}) = \exp \{ - \int^{y/x} \frac{dv}{1 + v^2} \} = \exp [ - \arctan(\frac{y}{x}) ], (3.208b)

leading to the integrating factor (3.208b), whose differential is:

d\lambda = -\lambda d [ \arctan(\frac{y}{x}) ] = -\lambda \frac{d(y/x)}{1 + y^2/x^2} = \lambda \frac{y dx - x dy}{x^2 + y^2}. (3.208c)

Multiplying the inexact differential (3.207a) by the integrating factor (3.208b) leads to an exact differential:

0 = \lambda [ (2x + y) dx - (x - 2y) dy ] = \lambda (y dx - x dy) + 2\lambda (x dx + y dy) = (x^2 + y^2) d\lambda + \lambda d(x^2 + y^2) = d [ \lambda (x^2 + y^2) ], (3.209)

where (3.208c) was used. Equating the term in square brackets to an arbitrary constant in (3.209) and using (3.208b) it follows that:

x^2 + y^2 = \frac{C}{\lambda} = C \exp [ \arctan(\frac{y}{x}) ], (3.210)

is the general integral (3.210) of the inexact differential (3.207a).

### 3.8.11 Unsymmetric Non-Homogeneous Integrating Factor

As an example of an integrating factor that depends on both variables (unlike subsection 3.8.6 and is neither symmetric (subsections 3.8.8–3.8.9) nor homogeneous (subsection 3.8.10), consider the differential (3.211a) that is inexact for \(a \neq b\) and has an integrating factor (3.211b):

\(0 = ay\,dx + bx\,dy: \qquad \lambda = x^{a-1}y^{b-1}, \qquad (3.211a, b)\)

as follows from their product (3.212a):

\(0 = \lambda(ay\,dx + bx\,dy) = ax^{a-1}y^b\,dx + bx^ay^{b-1}dy = d(x^ay^b): \quad x^ay^b = C, \qquad (3.212a, b)\)

this proves that (3.212b) is the general integral of the inexact differential (3.211a). Replacing \((a, b)\) by \((\alpha, \beta)\), it follows that the inexact differential (3.213a) has integrating factor (3.213b) leading to the general integral (3.213c):

\(0 = \alpha y\,dx + \beta x\,dy, \quad \mu = x^{\alpha-1}y^{\beta-1}, \quad x^\alpha y^\beta = C. \qquad (3.213a-c)\)

The ratio of the integrating factors (3.213b; 3.211b) is (3.214a):

\(\frac{\mu}{\lambda} = x^{\alpha-a}y^{\beta-b}: \quad 0 = (ay\,dx + bx\,dy) + x^{\alpha-a}y^{\beta-b}(\alpha y\,dx + \beta x\,dy), \qquad (3.214a, b)\)

implying that the inexact differential (3.214b) has integrating factor (3.211b) because their product is an exact differential:

\(0 = \lambda\left[(ay\,dx + bx\,dy) + x^{\alpha-a}y^{\beta-b}(\alpha y\,dx + \beta x\,dy)\right] = x^{a-1}y^{b-1}(ay\,dx + bx\,dy) + x^{\alpha-1}y^{\beta-1}(\alpha y\,dx + \beta x\,dy) = d(x^\alpha y^\beta + x^ay^b). \qquad (3.215)\)

It has been proved that the inexact differential (3.214b) has integrating factor (3.211b) leading to the general integral:

\(C = x^\alpha y^\beta + x^ay^b. \qquad (3.216)\)

The integrating factor (3.211b) is:
- (i) symmetric if \(a = b\);
- (ii) homogeneous if \(a - 1 = 1 - b\) or \(a + b = 2\);
- (iii) both (i) and (ii) if \(a = 1 = b\) in which case the integrating factor is unity, and is not needed because the differential is exact.

In the case (i), that includes (iii), the condition (3.217a) leads in (3.211a) to an exact differential (3.217b), whose solution (3.217c):

\(a = b: \quad 0 = a(y\,dx + x\,dy) = d(axy), \quad xy = C, \qquad (3.217a-c)\)

and does not require an integrating factor. In the case (3.217a) the integrating factor (3.211b) simplifies to (3.218a), leading to (3.218b):

```
\lambda = (xy)^b : \quad \lambda(y dx + x dy) = (xy)^b d(xy) = d\left[\frac{(xy)^{b+1}}{a+1}\right], \quad (3.218a, b)
```

that specifies the same general integral as before (3.217c). Five other cases of integrating factors for inexact differentials are considered in the EXAMPLE 10.8.

## 3.9 Existence or Non-Existence of Integrating Factor

In addition to the two cases (i, ii) for a first-order differential in two variables (section 3.8) there is a third case (iii) for three variables, that is non-existence of an integrating factor leading to the Pfaff problems. For a first-order differential in two variables an integrating factor always exists, implying that there are plane curves orthogonal to a continuous vector field specified by the coefficients. For a first-order differential in three variables there are three cases (i–iii). The case (i) is an exact differential if the curl of the vector of coefficients is zero (subsection 3.9.1); in this case the integration is immediate and specifies a family of surfaces orthogonal to the vector field. A family of surfaces orthogonal to the vector field also exists (subsection 3.9.4) in the case (ii), when the differential is inexact and has an integrating factor (subsection 3.9.2); the necessary and sufficient condition of integrability is the Beltrami condition that the vector field of coefficients is orthogonal to its curl (subsection 3.9.3), implying that the tangent curves have no torsion or have zero helicity (subsection 3.9.5).

The simplest Pfaff problem arises in the case (iii) of an inexact differential in three variables for which the vector of coefficients does not satisfy the Beltrami condition (subsection 3.9.6): there is no family of surfaces orthogonal to the vector field, but on any regular surface there is a family of curves orthogonal to the vector field (subsection 3.9.7). The general inexact first-order differential in three variables leads to a general representation of a vector field by three scalar Clebsch potentials (subsection 3.9.8). Two alternative representations exist (subsection 3.9.9): (i) by a different set of three scalar potentials; and (ii) replacing two of the scalar potentials by a vector potential. The work of a three-dimensional force is, in general, (an) inexact first-order differential in three variables without an integrating factor (subsection 3.9.10); it becomes an exact differential in the particular case (b) of a conservative force field that is the gradient of a single scalar potential. The general case (a) leads to the first principle of thermodynamics (subsection 3.9.11); that is, to the existence of entropy, temperature, and internal energy.
