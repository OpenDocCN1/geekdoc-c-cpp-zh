so

\(|e_{n+1}| \le |e_n| + h|f(t_n, y_n) - f(t_n, y(t_n))| + |e_n|.\)

We assume that \(y_n \in B(0, M+C)\). Using the fact that \(f\) is \(L\)-Lipschitz in the state variable on \([0,T] \times B(0, M+C)\), and the estimate on the local consistency error \(|e_n| \le \frac{\|y'''\|_\infty}{2} h^2\), we obtain

\(|e_{n+1}| \le (1+Lh)|e_n| + \frac{\|y'''\|_\infty}{2} h^2\)

which leads to

\(|e_{n+1}| \le e^{LT} \left( |e_0| + \frac{\|y'''\|_\infty}{2L} h \right).\)

Therefore, the desired estimate \((y_{n+1} \in B(0, M+C))\) is satisfied under the restrictive condition

\(h e^{LT} \frac{\|y'''\|_\infty}{2L} \le C.\)

With a fixed \(T\) and \(C\), the greater the \(L\) is, the smaller the time interval \(h\) must be, and the condition is more restrictive than that shown for the implicit scheme by using the dissipative nature of the equation.

This discussion reveals that, in fact, several notions of stability for a numerical scheme coexist, which are more or less pertinent according to the problem being considered, and can be related to a scheme's capacity to

+   a) not amplify perturbations introduced by the numerical approximation in an uncontrolled manner (stability with respect to errors);

+   b) produce an approximate solution that remains bounded within a domain as close as possible to that of the solution to the continuous problem;

+   c) provide a solution that preserves the known properties (posiveness8, conservation of energy, etc.) of the continuous solution;

7 The relevant errors are those produced by the scheme itself: the continuous problem's solution does not satisfy the recurrence formula that defines the scheme and we can wonder how this consistency error is propagated by the scheme. This consistency error is the leading phenomena; in particular, it largely dominates the so-called "machine round-off" that results from the way real numbers are represented on a computer!

8 On this point, we can compare the implicit and explicit Euler schemes for solving \(y'(t) = -ay(t)\), with \(a > 0\). The continuous solution is known: if \(y(0) = y_{init}\), then \(y(t) = e^{-at} y_{init}\), which is non-negative if \(y_{init} \ge 0\). The explicit Euler scheme can be written as \(y_{n+1} = (1 - a\Delta t)y_n\); it preserves only non-negative values under the constraint \(\Delta t < 1/a\). The implicit Euler scheme can be written as \(y_{n+1} = (1 + a\Delta t)^{-1} y_n\), and guarantees that all iterations are non-negative regardless of \(\Delta t > 0\). For the implicit scheme, if \(a < 0\), there arise constraints on the time step.