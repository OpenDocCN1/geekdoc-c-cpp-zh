
## TABLE 4.8 Higher Accuracy with Smaller Step Size

| n | θ | x_n = π/20 | cos(x_n) | y_n^(1) | e_n^(1) | y_n^(2) | e_n^(2) |
|---|---|---|---|---|---|---|---|
| 0 | 0° | 0.000 00 | 1.000 00 | 1.000 00 | 1.000 00 | 1.000 00 | 0.000 00 |
| 1 | 9° | 0.157 08 | 0.987 69 | 1.000 00 | 0.012 31 | 1.000 00 | 0.012 31 |
| 2 | 18° | 0.314 16 | 0.951 06 | 0.975 33 | 0.024 27 | 0.975 33 | 0.024 27 |
| 3 | 27° | 0.471 24 | 0.891 01 | 0.925 98 | 0.034 97 | 0.925 98 | 0.034 97 |
| 4 | 36° | 0.628 32 | 0.809 02 | 0.851 96 | 0.042 94 | 0.852 57 | 0.043 55 |
| 5 | 45° | 0.785 40 | 0.707 11 | 0.753 26 | 0.046 15 | 0.756 30 | 0.049 20 |
| 6 | 54° | 0.942 48 | 0.587 79 | 0.629 89 | 0.042 10 | 0.639 02 | 0.051 24 |
| 7 | 63° | 1.099 56 | 0.453 99 | 0.481 85 | 0.027 86 | 0.503 15 | 0.049 16 |
| 8 | 72° | 1.256 64 | 0.309 02 | 0.309 13 | 0.000 11 | 0.351 74 | 0.042 73 |
| 9 | 81° | 1.413 72 | 0.156 43 | 0.111 74 | -0.044 70 | 0.188 45 | 0.032 01 |
| 10 | 90° | 1.570 80 | 0.000 00 | -0.110 33 | -0.110 33 | 0.017 52 | 0.017 52 |

Note: The accuracy of a numerical method improves from a larger (Table 4.7) to a smaller (Table 4.8) step size. The smaller step size requires a larger number of steps to cover the same range and leads to a larger number of computations that requires more digits to preserve accuracy.

do not reproduce accurately the zero at the end point. The second-order approximation may or may not lead to greater accuracy than the first-order approximation. For example, in Table 4.7, with five steps of (4.536e) corresponding to angles of θ = 18°: (i) the first (second-order) approximation (4.533a) [(4.533b)] applies only for n ≥ 2 (n ≥ 4); (ii) thus for n = 1, 2, 3 the error is the same in the first and second approximations; (iii) for n = 4 the first-order approximation is more accurate, because the second-order increases the error; (iv) for n = 5 the second-order approximation reduces the error of the first-order approximation, though both fail to give the exact value zero. In general, a higher-order approximation gives higher accuracy, but this may not be the case at every point from one order of approximation to the next. Similarly, the accuracy improves with smaller step size, for example halving the step size in Table 4.8, this doubles number of steps needed to cover the same interval. The second-order approximation (4.534a) adds a positive term to the first-order approximation (4.534b) and thus does not always improve accuracy. This was already shown with regard to the five steps in Table 4.7 and also applies to the ten steps in Table 4.8; that is, the second-order approximation (4.534a) relative to the first-order approximation (4.533a): (i) degrades the accuracy by a small amount when the first-order approximation is an overestimate for n ≤ 8; (ii) improves the accuracy when the lower order approximation is an underestimate for n ≥ 9.

## NOTE 4.13: Comparison of Truncation and Discretization Errors

The exact analytical solution (4.531c) of the differential equation may be approximated to the lowest (4.537a) [next (4.538a)] order with error (4.537b) [(4.538b)]:

```
$y^{(1)}(nh) = 1 - \frac{\pi^2 h^2}{2} + \delta^{(1)}, \quad \delta^{(1)} = O(h^4), \quad (4.537a, b)$
```

```
$y^{(2)}(nh) = y^{(1)}(nh) + \frac{n^4 h^4}{24} + \delta^{(2)}, \quad \delta^{(2)} = O(h^4). \quad (4.538a, b)$
```

