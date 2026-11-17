This proves that (problem 195) the cantilever beam will buckle without an axial load (6.127a) corresponding to (6.126b) ≡ (6.127b, c):

```
$T_k(k_c) = 0: \quad \alpha = 0, \quad \beta = -3, \quad k_c = -\frac{3EI}{L^3}, \quad (6.127a-d)$
```

If the spring resilience (6.117a) is (6.127d), The plot of (6.125c) in Panel 6.3a includes the preceding three cases (6.121a-d, 6.122a-e, 6.127a-d) as well as intermediate values, and concerns a cantilever beam. The shape of the elasticity of the buckled, clamped-free beam with translational spring at the free end is given to within a multiplying constant by (6.128b):

```
$D = -C \cot(pL): \quad \zeta_4(x) = C \left[ \cos(px) - 1 + \frac{p x - \sin(px)}{\tan(pL)} \right], \quad (6.128a, b)$
```

that is obtained by substituting (6.128a) in (6.27c); the first line of (6.119) coincides with (6.128a). The same method applies to other cases of support, for example a beam clamped at both ends that is considered next (subsection 6.2.3).

# 6.2.3 Clamped Beam with a Translational Spring at the Middle

Since the beam is clamped at the end $x=0$, the equation of the elastica (6.27c) remains valid. The shape of the elastica is symmetric and thus the slope vanishes at the middle (6.129a) where the translational spring (6.117b) is applied (6.129b):

```
$\zeta'_1\left(\frac{L}{2}\right) = 0, \quad \zeta'''_1\left(\frac{L}{2}\right) + p^2 \zeta'_1\left(\frac{L}{2}\right) = q^3 \zeta_1\left(\frac{L}{2}\right). \quad (6.129a, b)$
```

Substituting the shape of the elastica (6.27c) in the boundary conditions (6.129a, b) leads to the system of equations:

```
\(\begin{bmatrix} -\sin\left(\frac{pL}{2}\right) & \cos\left(\frac{pL}{2}\right) - 1 \\ q^3 \left[ 1 - \cos\left(\frac{pL}{2}\right) \right] & -p^3 + q^3 \left[ \frac{pL}{2} - \sin\left(\frac{pL}{2}\right) \right] \end{bmatrix} \begin{Bmatrix} C \\ D \end{Bmatrix} = 0. \quad (6.130)\)
```

The relation between the critical buckling load and spring resilience is specified by the vanishing of the determinant of the matrix in (6.130), leading to:

```
$p^3 \sin\left(\frac{pL}{2}\right) = q^3 \left[ \frac{pL}{2} \sin\left(\frac{pL}{2}\right) + 2 \cos\left(\frac{pL}{2}\right) - 2 \right]. \quad (6.131)$
```