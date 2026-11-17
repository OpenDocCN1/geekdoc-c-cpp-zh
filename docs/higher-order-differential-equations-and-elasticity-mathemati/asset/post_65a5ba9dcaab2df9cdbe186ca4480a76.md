
where was introduced the factor (6.627c) that is positive for a compression \( P < 0 \), when buckling is possible. The roots of the characteristic polynomial (6.627b) are (6.628a-c):

```
\( (\vartheta_z)^2 = \frac{m^2\pi^2}{a^2} \pm \frac{m\pi k^2}{a}, \quad \vartheta_{\pm z} = \pm \sqrt{\vartheta_z} = \pm \frac{m\pi}{a} \sqrt{1 \pm \frac{k^2 a}{m\pi}}. \quad (6.628a-c) \)
```

The roots (6.628a-c) are two real and distinct symmetric pairs if the condition (6.629a) is met:

```
\( 0 < \frac{k^2 a}{m\pi} < 1: \qquad -P \le \frac{\pi^2 m^2 E h^2}{12(1-\sigma^2)a^2} \equiv -P_{cr}, \quad (6.629a, b) \)
```

implying (6.629b) that: (i) holds for any traction \( P > 0 \), and (ii) limits a compression \( P < 0 \) to a critical value \( P_{cr} \). The shape of the directrix of the plate in the case (6.629a, b) of two pairs of distinct symmetric real roots (6.628a-c) of the characteristic polynomial (6.627b) is a linear combination of real exponentials (6.627a) that can be replaced (subsection 1.3.3) by hyperbolic sines and cosines:

```
\( \Phi_m(y) = C_+ \cosh(\vartheta_+ y) + C_- \sinh(\vartheta_+ y) + C'_- \cosh(\vartheta_- y) + C''_- \sinh(\vartheta_- y), \quad (6.630) \)
```

