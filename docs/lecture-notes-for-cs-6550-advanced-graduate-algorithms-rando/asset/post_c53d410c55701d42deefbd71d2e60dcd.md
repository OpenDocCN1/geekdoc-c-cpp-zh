
Putting these pieces together, and using $T \ge 1$, we get

$$
E_{-i}[|\Delta_{ij}|] \Pr[\tilde{X}_i] \le 2\overline{\Phi}(T) + \frac{2}{T\sqrt{2\pi}}e^{-T^2/2} + \frac{2}{T^2}\overline{\Phi}(T) + \frac{2}{T^2\pi}e^{-T^2/2}
\le 4\overline{\Phi}(T) + \frac{2}{T}e^{-T^2/2}.
$$

We can bound $\overline{\Phi}(T)$ for $T \ge 1$ with

$$
\overline{\Phi}(T) = \int_T^\infty p(x) dx \le \int_T^\infty x p(x) dx = \frac{1}{\sqrt{2\pi}} \int_T^\infty x e^{-x^2/2} = -\frac{1}{\sqrt{2\pi}} e^{-x^2/2} \big|_T^\infty \le \frac{1}{2} e^{-T^2/2}.
$$

Now we can put everything together. We have that

$$
|E[\Delta_{ij}]| \le 2E_{-i}[|\Delta_{ij}|] \Pr[\tilde{X}_i] \le 4e^{-T^2/2} + \frac{4}{T}e^{-T^2/2} \le 8e^{-T^2/2},
$$

and we are done.

Before we move on, it is worth pausing for a moment to reflect on why the analysis above is unnecessary. Consider an alternative: suppose we solve the vector program and pick a random hyperplane $r$; if $z_i = (v_i \cdot r)/T$ is such that $|z_i| \le 1$ for all $i$, return $z_i$ as a solution, otherwise return any nonnegative solution as given in Lemma 13.1. The probability that for a given $i$, $|z_i| > 1$ is the probability that $|v_i \cdot r| > T$, which is $2\overline{\Phi}(T) \le e^{-T^2/2}$. If we set $T = O(\sqrt{\log n})$, then with high probability, for all $i$, $|z_i| \le 1$. We already know that the expected value $E[z_i z_j] = (v_i \cdot v_j)/T^2$ by Lemma 13.3, so the expected value is within $O(1/\log n)$ of $Z_{VP}$. Why isn't this expected? The problem with this analysis is that it does not consider the expected value of $E[z_i z_j]$ conditioned on $|z_i| \le 1$ for all $i$; that is, the expected value of the solutions we actually return. Perhaps the value of solutions for which $|z_i| > 1$ is particularly high, and this is what makes the overall expectation large. It is this possibility that the analysis above of the error term $\Delta_{ij}$ considers.

## 13.2 Coloring 3-colorable graphs

In this section, we return to the problem discussed in Section 6.5 of coloring 3-colorable graphs with as few colors as possible. Our coloring algorithm in this section will work by repeatedly finding a large independent set in the graph. Recall from Section 10.2 that an independent set of vertices $S \subseteq V$ is one such that for all pairs $i,j$ of vertices in $S$, there is no edge $(i,j)$. Given an independent set in the graph, we can color all of its vertices the same color. We then remove the independent set from the graph, find another large independent set in the remaining graph, color all its vertices with a new color, and repeat. Clearly this process results in a feasible coloring of the graph. Now we bound the number of colors used. If in each iteration we find an independent set of size at least $\gamma$ fraction of the remaining vertices, then after one iteration at most $(1-\gamma)n$ vertices remain. After $k$ iterations, $(1-\gamma)^k n$ vertices remain. Since $(1-\gamma)^k \le e^{-\gamma k}$, using $1-x \le e^{-x}$, after $k = \frac{1}{\gamma} \ln n$ rounds, at most

$$
(1-\gamma)^k n \le e^{-\gamma k} n = e^{-\ln n} n = 1
$$

vertex remains, which we can color with its own color. Thus if in each iteration we can find an independent set of size at least a $\gamma$ fraction of the remaining number of vertices, then we can color the graph with $O(\frac{1}{\gamma} \ln n)$ colors overall. Let $\Delta$ be the maximum degree of the graph. We will modify the algorithm somewhat so that if \(\Delta\) ever becomes smaller than a constant in the remaining graph, we simply use the greedy \(\Delta + 1\) coloring algorithm of Exercise 6.4 to color the remaining graph; we state the constant below. This modification still yields a \(O(\frac{1}{\gamma} \ln n)\) coloring algorithm.

