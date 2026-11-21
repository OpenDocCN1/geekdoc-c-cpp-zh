
Substituting (4.153a, b; 4.154a, b) in (4.150c) gives:

```
\begin{align*}
\left\{ \dot{A} + \left[ h\omega_0^2 - \epsilon(\omega_0 + \omega_0) \right] A + 2\omega_0 \dot{B} \right\} \cos(\omega t) \\
+ \left\{ \dot{B} - \left[ h\omega_0^2 + \epsilon(\omega_0 + \omega_0) \right] B - 2\omega_0 \dot{A} \right\} \sin(\omega t) \\
= -h\omega_0^2 \left[ A \cos(3\omega t) + B \sin(3\omega t) \right].
\end{align*}
(4.155)
```

For a frequency close (4.156a) to the natural frequency (4.154a) it may be expected that (i/ii) the first (second)-order derivatives of the amplitudes are small (4.156b) (negligible (4.156c)):

```
\epsilon^2 \ll \omega_0^2: \quad \{ \dot{A}, \dot{B} \} \sim \epsilon \{ A, B \}, \quad \{ \dot{A}, \dot{B} \} \sim \epsilon^2 \{ A, B \}; \quad (4.156a-c)
```

and (iii) the terms on the r.h.s. of (4.155) with triple frequency \(3\omega\) are also of higher order (subsection 4.3.14) and hence (4.155) simplifies to:

```
\left[ 2\dot{B} + (\omega_0 h - 2\epsilon) A \right] \cos(\omega t) - \left[ 2\dot{A} + (\omega_0 h + 2\epsilon) B \right] \sin(\omega t) - O(h^2). \quad (4.157)
```

The vanishing of the coefficients of the terms of frequency \(\omega\) on the l.h.s. of (4.157) leads to the coupled system of first-order differential equations with constant coefficients for the amplitudes:

```
2\dot{A} + (\omega_0 h + 2\epsilon) B = 0 = 2\dot{B} + (\omega_0 h - 2\epsilon) A. \quad (4.158a, b)
```

Elimination between (4.158a, b) leads to a linear second-order differential equation with constant coefficients:

```
4\ddot{A} - (\omega_0 h + 2\epsilon)^2 \dot{B} = (\omega_0 h + 2\epsilon)(\omega_0 h - 2\epsilon) A = (\omega_0^2 h^2 - 4\epsilon^2) A, \quad (4.159)
```

that applies (4.160b) \(\equiv\) (4.159) both to \(A\) and \(B\) in the form (4.160a, c):

```
b^2 \equiv \left( \frac{\omega_0 h}{2} \right)^2 - \epsilon^2: \quad 0 = \left[ \frac{d^2}{dt^2} + \epsilon^2 - \left( \frac{\omega_0 h}{2} \right)^2 \right] A, B(t) = \left[ \frac{d^2}{dt^2} - b^2 \right] A, B(t). \quad (4.160a-c)
```

The characteristic polynomial (4.160c) has real roots for (4.161a):

```
b^2 > 0: \quad A(t), B(t) \sim \exp(bt) = \exp(\pm |b|t), \quad \delta_0 \equiv 2\epsilon_0 \equiv |\omega - 2\omega_0| < \omega_0 h, \quad (4.161a-d)
```

implying that the amplitude of oscillation (4.153b) near the natural frequency (4.154a) grows exponentially in time (4.161b, c) for excitation frequency in a narrow band (4.161d) around the first harmonic. Outside (4.162a) the frequency band (4.161d) the amplitudes are oscillatory (4.162b, c), hence have constant modulus (4.162d, e) and there is no parametric resonance:

\(|\omega - 2\omega_0| > \omega_0 h: \quad A(t), B(t) \sim \exp[\pm \frac{1}{2} h |b| t], \quad |A(t)| = const = |B(t)|.\) (4.162a-e)

It has been shown that a harmonic oscillator (4.88) with natural frequency (4.87a) whose support (problem 96) is excited with an amplitude 2h at a frequency close to the first harmonic (4.153a):

\(\ddot{x} + \omega_0^2 x \{1 + 2h \cos[2(\omega_0 + \epsilon)t]\} = 0,\) (4.163)

responds with an oscillation close to the natural frequency:

\(x(t) = \exp\{t \sqrt{(\frac{\omega_0 h}{2})^2 - \epsilon^2}\} [C_1 \cos[(\omega_0 + \epsilon)t] + C_2 \sin[(\omega_0 + \epsilon)t]],\) (4.164)

with an amplitude that: (i) oscillates in time (4.162b, c) with constant modulus (4.162d, e) outside (4.162a) the range (4.161d); (ii) within the range of frequencies of oscillation close to the first harmonic (4.161d) the amplitude increases exponentially with time (Figure 4.5a). The maximum growth (4.165c) is for excitation at twice the natural frequency (4.165a) \(\equiv\) (4.165b):

\(\epsilon = 0, \quad \omega = 2\omega_0: \quad x(t) = \exp(\frac{\omega_0 h t}{2}) [C_1 \cos(\omega_0 t) + C_2 \sin(\omega_0 t)].\) (4.165a-c)

The result (4.164) was obtained by neglecting the r.h.s. of (4.155), on the assumption it is of higher order \(O(\epsilon^2)\); this assumption is proved next (subsection 4.3.14).

## 4.3.14 First- and Second-Order Parametric Resonance

The second-order approximation adds terms to (4.153b) at the triple of the fundamental frequency corresponding to the term on the r.h.s. of (4.155):

\(x_1(t) = x_0(t) + C(t) \cos[3(\omega_0 + \epsilon)t] + D(t) \sin[3(\omega_0 + \epsilon)t].\) (4.166)