The truncation error (problem 160) of the exact solution is indicated in Table 4.9 for the same steps (4.536a, c, d, e) as the direct numerical solutions of the differential equation with lowest (4.533a, b) [next order (4.534a, b)] accuracy in Table 4.7. The comparison of the approximations to the exact analytical solution (Table 4.9) [with the approximations to the direct numerical solution (Table 4.7)] shows that: (i) the lowest order approximation underestimates (overestimates) the exact value, with a smaller (larger) error; (ii) the second-order correction is positive in both cases, and thus mostly improves (degrades) the accuracy. An approximation, either analytical or numerical, becomes less accurate far from the starting point, and may be unsuitable for large \(x\); this can be avoided by using the periodicity or symmetry properties of the solution (4.535a–c) to map \(x\) back to the range \(0 \le x \le \pi/2\) where accuracy is better. If the solution is not periodic and symmetry properties do not apply, then an asymptotic solution for large \(x\) may be necessary. At a given point \(x\) in general a (\(\alpha\)) numerical approximation of the exact analytical solution of the differential equation is more accurate to the same order than (\(\beta\)) the direct numerical

## TABLE 4.9 Numerical Approximations of the Analytical Solution

| n | \(\theta\) | \(x_n\) | \(\cos(x_n)\) | \(y^{(1)}(x_n)\) | \(\delta_n^{(1)}\) | \(y^{(2)}(x_n)\) | \(\delta_n^{(2)}\) |
|---|---|---|---|---|---|---|---|
| 0 | \(0^\circ\) | 0.000 00 | 1.000 00 | 1.000 00 | 0.000 00 | 1.000 00 | 0.000 00 |
| 1 | \(18^\circ\) | 0.314 16 | 0.951 06 | 0.950 65 | -0.000 41 | 0.951 06 | 0.000 00 |
| 2 | \(36^\circ\) | 0.628 32 | 0.809 02 | 0.802 61 | -0.006 41 | 0.809 10 | 0.000 08 |
| 3 | \(54^\circ\) | 0.942 48 | 0.587 79 | 0.555 87 | -0.031 92 | 0.588 74 | 0.000 96 |
| 4 | \(72^\circ\) | 1.256 64 | 0.309 02 | 0.210 43 | -0.098 59 | 0.314 33 | 0.005 32 |
| 5 | \(90^\circ\) | 1.570 80 | 0.000 00 | -0.233 70 | -0.233 70 | 0.019 97 | 0.019 97 |

Note: An exact analytical solution approximated or truncated numerically (Table 4.9) is generally more accurate than a direct numerical solution of the differential equation (Table 4.7), when compared for the same step size \(h\) and order \(O(h^4)\).

## TABLE 4.10 Numerical Solution versus Truncated Analytical Solution to O(h⁴)

| n | xₙ = nh | yₙ | cos(xₙ) |
|---|---|---|---|
| 0 | x₀ = 0 | y₀ = 1 | cos(0) = 1 |
| 1 | x₁ = h | y₁ = 1 | cos(h) = 1 - h²/2! + h⁴/24 |
| 2 | x₂ = 2h | y₂ = 1 - h² | cos(2h) = 1 - 2h² + 2h⁴/3 |
| 3 | x₃ = 3h | y₃ = 1 - 3h² | cos(3h) = 1 - 9h²/2 + 81h⁴/24 |
| 4 | x₄ = 4h | y₄ = 1 - 6h² + h⁴ | cos(4h) = 1 - 8h² + 32h⁴/3 |

Note: Comparison of analytical formulas for the first five steps (i): O(h⁴); (ii) truncated finite difference approximation that involves terms up to O(h⁴); (iii) truncation at the same order of the exact power series solution.

solution of the differential equation. Thus: (i) the numerical approximation of the exact analytical solution (α) is preferable if it is available; (ii) if the former (α) is not available then a direct numerical solution (β) must be used. Table 4.10 compares for the first five points: (i) the numerical solution (4.534a) that involves only terms to O(h⁴); (ii) the first three terms (4.538a) of the exact analytical solution that is truncated at the same O(h⁴). The higher accuracy of the (ii) truncated analytical solution versus (i) the numerical approximation involves algebraic coefficients that are less simple.

