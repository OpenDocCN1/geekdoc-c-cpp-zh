
## NOTE 5.13: Electromagnetic Waves in a Medium with Non-Uniform Wave Speed

The propagation of electromagnetic waves (2.39a, b) ≡ (5.258e) is described (problem 171) by the classical wave equation:

```
\(\Phi = \{E, B\}, q = 0 = J, \sigma_e = 0, \epsilon_{em} = c(x) : \frac{1}{[c(x)]^2} \frac{\partial^2 \Phi}{\partial t^2} = \frac{\partial^2 \Phi}{\partial x^2} + \frac{\partial^2 \Phi}{\partial y^2} + \frac{\partial^2 \Phi}{\partial z^2}, \quad (5.258a-e)\)
```

where: (i) the dependent or wave variable is any Cartesian component of electric field or magnetic induction; (ii) there are no wave sources, that is, the medium is devoid (5.258b) of electric charges or currents; (iii) the electrical resistivity is neglected (5.258c), corresponding to infinite conductivity so that waves are not dissipated as they propagate; and (iv) in the classical wave equation (5.258e) the speed of propagation of electromagnetic waves (5.258d) is assumed to depend only on one coordinate x in the direction of non-uniformity of the medium. The electromagnetic wave equation in a steady inhomogeneous medium (note 7.14) is not of the form (5.258e); the latter will be considered next as the expression often used in the literature with the variation of wave speed interpreted as index of refraction of the medium. Since the properties of the medium do not depend on time t or on the transverse Cartesian coordinates (y, z) a Fourier integral representation (1.549e) ≡ (5.259) is used:

```
\(\Phi(x, y, z, t) = \int \int \int d\omega \int dk_y \int dk_z \Psi(k_x, k_y, k_z, \omega) \exp[i(k_y y + k_z z - \omega t)], \quad (5.259)\)
```

where \(\Psi\) is the spectrum for a wave of frequency \(\omega\) and transverse wave-numbers \((k_y, k_z)\) in the directions \((y, z)\) at the position x. The implication of (5.259) is (Note 5.14) that the waves are non-sinusoidal (sinusoidal) in x (y, z).

## NOTE 5.14: Non-sinusoidal (Sinusoidal) Waves with Variable (Constant) Speed of Propagation

Consider a sinusoidal oscillation with constant frequency \(\omega\) and amplitude A at (5.260a) position x = 0:

```
\(\Phi(0, t) = A \cos(\omega t): \quad \Phi(x; t) = A \cos\left\{ \omega \left[ t \mp \int^x \frac{d\xi}{c(\xi)} \right] \right\}, \quad (5.260a, b)\)
```

and add a non-uniform speed of propagation c(x) in (5.260b). In (5.260b) the upper (-) (lower +) sign corresponds to propagation to the right (left; that is, the positive (negative) x-direction. The effect of the speed of propagation can be simulated (Figure 5.22) assuming a harmonic oscillation (5.260a) with frequency \(\omega\) and amplitude A and pulling the paper with propagation velocity

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_109_0.png)

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_109_1.png)

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_109_2.png)

### FIGURE 5.22: Consider a harmonic oscillation in time with frequency \(\omega\) and amplitude \(A\) at \(x = 0\): (i) pulling the paper with uniform velocity c leads to a sinusoidal wave with equally spaced zeros or nodes (Figure 5.22b); (ii) pulling the paper with increasing (decreasing) velocity leads (Figure 5.22a (c)) to a non-sinusoidal wave with nodes increasingly (decreasingly) spaced.

$c(x)$ in the $x$-direction. If the speed of propagation is constant (Figure 5.22b) the waves are sinusoidal with equally spaced zeros or nodes; if the propagation speed increases (decreases) with distance [Figure 5.22a] (c) the nodes become progressively more (less) spaced and the waves are no longer sinusoidal. Since the wave speed does not depend on time $t$ [and] on the transverse coordinates $(y, z)$ the waves are sinusoidal, and differentiation corresponds (5.261a-c) to multiplication by the frequency (transverse wavenumber) times $-\mathrm{i}(+i)$:

\(\left\{ \frac{\partial}{\partial t}, \frac{\partial}{\partial y}, \frac{\partial}{\partial z}, \frac{\partial}{\partial x} \right\} \Phi(x,y,z,t) \leftrightarrow \left\{ -\mathrm{i}\omega, \mathrm{i}k_y, \mathrm{i}k_z, \frac{d}{dx} \right\} \Psi(x;k_y,k_z,\omega);\) (5.261a-c)

