PROOF- If formula [A2.3] is \(\mathbb{P}_r\)-exact, then we have

\(\int_0^1 t^\ell d\tau = \frac{1}{\ell+1} = \sum_{m=1}^M \omega_m \tau_m^\ell\)

for all \(\ell \in \{0, ..., r\}\). Conversely, if these relations are satisfied, then, for all polynomials \(P(\tau) = \sum_{\ell=0}^r a_\ell \tau^\ell\), we have

\(\int_0^1 P(\tau) d\tau = \sum_{\ell=0}^r \frac{a_\ell}{\ell+1} = \sum_{\ell=0}^r a_\ell \left( \sum_{m=1}^M \omega_m \tau_m^\ell \right) = \sum_{m=1}^M \omega_m \left( \sum_{\ell=0}^r a_\ell \tau_m^\ell \right) = I_M(P).\)

Using these results, we shall seek to improve the order by working with polynomials of a higher degree. A polynomial of degree 2 defined over \([0, 1]\) can be expressed as

\(P(\tau) = a_0 + a_1 \tau + a_2 \tau^2 = P(0)\psi_0(\tau) + P(1/2)\psi_{1/2}(\tau) + P(1)\psi_1(\tau)\)

where the functions \(\psi_0, \psi_{1/2}, \psi_1\) are defined as in section 2.4.2:

\(\psi_0(\tau) = 2(1-\tau)(1/2-\tau), \quad \psi_{1/2}(\tau) = 4(1-\tau)\tau, \quad \psi_0(\tau) = 2\tau(\tau-1/2).\)

We thus have

\(\int_0^1 P(\tau) d\tau = \frac{1}{6}(P(0) + 4P(1/2) + P(1)).\)

We thus define the formula of numerical integration of type [A2.3], called *Simpson's rule*:

\(I^{\text{Sim}}[g] = \frac{1}{6}(g(0) + 4g(1/2) + g(1)).\)

For this method \(M=3\), the nodes \(\tau_m\) are the points \(0, 1/2, 1\) and the weights \(\omega_m\) are, respectively, \(1/6, 2/3, 1/6\). By definition, this method is \(\mathbb{P}_2\)-exact. However, we note that we also have \(\int_0^1 (\frac{3}{2}\tau^4 + \frac{1}{6}\tau^3 + \frac{1}{2}\tau^4 - \frac{1}{4})\); according to theorem A2.4, Simpson's rule is \(\mathbb{P}_3\)-exact. (But we have \(\int_0^1 \tau^4 + \frac{3}{2}\tau^3 + \frac{1}{2}\tau^4 = \frac{21}{5} \neq \frac{1}{5}\) thus it is not \(\mathbb{P}_4\)-exact.) It thus gives us an approximation method of order 4.