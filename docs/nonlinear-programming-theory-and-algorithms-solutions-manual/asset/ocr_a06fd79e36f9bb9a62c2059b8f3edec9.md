$g(x_2)h(x_1) \le [\lambda g(x_1) + (1-\lambda)g(x_2)]h(x_1)$ since $g(x)$ is convex and $h(x) > 0$ on $S$;
$g(x_1)h(x_2) \ge g(x_1)[\lambda h(x_1) + (1-\lambda)h(x_2)]$ since $h(x)$ is convex and $g(x) \le 0$ on $S$;
$g(x_2)h(x_1) - g(x_1)h(x_2) \le 0$, since $f(x_1) \ge f(x_2)$ and $h(x) > 0$ on $S$.

From the foregoing inequalities we obtain
$g(x_2)h(x_1) - g(x_1)h(x_2)$
\(\le [\lambda g(x_1) + (1-\lambda)g(x_2)]h(x_1) - g(x_1)[\lambda h(x_1) + (1-\lambda)h(x_2)]
= (1-\lambda)[g(x_2)h(x_1) - g(x_1)h(x_2)] \le 0\),

which implies that \(f(x_\lambda) = \max\{f(x_1), f(x_2)\} = f(x_1)\). \(\square\)

**Note:** See also the alternative proof technique for Exercise 3.61 for a similar simpler proof of this result.

**3.63** By assumption, \(h(x) \neq 0\), and so the function \(f(x)\) can be rewritten as \(f(x) = g(x)/p(x)\), where \(p(x) = 1/h(x)\). Furthermore, since \(h(x)\) is a concave and positive-valued function, we conclude that \(p(x)\) is convex and positive-valued on \(S\) (see Exercise 3.11). Therefore, the result given in Exercise 3.62 applies. This completes the proof. \(\square\)

**3.64** Let us show that if \(g(x)\) and \(h(x)\) are differentiable, then the function defined in Exercise 3.61 is pseudoconvex. (The cases of Exercises 3.62 and 3.63 are similar.) To prove this, we show that for any \(x_1, x_2 \in S\), if \(\nabla f(x_1)^t(x_2 - x_1) \ge 0\), then \(f(x_2) \ge f(x_1)\). From the assumption that \(h(x) > 0\), it follows that \(\nabla f(x_1)^t(x_2 - x_1) \ge 0\) if and only if \([h(x_1)\nabla g(x_1) - g(x_1)\nabla h(x_1)]^t(x_2 - x_1) \ge 0\). Furthermore, note that \(\nabla g(x_1)^t(x_2 - x_1) \le g(x_2) - g(x_1)\), since \(g(x)\) is a convex and differentiable function on \(S\), and \(\nabla h(x_1)^t(x_2 - x_1) \ge h(x_2) - h(x_1)\), since \(h(x)\) is a concave and differentiable function on \(S\). By multiplying the latter inequality by \(-g(x_1) \le 0\), and the former one by \(h(x_1) > 0\), and adding the resulting inequalities, we obtain (after rearrangement of terms):
\([h(x_1)\nabla g(x_1) - g(x_1)\nabla h(x_1)]^t(x_2 - x_1) \le h(x_1)[g(x_2) - g(x_1)]h(x_2)\).