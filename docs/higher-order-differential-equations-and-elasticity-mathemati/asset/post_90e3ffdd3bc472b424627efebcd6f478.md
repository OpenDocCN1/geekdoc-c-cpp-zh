
namely the buckling parameter (6.10c) and the *rotational resilience parameter* (6.155a) defined as the ratio of the resilience of the rotary spring to the bending stiffness; both have the dimensions of inverse length.

### 6.2.7 Rotary Spring at the Free End of a Cantilever Beam

The shape of the elastica (6.18) for a beam clamped (6.26a, b) at x = 0 is (6.27c). Substituting the shape (6.27c) of the elastica in the boundary conditions (6.155b, c) leads to the system of equations:

```
\(\begin{bmatrix} p^2 \cos(pL) + p\bar{q} \sin(pL) & p^2 \sin(pL) - p\bar{q} \cos(pL) + p\bar{q} \\ 0 & 1 \end{bmatrix} \begin{bmatrix} C \\ D \end{bmatrix} = 0.\)
```

The vanishing of the determinant of the matrix in (6.156) specifies the relation between the critical buckling load and resilience of the rotary spring:

```
\(p \cos(pL) = -\bar{q} \sin(pL).\)
```

In the absence of spring \(\bar{q}=0\), this leads to the same critical buckling load (6.121a–d) as before. The critical buckling load (6.121d) is multiplied by four to (6.158a) as for a free pinned beam (6.158c) by choosing (6.158c):

```
\(T_1(\bar{k}_s) = -\pi^2 \frac{EI}{L^2} = 4T_1(0) = T_3(0); \quad pL=\pi; \quad \bar{q}=\infty; \quad \bar{k}_s=\infty,\)
```

this would require (6.155a) an infinite (6.158d) resilience (6.158e) of the rotary spring. The critical buckling load (6.121d) is divided by four (6.159a) for (6.159b):

```
\(T_1(\bar{k}_s) = -\frac{\pi^2 EI}{16L^2}, \quad pL=\frac{\pi}{4}; \quad \bar{q}=-p=-\frac{\pi}{4L}, \quad \bar{k}_s=\frac{\pi EI}{4L},\)
```

this corresponds (6.155a) to (6.155d) the resilience (6.155e) of the rotary spring. The (problem 200) relation (6.157) between the critical buckling load (6.125a) and the resilience (6.155a) of the rotary spring (6.160a) is (6.160b):

```
\(\bar{\beta} \equiv \bar{q}L = \frac{\bar{k}L}{EI}; \qquad \bar{\beta} = -\alpha \cot \alpha.\)
```

The buckling in the absence of an axial load (6.161b) occurs (6.161a) for the resilience (6.161c) of the rotary spring:

```
lim_{α→0} β̄ = lim_{α→0} -α / tan α = -1: T_4(k̄_c) = 0, k̄_c = -EI / L. (6.161a-c)
```

The relation (6.160b) between the critical buckling load (6.125a) and resilience of the spring (6.160a) is plotted in Panel 6.34, including the cases (6.158a–d, 6.159a–d). The shape of the elastica of the buckled clamped-free beam with a rotary spring at the free end is given to within a multiplying constant by (6.162b):

```
D=0: ζ_t(x) = C [cos(px) - 1], (6.162a, b)
```

that is obtained by substituting (6.162a) in (6.27c); the second line of (6.156) coincides with (6.162a).

### 6.2.8 Rotary Spring at the Middle of a Clamped Beam

The rotary spring can cause a skew-symmetry that breaks the symmetry of the shape of the elastica of the buckled beam. Thus the shape of the elastica is given: (i) in the lower half by (6.27c) ≡ (6.163a) that meets the boundary condition (6.26a, b) of clamping at x = 0:

```
ζ_t(x) = { A[1 - cos(px)] + D[sin(px) - px] if 0 ≤ x ≤ L/2; B[1 - cos[p(L-x)]] + C[sin[p(L-x)] - p(L-x)] if L/2 ≤ x ≤ L, (6.163a, b)
```

and (ii) in the upper half by (6.163b) that replaces x by L - x to satisfy the clamping condition at x = L. At the matching point in the middle x = L/2: (i) the displacement and slope are continuous (6.152a, b); (ii) since there is no transverse force the third derivative is also continuous (6.164a); and (iv) the bending moment has a jump (6.164b) due to the rotary spring:

```
ζ''_m(L/2 - 0) = ζ''_m(L/2 + 0), ζ''_m(L/2 + 0) - ζ''_m(L/2 - 0) = \bar{q} ζ(L/2). (6.164a, b)
```

Substituting (6.163a, b) in the matching conditions (6.152a, b; 6.164a, b) leads to:

