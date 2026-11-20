# 3.4 Appendix A: A Reduced Covariant String Model for the Extrinsic String

Our aim in this appendix is very modest: we write a covariant action for the elastic string and quantize in the Polyakov's path integral framework a truncated version of the covariant written theory.

Let us start our study by considering the classical action for the elastic string in the conformal gauge.

$$S_0 = \frac{1}{2\pi\alpha'} \int d^2z \rho + \gamma \int d^2z \rho \left[ \left(-\frac{1}{\rho}\partial^2 X\right)^2 + i\frac{\lambda_{ab}}{\rho}(\partial_a X \partial_b X - g_{ab}) \right].$$ (A-1)

The string surface is described by $X = X(z)$, where $X$ is the surface vector position in $D$ Euclidean dimensions; $z_a$ ($a = 1, 2$) are the coordinates of the world sheet. The first term in (A-1) is the Nambu term with the string tension equal to $1/2\pi\alpha$. The second term is the square of the extrinsic curvature with the rigidity coupling constant denoted by $\gamma$ ($\gamma = \lim_{N_c \to \infty} (g^2(N_c))$) and $\lambda^{ab}(z)$ is a Lagrange multiplier which insures that the metric ($g_{ab}$) coincides with the intrinsic metrics ($\partial_a X \partial_b X$).

Let us consider a covariant version of action (A1) by promoting $\rho(z) = g_{ab}(z)$ to be a dynamical field. This procedure yields the following action

$$S_1[X(z), g_{ab}(z), \lambda_{ab}(z)] = \frac{1}{2\pi\alpha} \int d^2z \sqrt{g} + \int d^2z \sqrt{g} [\gamma(-\Delta_g X)^2 + i\lambda_{ab}(g_{ab} - \partial_a X \partial_b X)].$$ (A-2)

Here $\sqrt{g(z)} = \det(g_{ab}(z))$ and $-\Delta g = -\frac{1}{\sqrt{g}}\partial_a(g^{ab}\sqrt{g}\partial_b)$ is the Laplace-Beltrami operator associated to the intrinsic metric $g_{ab}(z)$.

In the Polyakov's path integral quantization effective framework the partition functional for the theory (A-1) should be given by

$$Z = \int D^c[g^c]D^c[X]D^c[\lambda_{ab}] \times \exp -S_1[X(z), g_{ab}(z), \lambda_{ab}(z)]$$ (A-3)

where the functional measures are the DeWitt covariant functional measures [1].

Let us suppose that the constraint field in approximated by the intrinsic metric $\lambda_{ab}(z) = \langle \lambda \rangle g_{ab}(z)$. (The covariant version of the usual mean field approximation $\lambda_{ab}(z) = i(\lambda)\delta_{ab}$ with $\langle \lambda \rangle$ a positive fixed value.) As a consequence of this hypothesis we get the truncated theory.

$$Z_{(T)} \equiv D^c[g^c]D^c[X] \exp -S^{(T)}[g_{ab}(z), X(z)]$$ (A-4)