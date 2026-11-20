= \(\left( \frac{1}{C_0} \sqrt{\frac{2}{C}} \sin \left( \frac{|k| C_0 t}{\sqrt{2C}} \right) e^{ik(x-y)} \right)\)
\(+ \left( - \frac{\sqrt{2}}{C_0 \sqrt{C}} k | \sin \left( \frac{|k| C_0^2 t}{2} + \delta(t) \right) \right.\)
\(\left. \times \left( e^{-iky} \bar{\psi}_k^{(1)}(x) + e^{ikx} (\bar{\psi}_k^{(1)}(y))^* \right) . \right)\)
(10.19)

Here \(\vec{K}\) is the wave vector on the bottom of the spectrum of the well-defined free problem on \(\Omega\)

\(- \left( \frac{C_0^2}{2} \Delta \right) (e^{i \vec{K} \cdot \vec{x}}) = \frac{|\vec{K}|^2}{2} C_0^2 (e^{i \vec{K} \cdot \vec{x}}).\) (10.20)

Extensive applications of this direct problem in scalar wave propagation needs the explicity form of the wave field scatter \(q(x) = C^2(x)/C_0^2\) and will be left to geophysics oriented papers to appear elsewhere.

Finally, we would like to address ourselves to the important application of using Feynman-Kac path integrals representations to the classical problem of determining the electromagnetic field strength \(E(|(x,y); z, t])\) originating from a monochromatic point source and propagating in a medium characterized by a deterministic refractive index \(\eta(x,y,z)\) in the half-space \(R_+^3 = \{(x,y,z) | 0 \le z < \infty, (x,y) \in R^2\}\). In the well-known paraxial approximation ([6]), this paraxial pulse is supposed to have explicitly the following structural form

\(E_{(k,\eta)}((x,y); z, t) = \text{Real}\{A(x,y); z] e^{i(kz - \omega t)}\}\) (10.21)

where the (paraxial) amplitude \(A(x,y), z]\) satisfies the following two-dimensional Schrodinger initial value equation with the depth coordinate \(z\) playing the role of the time variable

\(\left( i \frac{\partial}{\partial z} + \frac{1}{2k} \Delta_{(x,y)} - k(1 - \eta(x,y,z)) \right) A(x,y); z] = 0.\) (10.22)

Here, the initial data condition is supposed to be known, namely:

\(A|(x,y); z \to 0^+] = B(x,y).\) (10.23)

Instead of the full set Eqs. (10.22)-(10.23), let us firstly solve them under the depth-independent condition on the refractive index \(\eta(x,y,z) := \eta(x,y)\). In order to implement such analysis, let us consider the Feynman propagator like problem associated to Equation (10.22) (\(k = \frac{1}{2}, \vec{r} = (x,y)\))

\(i \frac{\partial \psi}{\partial z} = - \frac{1}{2} \Delta_r \psi + V(\vec{r}) \psi + i \delta(\vec{r} - \vec{r}') \delta(z - z').\) (10.24)