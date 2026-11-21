6.21 Let \(\gamma = \inf\{f(x) : g(x) \le 0, h(x) = 0, x \in X\}\). Readily, \(\gamma\) is a finite number, since \(\overline{x}\) solves Problem P: minimize \(f(x)\) subject to \(g(x) \le 0, h(x) = 0, x \in X\). Moreover, the system

\(f(x) - \gamma < 0, g(x) \le 0, h(x) = 0, x \in X\)

has no solution. By Lemma 6.2.3, it then follows that there exists a nonzero vector \((\overline{u}_0, \overline{u}, \overline{v})\), such that \((\overline{u}_0, \overline{u}) \ge 0\), and

\(\overline{u}_0(f(x) - \gamma) + \overline{u}^T g(x) + \overline{v}^T h(x) \ge 0 \text{ for all } x \in X.\) (1)

That is, \(\phi(\overline{u}_0, \overline{u}, \overline{v}, x) \ge \overline{u}_0 \gamma\) for all \(x \in X\). But, since \(\overline{x}\) solves Problem P, we have \(\gamma = f(\overline{x})\). Moreover, \(h(\overline{x}) = 0\) and \(g(\overline{x}) \le 0\), so that \(\overline{v}^T h(\overline{x}) = 0\) and \(\overline{u}^T g(\overline{x}) \le 0\). Therefore, for any \(x\) in \(X\)

\(\phi(\overline{u}_0, \overline{u}, \overline{v}, x) \ge \overline{u}_0 f(\overline{x}) + \overline{u}^T g(\overline{x}) + \overline{v}^T h(\overline{x}) = \phi(\overline{u}_0, \overline{u}, \overline{v}, \overline{x}).\)

This establishes the second inequality. To prove the first inequality, note that for any \(u \ge 0\), we have

\(\phi(\overline{u}_0, \overline{u}, \overline{v}, \overline{x}) - \phi(\overline{u}_0, u, v, \overline{x}) = (\overline{u} - u)^T g(\overline{x}) + (\overline{v} - v)^T h(\overline{x}) = (\overline{u} - u)^T g(\overline{x}) \ge \overline{u}^T g(\overline{x}).\) (2)

Now, from (1) for \(x = \overline{x}\), since \(f(\overline{x}) = \gamma\), we get \(\overline{u}^T g(\overline{x}) + \overline{v}^T h(\overline{x}) \ge 0\), i.e., \(\overline{u}^T g(\overline{x}) \ge 0\). But \(g(\overline{x}) \le 0\) since \(\overline{x}\) is a feasible solution, and \(\overline{u} \ge 0\), which necessarily implies that \(\overline{u}^T g(\overline{x}) = 0\). Thus, (2) implies that for any \(u \ge 0\) and \(v \in R^l\), we have that \(\phi(\overline{u}_0, \overline{u}, \overline{v}, \overline{x}) - \phi(\overline{u}_0, u, v, \overline{x}) \ge 0\). \(\square\)

6.23 a. \(\theta(u) = \min\{-2x_1 + 2x_2 + x_3 - 3x_4 + u_1(x_1 + x_2 + x_3 + x_4 - 8) + u_2(x_1 - 2x_3 + 4x_4 - 2) : x \in X\} = \min\{-2 + u_1 + u_2)x_1 + (2 + u_1)x_2 : x_1 + x_2 \le 8, x_1 \ge 0, x_2 \ge 0\} + \min\{(1 + u_1 - 2u_2)x_3 + (-3 + u_1 + 4u_2)x_4 : x_3 + 2x_4 \le 6, x_3 \ge 0, x_4 \ge 0\} - 8u_1 - 2u_2.\)