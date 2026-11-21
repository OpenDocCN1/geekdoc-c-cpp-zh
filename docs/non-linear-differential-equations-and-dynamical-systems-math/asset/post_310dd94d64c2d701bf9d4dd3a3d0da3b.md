
(lower \(\omega < \omega_0\)) frequency for the hard \(\gamma > 0\) (soft \(\gamma < 0\)) spring that becomes stiffer (less stiff) as (problem 112) the displacement increases (Figure 4.8a). The lowest order non-linear approximation (4.263a) \(\equiv\) (4.266a) to the ratio of oscillation and natural frequencies corresponds to the first two terms on the r.h.s. of (4.256b):

```
\(\gamma^2 << 1: \quad \frac{\omega_0}{\omega} = \frac{1 - (\gamma/4)/(\gamma+1)}{\sqrt{1+\gamma}} = \frac{1 - \gamma/4}{1 + \gamma/2} = 1 - \frac{\gamma}{4} - \frac{\gamma}{2} - 1 = \frac{3\gamma}{4} - 1 - \frac{3\beta a^2}{8}, \quad (4.266a, b)\)
```

that is the inverse of (4.265c). The effect of non-linearity is considered to first-order not only on the frequency of oscillation (subsection 4.4.13) but also on the displacement as a function of time (subsection 4.4.14).

### 4.4.14 Effect of Non-Linearity on the Displacement

The path of the undamped, unforced non-linear oscillator (4.215a) with biquadratic potential (4.215b) is specified exactly: (i) by (4.245) in the direct form, with position as a function of time, in terms of the elliptic sine function; and (ii) by (4.254a) in inverse form, with time as a function of position, involving only elementary functions, namely circular sines. Next is obtained the trajectory in direct form (i) of position as a function of time in terms (ii) of circular functions, as an approximation to lowest order of non-linearity (4.263a) \(\equiv\) (4.262a) \(\equiv\) (4.263a). If the long time approximation (4.264a) is not made, for consistency to first-order of non-linearity (4.263b) the second term on the r.h.s. of (4.262b) should be included in the calculation of the path (4.267b) using the non-linearity parameter:

```
\(\gamma^2 << 1: \quad \omega_0 t \left(1 + \frac{\gamma}{2}\right) = \left(1 - \frac{\gamma}{4}\right) \phi + \frac{\gamma}{8} \sin(2\phi); \quad (4.267a, b)\)
```

from (4.267b) follows to the oscillation frequency (4.264b): (4.265a) \(\equiv\) (4.267c):

```
\(\alpha t = \omega_0 t \frac{1 + \gamma/2}{1 - \gamma/4} = \phi + \frac{\gamma/8}{1 - \gamma/4} \sin(2\phi) = \phi + \frac{\gamma}{4} \cos \phi \sin \phi. \quad (4.267c)\)
```

Noting that (4.268a) implies (4.268b-d):

```
\(\chi \equiv \frac{\gamma}{4} \cos \phi \sin \phi: \quad \chi^2 << 1; \quad \cos \chi = 1, \quad \sin \chi = \chi \quad (4.268a-d)\)
```

leads to:

```
\(\sin(\alpha t) = \sin\left(\phi + \frac{\gamma}{8} \cos \phi \sin \phi\right) = \sin(\phi + \chi) = \sin \phi \cos \chi + \sin \chi \cos \phi \quad (4.269)\)
\(= \sin \phi + \chi \cos \phi,\)
```

that is equivalent to:

$$\sin(\alpha t) = \sin \phi \left( 1 + \frac{\gamma}{4} \cos^2 \phi \right),$$ (4.270)

using (4.268a). Substituting (4.246a) in (4.270) leads to the same first-order of non-linearity to:

$$\frac{x}{a} = \sin \phi = \frac{\sin(\alpha t)}{1 + (\gamma/4) \cos^2(\alpha t)} = \sin(\alpha t) \left[ 1 - \frac{\gamma}{4} \frac{1 + \cos(2\alpha t)}{2} \right]$$ $$= \left( 1 - \frac{\gamma}{8} \right) \sin(\alpha t) - \frac{\gamma}{8} \frac{\sin(3\alpha t) - \sin(\alpha t)}{2} = \left( 1 - \frac{\gamma}{16} \right) \sin(\alpha t) - \frac{\gamma}{16} \sin(3\alpha t),$$ (4.271)

where (II.5.82a; II.5.88c) were used. It follows from (4.271) that the non-linear effect changes the amplitude (subsection 4.4.14) and generates harmonics (subsection 4.4.15).

### 4.4.15 Generation of Harmonics in a Non-Linear Oscillator

Writing (4.271) in the form:

$$x(t) = a \left( 1 - \frac{\beta a^2}{32} \right) \sin(\alpha t) - \frac{\beta a^3}{32} \sin(3\alpha t) = -x(-t),$$ (4.272a, b)

shows that an undamped unforced anharmonic oscillator (4.215a) with (problem 113) biquadratic potential (4.215b) has, relative to a harmonic oscillator (2.54a, c; 4.223c) to lowest order in the non-linear parameter (4.236a) in the case of the hard \(\beta > 0\) (soft \(\beta < 0\)) spring: (i) an increase (decrease) in frequency (4.265c) and a degree (increasing) of the amplitude of the oscillation at the fundamental frequency, corresponding to the first term on the r.h.s. of (4.272a); (ii) corresponding to the second term on the r.h.s. of (4.272a) a second harmonic with triple frequency is generated, with small amplitude, and out of (in) phase with the fundamental. The cubic non-linearity in the restoring force (4.215a) leads to lowest-order in the non-linear parameter (4.236a) to the generation of the second harmonic rather than the first harmonic, since the second term on the r.h.s. of (4.272a) has frequency \(3\alpha\) instead of \(2\alpha\); this implies that the displacement remains an odd function of time (4.272b) implying a zero displacement at time zero. Thus a non-linear restoring force leads to the generation of harmonics of the natural frequency of the linear oscillator; this is confirmed next (section 4.5) using the approximate method of perturbation expansions, applied to a more general non-linear restoring force containing a quadratic in addition to the cubic term.

## 4.5 Perturbation Expansions and Generation of Harmonics

It has been shown (section 4.4) that a non-linear restoring force: (i) changes the frequency of oscillation relative to the natural frequency of the linear system (subsection 4.4.13); and (ii) generates harmonics of the fundamental mode (subsection 4.4.15). The most direct way to obtain the frequency changes and amplitudes of the harmonics is to use a perturbation expansion (section 4.5). The perturbation expansion is an approximate method alternative to the exact solution (section 4.4). It is applied to a more general restoring force including linear, quadratic, and cubic terms (subsection 4.5.1), to obtain the first (second) order non-linear corrections (subsection 4.5.2 (4.5.3)) to the harmonic oscillator, that specify (subsection 4.5.4) the change in fundamental frequency and the generation of harmonics.

### 4.5.1 Restoring Force with Quadratic and Cubic Terms

The unforced, undamped, unharmonic oscillator (4.216b) is reconsidered with a restoring force containing linear, quadratic, and cubic terms (4.273) corresponding to the potential (4.274) with quadratic, cubic, and quartic terms:

```
m\ddot{x} = -j(x) = -kx(1 + \epsilon \alpha x + \epsilon^2 \beta x^2) = -\frac{d\Phi}{dx}, \quad (4.273)
```

```
\Phi(x) = \frac{1}{2}kx^2 \left( 1 + \frac{2}{3}\epsilon \alpha x + \frac{1}{2}\epsilon^2 \beta x^2 \right), \quad (4.274)
```