where the constants \( C_+, C_-, C'_-, C''_- \) are determined by boundary conditions.

## 6.8.19 Critical Buckling Stress for a Plate

The boundary conditions (6.624a-c) imply that the function (6.630) must be even (6.631a), and thus the hyperbolic sines in (6.630) are suppressed (6.631b, c), leading the displacement (6.625b) to the displacement (6.631d) of the directrix:

```
\(\Phi_m(y) = \Phi_m(-y): \quad C_- = 0 = C'_-,\)
\(\zeta_m(x, y) = [C_+ \cosh(\vartheta_+ y) + C'_- \cosh(\vartheta_- y)] \sin\left(\frac{m\pi x}{a}\right). \quad (6.631a-d)\)
```

Substitution of (6.631d) in the boundary conditions (6.624a-c) leads to:

```
\( 0 = \left( \vartheta_z^2 - \frac{m^2 \pi^2 \sigma}{a^2} \right) C_+ \cosh\left(\vartheta_+ \frac{b}{2}\right) + \left( \vartheta_z^2 - \frac{m^2 \pi^2 \sigma}{a^2} \right) C'_- \cosh\left(\vartheta_- \frac{b}{2}\right),\)
\( 0 = \vartheta_+ \left( \vartheta_z^2 - \frac{m^2 \pi^2}{a^2} \right) C_+ \sinh\left(\vartheta_+ \frac{b}{2}\right) + \vartheta_- \left( \vartheta_z^2 - \frac{m^2 \pi^2}{a^2} \right) C'_- \sinh\left(\vartheta_- \frac{b}{2}\right), \quad (6.632a, b) \)
```

that is, equivalent to the matrix system:

\(\begin{bmatrix} (\mu_+^2 - \sigma) \cosh(\vartheta_+ \frac{b}{2}) & (\mu_-^2 - \sigma) \cosh(\vartheta_- \frac{b}{2}) \\ \mu_+(\mu_+^2 - 1) \sinh(\vartheta_+ \frac{b}{2}) & \mu_-(\mu_-^2 - 1) \sinh(\vartheta_- \frac{b}{2}) \end{bmatrix} \begin{Bmatrix} C_+ \\ C'_- \end{Bmatrix} = 0,\)

using the parameters:

\(\mu_\pm^2 \equiv \left(\frac{\vartheta_\pm a}{m \pi}\right)^2 = 1 \pm \frac{k^2 a}{m \pi} = 1 \pm \sqrt{\frac{12(1-\sigma^2) P a^2}{m^2 \pi^2 h^2 E}}.\)

A non-trivial solution (6.631d) requires that the integration constants cannot be both zero (6.633a), implying that the determinant of the matrix in (6.633) must be zero (6.633b):

\((C_+, C'_-) \neq (0, 0): \quad \mu_-(\mu_-^2 - 1)(\mu_+^2 - \sigma) \cosh(\vartheta_+ \frac{b}{2}) \sinh(\vartheta_- \frac{b}{2}) = \mu_+(\mu_+^2 - 1)(\mu_-^2 - \sigma) \cosh(\vartheta_- \frac{b}{2}) \sinh(\vartheta_+ \frac{b}{2}).\)

Using (6.634b) leads to (6.636a), so that the condition (6.635b) can be rewritten (6.636b):

\(\mu_+^2 - 1 = 1 - \mu_-^2: \quad 0 = \mu_+(\mu_-^2 - \sigma) \tanh(\vartheta_+ \frac{b}{2}) + \mu_-(\mu_+^2 - \sigma) \tanh(\vartheta_- \frac{b}{2}).\)

Also (6.636a) or (6.634a) imply (6.637a), that confirms that (6.636b) is:

\(\mu_+^2 + \mu_-^2 = 2: \quad 0 = \mu_+(\mu_-^2 - \sigma) \tanh\left(\frac{m \pi \mu_+ b}{2a}\right) + \mu_-(2 - \mu_-^2 - \sigma) \tanh\left(\frac{m \pi \mu_- b}{2a}\right) \equiv G(\mu_-).\)

a function (6.637b) of \(\mu_-\) only.

From (6.637b) follow the inequalities:

```
\( G(0) = -\sqrt{2}\sigma \tanh \left( \frac{m \pi b}{a \sqrt{2}} \right) \le 0 \le 2 \sqrt{(1 - \sigma) \tanh \left( \frac{m \pi b \sqrt{\sigma}}{2a} \right)} = G \left( \sqrt{\sigma} \right),\)

(6.638)
```

that shows that \( G \) has opposite signs at \( \mu_- = 0 \) and \( \mu_- = \sqrt{\sigma} \), so there must be a root in between (6.639a):

```
\( 0 \le \mu_-^2 \le \sigma; \quad 2 - \sigma \le \mu_+^2 = 1 + \frac{k^2 a}{m \pi} \le 2,\)

(6.639a, b)
```

the relation (6.637a) then implies (6.639b) that there is another root between \( 2 - \sigma \) and 2. Substitution of (6.634b) in (6.639a) \(\equiv\) (6.640a) leads by (6.627c) to (6.640b):

```
\( 1 - \sigma \le \frac{k^2 a}{m \pi} \le 1; \quad (1 - \sigma)^2 \le -\frac{12(1 - \sigma^2) Pa^2}{m^2 \pi^2 h^2 E} \le 1,\)

(6.640a, b)
```

showing that the buckling load for a rectangular plate (Figure 6.28b) with sides \( x = 0, a \) (\( y = \pm b / 2 \)) under compression \( P < 0 \) (free), lies between the bounds:

```
\( -P_b \equiv \frac{m^2 \pi^2 E h^2}{12a^2} \frac{1 - \sigma}{1 + \sigma} \le -P \le \frac{m^2 \pi^2 E h^2}{12(1 - \sigma^2) a^2} = -P_{cr}.\)

(6.641a, b)
```

The two bounds coincide (6.642c) for a beam (6.642a, b) whose \( m \)-th mode has the critical buckling load (6.642d):

```
\( \sigma = 0, a = L: \quad -P = \frac{\pi^2 E h^3 m^2}{12a^2} = \frac{\pi^2 E I m^2}{L^2} = -T_{3,m},\)

(6.642a-e)
```

in agreement with (6.642e) \(\equiv\) (6.221) with (6.39d) for the fundamental mode \( m = 1 \) of a beam pinned at both ends. For a plate the critical buckling load is the lower bound in (6.641a). The upper bound (6.642b) is \(\equiv\) (6.629b) is a consequence of the assumption (6.629a) of real roots (6.628a-c) of the characteristic polynomial, leading to the buckled shape (6.631d) of the directrix. If the upper bound (6.641b) is exceeded, the shape of the directrix changes (subsection 6.8.20).

## 6.8.20 Shape of the Directrix of a Buckled Plate

The rectangular plate (Figure 6.29b) with two supported sides under tension and two free sides leads to three cases (Table 6.8) depending on the roots of the characteristic polynomial (6.628a–c) and on the characteristic polynomial (6.627b): (i) in the case I of traction (6.643a) the roots are two distinct complex conjugate pairs and there is no buckling (6.643b) as in the case X of a beam (Table 6.7) supported on continuous springs (subsection 6.3.11); (ii) in the case II of weak compression, (6.629a, b) the roots are two distinct real and symmetric pairs, leading to buckling for compression in the range (6.641a, b) with shape of the directrix specified by (6.631d); and (iii) in the case III of strong compression exceeding (6.643c) the upper bound there is always buckling (6.643d):

```
P > 0: \quad \zeta_I(x, y) = 0; \quad -P \ge -P_{cr}; \quad \zeta_{II}(x, y) \neq 0, \quad (6.643a-d)
```

as shown next. If the condition (6.629a) is not met (6.644a) the upper bound (6.641b) is exceeded (6.644b) and (6.628c) implies that the characteristic polynomial (6.627b) has (6.644c) one pair of real and symmetric (6.644d) and one pair of imaginary conjugate (6.644e) roots:

```
k^2 a > m\pi: \quad -P \ge -P_{cr}, \quad \partial_x^2 > 0 > \partial_y^2, \quad \partial_{x\pm} = \pm |\partial_x|, \quad \partial_{y\pm} = \pm j |\partial_y|. \quad (6.644a-e)
```

| Case | I | II | III |
| :--- | :--- | :--- | :--- |
| Tension Type | \( P > 0 \) traction | \( -P \le -P_{cr} \) weak compression | \( -P \ge -P_{cr} \) strong compression |
| Squared roots | (6.228a–c) complex | \( (\partial_x)^2 > 0 \), \( \partial_{x\pm} = \pm |\partial_x| \) | \( \partial_y^2 > 0 > \partial_x^2 \), \( \partial_{x\pm} = \pm |\partial_x| \), \( \partial_{y\pm} = \pm j |\partial_y| \) |
| Condition | \( k^4 < 0 \) | \( 0 < \frac{k^2 a}{m\pi} < 1 \) | \( \frac{k^2 a}{m\pi} > 1 \) |
| Type | two distinct complex conjugate pairs | two distinct real symmetric pairs | a real symmetric and an imaginary conjugate pair |
| Buckling load | \( x \) (6.643b) | (6.641a, b) | (6.653a, b) |
| Shape of the directrix | (6.631d) | | (6.646) |
| | \( k^* = \frac{12(1-\sigma^2)P}{h^2 E}; P_{cr} = -\frac{\pi^2 m' E h^2}{12(1-\sigma^2)a^2} \) | | |

Note: In the case (Figure 6.29b) of a rectangular plate clamped on two opposite sides and subject to normal stresses on the two remaining opposite sides, there are three cases of occurrence or non-occurrence of buckling.
