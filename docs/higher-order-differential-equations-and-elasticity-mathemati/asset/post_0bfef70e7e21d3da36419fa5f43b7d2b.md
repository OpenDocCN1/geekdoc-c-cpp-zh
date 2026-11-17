
![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_126_0.png)

FIGURE 6.1 The bending moment on a beam can be due to transverse forces (c), and bending is opposed (facilitated) by axial traction (a) [compression (b)]. The shape of the elastica is determined by the balance (d) of the transverse force and tangential tension. The transverse component of the tangential tension is negligible (not negligible) for linear (non-linear) bending with (large) shape (e).

The simplest case of curvature is (Figure 6.2 a) a circle of radius R that multiplied by the angle \(\theta\) specifies (6.3a) the arc length \(s\), leading to (6.3b):

```
\(s = R\theta: R = \frac{d\theta}{ds}; k = \frac{1}{R} = \frac{d\theta}{ds} = \frac{dx}{ds}\frac{d\theta}{dx} = [1 + \zeta'^2]^{-1/2} \frac{d}{dx} (arctan \zeta') = \zeta'' [1 + \zeta'^2]^{-3/2},\)
(6.3a-c)
```

in the case of an arbitrary curve (Figure 6.2b), like the elastica (6.1a), the radius of curvature is not constant (6.3a) as for the circle (Figure 6.2a); the local radius of curvature for an arbitrary curve varies along its length and is determined at each point by the radius of the curve that most closely approximates the curve (subsection II.6.4.1). Substitution of (6.1b) in (6.3b) leads to (6.3c) that specifies (II.6.97a, b) ≡ (6.4a) the radius of curvature R, and its inverse, that is, the curvature k:

```
k = \frac{1}{R} = \zeta''[1 + \tau'^2]^{-3/2} = \{ \zeta'[1 + \tau'^2]^{-1/2} \}'. \quad (6.4a, b)
```

