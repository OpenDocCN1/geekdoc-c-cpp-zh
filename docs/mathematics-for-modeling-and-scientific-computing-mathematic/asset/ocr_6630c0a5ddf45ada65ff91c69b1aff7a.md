This quantity is well defined since, by assuming \(\text{supp}(\zeta) \subset [-R+R]\), for all fixed \(t\), \(x \mapsto \psi(t,x)\) is supported in \([-R - c(t - T), R + c(t - T)]\). We even have \(I \in C^1(\mathbb{R})\) with \(I(0) = 0\) and \(I(T) = - \int v(T,x)\zeta(x) dx\). We shall finish by showing that \(I\) is identically null. Let \(\theta \in C_c^\infty(\mathbb{R})\). By using integrations by parts, we evaluate

\(\int_{\mathbb{R}} I(t)\theta'(t) dt = \int\int_{\mathbb{R}\times\mathbb{R}} \partial_t v(t,x)\psi(t,x)\theta'(t) dx dt - \int\int_{\mathbb{R}\times\mathbb{R}} v(t,x)\partial_t\psi(t,x)\theta'(t) dx dt\)
\(= \int\int_{\mathbb{R}\times\mathbb{R}} \partial_t v(t,x)\partial_t(\psi(t,x)\theta'(t)) dx dt - \int\int_{\mathbb{R}\times\mathbb{R}} \partial_t v(t,x)\partial_t\psi(t,x)\theta(t) dx dt\)
\(- \int\int_{\mathbb{R}\times\mathbb{R}} v(t,x)\partial_t\psi(t,x)\theta'(t) dx dt\)
\(= \int\int_{\mathbb{R}\times\mathbb{R}} \partial_t v(t,x)\partial_t(\psi(t,x)\theta'(t)) dx dt + \int\int_{\mathbb{R}\times\mathbb{R}} v(t,x)\partial_t(\partial_t\psi(t,x)\theta(t)) dx dt\)
\(- \int\int_{\mathbb{R}\times\mathbb{R}} v(t,x)\partial_t\psi(t,x)\theta'(t) dx dt\)
\(= \int\int_{\mathbb{R}\times\mathbb{R}} \partial_t v(t,x)\partial_t(\psi(t,x)\theta'(t)) dx dt + \int_{\mathbb{R}} v(t,x)\partial_x^2\psi(t,x)\theta(t) dx dt\)
\(= \int\int_{\mathbb{R}\times\mathbb{R}} \partial_t v(t,x)\partial_t(\psi(t,x)\theta'(t)) dx dt + \int_{\mathbb{R}} v(t,x)c^2\partial_x^2\psi(t,x)\theta(t) dx dt\)
\(= \int\int_{\mathbb{R}\times\mathbb{R}} (\partial_t - c\partial_x)v(t,x)(\partial_t + c\partial_x)(\psi(t,x)\theta(t)) dx dt = 0.\)

We can apply this reasoning again to

\(\theta(t) = \int_0^t \left( h(\tau) - \kappa(\tau) \int_0^T h(s) ds \right) d\tau\)

where \(h\) and \(\kappa\) are continuous functions, supported in \([0, T]\), additionally with \(\int_0^T \kappa(s) ds = 1\). In particular, \(\theta\) is \(C^1\) over \([0, T]\) (without loss of generality, we assume here that \(T > 0\)) and satisfies \(\theta(0) = 0\) as well as \(\theta(T) = 0\) (thanks to the normalization hypothesis over \(\kappa\), which justifies the integrations by parts carried out above. As \(\theta'(t) = h(t) - \kappa(t) \int_0^T h(s) ds\), we thus obtain

\(\int_{\mathbb{R}} I(t)\theta'(t) dt = \int_0^T (I(t)\theta'(t) dt = 0 = \int_0^T \left( I(t) - \int_0^T I(s)\kappa(s) ds \right) h(t) dt.\)

With this being satisfied for all test functions \(h\), we deduce that \(I(t)\) is constant over \([0, T]\) with \(I(0) = 0\), thus \(I(t) = 0\) over \([0, T]\), and finally \(v(t,x) = 0\).