## Conclusion 4

The integral curves of the first-order differential equation, with a singularity of first degree, represent (i) the paths in a plane motion, in the neighborhood of a stagnation point of first degree or (ii) the trajectories resulting from the composition of two identical orthogonal generalized oscillators (Table 4.1). There are three cases (i–ii) and seven sub-cases (I–VII) as follows (Figure 4.1): (i) for critically damped oscillators, or paths with one principal line, the singularity is (I) an inflexion point (a); (ii) for oscillators with over-critical damping, or paths with two principal lines, the singularity may be a (II) nodal point (b), a (III) focus (c), a (IV) simple point (d) or (V) a saddle-point (e); (iii) for oscillators with no (sub-critical) damping or imaginary principal lines, the singularity is (VI) a center (f) [(VII) an asymptotic point (g)]. The composition of two harmonic oscillators leads to a path (Figure 4.2) that is: (i) a straight line if they are in phase (a); (ii) an ellipse if they are out-of-phase (b); (iii) in all other cases (c) of intermediate phase the ellipse has rotated axis (Figure 4.3). The parametric resonance applies to a harmonic oscillator with vibrating support (Figure 4.4), such as the small oscillations of a pendulum whose suspension point oscillates vertically (Figure 4.6). The parametric resonance (Figure 4.5): (i) occurs for excitation frequency in a narrow range around the frequency of the first harmonic and its submultiples (a) with decreasing amplitude; (ii/iii) in the presence of damping the range of excitation frequencies is narrower (b) and there is an increasing threshold amplitude of excitation (c). The parametric resonance (Table 4.2) is distinct from ordinary resonance either linear (Table 4.3) or non-linear (Table 4.4).

A non-linear restoring force (Figure 4.7) associated with a potential (a), in the absence of damping and forcing, leads (b) either to closed limit cycles or open paths. For example, (Figure 4.8a) the hard spring (b) has limit cycles only (c), whereas the soft spring (d) has limit cycles (open paths) between (outside) the (e) separatrices. The soft or hard spring (Figure 4.8) corresponds to a cubic term in the non-linear restoring force, and to a quartic term in the potential, preserving the equilibrium at the origin (Figure 4.9b); a quadratic term in the non-linear restoring force corresponds to a cubic term in the potential (Figure 4.9a) and the inflexion at the origin shifts the average position towards the lower potential. For a damped (Figure 4.10) non-linear oscillator forced close to the natural frequency or half of it, there is non-linear resonance at the natural frequency with amplitude increasing towards higher frequencies as the amplitude of forcing increases (a–c); if the forcing amplitude exceeds a threshold there are amplitude jumps and a hysteresis loop (d). In the case of forcing at the first (second) harmonic [Figure 4.14 (4.15)] the non-linear resonance at the natural frequency may have amplitude jumps (thresholds) as well as frequency ranges of suppression of oscillations. The limit cycle (Figure 4.10d) described in opposite directions either extracts (or provides) oscillation. An example of a limit cycle with growing oscillation is the “flutter” of a control surface of an aircraft (Figure 4.11a) subject to non-linear aerodynamic forces. The oscillation grows until the control surface hits the bump stops with loss of control, structural damage, or both. The flutter may be avoided by reducing the aerodynamic forces by flying at lower speed, thereby reducing (dotted line) the flight envelope (solid line) of the aircraft in terms of accessible combinations of velocity v and altitude z. The “breaking wave” sequence (Figure 4.10a–d) of non-linear resonance is analogous to water waves (Figure 4.12): (a) in the deep ocean the waves are linear because their amplitude is small compared with the depth; (b) when approaching a sloping beach the amplitude is no longer small compared with depth, and the waves steepen and break. Another example of non-linear wave is (Figure 4.13) a sound wave of large amplitude in a compressible medium: (a) the wave speed is larger (smaller) in the compression (rarefactions) phase; (b) thus the compression front advances relative to the lagging rarefaction tail until a shock wave forms.
