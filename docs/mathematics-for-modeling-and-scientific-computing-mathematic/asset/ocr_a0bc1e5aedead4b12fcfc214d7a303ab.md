which are associated with the spectral radius and normalized by \(|V| = 1, V \cdot \phi = 1\). We calculate

\(\frac{1}{2} \frac{d}{dt} \sum_{j=1}^n \left( e^{-\rho t} \frac{y_j(t)}{v_j} \right)^2 v_j \phi_j\)
\(= \sum_{j=1}^n e^{-2\rho t} \frac{y_j(t)}{v_j} \left( \frac{-\rho y_j(t)}{v_j} + \frac{(Ay(t))_j}{v_j} \right) v_j \phi_j\)
\(= \sum_{j=1}^n e^{-2\rho t} \left( -\rho v_j \phi_j \left( \frac{y_j(t)}{v_j} \right)^2 + \sum_{k=1}^n a_{j,k} y_k(t) \left( \frac{y_j(t)}{v_j} \phi_j \right) \right)\)

However, we have

\(\rho v_j \phi_j = \frac{1}{2} \sum_{k=2}^n a_{j,k} v_k \phi_j + \frac{1}{2} \sum_{k=1}^n a_{k,j} \phi_k v_j\)

which allows us to write

\(\frac{1}{2} \frac{d}{dt} \sum_{j=1}^n \left( e^{-\rho t} \frac{y_j(t)}{v_j} \right)^2 v_j \phi_j\)
\(= -\frac{1}{2} \sum_{j=1}^n \sum_{k=1}^n e^{-2\rho t} a_{j,k} \left( v_k \phi_k \left( \frac{y_j(t)}{v_j} \right)^2 + v_k \phi_j \left( \frac{y_k(t)}{v_k} \right)^2 - 2 v_k \phi_k \frac{y_j(t)}{v_j} \frac{y_k(t)}{v_k} \right)\)
\(= -\frac{1}{2} \sum_{j=1}^n \sum_{k=1}^n a_{j,k} v_k \phi_j \left( e^{-\rho t} \frac{y_k(t)}{v_k} - e^{-\rho t} \frac{y_j(t)}{v_j} \right)^2.\)

We denote the right-hand term as \(-D(t)\). This calculation shows that the positive-valued function \(H : t \mapsto \sum_{j=1}^n \left( e^{-\rho t} \frac{y_j(t)}{v_j} \right)^2 v_j \phi_j\) is decreasing on \(\mathbb{R}^+\) and thus has a limit \(H_\infty \ge 0\) when \(t \to \infty\), and also \(t \mapsto D(t) \in L^2(\mathbb{R}^+)\). Let \((t^{(\nu)})_{\nu \in \mathbb{N}}\) be an increasing sequence that tends towards \(+\infty\). We can apply the Arzela-Ascoli theorem to the sequence of functions \(z^{(\nu)}(t) = e^{-\rho t(t+\nu)} y_j(t+t^{(\nu)})\) because these functions are uniformly bounded. Even if it means extracting a subsequence denoted as \((t^{(\nu_m)})_{m \in \mathbb{N}^*}\), we may assume that \(z_j^{(\nu_m)}\) converges uniformly on \([0, T], 0 < T < \infty\), towards a limit \(\ell_T^{(\nu)}(t)\). However, we have

\(H(t + t^{(\nu_m)}) + \int_{t^{(\nu_m)}}^{t+t^{(\nu_m)}} D(s) \, \mathrm{d}s = H(t + t^{(\nu_m)}) + \int_0^t D(s + t^{(\nu_m)}) \, \mathrm{d}s = H(t^{(\nu_m)}).\)