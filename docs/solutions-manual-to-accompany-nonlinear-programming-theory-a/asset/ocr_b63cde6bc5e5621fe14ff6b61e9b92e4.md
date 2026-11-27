Note that \(\vec{x} + \frac{1}{\lambda_n} y \in S_1, z \in S_2, \text{and so } x_n \in conv(S), \forall n\). Moreover, letting \(\{z_n\} \to 0^+\), we get that \(\{x_n\} \to y + z \equiv x\), and so \(x \in cconv(S)\) by definition. This completes the proof. \(\square\)

**2.21 a.** The extreme points of \(S\) are defined by the intersection of the two defining constraints, which yield upon solving for \(x_1\) and \(x_2\) in terms of \(x_3\) that

\(x_1 = -1 \pm \sqrt{5-2x_3}, x_2 = \frac{3-x_3 \mp \sqrt{5-2x_3}}{2}, \text{where } x_3 \le \frac{5}{2}.\)

For characterizing the extreme directions of \(S\), first note that for any fixed \(x_3\), we have that \(S\) is bounded. Thus, any extreme direction must have \(d_3 \neq 0\). Moreover, the maximum value of \(x_3\) over \(S\) is readily verified to be bounded. Thus, we can set \(d_3 = -1\). Furthermore, if \(\bar{x} \equiv (0,0,0)\) and \(d = (d_1, d_2, -1)\), then \(\bar{x} + \lambda d \in S, \forall \lambda > 0\), implies that

\(d_1 + 2d_2 \le 1 \quad (1)\)

and that \(4\lambda d_2 \ge \lambda^2 d_1^2\), i.e., \(4d_2 \ge \lambda^2 d_1^2, \forall \lambda > 0\). Hence, if \(d_1 \neq 0\), then we will have \(d_2 \to \infty\), and so (for bounded direction components) we must have \(d_1 = 0\) and \(d_2 \ge 0\). Thus together with (1), for extreme directions, we can take \(d_2 = 0\) or \(d_2 = 1/2\), yielding \((0,0,-1)\) and \((0, \frac{1}{2}, -1)\) as the extreme directions of \(S\).

**b.** Since \(S\) is a polyhedron in \(R^3\), its extreme points are feasible solutions defined by the intersection of three linearly independent defining hyperplanes, of which one must be the equality restriction \(x_1 + x_2 = 1\). Of the six possible choices of selecting two from the remaining four defining constraints, we get extreme points defined by four such choices (easily verified), which yields \((0, 1\frac{1}{2}), (1, 0, \frac{3}{2}), (0,1,0), \text{and } (1,0,0)\) as the four extreme points of \(S\). The extreme directions of \(S\) are given by extreme points of \(D \equiv \{(d_1, d_2, d_3) : d_1 + d_2 + 2d_3 \le 0, d_1 + d_2 = 0, d_1 + d_2 + d_3 = 1, d \ge 0\}\), which is empty. Thus, there are no extreme directions of \(S\) (i.e., \(S\) is bounded).