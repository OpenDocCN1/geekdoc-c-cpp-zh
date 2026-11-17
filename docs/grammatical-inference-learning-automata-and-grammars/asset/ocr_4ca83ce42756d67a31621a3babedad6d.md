It should be noticed that in the case where some string has a null probability in \(\mathcal{D}'\), but not in \(\mathcal{D}\), the denominator \(Pr_{\mathcal{D}'}(x)\) is null. As it is supposed to divide the expression, the Kullback-Leibler divergence is infinite. This is obviously a crucial issue:

+   • A model that assigns a null probability to a possible string is bad. The KL-measure tells us it is worse than bad, as no matter what the rest of the distribution looks like, the penalty is infinite and cannot be compensated.

+   • A first way to deal with this serious problem is through smoothing: the model is generalised in order to assign (small) probabilities to events that were not regarded as possible during the learning phase. The crucial question is how to do this and is a research field in itself.

+   • The second way consists of using a metric that does not have the inconveniences of the KL-divergence. This is theoretically sound, but at the same time does not address the practical issues of assigning a null probability to a possible event.

Rewriting the Kullback-Leibler divergence as

```
\(d_{KL}(\mathcal{D}, \mathcal{D}') = \sum_{x \in \Sigma^*} Pr_{\mathcal{D}}(x) \cdot \log Pr_{\mathcal{D}}(x) - \sum_{x \in \Sigma^*} Pr_{\mathcal{D}}(x) \cdot \log Pr_{\mathcal{D}'}(x), \quad (5.1)\)
```

one can note the first term is the entropy of \(\mathcal{D}\) and does not depend on \(\mathcal{D}'\), and the second term is the cross-entropy of \(\mathcal{D}\) given \(\mathcal{D}'\). One interpretation (from information theory) is that we are measuring the difference between the optimal number of bits needed to encode a random message (the left-hand side) and the average number of bits when using distribution \(\mathcal{D}'\) to encode the data.

# ## 5.4.4 Some properties

+   • \(L_n (\forall n), L_\infty\) are metrics, i.e. they comply with the usual properties: \(\forall \mathcal{D}, \mathcal{D}', \forall d \in \{L_n, L_\infty\}\),

+   1. \(d(\mathcal{D}, \mathcal{D}') = 0 \Longleftrightarrow \mathcal{D} = \mathcal{D}'\).
+   2. \(d(\mathcal{D}, \mathcal{D}') = d(\mathcal{D}', \mathcal{D})\).
+   3. \(d(\mathcal{D}, \mathcal{D}') + d(\mathcal{D}', \mathcal{D}'') \ge d(\mathcal{D}, \mathcal{D}'')\).

+   • \(d_{KL}\) is not a metric (Definition 3.1.1, page 47) but can be adapted to comply with those conditions. This is usually not done because the asymmetrical aspects of \(d_{KL}\) are of interest in practical and theoretical settings.

It nevertheless verifies the following properties: \(\forall \mathcal{D}, \mathcal{D}'\),

+   1. \(d_{KL}(\mathcal{D}, \mathcal{D}') \ge 0\).
+   2. \(d_{KL}(\mathcal{D}, \mathcal{D}') = 0 \Longleftrightarrow \mathcal{D} = \mathcal{D}'\).

+   • Obviously \(\forall \mathcal{D}, \mathcal{D}', L_\infty(\mathcal{D}, \mathcal{D}') \le L_1(\mathcal{D}, \mathcal{D}')\).

+   • Pinsker's inequality states that:

```
\(d_{KL}(\mathcal{D}, \mathcal{D}') \ge \frac{1}{2 \ln 2} L_1(\mathcal{D}, \mathcal{D}')^2.\)
```

These inequalities help us to classify the distances over distributions in the following (informal) way:

```
\(d_{log} \lesssim D_{KL} \lesssim L_1 \lesssim \dots \lesssim L_n \lesssim L_{n+1} \lesssim L_\infty.\)
```