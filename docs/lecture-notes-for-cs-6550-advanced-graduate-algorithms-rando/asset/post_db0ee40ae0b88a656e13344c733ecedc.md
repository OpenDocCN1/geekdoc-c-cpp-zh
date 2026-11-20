
![](img/d08f1a80fbb331dd1e331a465c5a9238_651_0.png)

Figure 15.1: An example of the choices of radii \(r_t\) around \(s_i\) and \(t_i\). The radius \(r_1\) is the smallest such that \(|B(s_i, r_1)| \ge 4\) and \(|B(t_i, r_1)| \ge 2\) and \(|B(t_i, r_2)| \ge 4\). The radius \(r_2\) is the smallest such that \(|B(s_i, r_2)| \ge 4\) and \(|B(t_i, r_2)| \ge 4\). The radius \(r\) is the smallest such that \(|B(s_i, r)| \ge 8\) and \(|B(t_i, r)| \ge 8\). Since \(r \ge \frac{1}{4} d_{s_i t_i}\), but \(r_2\) is less than this, \(\hat{t} = 3\), and \(r_\hat{t} = r_3 = \frac{3}{4} d_{s_i t_i}\).

choice of \(i\) made above). We define \(r_0 = 0\), and let \(r_t\) be the minimum distance \(r\) such that \(|B(s_i, r)| \ge 2^t\) and \(|B(t_i, r)| \ge 2^t\) for \(t = 1, \dots, \tau\). Define \(\hat{t}\) to be the minimum index \(t\) so that \(r_t \ge \frac{1}{4} d_{s_i t_i}\), and we redefine \(r_t = \frac{1}{4} d_{s_i t_i}\). Then note that the balls of radius \(r_t\) around \(s_i\) and \(t_i\) don't intersect, so that \(B(s_i, r_t) \cap B(t_i, r_t) = \emptyset\). See Figure 15.1 for an illustration. Since \(|B(s_i, r_{t-1})| \ge 2^{t-1}\) and \(|B(t_i, r_{t-1})| \ge 2^{t-1}\) and these balls also don't intersect, if \(\hat{t} = \tau\), then \(|B(s_i, r_\hat{t})| = |B(t_i, r_\hat{t})| = 2^{\tau-1}\) as there are \(2^{\tau-1}\) vertices total in \(T\).

The idea of the proof is to show that for any \(\ell = 1, \dots, L\) and \(t = 1, \dots, \hat{t}\), the randomly chosen set \(A_{\ell t}\) has a constant probability of having an intersection with the ball of radius \(r_{t-1}\) around one of terminals \(s_i, t_i\) and also having no intersection with the ball of radius \(r_t\) around the other terminal. Then with constant probability, the distance from one terminal to \(A_{\ell t}\) is at most \(r_{t-1}\) and the distance from the other terminal to \(A_{\ell t}\) is at least \(r_t\), or \(|d(s_i, A_{\ell t}) - d(t_i, A_{\ell t})| \ge r_t - r_{t-1}\). By applying a Chernoff bound (from Section 5.10), we will be able to show that with high probability that for \(t = 1, \dots, \hat{t}\), \(\sum_{\ell=1}^L |d(s_i, A_{\ell t}) - d(t_i, A_{\ell t})| \ge \Omega(L(r_t - r_{t-1}))\). This will allow us to conclude that with high probability,

\[
\|f(s_i) - f(t_i)\|_1 \ge \sum_{t=1}^{\hat{t}} \sum_{\ell=1}^L |d(s_i, A_{\ell t}) - d(t_i, A_{\ell t})|
\ge \sum_{t=1}^{\hat{t}} \Omega(L(r_t - r_{t-1}))
= \Omega(L r_\hat{t})
= \Omega(L d_{s_i t_i}).
\]

Note that we only need to show the statement for \(t\) from 1 to \(\hat{t}\), not from 1 to \(\tau\); since the sum of \(r_t - r_{t-1}\) telescopes to \(r_\hat{t} = \Omega(d_{s_i t_i})\), this is sufficient.

