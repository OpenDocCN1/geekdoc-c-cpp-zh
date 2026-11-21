\sqrt{(u(x+dx)-u(x))^2 + (x+dx-x)^2}. The energy corresponding to the stretching of the cord is proportional to the increase in length:

\mathcal{E} = k(x) \left( \sqrt{(u(x+dx)-u(x))^2 + dx^2} - dx \right).

We assume that the function \(x \mapsto u(x)\) is regular enough to use the expansion \(u(x+dx) - u(x) = \frac{\partial}{\partial x} u(x) dx + dx \epsilon(dx)\), with \(\lim_{h \to 0} \epsilon(h) = 0\). Then, we have

\mathcal{E} = k(x) \left( \sqrt{\left( \frac{\partial}{\partial x} u(x) + \epsilon(dx) \right)^2 dx^2 + dx^2} - dx \right),

and since we are considering infinitesimal elements \(0 < dx \ll 1\), we can replace \(\mathcal{E}\) with the approximate expression

\widetilde{\mathcal{E}} = k(x) \left( \sqrt{\left( \frac{\partial}{\partial x} u(x) \right)^2 + 1} - 1 \right) dx.

Moreover, the potential energy is the opposite of the work from the external force on that displacement, which is given by

-f(x)u(x) dx.

Note that, since \(f\) is a force density by length unit, this quantity has the homogeneity of a "force\(\times\)length" product, that is to say, mass \(\times \frac{\text{length}}{\text{time}^2}\), which is, indeed, the dimension of an energy. The total energy is obtained by adding all the infinitesimal elements, and we thus write

\mathcal{E}_{\text{Tot}}(u) = \int_0^1 \left\{ k(x) \left( \sqrt{\left( \frac{\partial}{\partial x} u(x) \right)^2 + 1} - 1 \right) - f(x)u(x) \right\} dx.

Next, we simplify the expression further by assuming that the displacement \(u\) and its derivative are small. We resort to the expansion \(\sqrt{1+y} = 1 + \frac{1}{2}y + \eta y(y)\), where \(\lim_{y \to 0} \eta(y) = 0\). Finally, we focus in this context on the functional

\widetilde{\mathcal{E}}_{\text{Tot}}(u) = \frac{1}{2} \int_0^1 k(x) \left( \frac{\partial}{\partial x} u(x) \right)^2 dx - \int_0^1 f(x)u(x) dx.

The cord's position at equilibrium under charge \(f\) is thus defined as the function \(x \mapsto u(x)\), which satisfies the boundary conditions \(u(0) = 0\) and \(u(1) = 0\) that minimize \(\widetilde{\mathcal{E}}_{\text{Tot}}\).