substitution of (5.261a-c) in (5.258e) leads to:

\(\frac{d^2\Psi}{dx^2} + \left[ \frac{\omega^2}{[c(x)]^2} - (k_x)^2 - (k_y)^2 \right] \Psi = 0,\) (5.262)

showing that (problem 172) the waves are not sinusoidal in the $x$-direction of variable of the wave speed. The differential equation (5.262) is of the invariant form (5.242b) = (5.252b) = (5.263a):

\(\frac{d^2\Psi}{dx^2} + [K(x)]^2 \Psi = 0: \quad I(x) = [K(x)]^2 = \frac{\omega^2}{[c(x)]^2} - k^2, \quad k^2 \equiv (k_y)^2 + (k_z)^2,\) (5.263a-c)

where: (i) the transverse wavenumber (5.263c) is constant; (ii) the longitudinal wavenumber (5.263b) depends on position, and its square plays the role of invariant.

## NOTE 5.15: Transition from Propagating to Evanescent Waves

The turning points correspond to zero longitudinal wavenumber. For example, if the wave speed is monotonic increasing (5.264a) there is a single turning point (5.264b):

\(\frac{dc}{dx} > 0: \quad K(x_c) = 0 \Leftrightarrow c(x_c) = \pm \frac{\omega}{k}.\) (5.264a-c)

where the propagation speed (5.264c) equals the wave frequency divided by the transverse wavenumber (Figure 5.23). Thus:

\(\Psi_\pm(x;k_y,k_z,\omega) = C_\pm \times \left\{ \begin{array}{ll} \exp(\pm i|K|x) & \text{if } x << x_c, \\ \exp(-|K|x) & \text{if } x >> x_c, \end{array} \right.\) (5.265a) (5.265b)

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_111_0.png)

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_111_1.png)

### FIGURE 5.23: The transition between light (and darkness) occurs (Figure 5.21) for: (a) wave transmission (total reflection) at an interface between two media (Figure 1.22.1), that is a discontinuity in wave speed; (b) for gradual variation of the wave speed in a non-uniform medium. An example of case (b) is a medium with wave speed increasing monotonically in a direction x, so that there is a single turning point (Figure 5.23a) where the longitudinal wavenumber vanishes. Far before (after) the turning point the wavenumber is real (imaginary) corresponding to propagating (evanescent) waves (Figure 5.23b).

(Figure 5.23b) the waves propagate (5.265a) [become evanescent (5.265b)] before (after) the turning (Figure 5.23a). The preceding conclusions are approximate and can be reviewed (Notes 5.71–5.75) in the context of the exact theory of waves in non-uniform media whose properties vary rapidly on the scale of a wavelength. The case of waves in a medium whose properties vary on a lengthscale $L$ much larger the wavelength $K^2L^2 >> 1$ leads to ray theory (Notes 5.16–5.20), that improves on the approximation (5.265a, b) of constant longitudinal wavenumber. Considering the relation (5.257b) $\equiv$ (6.266a) between local wavelength and local wavenumber varying with position

$K(x) = \frac{2\pi}{\lambda(x)}; \quad \lim_{\lambda \to \infty} K = 0, \quad \lim_{\lambda \to 0} K = \infty, \quad (5.266a-c)$

there are two extremes: (i) oscillations cease at a turning point (Figures 5.18–5.23) that corresponds (Notes 5.10–5.15) to an infinite wavelength or zero longitudinal wavenumber (5.264b) $\equiv$ (5.226b); (ii) the opposite case of infinite wavenumber or zero wavelength (5.266c) corresponds to high-frequency waves propagating along rays (Figures 5.24–5.27) in analogy with particles along paths (Notes 5.16–5.19).

## NOTE 5.16: Light and Sound in the Ray Limit

The electromagnetic waves with very small wavelength propagating in a medium whose properties vary slowly in a wavelength can be interpreted as light rays (Figure 5.24) in an optical system or sound rays in air in analogy with particles travelling along a trajectory. The wave equation (5.258a–e) leads to an unforced linear second-order differential equation of the form (5.242b) with the invariant corresponding (5.267a) to the square of the longitudinal wavenumber (5.263b). Far from the turning points into the

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_112_0.png)

### FIGURE 5.24: Far from the turning points into the propagation zone, high-frequency waves with wavelength (5.287c) small (5.287a) compared with the lengthscale (5.284b) variation of properties of the medium waves can be represented by rays, in analogy with particles along a trajectory.