Assume that the ball around \(s_i\) defines the radius \(r_t\) so that \(|B(s_i, r_t)| = 2^t\) but \(|B^o(s_i, r_t)| < 2^t\); otherwise, we can switch the roles of \(s_i\) and \(t_i\) in the following discussion. Consider the event \(E_{t\ell}\), which occurs when the randomly chosen set \(A_{\ell t}\) has \(A_{\ell t} \cap B^o(s_i, r_t) = \emptyset\) and \(A_{\ell t} \cap B(t_i, r_{t-1}) \neq \emptyset\). If \(E_{t\ell}\) occurs, then it must be the case that \(d(s_i, A_{\ell t}) \ge r_t\) and \(d(t_i, A_{\ell t}) \le r_{t-1}\), which in turn implies that \(|d(s_i, A_{\ell t}) - d(t_i, A_{\ell t})| \ge r_t - r_{t-1}\). We want to show that \(\text{Pr}[E_{t\ell}]\) is at least some constant. For notational simplicity, define \(G = B(s_i, r_{t-1})\) (the "good set"), \(B = B^o(s_i, r_t)\) (the "bad set"), and \(A = A_{\ell t}\). Then we know that \(|G| \ge 2^{t-1}\) by the definition of \(r_{t-1}\), \(|B| < 2^t\) by the assumption we made above on \(r_t\), and \(|A| = 2^{\tau-t} = |T|/2^t\); these statements are true even in the case \(t = \hat{t}\). Recall \(|T| = 2^\tau\). Then

\[
\Pr[E_{t\ell}] = \Pr[A \cap B = \emptyset \wedge A \cap G \neq \emptyset]
= \Pr[A \cap G \neq \emptyset \mid A \cap B = \emptyset] \cdot \Pr[A \cap B = \emptyset]
\ge \Pr[A \cap G \neq \emptyset] \cdot \Pr[A \cap B = \emptyset].
\]

Recall that the vertices in \(A\) are drawn randomly from \(T\) with replacement; if we want \(A \cap B = \emptyset\), then each vertex drawn for \(A\) must be drawn from \(T - B\). The probability that one vertex drawn from \(T\) is not in \(B\) is \(1 - \frac{|B|}{|T|}\). Thus

\[
\Pr[A \cap B = \emptyset] = \left( 1 - \frac{|B|}{|T|} \right)^{|A|}.
\]

Substituting bounds on the sizes of \(B\) and \(T\), we obtain that \(\Pr[A \cap B = \emptyset] \ge (1 - 2^{-\tau} 2^{\tau-t})^t\). Using \((1 - \frac{1}{x})^x \ge \frac{1}{4}\) for \(x \ge 2\), we get that \(\Pr[A \cap B = \emptyset] \ge \frac{1}{4}\) as long as \(\tau - t \ge 1\); this is certainly true if \(t \le \hat{t} < \tau\), while if \(t = \hat{t} = \tau\), we earlier observed that \(|B| = |B^o(s_i, r_t)| \le 2^{\tau-1}\), so the statement still holds. Similarly, using \(1 - x \le e^{-x}\), we obtain that

\[
\Pr[A \cap G \neq \emptyset] = 1 - \left( 1 - \frac{|G|}{|T|} \right)^{|A|} \ge 1 - e^{-|G||A|/|T|} \ge 1 - e^{-2^{t-1}/2^t} = 1 - e^{-1/2}.
\]

Thus

\[
\Pr[E_{t\ell}] \ge \Pr[A \cap G \neq \emptyset] \cdot \Pr[A \cap B = \emptyset] \ge \frac{1}{4}(1 - e^{-1/2}) \ge .098
\]

for \(t \le \hat{t}\).

Now we apply a Chernoff bound to show that the desired result occurs with high probability. Let \(X_{t\ell}\) be a 0-1 random variable which is 1 if event \(E_{t\ell}\) occurs, and let \(X_t = \sum_{\ell=1}^L X_{t\ell}\) for \(1 \le t \le \hat{t}\). Let \(\mu = E[X_t] \ge .098L\). Observe that \(\sum_{\ell=1}^L |d(s_i, A_{\ell t}) - d(t_i, A_{\ell t})| \ge X_t(r_t - r_{t-1})\). Applying the Chernoff bound of Lemma 5.26 and recalling that \(L = q \ln k\) for some constant \(q\), we get that the probability that \(\Pr[X_t < \mu/2] \le e^{-L/8} = k^{-q/8}\). Then with probability at least \(1 - k^{-q/8}\), \(\sum_{\ell=1}^L |d(s_i, A_{\ell t}) - d(t_i, A_{\ell t})| \ge .049L(r_t - r_{t-1})\). Recalling that \(\hat{t} \le \tau = \log_2(2k)\), we have with probability at least \(1 - \frac{\log_2(2k)}{k^{q/8}}\),

\[
\|f(s_i) - f(t_i)\|_1 \ge \sum_{t=1}^{\hat{t}} \sum_{\ell=1}^L |d(s_i, A_{\ell t}) - d(t_i, A_{\ell t})| \ge \sum_{t=1}^{\hat{t}} \Omega(L(r_t - r_{t-1})) \ge \Omega(L d_{s_i t_i}),
\]

