
(ii) the first and third (4.43a; 4.44a; 4.45a) terms lead (4.41b) to oscillatory (4.43c, d) [monotonic (4.44c, d)] motion if the condition (4.43b) [(4.44b)] is met:

a + d = 0, \quad ad > bc: \quad \dot{x} + |\omega_0|^2 x = 0, \quad x(t) = x(0) \exp(\pm i |\omega_0| t), \quad (4.43a-d)

a + d = 0, \quad ad < bc: \quad \dot{x} - |\omega_0|^2 x = 0, \quad x(t) = x(0) \exp(\pm |\omega_0| \quad (4.44a-d)

a + d = 0, \quad ad = bc: \quad \dot{x} = 0, \quad x(t) = x(0) + t \dot{x}(0), \quad (4.45a-d)

with the intermediate case (4.45b) corresponding to uniform motion (4.45c, d). Thus the trajectories near a stagnation point of first degree (4.35a-c), corresponding to the composition of two identical generalized oscillators, which are orthogonal (x, y) and coupled and can be decoupled (subsection 4.2.3).

## 4.2.3 Decomposition into a Pair of Decoupled Coordinates

The linear second-order differential equation (4.37a, b) for the generalized oscillator has two particular integrals \(\zeta(t), \eta(t)\), that may be called decoupled coordinates because they satisfy differential equations that are decoupled, unlike (4.35a-c). The orthogonal coupled coordinates of the generalized oscillators are linear combinations of the decoupled ones:

\(\begin{bmatrix} x(t) \\ y(t) \end{bmatrix} = \begin{bmatrix} C_1 & C_2 \\ D_1 & D_2 \end{bmatrix} \begin{bmatrix} \zeta(t) \\ \eta(t) \end{bmatrix}, \quad (4.46)\)

where \((C_1, C_2)\) are arbitrary constants of integration and \((D_1, D_2)\) are functions of \(C_1, C_2\) determined by compatibility with (4.35b, c); thus the decoupled coordinates \(\zeta, \eta\) specify rectilinear axis that are generally oblique. The integral curves of a singular first-order differential equation of first-degree (4.5b) correspond to two identical, orthogonal coupled (4.35a-c) generalized oscillators (4.37a, b) that may be decoupled into motions along oblique (4.46) axis \((\zeta, \eta)\) that are always distinct since they are linearly independent particular integrals of the generalized free oscillator. The discriminant of the characteristic polynomial (4.40b):

\(\Delta = 4(\lambda^2 - \omega_0^2) = (a + d)^2 - 4(ad - bc) = (a - d)^2 + 4bc, \quad (4.47)\)

coincides with that (4.47) \(\equiv\) (4.34a) \(\equiv\) (4.11a) of the quadratic form or binomial (4.8c) specifying the principal lines; that is, the decoupled coordinates lie along the principal lines. Thus the same three cases arise: (i) double real root of (4.8c) corresponding to a contact point (subsection 4.1.4) and generalized oscillators with critical damping (subsection 4.2.4); (ii) two real distinct roots of (4.8c) corresponding (subsection 4.1.5) to a saddle point (subsection 4.1.6) or a focus, or a nodal or simple point (subsection 4.1.7) and generalized oscillators with supercritical damping (subsection 4.2.5); and (iii) a complex conjugate pair of roots of (4.8c), corresponding [subsection 4.1.8 (4.1.9)] to a center (asymptotic point) for undamped (subcritically damped) generalized oscillators (subsection 4.2.6).

## 4.2.4 Critical Damping and Double Root

In the case (i) of problem 80) a real double root (4.48a) of the characteristic polynomial (4.48b):

0 = \(\Delta = 4(\lambda^2 - \omega_0^2)\);
\(P_2(D) = D^2 + 2\lambda D + \lambda^2 = (D + \lambda)^2\), (4.48a, b)

the linearly independent particular integrals (2.85a, b) \(\equiv\) (4.49a, b):

