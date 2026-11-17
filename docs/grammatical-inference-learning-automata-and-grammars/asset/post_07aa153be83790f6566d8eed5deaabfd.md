
Proof. Remember that the sample can be considered as a random variable. Denote by \(\mu_\epsilon\) the smallest integer such that the probability of a randomly drawn string being longer than \(\mu_\epsilon\) is \(Pr_{\mathcal{D}}(\Sigma^{>\mu_\epsilon}) < \epsilon\).

A sufficient condition for \(Pr_{\mathcal{D}}(|x| > \mu_\epsilon) < \epsilon\) to hold is that we take a sample large enough to be nearly sure (i.e. with probability at least \(1 - \delta\)) of having at least one string longer than \(\mu_\epsilon\). On the contrary, the probability of having all \(n\) strings in \(S\) of length bounded by \(\mu_\epsilon\) is at most \((1 - \epsilon)^n\). Using the fact that \((1 - \epsilon)^n > \delta\) implies that \(n < \frac{1}{\epsilon} \ln \frac{1}{\delta}\), it follows that it is sufficient to take \(n > \frac{1}{\epsilon} \ln \frac{1}{\delta}\) to have a convenient value of \(\mu_\epsilon\).

The above result should not mislead us to believe that we have gone from distribution-free learning to a setting where the distributions are controlled. We are just indicating that if we are asked to learn for a given pair \(\epsilon, \delta\) then we can test (for \(\delta/2\) and \(\epsilon/2\)) in order to get a bound we can work with. That means that at the end of the learning process the errors will sum up and we will get the desired result over all strings in \(\Sigma^*\).

There are usually two ways of describing a distribution learning algorithm. The first consists of supposing the sample is already present, that it has randomly been drawn according to the distribution. In that case we should learn from there, and the sample being part of the data, it is reasonable to consider tractability issues depending on the size of this sample. In practical settings this is usually what the algorithms do, and we will present them in that way for the task of learning probabilistic automata (in Chapter 16) and for that of estimating the parameters of an automaton or a grammar (in Chapter 17). The second possibility (which we will follow in this chapter) is that the learning algorithm starts from nothing and that sampling is part of the learning process. This allows a better measure of the hardness of the learning problems (which is the goal here). It should be added that both paradigms can reduce to each other, at the price of technical details.

The algorithm can query an Oracle: It may ask for an example randomly drawn according to the distribution \(\mathcal{D}\). The query will be denoted EX(). When the Oracle is only being queried for a positive example of a language we will write POS-EX(). Finally, if we pass a value \(m\) bounding the length of the admissible strings, we will write EX(\(m\)) (or POS-EX(\(m\))) and the Oracle will return a string drawn from \(\mathcal{D}(L)\), \(\mathcal{D}(\Sigma^{\le m})\) or from \(\mathcal{D}(L \cap \Sigma^{\le m})\), where we denote by \(\mathcal{D}(L)\) the restriction of distribution \(\mathcal{D}\) to the strings in \(L\): \(Pr_{\mathcal{D}(L)}(x) = \frac{Pr_{\mathcal{D}}(x)}{Pr_{\mathcal{D}}(L)}\) if \(x \in L\), 0 if not. \(Pr_{\mathcal{D}(L)}(x)\) is undefined if \(L\) is the empty set. This idea is extended to the notion of specific sampling (which we discussed briefly in Chapter 7, page 163), consisting of sampling for a string that has a chosen property.

## 10.2 Some bounds

As soon as an underlying distribution exists over \(\Sigma^*\), we can consider sampling and the first important question is:

How good is my sample?

Now the question in itself is ill-posed: is a sample of 500 heads and 500 tails good or bad for an unbiased coin? In other words, once the sample is there, where is the randomness?

The correct question is therefore a priori:

How good is my sample going to be?

This means that when measuring statistical properties related to a sample, we will consider the sample as a random variable.

The next issue is to measure this, and we will have to use distances. The key idea is to be able to say that the sample is with high probability going to be representative, in which case learning should be able to take place. We recall here some of the main sampling bounds used in machine learning.

Chernoff additive bounds measure the probability that in a sample randomly drawn from a distribution $\mathcal{D}$, if we are measuring some event of probability $p$ over this sample, then we have

\(\forall \epsilon > 0, \forall n \in \mathbb{N}, Pr_{\mathcal{D}} \left( \frac{f}{n} - p > \epsilon \right) < e^{-2n\epsilon^2}\)

where the sample is of size $n$ and the observed frequency is $f$. Notice that the test is one-sided only.

The Hoeffding bound is derived as follows. For the observed frequency $f$ (over $n$ trials) of a Bernoulli variable of probability $p$, given some value \(\delta > 0\) and \(\epsilon = \sqrt{\frac{1}{2n} \log \frac{2}{\delta}}\), then with probability greater than \(1 - \delta\),

