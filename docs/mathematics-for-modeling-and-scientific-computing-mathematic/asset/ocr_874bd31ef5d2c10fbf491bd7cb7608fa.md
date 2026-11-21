We let \(F_{i+1/2}\) denote this common value, which will be the value of the numerical flux at the interface \(x_{i+1/2}\). In other words, we have

\(u_{i+1/2} = \frac{u_{i+1}k^+/h_{i+1} + u_i k^-/h_i}{k^+/h_{i+1} + k^-/h_i}.\)

Then, \(k_{i+1/2}\) is defined, so that \(F_{i+1/2} = k_{i+1/2} \frac{u_{i+1} - u_i}{h_{i+1/2}}\). We thus obtain the following expression for the numerical flux

\(F_{i+1/2} = \frac{2k^+k^-}{h_{i+1}k^- + k^+/h_{i+1} + k^-/h_i} \frac{h_{i+1/2}}{h_{i+1/2}} \frac{u_{i+1} - u_i}{h_{i+1/2}},\)

this is to say,

\(k_{i+1/2} = \frac{2h_{i+1/2}}{h_i/k^- + h_{i+1}/k^+}.\) [2.26]

When \(h_i = h_{i+1/2} = h\), this coefficient is just the harmonic mean \(1/k^- + 1/k^+\).

We have seen that the key point in establishing convergence of the finite volume method lies in the consistency property of the fluxes, which is equivalent to showing that

\(\lim_{h \to 0} R_{i+1/2} = \lim_{h \to 0} k_{i+1/2} \frac{u(\bar{x}_{i+1}) - u(\bar{x}_i)}{h_{i+1/2}} - w(\bar{x}_{i+1/2}) = 0,\)

where \(w(x) = (k \frac{d}{dx} u)(x)\). Even though \(k\) is discontinuous, the regularity of the second member \(f\) implies that \(w\) is a regular function (at least continuous for \(f \in L^2\), see lemma 2.1), and we will specify the required degree of regularity for the proof). We rewrite the desired quantity in the form

\(R_{i+1/2} = \frac{k_{i+1/2}}{h_{i+1/2}} \int_{\bar{x}_i}^{\bar{x}_{i+1}} \frac{w(y)}{k(y)} dy - w(\bar{x}_{i+1/2}).\)

Now, we have

\(w(y) = w(\bar{x}_{i+1/2}) + \int_0^1 w'(\bar{x}_{i+1/2} + \theta(y - \bar{x}_{i+1/2}))(y - \bar{x}_{i+1/2}) d\theta\)

which leads to

\(R_{i+1/2} = w(\bar{x}_{i+1/2}) \left( \frac{k_{i+1/2}}{h_{i+1/2}} \int_{\bar{x}_i}^{\bar{x}_{i+1}} \frac{dy}{k(y)} - 1 \right) + r_h\)