\(\zeta(t) = e^{-\lambda t}\),
\(\eta(t) = t e^{-\lambda t}\), (4.49a, b)

satisfy the differential equations of first and second order respectively:

0 = \((D + \lambda)\zeta = \dot{\zeta} + \lambda\zeta\),
0 = \((D + \lambda)^2\eta = \ddot{\eta} + 2\lambda\dot{\eta} + \lambda^2\eta\); (4.50a, b)

although the orders of the decoupled equations (4.50a, b) add 1 + 2 = 3 to three, they are dependent, and the actual order of the system (4.35a-c) remains (4.36) two.

Substituting (4.49a, b) in the first line of (4.46) leads to (4.51a):

\(x(t) = (C_1 + C_2 t)e^{2\lambda t}\), (4.51a)

\(by(t) = \dot{x} - ax = \left[C_2 - (\lambda + a)C_1\right]e^{2\lambda t} - C_2(\lambda + a)te^{2\lambda t}\), (4.51b)

substitution of (4.51a) in (4.35b) leads to (4.51b). Comparison of (4.51b) with the second line of (4.46) specifies the constants:

\(\left[\begin{array}{ c }
D_1 \\
D_2
\end{array}\right] = \frac{1}{b}\left[\begin{array}{ c c }
-\lambda - a & 1 \\
0 & -\lambda - a
\end{array}\right]\left[\begin{array}{ c }
C_1 \\
C_2
\end{array}\right]\). (4.52)

Substitution of the decoupled coordinates (4.49a, b) in (4.51a, b) specifies the directions of the oblique decoupled axis \(\zeta, \eta\) relative to the orthogonal coupled axis x, y:

\(\left[\begin{array}{ c }
x(t) \\
y(t)
\end{array}\right] = \frac{1}{b}\left[\begin{array}{ c c }
C_1 b & C_2 b \\
C_2 - C_1(\lambda + a) & -C_2(\lambda + a)
\end{array}\right]\left[\begin{array}{ c }
\zeta(t) \\
\eta(t)
\end{array}\right]\). (4.53)

Eliminating the parameter time \( t \) between the decoupled coordinates (4.49a, b) leads to:

\(-\lambda t = \log \zeta : \qquad -\lambda \eta(t) = \zeta(t) \log \{ \zeta(t) \}, \qquad (4.54a, b)\)

the integral curves (4.54b), correspond (problem 80) to (4.13c) that are tangent to the principal line \(\zeta\) at a (sub-case I) the contact point of inflection (Figure 4.1a); this applies to the decoupled oblique coordinates (4.49a, b) and to coupled orthogonal generalized oscillators (4.53), with critical damping in (4.48a) or \(\omega_0 = \lambda\) in (4.41a, b).

## 4.2.5 Supercritical Damping and Distinct Real Roots

In the case (ii) of real distinct roots of the characteristic polynomial (4.40b):

\(\Delta > 0: \quad P_2(D) = (D-r)(D-s), \quad r,s = \frac{a+d \pm \sqrt{\Delta}}{2}, \quad (4.55a, b)\)

the particular integrals (4.56a, b):

\(\zeta(t) = e^{rt}, \eta(t) = e^{st}: \quad \dot{\zeta} = r\zeta, \quad \dot{\eta} = s\eta, \quad (4.56a-d)\)

satisfy decoupled, real, first-order differential equations (4.56c, d). Substituting (4.56a, b) in the first line of (4.46) leads to (4.57a):

\(x(t) = C_1 e^{rt} + C_2 e^{st}, \quad by(t) = \dot{x} - ax = C_1(r-a)e^{rt} + C_2(s-a)e^{st}; \quad (4.57a, b)\)

substitution of (4.57a) in (4.35b) leads to (4.57b). Comparison of (4.57b) with the second line of (4.46) specifies the constants \((D_1, D_2)\) in (4.58a):

