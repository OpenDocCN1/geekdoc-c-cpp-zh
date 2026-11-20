By combining (C-15) with (C-14) and coming back to the real coupling constant \( g \), we obtain the final expression for the Jacobian (8a) after integrating the differential equation (C-12)

\(\log \det \mathcal{D}(B_\mu, A_\mu^{(n)}) - \log \det \mathcal{D}(B_\mu = 0, A_\mu^{(n)})\)
\(= \frac{g^2}{\pi} \int d^2x \frac{1}{2}(\partial u)^2 + \frac{g}{\pi} \int d^2x \varepsilon_{\mu\nu} F_{\mu\nu}(A_\mu^{(n)})u\)
\(- igC(\sum_{l=1}^n \int d^2x \chi_{(0),l}^+(x)u(x)\psi_{(0),l}(x))\) (C-16)

where we have used the unitarity of the matrix \(\exp\{ig\gamma_5 u\}\) to evaluate (C- 16) and \(C(\varepsilon)\) is the usual infrared divergence contribution for the zero-mode term, which can be made finite by a multiplicative renormalisation of the Thirring coupling constant \( g \).

The generating functional thus takes the simple form

\(Z[\eta, \bar{\eta}, A_\mu^{(n)}]\)
\(= \int \widehat{\mathcal{D}}[u] \exp \{ - \frac{1}{2} \int d^2x \left[ \left( 1 - \frac{g^2}{\pi} \right) (\partial u)^2 \right] (x)\)
\(- \frac{g}{\pi} \int d^2x (\varepsilon_{\mu\nu} F_{\mu\nu}(A_\mu^{(n)})u(x))\)
\(\times \exp \left( - ig \int d^2x \chi_{(0),l}^+(x)u(x)\psi_{(0),l}(x) \right) \} Z_{(0)}[\eta, \bar{\eta}, A_\mu^{(n)}, u]\) (C-17)

with \(Z_{(0)}[\eta, \bar{\eta}, A_\mu^{(n)}, u]\) being the generating functional for the fermions in the pure vortex field configuration

\(Z_{(0)}[\eta, \bar{\eta}, A_\mu^{(n)}, u] = \int D[\chi] D[\bar{\chi}]\)
\(\times \exp \left( - \int d^2x (\bar{\chi} \mathcal{D}(A_\mu^{(n)})\chi + \bar{\chi} \exp ig\gamma_5 u \eta + \bar{\eta} \exp ig\gamma_5 u \chi) \right) .\) (C-18)

Let us exemplify our approach by calculating the two-point fermion correlation function for an external vortex field with topological charge 1. By functional differentiation of \(Z_{(0)}[\eta, \bar{\eta}, A_\mu^{(n)}, u]\) twice, we get

\((\bar{\chi} \exp ig\gamma_5 u)_\alpha(x)(\exp ig\gamma_5 u \chi)_\beta(y)\)
\(= [\exp(ig\gamma_5 u(x)) S^{(1)}(x-y) \exp(ig\gamma_5 u(y))]_{\alpha\beta} \times \det(\mathcal{D}(A_\mu^{(n)}))\) (C-19)