```
\begin{vmatrix}
1-\cos(\frac{pL}{2}) & \cos(\frac{pL}{2})-1 & \frac{pL}{2}-\sin(\frac{pL}{2}) & \sin(\frac{pL}{2})-\frac{pL}{2} \\
p\sin(\frac{pL}{2}) & -p\sin(\frac{pL}{2}) & -p-p\cos(\frac{pL}{2}) & -p+p\cos(\frac{pL}{2}) \\
-\sin(\frac{pL}{2}) & \sin(\frac{pL}{2}) & \cos(\frac{pL}{2}) & -\cos(\frac{pL}{2}) \\
p^2\cos(\frac{pL}{2})+p\bar{q}\sin(\frac{pL}{2}) & -p^2\cos(\frac{pL}{2}) & p^2\sin(\frac{pL}{2}) & -p^2\sin(\frac{pL}{2})-p\bar{q}+p\bar{q}\cos(\frac{pL}{2})
\end{vmatrix}
\begin{vmatrix} A \\ B \\ C \\ D \end{vmatrix} = 0, \quad (6.165)
```

The relation (problem 201) between the critical buckling load (6.125a) and the resilience of the rotary spring (6.160a) is specified for the clamped-clamped beam by the vanishing of the determinant of the matrix (6.165). The shape of the elastica of a buckled clamped-clamped beam with a rotary spring in the middle is given to within a multiplying constant by (6.163a, b), where all four constants of integration can be expressed in terms of one of them using (6.165).

### 6.2.9 Pinned Beam with Rotary Spring at the Middle

The symmetry under buckling is again violated by the skew-symmetry of the rotary spring, and the shape of the elastica is given: (i) in the lower half by (6.141) \(\equiv\) (6.166a) that meets the pinning boundary conditions at \(x = 0\):

```
\zeta_3(x) = \begin{cases} Bx + D\sin(px) & \text{if } 0 \le x \le \frac{L}{2} \\ A(L-x) + C\sin[p(L-x)] & \text{if } \frac{L}{2} \le x \le L, \end{cases} \quad (6.166a, b)
```

and (ii) in the upper half (6.166b) substituting \(x\) by \(L - x\). Substituting the shape of the elastica (6.166a, b) in the matching conditions (6.152a, b; 6.164a, b) leads to the system of equations:

```
\begin{vmatrix}
-\frac{L}{2} & \frac{L}{2} & -\sin(\frac{pL}{2}) & \sin(\frac{pL}{2}) \\
1 & 1 & -p\cos(\frac{pL}{2}) & p\cos(\frac{pL}{2}) \\
0 & 0 & -\cos(\frac{pL}{2}) & \cos(\frac{pL}{2}) \\
0 & -\bar{q} & p^2\sin(\frac{pL}{2}) & -p^2\sin(\frac{pL}{2})-p\bar{q}\cos(\frac{pL}{2})
\end{vmatrix}
\begin{vmatrix} A \\ B \\ C \\ D \end{vmatrix} = 0, \quad (6.167)
```

The relation (problem 202) between the critical buckling load (6.125a) and resilience of the rotary spring (6.160a) is specified for the pinned-pinned beam by the vanishing of the determinant of the matrix in (6.167). The shape of the elastica of a buckled pinned-pinned beam with a rotary spring in the middle is given to within a multiplying constant by (6.166a, b) where the four constants of integration can be expressed in terms of one of them using (6.167).

### 6.2.10 Clamped-Pinned Beam with a Rotary Spring

The shape of the elastica is not symmetric because: (i) the clamping and pinning boundary conditions are distinct and lead to an unsymmetric shape of the elastica; and (ii) the rotary spring in the middle violates symmetry by adding skew-symmetry. The shape of the elastica is given by (6.151a) in the lower and (6.151b) in the upper half. The matching conditions at the location x = L/2 of the rotary spring are (6.152a, b; 6.164a, b). Substituting the former (6.151a, b) in the latter (6.152a, b; 6.164a, b) leads to the system of equations:

```
\begin{bmatrix}
1 - \cos(pL/2) & -L/2 & -\sin(pL/2) & \sin(pL/2) - pL/2 \\
p \sin(pL/2) & 1 & -p \cos(pL/2) & -p + p \cos(pL/2) \\
-\sin(pL/2) & 0 & \cos(pL/2) & -\cos(pL/2) \\
-p^2 \cos(pL/2) & \bar{q} & -p^2 \sin(pL/2) & -p \bar{q} \cos(pL/2)
\end{bmatrix}
\begin{bmatrix} A \\ B \\ C \\ D \end{bmatrix} = 0,
\quad (6.168)
```

The relation (problem 203) between the critical buckling load (6.125a) and the resilience of the rotary spring (6.160a) for a clamped-pinned beam is specified by the roots of the determinant of the matrix (6.168). The shape of the elastica of a buckling clamped-pinned beam with a rotary spring at the middle is given to within a multiplying constant by (6.151a, b) where the four constants of integration can be expressed in terms of one of them using (6.168).

### 6.2.11 Combinations of Four Supports and Two Types of Springs

The effect of a translational (rotary) spring on the buckling of a beam [subsections 6.2.1(6.2.6)] has been considered for the four classical combinations of support: (i) clamped-free [subsection 6.2.2. (6.2.7)]; (ii) clamped-clamped [subsection 6.2.3 (6.2.8)]; (iii) pinned-pinned [subsection 6.2.4 (6.2.9)]; and (iv) clamped-pinned [subsection 6.2.5 (6.2.10)]. The spring was placed at the tip in the case (i) and at the middle in the remaining cases (iii-iv). For each
