![](bbox=[0.33, 0.1, 0.67, 0.34])

# Figure 6.2: Figure for proof of Lemma 6.7.

in which \((i,j)\) is in the cut is \(2\theta/2\pi\). Thus the probability that \((i,j)\) is in the cut is \(\frac{\theta}{\pi}\). We know that \(v_i \cdot v_j = \|v_i\|\|v_j\|\cos\theta\). Since \(v_i\) and \(v_j\) are both unit length vectors, we have that \(\theta = \arccos(v_i \cdot v_j)\), which completes the proof of the lemma.

# Lemma 6.8: For \(x \in [-1, 1]\),

\(\frac{1}{\pi} \arccos(x) \ge 0.878 \cdot \frac{1}{2}(1 - x).\)

Proof. The proof follows from simple calculus. See Figure 6.3 for an illustration.

# Theorem 6.9: Rounding the vector program (6.4) by choosing a random hyperplane is a .878-approximation algorithm for the maximum cut problem.

Proof. Let \(X_{ij}\) be a random variable for edge \((i,j)\) such that \(X_{ij} = 1\) if \((i,j)\) is in the cut given by the algorithm, and 0 otherwise. Let \(W\) be a random variable which gives the weight of the cut; that is, \(W = \sum_{(i,j)\in E} w_{ij}X_{ij}\). Then by Lemma 6.7,

\(E[W] = \sum_{(i,j)\in E} w_{ij} \cdot \text{Pr}[\text{edge } (i,j) \text{ is in cut}] = \sum_{(i,j)\in E} w_{ij} \cdot \frac{1}{\pi} \arccos(v_i \cdot v_j).\)

By Lemma 6.8, we can bound each term \(\frac{1}{\pi} \arccos(v_i \cdot v_j)\) below by \(0.878 \cdot \frac{1}{2}(1 - v_i \cdot v_j)\), so that

\(E[W] \ge 0.878 \cdot \frac{1}{2} \sum_{(i,j)\in E} w_{ij}(1 - v_i \cdot v_j) = 0.878 \cdot Z_{VP} \ge 0.878 \cdot \text{OPT}.\)

We know that \(Z_{VP} \ge \text{OPT}\). The proof of the theorem above shows that there is a cut of value at least \(0.878 \cdot Z_{VP}\), so that \(\text{OPT} \ge 0.878 \cdot Z_{VP}\). Thus we have that \(\text{OPT} \le Z_{VP} \le \frac{1}{0.878} \text{OPT}\). It has been shown that there are graphs for which the upper inequality is met with equality. This implies that we can get no better performance guarantee for the maximum cut problem