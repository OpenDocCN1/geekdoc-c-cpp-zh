# # Estimating Frequency Moments

# ## 6.1 Background and Motivation

We are in the vanilla streaming model. We have a stream \(\sigma = \langle a_1, \dots, a_m \rangle\), with each \(a_j \in [n]\), and this implicitly defines a frequency vector \(f = f(\sigma) = (f_1, \dots, f_n)\). Note that \(f_1 + \dots + f_n = m\). The \(k\)th frequency moment of the stream, denoted \(F_k(\sigma)\) or simply \(F_k\), is defined as follows:

```
\(F_k := \sum_{j=1}^n f_j^k = \|f\|_k^k.\)
```

Using the terminology "kth" suggests that \(k\) is a positive integer. But in fact the definition above makes sense for every real \(k > 0\). And we can even give it a meaning for \(k=0\), if we first rewrite the definition of \(F_k\) slightly: \(F_k = \sum_{f_j > 0} f_j^k\). With this definition, we get

```
\(F_0 = \sum_{j: f_j > 0} f_j^0 = |\{j : f_j > 0\}|,\)
```

which is the number of distinct tokens in \(\sigma\). (We could have arrived at the same result by sticking with the original definition of \(F_k\) and adopting the convention \(0^0 = 0\).)

We have seen that \(F_0\) can be \((\varepsilon, \delta)\)-approximated using space logarithmic in \(m\) and \(n\). And \(F_1 = m\) is trivial to compute exactly. Can we say anything for general \(F_k\)? We shall investigate this problem in this and the next few lectures.

By way of motivation, note that \(F_2\) represents the size of the self join \(r \bowtie r\), where \(r\) is a relation in a database, with \(f_j\) denoting the frequency of the value \(j\) of the join attribute. Imagine that we are in a situation where \(r\) is a huge relation and \(n\), the size of the domain of the join attribute, is also huge; the tuples can only be accessed in streaming fashion (or perhaps it is much cheaper to access them this way than to use random access). Can we, with one pass over the relation \(r\), compute a good estimate of the self join size? Estimation of join sizes is a crucial step in database query optimization.

The solution we shall eventually see for this \(F_2\) estimation problem will in fact allow us to estimate arbitrary equi-join sizes (not just self joins). For now, though, we give an \((\varepsilon, \delta)\)-approximation for arbitrary \(F_k\), provided \(k \ge 2\), using space sublinear in \(m\) and \(n\). The algorithm we present is due to Alon, Matias and Szegedy [AMS99], and is _not_ the best algorithm for the problem, though it is the easiest to understand and analyze.

# ## 6.2 The (Basic) AMS Estimator for \(F_k\)

We first describe a surprisingly simple basic estimator that gets the answer right in expectation, i.e., it is an _unbiased estimator_. Eventually, we shall run many independent copies of this basic estimator in parallel and combine the results to get our final estimator, which will have good error guarantees.