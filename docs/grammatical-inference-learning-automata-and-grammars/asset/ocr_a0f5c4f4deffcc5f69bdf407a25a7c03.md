We define now \(\eta_q\) as the probability of reaching state \(q\) in \(\mathcal{A}\). Computing \(\eta_q\) may seem complex but is not:

\(\eta_q = \mathbb{I}_{\mathcal{P},\mathcal{A}}(q) + \sum_{s \in Q_A} \sum_{a \in \Sigma} \eta_s \cdot \delta_{\mathcal{P},\mathcal{A}}(s, a, q).\)

In a similar way, we define \(\eta_{qq'}\) as the probability of jointly reaching (with the same string) state \(q\) in \(\mathcal{A}\) and state \(q'\) in \(\mathcal{B}\). This means summing over all the possible strings and paths. Luckily, the recursive definition is much simpler and allows a polynomial implementation by dynamic programming.

By considering on one hand the only zero-length prefix \(\lambda\) and on the other hand the other strings which are obtained by reading all but the last character, and then the last one, \(\forall q, q' \in Q_A \times Q_B\),

\(\eta_{qq'} = \mathbb{I}_{\mathcal{P},\mathcal{A}}(q)\mathbb{I}_{\mathcal{P},\mathcal{B}}(q') + \sum_{s \in Q_A} \sum_{s' \in Q_B} \sum_{a \in \Sigma} \eta_{s,s'} \cdot \delta_{\mathcal{P},\mathcal{A}}(s, a, q) \cdot \delta_{\mathcal{P},\mathcal{B}}(s', a, q'). \quad (5.2)\)

The above equation is one inside a system of linear equations. A cubic algorithm (in the number of equations and variables) can solve this, even if specific care has to be taken with manipulation of the fractions. In certain cases, where the PFAs have reasonably short probable strings, it can be noticed that convergence is very fast, and a fixed number of iterations is sufficient to approximate the different values closely.

We will use this result in Section 5.5.3 to compute \(\mathbf{L}_2\).

# 5.5.2 Computing the KL-divergence

We recall the second definition of the KL-divergence and adapt it for two DFPAs (Equation 5.1):

\(d_{KL}(\mathcal{A}, \mathcal{B}) = \sum_{x \in \Sigma^*} Pr_{\mathcal{A}}(x) \cdot \log Pr_{\mathcal{A}}(x) - \sum_{x \in \Sigma^*} Pr_{\mathcal{A}}(x) \cdot \log Pr_{\mathcal{B}}(x).\)

It follows that we need to know how to compute \(\sum_{x \in \Sigma^*} Pr_{\mathcal{A}}(x) \cdot \log Pr_{\mathcal{B}}(x)\). Then the first part of the formula can be computed by simply taking \(\mathcal{B} = \mathcal{A}\). We denote by \(Pr_{\mathcal{A}}(a|x)\) the probability of reading \(a\) after having read \(x\) and by \(Pr_A(\lambda|x)\) the probability of halting after having read \(x\).

Let us, in the case of DFPAs, show that we can compute \(\sum_{x \in \Sigma^*} Pr_{\mathcal{A}}(x) \cdot \log Pr_{\mathcal{B}}(x)\). If we take any string \(x = a_1 \cdots a_n\), we have \(\log Pr_{\mathcal{B}}(x) = \sum_{i \in [n]} \log Pr_{\mathcal{B}}(a_i | a_1 \cdots a_{i-1}) + \log Pr_{\mathcal{B}}(\lambda | x)\). Each term \(\log Pr_{\mathcal{B}}(a_i)\) therefore appears in every string (and every time) containing letter \(a_i\). We can therefore factorise:

\(\sum_{x \in \Sigma^*} Pr_{\mathcal{A}}(x) \cdot \log Pr_{\mathcal{B}}(x) = \sum_{x \in \Sigma^*} \sum_{a \in \Sigma} Pr_{\mathcal{A}}(xa\Sigma^*) \cdot \log Pr_{\mathcal{B}}(a|x) + \sum_{x \in \Sigma^*} Pr_{\mathcal{A}}(x) \cdot \log Pr_{\mathcal{B}}(\lambda|x).\)