To make matters slightly more complicated, the algorithm we give below for finding an independent set is a randomized algorithm that returns an independent set whose expected size is \(\gamma n\). We will argue below that we can simply run this algorithm \(O(\frac{1}{\gamma} \ln n)\) times to get an independent set of size at least \(\gamma n/2\) with high probability. If we let the random variable \(X\) denote the number of vertices not in the independent set, then if the expected size of the independent set is at least \(\gamma n\), it follows that \(E[X] \le n(1-\gamma)\). Then by applying Markov's inequality (Lemma 5.25),

$$
\Pr \left[ X \ge n \left( 1 - \frac{\gamma}{2} \right) \right] \le \frac{E[X]}{n(1-\frac{\gamma}{2})} \le \frac{n(1-\gamma)}{n(1-\frac{\gamma}{2})} \le 1 - \frac{\gamma}{2}.
$$

Thus the probability that the independent set has size smaller than \(\gamma n/2\) is at most \(1 - \frac{\gamma}{2}\), and the probability that the independent set has size at least \(\gamma n/2\) is at least \(\frac{\gamma}{2}\). Thus if we run the algorithm at least \(\frac{2c}{\gamma} \ln n\) times for some constant \(c\), the probability that the algorithm does not return an independent set of size at least \(\gamma n/2\) is at most

$$
\left( 1 - \frac{\gamma}{2} \right)^{\frac{2c}{\gamma} \ln n} \le e^{-c \ln n} \le \frac{1}{n^c}.
$$

To find a large independent set, we will use a feasible solution to the following vector program:

$$
\begin{aligned}
\text{minimize} \quad & 0 \\
\text{subject to} \quad & v_i \cdot v_j = -1/2, \quad \forall (i,j) \in E, \\
& v_i \cdot v_i = 1, \quad \forall i \in V, \\
& v_i \in \Re^n, \quad \forall i \in V. \tag{13.5}
\end{aligned}
$$

We use the objective function "minimize 0" since we are only interested in a feasible solution to the vector program. In Corollary 6.22, we showed that for any 3-colorable graph, there exists a feasible solution to this vector program. Given a feasible solution to the vector program, we choose a random vector \(r = (r_1, r_2, \dots, r_n)\) by drawing each \(r_i\) independently from the standard normal distribution \(\mathcal{N}(0, 1)\). For a value of \(\epsilon\) we specify momentarily, we find \(S(\epsilon) = \{ i \in V : v_i \cdot r \ge \epsilon \}\). The set \(S(\epsilon)\) may not be independent, so we let \(S'(\epsilon) \subseteq S(\epsilon)\) be all the \(i \in S(\epsilon)\) that have no neighbors in \(S(\epsilon)\). The set \(S'(\epsilon)\) is independent, and we return it as our solution. We summarize this algorithm in Algorithm 13.2.

### Algorithm 13.2: Algorithm for finding a large independent set in a 3-colorable graph.

```
Solve vector program (13.5), get vectors \(v_i\)
Draw random vector \(r\)
\(\epsilon \leftarrow \sqrt{\frac{2}{3} \ln \Delta}\)
\(S(\epsilon) \leftarrow \{i \in V : v_i \cdot r \ge \epsilon\}\)
\(S'(\epsilon) \leftarrow \{i \in S(\epsilon) : \forall (i,j) \in E, j \notin S(\epsilon)\}\)
return \(S'(\epsilon)\)
```

We will show below that this algorithm produces an independent set of expected size at least \(\Omega(n^{-1/3} (\ln n)^{-1/2})\). In particular, we will choose \(\epsilon = \sqrt{\frac{2}{3} \ln \ln n}\) for reasons explained later, and we would like \(\epsilon \ge 1\), so we use the greedy coloring algorithm when \(\Delta \le \epsilon^{3/2} \le 5\). Together with the previous discussion, this will yield an algorithm that colors any 3-colorable graph with \(O(\Delta^{1/3} \sqrt{\Delta \ln n} \ln n)\) colors. In Exercise 13.1, this is shown to lead to a coloring algorithm that uses \(O(n^{1/4})\) colors.

For our proofs we will need the following notation. As in the previous section, let the density function \(p(x)\) of the normal distribution \(\mathcal{N}(0, 1)\) be

$$
p(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2},
$$

