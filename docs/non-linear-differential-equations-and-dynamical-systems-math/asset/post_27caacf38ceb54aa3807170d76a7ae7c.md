
to the square of the amplitude, and thus negligible in the linear case; (iii) in the non-linear case the coefficient is the **non-linearity factor** (4.304b) combining the coefficients \(\alpha(\beta)\) of the quadratic (cubic) of the restoring force first on the r.h.s. of (4.301). Thus, instead of (4.303) it is sufficient to consider the linear damped oscillator (2.192a) with natural frequency replaced by (4.304a, b) and the same forcing:

\(\ddot{x} + 2\lambda\dot{x} + \omega_0^2 (1 + b^2\psi^2)x = \text{Re}\{f_a \exp[i((\omega_0 + \varepsilon)t)]\} \equiv \text{Re}\{f_a \exp(i\omega_0 t)\}.\) (4.305)

Excluding free oscillations, the forced oscillation (4.306a) at the applied frequency in (4.305) leads to (4.306b):

\(x(t) = \text{Re}\{b \exp(i\omega_0 t)\};\) \(f_a = b\left[\omega_0^2(1 + b^2\psi^2) + 2i\lambda\omega_0 - \omega_0^2\right].\) (4.306a, b)

where (4.302c) may be substituted leading to (4.306c):

\(f_a = b\left[2\omega_0^3b^2\psi + \omega_0^3b^4\psi^2 + 2i\lambda\omega_0 + 2i\lambda\varepsilon - 2\omega_0\varepsilon_0 - \varepsilon^2\right].\) (4.306c)

Neglecting the higher order terms (4.307a-c), the relation (4.306c) between the amplitudes of forcing \(f_a\) and oscillation \(b\) simplifies to (4.307d):

\(\varepsilon^2, \lambda\varepsilon << \omega_0^2 b^2\psi; \quad b^4\psi^2 << 1: \quad f_a = 2b\omega_0 (\omega_0 b^2\psi - \varepsilon + i\lambda).\) (4.307a-d)

Taking the modulus of (4.307d) leads to (4.308a):

\(\left(\frac{|f_a|}{2\omega_0}\right)^2 = b^2\left[(\omega_0 b^2\psi - \varepsilon)^2 + \lambda^2\right]; \quad \omega_\pm - \omega_0 = \varepsilon_\pm = \omega_0 b^2\psi \pm \sqrt{\left(\frac{|f_a|}{2\omega_0 b}\right)^2 - \lambda^2},\) (4.308a, b)

implying that for each pair of amplitudes \((f_a, b)\) there are two oscillation frequencies \(\omega_\pm\) shifted from the natural frequency by (4.308b).

The roots of (4.308a) specify the amplitude of oscillation \(b\) as a function of the frequency difference \(\varepsilon\) from the natural frequency (Figures 4.10a-d). Differentiation of (4.308a) with regard to \(\varepsilon\) leads to:

\(0 = \frac{db}{d\varepsilon}\left[(\omega_0 b^2\psi - \varepsilon)^2 + \lambda^2\right] + b(\omega_0 b^2\psi - \varepsilon)\left(2\omega_0\psi b\frac{db}{d\varepsilon} - 1\right) = \frac{db}{d\varepsilon}\left[(\omega_0 b^2\psi - \varepsilon)(3\omega_0 b^2\psi - \varepsilon) + \lambda^2\right] - b(\omega_0 b^2\psi - \varepsilon),\) (4.309a)

![](img/2f28ef3b4818de10a3784331b7d186ff_194_0.png)

![](img/2f28ef3b4818de10a3784331b7d186ff_194_1.png)

![](img/2f28ef3b4818de10a3784331b7d186ff_194_2.png)

![](img/2f28ef3b4818de10a3784331b7d186ff_194_3.png)

FIGURE 4.10
The resonances of a non-linear oscillator with the potential a quartic function of the position leads to an amplitude b that is a symmetric function of the difference ε = ω - ω0 between the applied and natural frequency when the excitation amplitude is small (a). As the excitation amplitude increases (b) the curve becomes unsymmetric with larger amplitude of oscillation at applied larger than natural frequency, until (c) a vertical slope occurs at a threshold amplitude f_ε. Beyond (d) the threshold amplitude, (i) there is one amplitude for each frequency as before (a-c) only outside the range (ε1, ε2); (ii) inside this range of frequencies there are three amplitudes, of which only the highest and lowest are stable. This leads to three situations: (i/ii) starting at A(f) at low (high) frequency, and increasing (decreasing) the frequency there is a downward CE (upward DB) amplitude jump at the higher ε1 (lower ε2) frequency in the hysteresis range; (iii) continuing (b) and (ii) it is possible to stay within the hysteresis range ε1 ≤ ε ≤ ε2 by describing the hysteresis loop with jumps at CD and EF.

that specifies the slope:

\(\frac{db}{d\varepsilon} = \frac{b(\omega_0 b^2 \psi - \varepsilon)}{\varepsilon^2 - 4\omega_0 b^4 \psi^2 + 3\omega_0^2 b^2 \psi^4 + \lambda^2}.\) (4.309b)

The cubic equation (4.308a) in \(b^2\) with real coefficients shows that for each forcing amplitude \(|f_\varepsilon|\) and frequency shift \(\varepsilon\) there are three roots for the square of the amplitude of oscillation \(b^2\), of which: (i) one must be real (i-a, b, c); the other two are either (ii-a) real and distinct, (ii-b) a double real root, or (ii-c) a complex conjugate pair. The three cases (a, b, c) are considered next (subsection 4.6.2).

## 4.6.2 Multiple Amplitudes for the Same Frequency

