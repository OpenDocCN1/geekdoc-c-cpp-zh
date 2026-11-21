by a **dissipation function** (4.340b) that equals is the work performed by the friction force per unit time:

$dW = j(x)dt = j(\dot{x})xdt = -\Psi(\dot{x})dt.$ (4.341)

If the system has a limit cycle, the energy returns to the same value after a period and the integral of the dissipation function must be zero:

$0 = \oint dE = \oint (dE/dt)dt = -\oint \Psi(\dot{x})dt.$ (4.342)

Thus two cases are possible: (i) if there is dissipation (amplification) at least some of the time $\Psi > 0, \Psi < 0$, then (4.342) cannot be met, and a limit cycle cannot exist; that is, there is braking (growth) of the system down to rest (away from rest); (ii) a limit cycle is possible if dissipation $\Psi > 0$ and amplification $\Psi < 0$ balance over a period (4.342). An example is a **self-excited oscillator**: (i) dissipation dominates for large velocity, so the path is bounded; (ii) amplification dominates for small velocity so it cannot come to rest. As an example with both first and second-order cases is the homopolar disk dynamo considered next (subsection 4.7.2).

# ## 4.7.2 Homopolar Disk Dynamo Under Uniform Rotation

The electric current $J$ due an homopolar disk dynamo corresponds (4.343a) to an electrical circuit with total induction $L$ and resistance $R$:

$L\dot{J} + RJ = F_e, \quad F_e = \pm \frac{\Phi_m \Omega}{2\pi}, \quad \Phi_m = ZJ,$ (4.343a-c)

where the electromotive force is due to the magnetic flux $\Phi_m$ through the rim of the disk (4.343b) and $\Omega$ is the angular velocity; the magnetic flux (4.343c) equals the current $J$ times the mutual induction $Z$. The upper + (lower -) sign in (4.343b) corresponds to corotation (counterrotation); that is, the external wire carrying the current (Figure 4.16) in the same (opposite) direction as that of the rotation. Substituting (4.343c) in (4.343b) specifies the electromotive force (4.344b) driving the circuit (4.343a) = (4.344a):

$L\dot{J} + RJ = F_e = \pm \frac{Z\Omega}{2\pi}J; \quad J_x(t) = J_x(0) \exp \left[ - \left( R \mp \frac{Z\Omega}{2\pi} \right) \frac{t}{L} \right],$ (4.344a, b)

the integral (4.344b) of (4.344a) shows that an homopolar electric disk dynamo for (problem 122) counterrotation, that is the + sign below in (4.344b) acts as a **brake** in (4.345a) since the mutual inductance and angular velocity act (4.345c)