![](img/2f28ef3b4818de10a3784331b7d186ff_152_0.png)

FIGURE 4.5 The parametric resonance (Figure 4.4) occurs (Figure 4.5) for excitation frequency close to the first harmonic of the natural frequency \(\omega_o = 2\omega_0\), and also for its submultiples \(\omega_o = 2\omega_0/n = 2\omega_0, 2\omega_0/3, ...\) with: (i) reduced amplitude; (ii) narrower range of frequencies of excitation; (iii) the range (ii) may be symmetric or not, for example for \(\omega_o = 2\omega_0\); and (iv) higher-order terms narrowing the range. Within each range of excitation frequency the characteristic exponent \(b\) of exponential amplification with time \(t^b\) is maximum at the center of the range decays to zero at the edges of the range (Figure 4.5b), and outside the range only oscillations occur. The range of excitation frequency for which the amplitude of parametric resonance is narrower and the peak value of the characteristic exponent smaller (Figure 4.5b); (ii) there is a threshold amplitude of excitation (Figure 4.5c) that increases for higher-order submultiples of the first harmonic, that is lower excitation frequency so that for a given excitation amplitude the parametric resonance is limited to the lowest orders.

In order to calculate the boundaries of parametric resonance the amplitudes are taken as constant when substituting (4.166; 4.153b) with (4.153a; 4.154a) in (4.88) \(\equiv\) (4.149) leading to:

```
\begin{align*}
\left[ \omega_0^2 - (\omega_0 + \varepsilon)^2 \right] \{ A \cos(\omega t) + B \sin(\omega t) \} \\
+ \left[ \omega_0^2 - 9 (\omega_0 + \varepsilon)^2 \right] \{ C \cos(3\omega t) + D \sin(3\omega t) \} \\
= - 2h \omega_0^2 \cos(2\omega t) x_1(t) \quad (4.167) \\
= - h \omega_0^2 \left\{ A \left[ \cos(3\omega t) + \cos(\omega t) \right] + B \left[ \sin(3\omega t) - \sin(\omega t) \right] \right\} \\
- h \omega_0^2 \left\{ C \left[ \cos(5\omega t) + \cos(\omega t) \right] + D \left[ \sin(5\omega t) + \sin(\omega t) \right] \right\},
\end{align*}
```

where (II.5.88a, c) = (4.117a, b) were used and: (i) the terms of frequency 5\(\omega\) may be neglected because they are of higher order \(O(h^2)\); (ii) the terms of frequency \(\omega\) and 3\(\omega\) are retained:

```
\begin{bmatrix} -A \left( 2\omega_0 \varepsilon + \varepsilon^2 \right) + h\omega_0^2 \left( A + C \right) \end{bmatrix} \cos \left( \omega t \right) \\
+ \begin{bmatrix} -B \left( 2\omega_0 \varepsilon + \varepsilon^2 \right) - h\omega_0^2 \left( B - D \right) \end{bmatrix} \sin \left( \omega t \right) \\
+ \omega_0^2 \begin{bmatrix} \left( hA - 8C \right) \cos \left( 3\omega t \right) + \left( hB - 8D \right) \sin \left( 3\omega t \right) \end{bmatrix} \\
= -h\omega_0^2 \begin{bmatrix} C \cos \left( 5\omega t \right) + D \sin \left( 5\omega t \right) \end{bmatrix} = O \left( h^2 \right). \\
(4.168)
```

Since all coefficients must vanish: (i) the amplitudes of the higher frequency 3\(\omega\) terms are determined (4.169a, b) by those of lower frequency \(\omega\):

```
C = \frac{hA}{8}, \quad D = \frac{hB}{8}, \quad 0 = \varepsilon^2 + 2\omega_0 \varepsilon \mp h\omega_0^2 - \frac{h^2 \omega_0^2}{4}, \quad (4.169a-d)
```

(ii) substitution of (4.169a, b) in the coefficients in square brackets of terms of frequency \(\omega\) in (4.168) leads to (4.169c, d). The latter (4.169c, d) is a binomial in \(\varepsilon\) with roots:

```
\varepsilon_{\pm} = -\omega_0 \left[ 1 \pm \sqrt{1 + h - \frac{h^2}{8}} \right] \\
= -\omega_0 \left\{ 1 + \left[ 1 + \frac{1}{2} \left( \pm \frac{h}{8} + \frac{h^2}{8} \right) - \frac{1}{8} \left( \pm \frac{h}{8} + \frac{h^2}{8} \right)^2 + O \left( h^3 \right) \right] \right\} \\
= -\omega_0 \left\{ 1 + \left[ 1 \pm \frac{h}{2} - \frac{h^2}{16} + O \left( h^3 \right) \right] \right\} = -2\omega_0, \quad \frac{\omega_0 h}{2} - \frac{\omega_0 h^2}{16}, \\
(4.170a, b)
```

evaluated to \(O(h^2)\) for small h. Only the positive root is relevant and specifies the range of frequencies around the first harmonic for parametric resonance:

```
\delta_1 \equiv 2\varepsilon_1 \equiv 2\varepsilon_1 = \left| \omega - 2\omega_0 \right| < \omega_0 h - \frac{\omega_0 h^2}{8} = \omega_0 h \left( 1 - \frac{h}{8} \right) < \omega_0 h = 2\varepsilon_0, \quad (4.171)
```

that to second-order \(O(h^2)\) is reduced relative to (4.161d) the first order \(O(h)\). Thus the excitation frequency range of parametric resonance (4.164) around the first harmonic of the natural frequency (4.165b), is reduced in the second (4.171) relative to the first (4.161d) order in the excitation amplitude (4.166); this is shown by (4.171)