In the case of the linear (4.310a) damped oscillator the amplitude (4.308a) is symmetric (Figure 4.10a) relative to the natural frequency (4.310b), where it is maximum (4.310c):

\(\psi = 0: \quad b(\varepsilon) = \frac{f_\varepsilon}{2\omega_0 \varepsilon^2 + \lambda^2}, \quad b_m = b(0) = \frac{f_\varepsilon}{2\omega_0 \lambda}.\) (4.310a-c)

in agreement with (2.201d) \(\equiv\) (4.310c). If the non-linearity parameter is non-zero the amplitude curve becomes unsymmetric (Figure 4.10b) and is shifted toward frequencies above the natural frequency, as follows from (4.309b) \(\equiv\) (4.311a) where (4.311b) are the roots of the denominator:

\(\frac{db}{d\varepsilon} = \frac{b(\omega_0 b^2 \psi - \varepsilon)}{(\varepsilon - \varepsilon_+)(\varepsilon - \varepsilon_-)}, \quad \varepsilon_{\pm} = 2\omega_0 b^2 \psi \pm \sqrt{\omega_0^2 b^4 \psi^2 - \lambda^2}.\) (4.311a, b)

The amplitude curve has one (two) vertical tangent(s) [Figure 4.10c(d)] when \(db/d\varepsilon = \infty\) in (4.311a), implying that the denominator vanishes, and the frequency difference (4.309b) equals one of the roots (4.311b) that may coincide (be different). Thus three cases arise. The intermediate case II of a single (4.312a) vertical tangent (Figure 4.10c) in (4.311b):

\(\frac{db}{d\varepsilon} = 0: \quad [b(\varepsilon_0)]^2 = \frac{\lambda}{\omega_0 \psi} = b_0^2, \quad \varepsilon_0 = \varepsilon_+ = \varepsilon_- = 2\omega_0 b_0^2 \psi = 2\lambda,\) (4.312a-c)

\(|f_\varepsilon| = 2\sqrt{2}\omega_0 b_0^3 = 2\sqrt{2}\omega_0 \lambda b_0 \equiv f_0,\) (4.312d)

leading (4.308a) to a forcing amplitude (4.312d).

In the case I of forcing amplitude (4.313a) less than (4.312d), the oscillation amplitude (4.313b) is less than (4.312a), the roots (4.311b) are complex conjugate (4.313c), and there is no vertical tangent anywhere:

\(|f_a| < f_0: \quad b^2 < \frac{\lambda}{\omega_0 \psi}, \quad \varepsilon_- = (\varepsilon_+)^*, \quad \frac{db}{d\varepsilon} \neq \infty, \quad (4.313a-d)\)

so there is only one amplitude for each frequency (Figure 4.10b). In the case III of forcing amplitude (4.314a) larger than (4.312d): (i) the oscillation amplitude (4.314b) exceeds (4.312b); (ii) there are two (4.314d, e) distinct (4.314c) vertical tangents:

\(|f_a| > f_0: \quad b^2 > \frac{\lambda}{\omega_0 \psi}, \quad \varepsilon_+ > \varepsilon_- > 0, \quad \frac{db}{d\varepsilon_+} = 0 = \frac{db}{d\varepsilon_-}, \quad (4.314a-e)\)

\(\omega_0 + \varepsilon_- < \omega < \omega_0 + \varepsilon_+: \quad \Delta\omega = \varepsilon_+ - \varepsilon_- = 2\sqrt{\omega_0^4 b^4 \psi^2 - \lambda^2} \le 2\omega_0 b^4 \psi, \quad (4.314f-h)\)

(iii) outside (inside) the frequency range (4.314g) between the vertical tangents there is one (are three) amplitudes for each frequency (Figure 4.10d); (iv) the frequency range (4.314g) is largest in the absence of damping (4.314h), reduces in the presence of damping, and disappears if damping exceeds the value (4.312b); and (v) in the frequency range (4.314f) are possible amplitude jumps and a hysteresis loop (subsection 4.6.3), corresponding to the case III above (subsection 4.6.2).

## 4.6.3 Amplitude Jumps and Hysteresis Loop

The theorem on stability boundaries (subsection 4.8.2) states that the parts of the curve facing downward (upward), in a dashed (solid) line in Figure 4.10d are unstable (stable); thus, in the interval \((\varepsilon_1, \varepsilon_2)\) only the highest and lowest amplitude of the motion are stable (Figure 4.10d) implying that: (i) starting from a high frequency the amplitude follows the curve \(FED\), then jumps \(DB\) up at \(\varepsilon_1\) from \(b_1\) to \(b_1'\), and then follows \(BA\); (ii) starting at low-frequency the amplitude follows \(ABC\), then jumps down \(CE\) at \(\varepsilon_2\) from \(b_2'\) to \(b_2\), and then follows \(EF\); (iii) starting in the interval \((\varepsilon_1, \varepsilon_2)\) the amplitude goes around the hysteresis loop \(BGCEBD\), thus performing (extracting) work due to the applied external force, depending on the direction clockwise (counterclockwise) in the Figure 4.10d. The maximum amplitude of oscillation corresponds to zero slope (4.315a) in (4.309b) \(\equiv\) (4.311a), leading to (4.315b) and the frequency (4.315c) \(\equiv\) (4.304a):

\(\frac{db}{d\varepsilon_m} = 0: \quad \varepsilon_m = \omega_0 b^2 \psi; \quad \omega_0 + \varepsilon_m = \omega, \quad |f_a| = 2\omega_0 \lambda b_m, \quad b_m = \frac{|f_a|}{2\omega_0 \lambda}, \quad (4.315a-e)\)