It has been shown that (problem 178) the elastica (6.1a) has slope (6.1b) and arc length (6.1c) leading to: (i) the horizontal (6.2a) (vertical (6.2b) components of a tangent vector such as: (i) the tension; and (ii) the curvature and radius of curvature (6.4a, b) ≡ (II.6.97a, b).

### 6.1.2 Stiff Beam under Traction/Compression

The transverse force F and tangential tension T cause (Figure 6.1d) a bending moment M given (Figure 6.1o) by (6.5a):

```
0 = dM + (F + T_y) \, ds, \quad F + T_y = - \frac{dM}{ds} = - [1 + \tau'^2]^{-1/2} M', \quad (6.5a-c)
```

that is equivalent to (6.5b) where (6.1c) prime denotes derivative (6.1b) \(\equiv\) (6.5c) with regard to x. The bending moment (chapter III.4) is equal (III.4.4b) \(\equiv\) (6.6a) to the product of the Young modulus E of the material, by the inertia moment I of the cross-section, by the curvature (6.4a) of the neutral line or elastica:

\(M(x)=-Ek, \quad \frac{d}{ds}(Ek)-T_y=F, \quad f=F'=\frac{d}{dx}\frac{d}{ds}(Ek)-T'_y, \quad (6.6a-d)\)

leading: (i) to (6.6b) for the transverse force; and (ii) to (6.6d) for the **shear stress** defined by (6.6c) as the transverse force per unit undeflected length. Substituting (6.2b) and (6.4a) in (6.6b) [(6.6d)] it follows that (problem 179) the transverse force (shear stress) is related to the shape of the elastica by (6.7) [(6.8)]:

\(F=|1+\zeta'^2|^{-1/2}\left[EI\zeta''|1+\zeta'^2|^{-3/2}\right]'-T\zeta'|1+\zeta'^2|^{-1/2}, \quad (6.7)\)

\(f=\left\{\left(1+\zeta'^2\right)^{-1/2}\left[EI\zeta''|1+\zeta'^2|^{-3/2}\right]'\right\}'- \left[T\zeta'|1+\zeta'^2|^{-1/2}\right]', \quad (6.8)\)

where: (i) T is the tangential tension; (ii) the product of the **Young modulus** of the material by the **moment of inertia** of the cross-section (6.9b) defines the **bending stiffness** (6.9a):

\(B(x)=E(x)I(x), \qquad I(x)=\int Ay^2dS; \quad (6.9a, b)\)

(iii) the bending stiffness (6.9a) may vary along the length of the beam due to non-uniformity of the material or variations of cross-section. **A uniform beam** has: (i) uniform axial tension (6.10a), and (ii) constant bending stiffness (6.10b). A constant (6.10b) bending stiffness (6.9a) applies to: (ii-a) a homogeneous beam E = const with uniform cross-section I = const; (ii-b) an inhomogeneous beam whose Young modulus varies along the length inversely to the moment of inertia of the cross-section (6.9a). The **buckling parameter** p in (6.10c) has the dimensions of inverse length:

\(T=const., \quad EI=const: \qquad p^2=-\frac{T}{EI}, \quad (6.10a-c)\)

is real \(p^2 > 0\) (imaginary \(p^2 < 0\)) for compression T < 0 (traction T > 0) and is constant for a uniform beam (6.10a, b). The buckling parameter (6.10c) for (problem 180) a uniform beam (6.10a, b) appears in the transverse force (6.11a–c) [shear stress (6.12a–c]):

\(\frac{F}{EI} = |1+\zeta'^2|^{-1/2} \left[ \zeta'' |1+\zeta'^2|^{-3/2} \right]' + p^2 \zeta' |1+\zeta'^2|^{-1/2}\)
\(= |1+\zeta'^2|^{-1/2} k' + p^2 \eta |1+\zeta'^2|^{-1/2} \eta'' + p^2 \eta,\)
(6.11a-c)

\(\frac{f}{EI} = \left\{ \left[ |1+\zeta'^2|^{-1/2} \left[ \zeta'' |1+\zeta'^2|^{-3/2} \right] \right]' + p^2 \zeta' |1+\zeta'^2|^{-3/2} \right\}'\)
\(= \left[ |1+\zeta'^2|^{-1/2} k' \right]' + p^2 \eta'' = \left[ |1+\zeta'^2|^{-1/2} \eta'' \right]' + p^2 \eta'',\)
(6.12a-c)

that have: (i) all terms non-linear in the slope (6.1b) of the elastica (6.1a); (ii) same terms linear using as variable the sine of the angle of inclination (6.2b) \(\equiv\) (6.13a):

\(\eta = \zeta' |1+\zeta'^2|^{-1/2} = \sin \theta = \frac{dy}{ds}; \quad k = \eta' \quad (6.13a, b)\)

(iii) the curvature (6.4a) is (6.4b) the derivative (6.13b) of (6.13a), that is, a non-linear function of the slope. Thus, the equation of the elastica for the transverse force (shear stress) is: (i) of the fourth (third) order in terms of the shape of the elastica (6.1a) and has all terms non-linear in (6.11a) [6.12a]); (ii) of the third (second) order (6.11c) [(6.12c)] involving some terms linear in an auxiliary variable, namely, the sine of the angle of inclination (6.13a), whose derivative (6.13b) is the curvature (6.4a) \(\equiv\) (6.4b). Thus the non-linearity does not lie entirely in the auxiliary variable (6.13a). The linear (non-linear) cases of small (large) slope are considered next [subsection 6.1.3 (6.14)].

### 6.1.3 Linear Bending for Small Slope

The linear bending corresponds to small slope (6.14a) in which case (problem 181): (i) the angle of inclination (6.1b; 6.13a) [curvature (6.4a)] of the elastica simplify to (6.14b) [(6.14c)] leading to the bending moment (6.14d); (ii) the transverse force (6.7) [shear stress (6.8)] simplify to (6.14e) [(6.14f)]:

\(\zeta'^2 << 1: \quad \eta = \zeta' = \theta, \quad k = \zeta'', \quad M = -EI\zeta'',\)
\(F = (EI\zeta'')' - T\zeta', \quad f = (EI\zeta'')'' - (T\zeta')'.\)
(6.14a-f)

In the case of the linear deflection (6.14a) = (6.15a) of a uniform beam (6.10a, b) = (6.15b, c) the transverse force (shear stress) simplify further to (6.15d) [(6.15e)]:

\(\zeta'^2 << 1; EI = const, T = const: F = EI\zeta'' - T\zeta', f = EI\zeta''' - T\zeta''.\) (6.15a-e)

The beam is elastically stable (unstable) if there is no (there is) deflection in the absence of shear stress. For a uniform beam (6.10a, b) in the absence of shear stress \(f = 0\) instability is possible only if the buckling parameter is positive \(p^2 > 0\) in (6.12c), that is under compression \(T < 0\), corresponding to (6.16a, b) and leading to (6.16c) for the shape of the elastica:

\(T = -|T|: p^2 = -\frac{|T|}{EI}, \zeta'''' + p^2\zeta'' = 0.\) (6.16a-c)

The linear homogeneous differential equation (6.16c) with constant coefficients (6.16b) = (6.17a) is specified by the characteristic polynomial (6.17b):

\(p^2 = const: 0 = \left(\frac{d^4}{dx^4} + p^2 \frac{d^2}{dx^2}\right)(\zeta)(x) = \left\{\frac{d^2}{dx^2}\left(\frac{d}{dx} - ip\right)\left(\frac{d}{dx} + ip\right)\right\}\zeta(x),\) (6.17a, b)

that has a double root zero and simple roots \(\pm ip\), so that the general integral is:

\(\zeta(x) = A + Bx + C\cos(px) + D\sin(px),\) (6.18)

where \(A, B, C, D\) are arbitrary constants of integration. Thus (problem 182) the *linear buckling* of a beam occurs for the lowest value of the buckling parameter (6.16b) for the solution (6.18) of the equation (6.16c) of the elastica is non-zero, corresponding to the *critical buckling load*. An intermediate case between the exact non-linear (linear) theory of buckling [subsection 6.1.2 (6.13)] is the lowest-order non-linear approximation (subsection 6.1.4).

### 6.1.4 Non-Linear Buckling with Large Slope

In the linear (non-linear) case of small (large) slope without forcing, the elastica satisfies a linear (non-linear) differential equation with constant coefficients of order four (6.16c) for the transverse displacement [order three (6.12c) = (6.19b) for the sine of the angle of inclination (6.13a) = (6.19a) that is a non-linear variable]:

\(\zeta' = \eta|1-\eta^2|^{-1/2}: \left\{|1-\eta^2|^{1/2}\eta'\right\}' + p^2\eta = 0.\) (6.19a, b)
