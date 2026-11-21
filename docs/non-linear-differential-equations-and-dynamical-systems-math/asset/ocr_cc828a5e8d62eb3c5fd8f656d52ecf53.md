with natural \(\omega_0\) and excitation \(\omega_s\) frequencies. The **response** of the oscillator to weak damping (4.185a, b) is (4.185c):

\(b^2, \lambda^2 << \omega_0^2, \omega_s^2: \quad x(t) = e^{(-b-\lambda)t} A(t) \cos(\omega t - \phi); \quad (4.185a-c)\)

where the phase is constant and the amplitude a function of time. It is assumed that the amplitude is a slowly varying function of time; that is, the time scale is long compared to the period of oscillation (4.186a) so that the time derivative of (4.185c) applies (4.186c) only to the cosine term:

\(\frac{\dot{A}}{A} \lll \omega, b - \lambda: \quad \dot{x}(t) = e^{(-b-\lambda)t} \omega A(t) \sin(\omega t - \phi), \quad (4.186a-c)\)

and the exponential term is also not differentiated on account of (4.186b). The exponential factor in (4.185c- 4.186c) is common to all terms of (4.184; 4.185c) and will be omitted in the sequel, for example when substituting (4.186c) in (4.184), leading to (4.187a):

\(m\ddot{x} + \mu\dot{x} + kx = -2khA \cos(\omega_s t) \cos(\omega t - \phi) = -khA \left\{ \cos[(\omega_s - \omega)t + \phi] + \cos[(\omega_s + \omega)t - \phi] \right\}, \quad (4.187a, b)\)

with ((II.5.88a) \(\equiv\) (4.177a) used in (4.187b). For the strongest parametric resonance to occur the excitation frequency must equal twice the natural frequency (4.174b) \(\equiv\) (4.188a), leading from (4.187b) to (4.188b):

\(\omega_s - \omega = \omega: \quad m\ddot{x} + \mu\dot{x} + kx = -khA \left[ \cos(\omega t + \phi) + \cos(3\omega t - \phi) \right], \quad (4.188a, b)\)

where the oscillation at triple frequency in the second term on the r.h.s. of (4.188b) is a higher order effect discarded in the sequel.

The total energy (2.14) \(\equiv\) (4.198a); that is, kinetic plus potential, has a rate of change with time (4.119b) specified by (4.189c) where (4.188b) was used with only the oscillation at frequency \(\omega\) in the first term on the r.h.s.:

\(2E = m\dot{x}^2 + kx^2: \quad \frac{dE}{dt} = \dot{x}(m\ddot{x} + kx) = -\mu\dot{x}^2 - khA\dot{x} \cos(\omega t + \phi). \quad (4.189a-c)\)

The first term on the r.h.s. of (4.189c) causes a decay of the total energy with time due to the dissipation function, whose average over a period is given (4.186c) by (4.190a-c), using (2.119b):

\(\theta = \omega t - \phi: \quad \Psi \equiv \mu \langle \dot{x}^2 \rangle = \mu \omega^2 A^2 \langle \sin^2 \theta \rangle = \frac{1}{2} \mu \omega^2 A^2. \quad (4.190a-c)\)