as explained earlier. Since this probability holds for one arbitrary \(s_i\)-\(t_i\) pair, the probability that it holds for all \(s_i\)-\(t_i\) pairs is at least \(1 - \frac{\log_2(2k)}{k^{q/8-1}}\). Choosing \(q\) sufficiently large gives the result with high probability.

Given the lemmas above, the proof of Theorem 15.6 is straightforward.

Proof of Theorem 15.6. We set \(r = \Theta(L)\), where \(L = q \ln k\) is the quantity used in the proof of Lemma 15.10. Then by that lemma \(\|f(s_i) - f(t_i)\|_1 \ge r \cdot d_{s_i t_i}\) for all \(i\) with high probability. By Lemma 15.9, for all \(u, v \in V\), \(\|f(u) - f(v)\|_1 \le O(\log^2 k) d_{uv} = r \cdot O(\log k) d_{uv}\), and the theorem is shown.

Note that we can consider embedding metrics \((V, d)\) into metrics other than tree metrics or \(\ell_1\) metrics. For instance, consider the \(\ell_p\) metric, where \(\|x - y\|_p = \sqrt[p]{\sum_i (x^i - y^i)^p}\). Then we have the following definition.

## Definition 15.11:

A metric \((V, d)\) embeds into \(\ell_p\) with distortion \(\alpha\) if there exists a function \(f : V \to \Re^m\) for some \(m\) and \(r\) such that

\[
r \cdot d_{uv} \le \|f(u) - f(v)\|_p \le r\alpha \cdot d_{uv}
\]

for all \(u, v \in V\).

The exercises consider embedding into \(\ell_p\) metrics with low distortion.

Some recent work has shown that the sparsest cut problem may be quite difficult to approximate.

## Theorem 15.12:

Assuming the unique games conjecture, there is no \(\alpha\)-approximation algorithm for the sparsest cut problem for constant \(\alpha\) unless P = NP.

However, some recent work has used semidefinite programming to achieve improved results for the sparsest cut problem. We discuss a special case of the sparsest cut problem called the uniform sparsest cut problem in Section 15.4, and show that in this case one can achieve an \(O(\sqrt{\log n})\)-approximation algorithm for the problem.

## 15.2 Oblivious routing and cut-tree packings

In this section, we turn to routing problems. In routing problems, we are typically given an undirected graph \(G = (V, E)\) with capacities \(c_e \ge 0\) for all edges \(e \in E\). We are also given a set of demands \(d_{uv}\) for all \(u, v \in V\); each demand \(d_{uv}\) must be routed along some \(u-v\) path in the graph \(G\); we will consider the case in which each demand \(d_{uv}\) can be split and sent along several different \(u-v\) paths. The total amount of demand (or total flow) using a given edge \(e \in E\) is the sum over all \(u-v\) paths containing \(e\) of the amount of demand sent along that path. We would like to know if demands can be routed in such a way that the total flow on each edge is at most its capacity; more generally, we would like to know by how much we would have to exceed the given capacities in order to route the flows. The congestion \(\rho\) of a routing of demands is the minimum value such that the total flow on each edge \(e\) is at most \(\rho c_e\). We would like to find a routing that minimizes the overall congestion.

The problem as stated thus far is solvable in polynomial time; one can write a linear program that will find a routing with the minimum possible congestion. However, let us now consider a more difficult variant of the problem in which we do not know the demands \(d_{uv}\) in advance. We must still find a set of \(u-v\) paths for each \(u, v \in V\), and for each path we specify the fraction of the demand that will be sent on that path; for example, our output for \(u, v\) may be three \(u-v\) paths \(P_1, P_2, P_3\), and we specify that half the demand will be sent on \(P_1\), a third on \(P_2\), and the remaining sixth on \(P_3\). We would like to find paths such that the congestion of routing on these paths is close to the minimum possible congestion no matter what demands \(d_{uv}\) we are given. This is the oblivious routing problem. We will give an \(O(\log n)\)-approximation algorithm for the problem, using some of the ideas from the probabilistic approximation of metrics by tree metrics as discussed in Section 8.7.

To begin, we will give some simple ideas about how to specify the paths, and then we will gradually refine them into ideas that will allow for the approximation algorithm. To start, it will be easier to express the capacity of edges in the graph by letting \(c_{uv} = c_e\) for all \(e = (u, v) \in E\), and \(c_{uv} = 0\) for all \((u, v) \notin E\). An initial idea on how to give the \(u-v\) paths is via some spanning tree \(T\) in the graph \(G\). Then for every \(u, v \in V\), there is a unique \(u-v\) path in \(T\). Furthermore, we can give a simple way of deciding if routing demands on the tree will come within some factor \(\alpha\) of the optimal congestion for any set of demands \(d_{uv}\). Consider any tree edge \((x, y) \in T\).
