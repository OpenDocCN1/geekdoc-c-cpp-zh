variable. Then the empirical distribution corresponding to this random variable is denoted \(\widehat{X}_{\mathcal{D},n}\).

Consider now some testable property \(\phi\) over a set of strings. We want to measure how close \(\widehat{X}_{\mathcal{D},n}\) is to \(\mathcal{D}\) using \(\phi\) as a measure. This means that in the above equations we use \(|X_{\mathcal{D},n}|_\phi\) instead of \(f\) and \(|X_\mathcal{P}|\) instead of \(n\), where the notation \(|X_{\mathcal{D},n}|_\phi\) measures the number of times property \(\phi\) is verified in sample \(X_{\mathcal{D},n}\) (see Section 5.4.2, page 103).

# 10.3 PAC-learning languages

The question here is not to learn underlying distributions, but to learn a classifier in a world where the strings belong (or not) to a language and there is a distribution over the strings, a distribution that will be followed both when we sample strings to learn from and when we have to sample strings to check if whatever we have learnt is of any value.

The combinatorial results from Chapter 6 imply that exact polynomial identification is very often too hard to obtain for most classes of grammars; this might still leave room for approximate learning. The PAC paradigm has been widely used in machine learning to provide a theoretical setting for this.

**Definition 10.31** (\(\epsilon\)-good hypothesis) Let \(G\) be the target grammar and \(H\) be a hypothesis grammar over \(\Sigma\). Let \(\mathcal{D}\) be a distribution over \(\Sigma^*\). We say, for \(\epsilon > 0\), that \(H\) is an \(\epsilon\)-good hypothesis with respect to \(G\) if \(def \ Pr_\mathcal{D}(x \in L(G) \oplus L(H)) \le \epsilon\).

A learning algorithm is now asked to learn a grammar given a confidence parameter \(\delta\) and an error parameter \(\epsilon\). The algorithm must also be given an upper bound on the size of the target grammar and on the length of the examples it is going to get (perhaps using an extra sample built thanks to Lemma 10.1.1, page 197).

**Definition 10.3.2** (Polynomially PAC-learnable) Let \(\mathcal{G}\) be a class of grammars. \(\mathcal{G}\) is PAC-learnable ifdef there exists an algorithm \(\mathbf{A}\) with the following property: For each \(n\) in \(\mathbb{N}\), for every grammar \(G\) in \(\mathcal{G}\) of size at most \(n\), for every distribution \(\mathcal{D}\) over \(\Sigma^*\), for every \(\epsilon > 0\) and \(\delta > 0\), if \(\mathbf{A}\) is given access to EX(m) m and \(n\), \(\epsilon\) and \(\delta\) then, with probability at least \(1 - \delta\), \(\mathbf{A}\) outputs an \(\epsilon\)-good hypothesis with respect to \(G\). If \(\mathbf{A}\) runs in time polynomial in \(\frac{1}{\epsilon'}\), \(\frac{1}{\delta}\), \(|\Sigma|\), \(m\) and \(n\) we say that \(\mathcal{G}\) is polynomially PAC-learnable.

Notice that in order to deal with the unbounded length of the examples we have implicitly used an \(\epsilon' = \frac{\epsilon}{2}\) and a fraction of \(\delta\) to compute \(m\) and accepted an error of at most \(\epsilon'\) over all the strings of length more than \(m\), and then used EX(m) instead of EX().

# 10.4 PAC-learning from text

In certain cases it may even be possible to PAC-learn from positive examples only. In this setting, during the learning phase, the examples are sampled following POS-EX() whereas