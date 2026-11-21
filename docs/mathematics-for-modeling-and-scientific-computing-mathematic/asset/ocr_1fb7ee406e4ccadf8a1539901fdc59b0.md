Scheme [3.2] takes the matrix form

\(\frac{1}{\Delta t}(U^{n+1} - U^n) = \kappa A_h U^n + F^{n+1},\)

where \(F^{n+1}\) is the vector with coordinates \(f_1^{n+1}, \dots, f_J^{n+1}\). We associate the sequence \(u_j^n\) defined by (3.2) with the sequence of functions over \([0, 2\pi]\) by

\(x \mapsto u^n(x) = \sum_{j=0}^J u_j^n \mathbf{1}_{\Delta x \le x < (j+1)\Delta x}(x)\)

which we extend over \(\mathbb{R}\) with \(2\pi-\)periodicity. We label as \(L_\#^2\) the set of functions \(g : \mathbb{R} \to \mathbb{R}\) which are \(2\pi-\)periodic and satisfy

\(\|g\|_{L_\#^2}^2 = \int_0^{2\pi} |g(y)|^2 dy < \infty.\)

Thus, we note that

\(\|u^n\|_{L_\#^2}^2 = \Delta x \sum_{j=0}^J |u_j^n|^2.\)

# DEFINITION 3.1.– We say that scheme [3.2] is \(L^2-\)stable, if we have

\(\|u^n\|_{L_\#^2} \le \|u^0\|_{L_\#^2} + \Delta t \sum_{m=1}^n \|F^m\|_{L_\#^2}.\)

# NOTE 3.2.– The quantity \(\Delta t \sum_{m=1}^n \|F^m\|_{L_\#^2}\) can be interpreted as the \(L^1(0, (n+1)\Delta t)\) norm of the step-wise function

\(\sum_{m=1}^n \|F^m\|_{L_\#^2} \mathbf{1}_{(m-1)\Delta t \le t < m\Delta t}.\)

The definition of \(L^2\) stability is hence natural, since it appears as a discrete version of the energy estimate

\(\frac{1}{2} \frac{d}{dt} \int_0^{2\pi} |u(t,x)|^2 \, dx + \kappa \int_0^{2\pi} |\partial_x u(t,x)|^2 \, dx = \int_0^{2\pi} f(t,x)u(t,x) \, dx\)
\(\le \left( \int_0^{2\pi} |f(t,x)|^2 \, dx \right)^{1/2} \left( \int_0^{2\pi} |u(t,x)|^2 \, dx \right)^{1/2}.\)