will modify the algorithm somewhat so that if \(\Delta\) ever becomes smaller than a constant in the remaining graph, we simply use the greedy \(\Delta + 1\) coloring algorithm of Exercise 6.4 to color the remaining graph; we state the constant below. This modification still yields a \(O(\frac{1}{\gamma} \ln n)\) coloring algorithm.

To make matters slightly more complicated, the algorithm we give below for finding an independent set is a randomized algorithm that returns an independent set whose expected size is \(\gamma n\). We will argue below that we can simply run this algorithm \(O(\frac{1}{\gamma} \ln n)\) times to get an independent set of size at least \(\gamma n/2\) with high probability. If we let the random variable \(X\) denote the number of vertices not in the independent set, then if the expected size of the independent set is at least \(\gamma n\), it follows that \(E[X] \le n(1-\gamma)\). Then by applying Markov's inequality (Lemma 5.25),

```
\(\Pr \left[ X \ge n \left( 1 - \frac{\gamma}{2} \right) \right] \le \frac{E[X]}{n(1-\frac{\gamma}{2})} \le \frac{n(1-\gamma)}{n(1-\frac{\gamma}{2})} \le 1 - \frac{\gamma}{2}.\)
```

Thus the probability that the independent set has size smaller than \(\gamma n/2\) is at most \(1 - \frac{\gamma}{2}\), and the probability that the independent set has size at least \(\gamma n/2\) is at least \(\frac{\gamma}{2}\). Thus if we run the algorithm at least \(\frac{2c}{\gamma} \ln n\) times for some constant \(c\), the probability that the algorithm does not return an independent set of size at least \(\gamma n/2\) is at most

```
\(\left( 1 - \frac{\gamma}{2} \right)^{\frac{2c}{\gamma} \ln n} \le e^{-c \ln n} \le \frac{1}{n^c}.\)
```

To find a large independent set, we will use a feasible solution to the following vector program:

```
minimize 0
subject to \(v_i \cdot v_j = -1/2, \forall (i,j) \in E,\)
\(v_i \cdot v_i = 1, \forall i \in V,\)
\(v_i \in \Re^n, \forall i \in V.\) (13.5)
```

We use the objective function "minimize 0" since we are only interested in a feasible solution to the vector program. In Corollary 6.22, we showed that for any 3-colorable graph, there exists a feasible solution to this vector program. Given a feasible solution to the vector program, we choose a random vector \(r = (r_1, r_2, \dots, r_n)\) by drawing each \(r_i\) independently from the standard normal distribution \(\mathcal{N}(0, 1)\). For a value of \(\epsilon\) we specify momentarily, we find \(S(\epsilon) = \{ i \in V : v_i \cdot r \ge \epsilon \}\). The set \(S(\epsilon)\) may not be independent, so we let \(S'(\epsilon) \subseteq S(\epsilon)\) be all the \(i \in S(\epsilon)\) that have no neighbors in \(S(\epsilon)\). The set \(S'(\epsilon)\) is independent, and we return it as our solution. We summarize this algorithm in Algorithm 13.2. We will show below that this algorithm produces an independent set of expected size at least \(\Omega(n^{-1/3} (\ln n)^{-1/2})\). In particular, we will choose \(\epsilon = \sqrt{\frac{2}{3} \ln \ln n}\) for reasons explained later, and we would like \(\epsilon \ge 1\), so we use the greedy coloring algorithm when \(\Delta \le \epsilon^{3/2} \le 5\). Together with the previous discussion, this will yield an algorithm that colors any 3-colorable graph with \(O(\Delta^{1/3} \sqrt{\Delta \ln n} \ln n)\) colors. In Exercise 13.1, this is shown to lead to a coloring algorithm that uses \(O(n^{1/4})\) colors.

For our proofs we will need the following notation. As in the previous section, let the density function \(p(x)\) of the normal distribution \(\mathcal{N}(0, 1)\) be

```
\(p(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2},\)
```