where the small parameter \epsilon indicates that quadratic (cubic) term in the restoring force (4.273a; that is, the cubic (quartic) term in the potential (4.274b) is of first (second) order of smallness. The potential (4.274) satisfies (4.214b, c) and thus the origin is a position of stable equilibrium, and its neighborhood is a potential well corresponding to oscillatory motion. Introducing the natural frequency (4.221c) = (4.275a) of the harmonic oscillator (4.54c) leads to (4.275b):

```
\omega_0 = \sqrt{\frac{k}{m}}: \quad \ddot{x} + \omega_0^2 x = -\omega_0^2 (\epsilon \alpha x^2 + \epsilon^2 \beta x^3), \quad (4.275a, b)
```

involving the quadratic (cubic) non-linearity parameters \alpha (\beta). The displacement (4.276a) and frequency (4.276b) are specified by parametric expansions:

```
x(t) = x_1(t) + \epsilon x_2(t) + \epsilon^2 x_3(t) + ..., \quad \omega = \omega_0 + \epsilon \omega_1 + \epsilon^2 \omega_2 + ..., \quad (4.276a, b)
```

A rigorous approach would require proof existence of the parametric expansions and of their convergence with n terms as n -> \infty. In most problems only the first O(\epsilon) or second O(\epsilon^2) terms can be obtained and this is considered as an acceptable approximation for small \epsilon. Substituting (4.276a, b) in (4.273a) gives:

\ddot{x}_1 + \epsilon \ddot{x}_2 + \epsilon^2 \ddot{x}_3 + (\omega - \epsilon \omega_1 - \epsilon^2 \omega_2)^2 (x_1 + \epsilon x_2 + \epsilon^2 x_3) = -\epsilon \omega_0 \delta_0^2 (x_1 + \epsilon x_2 + \epsilon x_3)^2 - \epsilon^2 \beta \delta_0^3 (x_1 + \epsilon x_2 + \epsilon^2 x_3)^3,

valid to O(\epsilon^2), for example in the second term of (4.277):

\epsilon^3 << 1: \omega_3^2 = (\omega - \epsilon \omega_1 - \epsilon^2 \omega_2)^2 = \omega^2 - \epsilon 2\omega_0 \omega + \epsilon^2 (\omega_1^2 - 2\omega_0 \omega).

Equating the coefficients of successive powers of \epsilon gives (4.279a; 4.280; 4.281):

\epsilon^0: \ddot{x}_1 + \omega^2 x_1 = 0, x_1(t) = a \sin(\omega t),

\epsilon^1: \ddot{x}_2 + \omega^2 x_2 = 2\omega_0 \omega_1 x_1 - \omega_0^2 \alpha x_1^2,

\epsilon^2: \ddot{x}_3 + \omega^2 x_3 = 2\omega_0 \omega_1 x_2 + (2\omega_0 \omega_2 - \omega_1^2) x_1 - 2\omega_0^2 \alpha x_1 x_2 - \omega_0^2 \beta x_1^3.

The method of parametric expansions (4.276a, b) transforms (4.277) a non-linear problem (4.273) into (problem 14) into an infinite recursive sequence of linear problems (4.279a; 4.280; 4.281; ...) with each order: (i) satisfying the same linear differential equation; (ii) forced by linear and non-linear combinations of the preceding orders. In the case of the anharmonic oscillator with restoring force (4.273a): (i) the lowest order (4.279a) is an oscillation (4.279b) at a frequency \omega to be determined; (ii) the next order n involves terms of lower order (1, 2, ..., n - 1) generating harmonics with frequencies up to n\omega. This method of parametric expansions is demonstrated next with the first (second) order approximation [subsections (4.5.2 - 4.5.4)]:

### 4.5.2 First-Order Perturbation and Secular Condition

Substituting the zero order solution (4.279b) in the first-order approximation (4.280) leads to:

\ddot{x}_2 + \omega^2 x_2 = 2\omega_0 \omega_1 a \sin(\omega t) - \frac{\alpha}{2} \omega_0 \delta_0^2 [1 - \cos(2\omega t)].
