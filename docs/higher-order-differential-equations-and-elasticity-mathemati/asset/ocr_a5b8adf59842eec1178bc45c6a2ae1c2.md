# NOTE 6.20: Amplitude and Phase of the Forced Response

Substituting the forcing (6.851a) and the response (6.851b) in the forced wave equation (6.849) leads to the algebraic relation (6.852a) between the known (unknown) forcing (6.850e) response (6.851b) coefficients:

```
$$f_n = g_n \left( \frac{v}{\rho_1} + 2i\omega_n \chi - \omega_n^2 + \frac{T}{\rho_1} \frac{n^2 \pi^2}{L^2} + \frac{B}{\rho_1} \frac{n^4 \pi^4}{L^4} \right)$$ $$= g_n \left( \omega_n^2 + c_k^2 k_n^2 + b^2 k_n^4 - \omega_n^2 + 2i\omega_n \chi \right)$$ $$= g_n \left( \omega_n^2 - \omega_n^2 + 2i\omega_n \chi \right),$$ (6.852a-c)
```

where: (i) were introduced (6.852b) the natural frequency of the translational spring (6.803b), the decay (6.803a), the transverse elastic wave speed (6.804a), and the dispersive stiffness parameter (6.804c) in addition to the wavenumber (6.810d) of the n-th mode; and (ii) using (6.812a, b) mode frequency simplifies (6.852b) to (6.852c). Provided that the factor in brackets on the r.h.s. of (6.852c) does not vanish (6.853a), the amplitudes $g_n$ can be obtained by division (6.853b):

```
$$\omega_n - \omega_* \neq 0 \neq \chi; \quad g_n = \frac{f_n}{\omega_n^2 - \omega_*^2 + 2i\omega_n \chi} = F_n E_n e^{i\phi_n};$$ (6.853a-c)
```

the result (6.853b) $\equiv$ (2.193) is analogous to the response of a damped harmonic oscillator to sinusoidal forcing at the applied frequency $\omega_0$, replacing the single natural frequency $\omega_0$ by the mode frequencies $\omega_n$ with amplitudes (6.854a) and phases (6.854b, c):

```
$$\frac{1}{E_n} = \left| (\omega_n - \omega_*)^2 + 2i\omega_n \chi \right| = \left| (\omega_n^2 - \omega_*^2)^2 + 4\omega_*^2 \chi^2 \right|^{1/2},$$ (6.854a)
```

```
$$\phi_n = -arctan \left( \frac{2\omega_n \chi}{\omega_n^2 - \omega_*^2} \right) = arccot \left[ \frac{(\omega_n^2 - \omega_*^2)}{2\omega_n \chi} \right].$$ (6.854b, c)
```

Substitution of (6.853a-c; 6.854a-c) in (6.851b) specifies the responses with (without) damping [note 6.21 (6.22)].

# NOTE 6.21: Non-Resonant and Resonant Forcing with Damping

The particular integral of the wave equation (6.849) with forcing sinusoidal in time (6.850b) and of bounded fluctuation is space (6.850a, e) is the forcing specified equivalently: (i) by substituting (6.853b) in (6.851a, b) leading to (6.855a):