its cumulative distribution function be \(\Phi(x) = \int_x^\infty p(s)ds\), and let \(\overline{\Phi}(x) = 1 - \Phi(x) = \int_x^\infty p(s)ds\). We can now start with a simple lemma.

**Lemma 13.6:** For any \(i \in V\), the probability that \(i \in S(\epsilon)\) is \(\overline{\Phi}(\epsilon)\), so that \(E[|S(\epsilon)|] = n\overline{\Phi}(\epsilon)\).

**Proof.** The probability that any \(i \in V\) is in \(S(\epsilon)\) is equal to the probability that \(v_i \cdot r \ge \epsilon\). By Fact 6.5, \(v_i \cdot r\) is normally distributed. By the definition of \(\overline{\Phi}\), the probability that \(v_i \cdot r\) is at least \(\epsilon\) is \(\overline{\Phi}(\epsilon)\).

Now we bound the probability that any vertex is not in \(S'(\epsilon)\) given that it is in \(S(\epsilon)\).

**Lemma 13.7:** The probability that \(i \notin S'(\epsilon)\) given that \(i \in S(\epsilon)\) is at most \(\Delta\overline{\Phi}(\sqrt{3}\epsilon)\).

**Proof.** If \(i \in S(\epsilon)\), then the only reason that \(i\) would not be in \(S'(\epsilon)\) is because some neighbor \(j\) of \(i\) is also in \(S(\epsilon)\). Thus

$$
\text{Pr}[i \notin S'(\epsilon) | i \in S(\epsilon)] = \text{Pr}[\exists (i,j) \in E : v_j \cdot r \ge \epsilon | v_i \cdot r \ge \epsilon].
$$

Because \(i\) and \(j\) are neighbors, there is an edge \((i,j) \in E\). Thus by the vector program (13.5), \(v_i \cdot v_j = -1/2\). We can write that \(v_j = -\frac{1}{2}v_i + \frac{\sqrt{3}}{2}u\) for a unit vector \(u\) orthogonal to \(v_i\) in the \(v_i\)-\(v_j\) plane (see Figure 13.1). Rewriting in terms of \(u\), we have \(u = \frac{2}{\sqrt{3}}(\frac{1}{2}v_i + v_j)\). Then if \(v_i \cdot r \ge \epsilon\) and \(v_j \cdot r \ge \epsilon\), this implies that \(u \cdot r \ge \frac{2}{\sqrt{3}}(\epsilon + \frac{1}{2}\epsilon) = \sqrt{3}\epsilon\). Since \(u\) is orthogonal to \(v_i\), by Fact 6.5, \(u \cdot r\) is normally distributed and independent of \(v_i \cdot r\). Thus given that \(v_i \cdot r \ge \epsilon\), the probability that \(v_j \cdot r \ge \epsilon\) is at most the probability that the independent, normally distributed random variable \(u \cdot r \ge \sqrt{3}\epsilon\), which happens with probability \(\overline{\Phi}(\sqrt{3}\epsilon)\). Thus \(\text{Pr}[v_j \cdot r \ge \epsilon | v_i \cdot r \ge \epsilon] \le \overline{\Phi}(\sqrt{3}\epsilon)\). Since \(i\) has at most \(\Delta\) neighbors, we have that

$$
\text{Pr}[\exists (i,j) \in E : v_j \cdot r \ge \epsilon | v_i \cdot r \ge \epsilon] \le \sum_{j:(i,j) \in E} \text{Pr}[v_j \cdot r \ge \epsilon | v_i \cdot r \ge \epsilon] \le \Delta \overline{\Phi}(\sqrt{3}\epsilon),
$$

and we are done.

Now if we can set \(\epsilon\) so that \(\overline{\Phi}(\sqrt{3}\epsilon)\) is at most \(\frac{1}{2\Delta}\), then the probability that \(i \notin S'(\epsilon)\) given that \(i \in S(\epsilon)\) is at most \(1/2\), which implies that the expected size of \(S'(\epsilon)\) will be at least half the expected size of \(S(\epsilon)\), or at least \(\frac{n}{2}\overline{\Phi}(\epsilon)\). To determine an \(\epsilon\) that gives this probability and a large independent set, we use the following bounds on \(\overline{\Phi}\).

**Lemma 13.8:** For \(x > 0\),

$$
\frac{x}{1+x^2}p(x) \le \overline{\Phi}(x) \le \frac{1}{x}p(x).
$$