\(\left| p - \frac{f}{n} \right| < \epsilon\) (10.1)

If we now turn our attention to the size of a sample with respect to \(\delta\) and \(\epsilon\), we can rewrite the above as follows. If we sample at least \(n > \frac{1}{2\epsilon^2} \log \frac{2}{\delta}\) elements, then with probability greater than \(1 - \delta\):

\(\left| p - \frac{f}{n} \right| < \epsilon\)

Practically, we may be given two samples extracted from the same distribution, and we want to measure if (with high probability) these two samples come from the same distribution or not. We cannot do this without prior knowledge of the parameters, but if we have two samples of respective sizes $n_1$ and $n_2$ over which the observed frequencies of the event are respectively $f_1$ and $f_2$, we can use:

\(\left| \frac{f_1}{n_1} - \frac{f_2}{n_2} \right| < \epsilon\)

which is true with probability at least $1 - \delta$, with \(\epsilon = \sqrt{\frac{1}{n_1+n_2} \log \frac{2}{\delta}}\).

Suppose now we have a distribution $\mathcal{D}$ over $\Sigma^*$, and suppose we sample $n$ strings following $\mathcal{D}$. We denote such a sample by $X_{\mathcal{D},n}$, which can therefore be used as a random variable. Then the empirical distribution corresponding to this random variable is denoted \(\widehat{X}_{\mathcal{D},n}\).

Consider now some testable property \(\phi\) over a set of strings. We want to measure how close \(\widehat{X}_{\mathcal{D},n}\) is to \(\mathcal{D}\) using \(\phi\) as a measure. This means that in the above equations we use \(|X_{\mathcal{D},n}|_\phi\) instead of \(f\) and \(|X_{\mathcal{D},n}|\) instead of \(n\), where the notation \(|X_{\mathcal{D},n}|_\phi\) measures the number of times property \(\phi\) is verified in sample \(X_{\mathcal{D},n}\) (see Section 5.4.2, page 103).

## 10.3 PAC-learning languages

The question here is not to learn underlying distributions, but to learn a classifier in a world where the strings belong (or not) to a language and there is a distribution over the strings, a distribution that will be followed both when we sample strings to learn from and when we have to sample strings to check if whatever we have learnt is of any value.

The combinatorial results from Chapter 6 imply that exact polynomial identification is very often too hard to obtain for most classes of grammars; this might still leave room for approximate learning. The PAC paradigm has been widely used in machine learning to provide a theoretical setting for this.

### Definition 10.3.1 (ε-good hypothesis)

Let \(G\) be the target grammar and \(H\) be a hypothesis grammar over \(\Sigma\). Let \(\mathcal{D}\) be a distribution over \(\Sigma^*\). We say, for \(\epsilon > 0\), that \(H\) is an \(\epsilon\)-good hypothesis with respect to \(G\) if \(Pr_\mathcal{D}(x \in L(G) \oplus L(H)) \le \epsilon\).

A learning algorithm is now asked to learn a grammar given a confidence parameter \(\delta\) and an error parameter \(\epsilon\). The algorithm must also be given an upper bound on the size of the target grammar and on the length of the examples it is going to get (perhaps using an extra sample built thanks to Lemma 10.1.1, page 197).

### Definition 10.3.2 (Polynomially PAC-learnable)

Let \(\mathcal{G}\) be a class of grammars. \(\mathcal{G}\) is PAC-learnable if there exists an algorithm \(\mathbf{A}\) with the following property: For each \(n\) in \(\mathbb{N}\), for every grammar \(G\) in \(\mathcal{G}\) of size at most \(n\), for every distribution \(\mathcal{D}\) over \(\Sigma^*\), for every \(\epsilon > 0\) and \(\delta > 0\), if \(\mathbf{A}\) is given access to EX(m), \(n\), \(\epsilon\) and \(\delta\) then, with probability at least \(1 - \delta\), \(\mathbf{A}\) outputs an \(\epsilon\)-good hypothesis with respect to \(G\). If \(\mathbf{A}\) runs in time polynomial in \(\frac{1}{\epsilon'}\), \(\frac{1}{\delta}\), \(|\Sigma|\), \(m\) and \(n\) we say that \(\mathcal{G}\) is polynomially PAC-learnable.

Notice that in order to deal with the unbounded length of the examples we have implicitly used an \(\epsilon' = \frac{\epsilon}{2}\) and a fraction of \(\delta\) to compute \(m\) and accepted an error of at most \(\epsilon'\) over all the strings of length more than \(m\), and then used EX(m) instead of EX().

## 10.4 PAC-learning from text

In certain cases it may even be possible to PAC-learn from positive examples only. In this setting, during the learning phase, the examples are sampled following POS-EX() whereas