\(\begin{bmatrix} D_1 \\ D_2 \end{bmatrix} = \frac{1}{b} \begin{bmatrix} r-a & 0 \\ 0 & s-a \end{bmatrix} \begin{bmatrix} C_1 \\ C_2 \end{bmatrix}, ; \begin{bmatrix} x(t) \\ y(t) \end{bmatrix} = \frac{1}{b} \begin{bmatrix} C_1 b & C_2 b \\ C_1(r-a) & C_2(s-a) \end{bmatrix} \begin{bmatrix} \zeta(t) \\ \eta(t) \end{bmatrix}; \quad (4.58a, b)\)

also, (4.57a, b) = (4.58b) indicate the direction of the oblique, decoupled axis \((\zeta, \eta)\) relative to the orthogonal, coupled axis \((x, y)\). Eliminating the time \(t\) between (4.56a, b):

\(\zeta(t) = (e^t)^r = (\eta^{1/s})^r = \{ \eta(t) \}^{r/s}, \quad (4.59)\)

specifies the integral curves (4.59) in oblique decoupled axis \(\zeta, \eta\), corresponding to (4.23a, b) in orthogonal coupled axis \(x, y\), leading to the following four instances of coupled generalized oscillators with super-critical damping: (sub-case II) if (4.60a) [(4.61a)] the integral curves are tangent to the $\eta$-axis ($\zeta$-axis) at the origin (4.60a) [(4.61b)]; that is, (problem 81) a **nodal point** (Figure 4.1b):

r > s: \lim_{\eta \to 0} \frac{d\zeta}{d\eta} = \lim_{\eta \to 0} \frac{r}{s} [\eta(t)]^{r/s - 1} = 0, \quad (4.60a, b)

s > r: \lim_{\eta \to 0} \frac{d\eta}{d\zeta} = \lim_{\eta \to 0} \frac{s}{r} [\zeta(t)]^{r/s - 1} = 0; \quad (4.61a, b)

(sub-case III) if (4.62a) (the problem 82) integral curves are straight lines (4.62b) passing in every direction through the origin; that is, a **focal point** (Figure 4.1c):

r = 0 \neq s: \zeta(t) = 1 \neq \eta(t); \quad s = 0 \neq r: \eta(t) = 0 \neq \zeta(t); \quad (4.62a, b; 4.63a, b)

(sub-case IV) if (4.63a) the integral curves are (4.63b) straight lines parallel to the $\eta$-axis, and only once passes through the origin; that is (problem 83), a **simple point** (Figure 4.1d); (sub-case V) in all preceding instances (II, III, IV) it was assumed that $r, s$ had the same sign $rs > 0$, whereas (problem 84) if they have opposite signs (4.64d):

rs < 0: \lim_{\eta \to 0} \zeta = \infty, \quad \lim_{\zeta \to 0} \eta = \infty, \quad \{ \zeta, \eta \} \neq \{0, 0\}, \quad (4.64a-d)

all integral curves have (4.64b, c) as asymptotes the $\zeta, \eta$-axis, and none passes (4.65d) through the origin; that is, a **saddle point** (Figure 4.1e).

## 4.2.6 Subcritical Damping and Complex Roots

In the case (iii) of complex conjugate roots of the characteristic polynomial:

\(\Delta < 0: \quad P_2(D) = (D + \lambda)^2 + \delta^2, \quad \delta = \frac{\sqrt{-\Delta}}{2}, \quad (4.65a-c)\)

the particular integrals (4.66a, b):

\zeta, \eta(t) = \exp(-\lambda t \pm i\delta t); \quad \dot{\zeta} = (i\delta - \lambda)\zeta, \quad \dot{\eta} = -(i\delta + \lambda)\eta \quad (4.66a-d)

satisfy decoupled equations of the first-order, with complex conjugate coefficients (4.66c, d). Real decoupled coordinates may be used instead of (4.66a, b):

\(\phi(t) = e^{-\lambda t} \cos(i\delta t), \quad \psi(t) = e^{-\lambda t} \sin(i\delta t). \quad (4.67a, b)\)
