
## 6.3.2 Biquadratic Differential Equation with Constant Coefficients

It has been shown that (problem 209) the linear (6.190a) displacement of a uniform beam (6.191a-c) under axial tension (6.192a-c) and supported on linear springs (6.193a-c) is specified (problem 209) in the absence of shear stress (6.195a) by a linear unforced fourth-order differential equation with constant coefficients (6.195b):

$f(x) = 0: \left\{ P_4 \left( \frac{d}{dx} \right) \right\} \zeta(x) = 0: \quad P_4(D) = D^4 - p^2 \text{sgn}(T) D^2 + r^4 \text{sgn}(k'), \quad (6.195a-c)$

whose characteristic polynomial (6.195c) = (6.196a) = (6.196b):

$P_4(D) = (D^2 - b_+)(D^2 - b_-) = (D - a_{++})(D - a_{+-})(D - a_{-+})(D - a_{--}), \quad (6.196a, b)$

has roots specified by (6.197a, b):

$2b_{\pm} = p^2 \text{sgn}(T) \pm \sqrt{p^4 - 4r^4 \text{sgn}(k')}, \quad a_{\pm\pm} = \pm \sqrt{b_{\pm}}. \quad (6.197a, b)$

The general integral of (6.195a, b) is:

$\zeta(x) = A \exp(a_{++}x) + B \exp(a_{+-}x) + C \exp(a_{-+}x) + D \exp(a_{--}x), \quad (6.198)$

where (A, B, C, D) are arbitrary constants determined by boundary conditions and the roots (6.196a, b) are assumed to be distinct; the case of coincident roots requires modification (subsections 1.3.6-1.3.10). A pinned beam is chosen as the detailed example (subsections 6.2.3-6.2.11) followed by extension to the other three classical combinations of supports as boundary conditions (subsections 6.2.12-6.2.13). The roots (6.196a, b) lead to ten cases I-X of solution (Table 6.5). The first (second) case I (II) without spring and with compression (traction) leads to buckling (subsection 6.1.6) [excludes any deflection (subsection 6.3.3.3)].

## 6.3.3 Beam under Traction without Spring Support

A beam (problem 210) without spring support (6.199a) under an axial traction (6.199b) has no deflection (6.199d) in the absence of shear stresses (6.199c):

II: \( k' = 0, \quad T > 0, \quad f(x) = 0: \quad \zeta_{II}(x) = 0. \quad (6.199a-d) \)

This is physically obvious because tractions straighten the beam. It can be proved mathematically from (6.195a–b) ≡ (6.200a–c):

```
r = 0, sgn(T) = 1: \quad 0 = \zeta'''' - \frac{|T|}{EI}\zeta'' = \zeta'''' - p^2 \zeta'', \quad (6.200a-c)
```

```
P_1(D) = D^2 (D^2 - p^2): \quad \{b_+, b_-\} = \{p^2, 0\}, \quad \{a_{x+}, a_{x-}\} = \{\pm p, 0\}, \quad (6.200d-f)
```

so that the characteristic polynomial (6.195c) ≡ (6.196a, b) ≡ (6.200d) has double roots (6.197a, b) ≡ (6.200e, f) that are real and symmetric. The corresponding general integral for the displacement is:

```
\zeta_{II}(x) = A + Bx + C \cosh(px) + D \sinh(px), \quad (6.201)
```

that is similar to the buckling case (6.18), replacing circular with hyperbolic functions; the replacement of oscillatory by monotonic functions excludes buckling as shown next. The pinning boundary conditions (6.36a, b) ≡ (6.202a, c) at the first support lead to (6.202b, d):

```
0 = \zeta_{II}(0) = A + C; \quad 0 = \zeta''_{II}(0) = C: \quad \zeta_{II}(x) = Bx + D \sinh(px). \quad (6.202a-e)
```

and the corresponding shape of the elastica (6.202e) is similar to (6.37c), replacing circular by hyperbolic functions. The pinned boundary conditions at the second support (6.36c, d) ≡ (6.203b, c) lead to (6.202d, e):

```
p \neq 0: \quad 0 = \zeta''_{II}(L) = p^2 D \sinh(pL), \quad 0 = \zeta_{II}(L) = BL: \quad B = 0 = D, \quad \zeta_{II}(x) = 0, \quad (6.203a-h)
```

that for (6.203a) imply (6.203e; f, g) and hence no deflection (6.203h) ≡ (6.199d). A similar conclusion of absence of deflection can be expected in the case III without axial tension and with attractive spring (subsection 6.3.4).

## 6.3.4 Bar Continuously Supported on Attractive Springs

A bar, that is a beam without axial tension (6.204a), supported along its entire length (problem 211) by linear attractive springs (6.204b) does not deflect (6.204d) in the absence of shear stresses (6.204c):

```
III: \quad T = 0, \quad k' > 0, \quad f(x) = 0: \quad \zeta_{III}(x) = 0. \quad (6.204a-d)
```

Again, this is physically obvious because the attractive springs keep the bar in the undeflected position. It can be proved mathematically from (6.195a) that in this case (6.195a-c) \(\equiv\) (6.205a-c):

```
p = 0, \text{sgn}(k') = 1: \quad 0 = \zeta'''' + \frac{|k'|}{EI} \zeta = \zeta'''' + r^4 \zeta, \quad (6.205a-c)
```

```
P_4(D) = D^4 + r^4: \quad b_\pm = \sqrt{-r^4} = \pm i r^2, \quad a_{\pm\pm} = r \frac{\mp 1 \pm i}{\sqrt{2}}, \quad (6.205d-f)
```

so that the characteristic polynomial (6.195c) \(\equiv\) (6.196a, b) \(\equiv\) (6.205d) has roots (6.197a, b) \(\equiv\) (6.205c, e) where the square (quartic) roots (L10.38b) \(\equiv\) (6.206a-c) of -1 were used:

```
-1 = e^{\pm i\pi}, \quad \sqrt[4]{-1} = \pm i = e^{\pm i\pi/2} = e^{i\pi/2+i2\pi k}, \quad (6.206a, b)
```

```
\sqrt[4]{-1} = \sqrt{\mp i} = e^{\pm i\pi/4}, e^{i\pi/4+i\pi} = \frac{\pm 1 \pm i}{\sqrt{2}}. \quad (6.206c)
```

The general integral for the displacement is:

```
\bar{r} \equiv \frac{r}{\sqrt{2}}: \quad \zeta_{III}(x) = e^{\bar{r}x} [A \cos(\bar{r}x) + B \sin(\bar{r}x)] + e^{-\bar{r}x} [C \cos(\bar{r}x) + D \sin(\bar{r}x)]. \quad (6.207)
```

The pinning boundary conditions at the first support (6.36a, b) \(\equiv\) (6.208a, c) lead to (6.208b, d):

```
0 = \zeta_{III}(0) = A + C; \quad 0 = \zeta''_{III}(0) = 2\bar{r}^2(B - D):
\zeta_{III}(x) = 2A \cos(\bar{r}x)\sinh(\bar{r}x) + 2B \sin(\bar{r}x)\cosh(\bar{r}x), \quad (6.208a-e)
```

substitution of (6.208a, b) in (6.207) specifies the displacement (6.208e). When substituting (6.207) in (6.208b) were used:

```
\left[ e^{\pm \bar{r}x} \cos(\bar{r}x) \right]'' = \mp 2\bar{r}^2 e^{\pm \bar{r}x} \sin(\bar{r}x), \quad (6.209a)
```

```
\left[ e^{\pm \bar{r}x} \sin(\bar{r}x) \right]'' = \pm 2\bar{r}^2 e^{\pm \bar{r}x} \cos(\bar{r}x). \quad (6.209b)
```

The pinning boundary conditions at the other end (6.36c, d) ≡ (6.210a, b) lead to (6.210c):

```
$\zeta_{III}(L) = 0 = \zeta''_{III}(L): \begin{bmatrix} \cos(\bar{r}L)\sinh(\bar{r}L) & \sin(\bar{r}L)\cosh(\bar{r}L) \\ -\sin(\bar{r}L)\cosh(\bar{r}L) & \cos(\bar{r}L)\sinh(\bar{r}L) \end{bmatrix} \begin{Bmatrix} A \\ B \end{Bmatrix} = 0, \quad (6.210a-c)$
```

where were used:

```
$\left[\cos(\bar{r}x)\sinh(\bar{r}x)\right]'' = -2\bar{r}^2\sin(\bar{r}x)\cosh(\bar{r}x), \quad (6.211a)$
```

```
$\left[\sin(\bar{r}x)\cosh(\bar{r}x)\right]'' = 2\bar{r}^2\cos(\bar{r}x)\sinh(\bar{r}x). \quad (6.211b)$
```

The determinant of the matrix in (6.210c) is given by:

```
$E_{III} = \cos^2(\bar{r}L)\sinh^2(\bar{r}L) + \sin^2(\bar{r}L)\cosh^2(\bar{r}L) \\ = \sin^2(\bar{r}L) + \sin^2(\bar{r}L)[\cosh^2(\bar{r}L) - \sinh^2(\bar{r}L)] \\ = \sin^2(\bar{r}L) + \sin^2(\bar{r}L), \quad (6.212)$
```

that cannot vanish (6.213b) for (6.213a):

```
$r \neq 0: \quad E_{III} \neq 0, \quad A=0=B, \quad \zeta_{III}(x) = 0, \quad (6.213a-e)$
```

and hence (6.210c) implies (6.213c, d) and by (6.208e) zero displacement (6.213e) ≡ (6.204d). This conclusion will change in the case IV a bar supported on repulsive springs (subsection 6.3.5) that push it away from the undeflected position.

## 6.3.5 Bar Supported on Translational Repulsive Springs

In this case IV still in the absence of axial tension (6.204a) ≡ (6.214a), changing attractive (6.204d) to repulsive (6.214b) springs leads (6.214c, d) to different roots (6.197a, b) ≡ repulsive: (6.214f, g) of the characteristic polynomial (6.195c) ≡ (6.196a, b) ≡ (6.214e):

```
IV: \( T=0, \quad k' < 0: \quad 0 = \zeta'''' - \frac{|k'|}{EI}\zeta = \zeta'''' - r^4\zeta, \quad (6.214a-d) \)
```

```
\( P_4(D) = D^4 - r^4: \quad b_\pm = \sqrt{r^4} = \pm r^2, \quad a_{\pm\pm} = \pm r, \pm ir, \quad (6.214e-g) \)
```

and the corresponding deflection (6.215) is:

\(\zeta_{IV}(x) = A \cos(rx) + B \sin(rx) + C \cosh(rx) + D \sinh(rx). \quad (6.215)\)

The pinned boundary conditions at the first end (6.36a, b) = (6.216a, c) lead to (6.216b, d) and hence (6.216e, f):

\(0 = \zeta_{IV}(0) = A + C, \quad 0 = \zeta''_{IV}(0) = r^2(C - A):\)
\(A = 0 = C, \quad \zeta_{IV}(x) = B \sin(rx) + D \sinh(rx), \quad (6.216a-g)\)

that simplifies (6.215) to (6.216g). The pinned boundary conditions at the other end (6.36c, d) \(\equiv\) (6.217a, b) lead to (6.217c):

\(\zeta_{IV}(L) = 0 = \zeta''_{IV}(L): \begin{bmatrix} \sin(rL) & \sinh(rL) \\ -\sin(rL) & \sinh(rL) \end{bmatrix} \begin{Bmatrix} B \\ D \end{Bmatrix} = 0. \quad (6.217a-c)\)

A non-trivial solution (6.218a) corresponds to a vanishing determinant (6.218b) that is possible for (6.218b) if (6.218d) holds:

\((B, D) \neq (0, 0), \quad r \neq 0: \quad E_{IV} = 2 \sin(rL) \sinh(rL) = 0, \quad \sin(rL) = 0, \quad r_{3n}L = n\pi; \quad (6.218a-d)\)

thus there is a critical spring resilience (6.219a) for buckling (6.219b):

\(r_{3,1} = \frac{\pi}{L}, \quad k'_3 = -EI |r_{3,1}|^4 = -\frac{\pi^4 EI}{L^4}. \quad (6.219a, b)\)

Substituting (6.219a) in (6.217c) implies (6.220a) so that the shape of the buckled bar (6.216g) is (6.220b):

\(D = 0: \quad \zeta_{IV}(x) = B \sin(r_{3,1}x) = B \sin\left(\frac{\pi x}{L}\right), \quad (6.220a, b)\)

which is the same (6.220b) \(\equiv\) (6.40a) as for a beam without springs and with an axial compression (6.221d):

\(\gamma \equiv \frac{\pi^2}{L^2}: \quad -\left(\frac{T}{EI}\right)^2 = \gamma^2 = \frac{k'}{EI}, \quad T^2 \leftrightarrow -k' EI. \quad (6.221a-d)\)
