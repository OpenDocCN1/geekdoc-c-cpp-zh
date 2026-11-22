![](bbox=[0.17, 0.08, 0.79, 0.39])

Figure 2.8 Graphical Interpretation of \( U(\lambda) \) as an Integral: Case 1

On the other hand, if \( \bar{F}(x-) = \bar{F}(x) \), then \( \lambda = \Lambda \bar{F}(x) \) and

```
U = \Lambda \int_x^\infty r dF(r)
= \Lambda \left( x \bar{F}(x) + \int_x^\infty (r-x) dF(r) \right)
= \lambda x + \Lambda \int_x^\infty \bar{F}(r) dr .
```

But, for any \( \lambda \in [0, \Lambda] \), it follows by a change of variable that

```
\lambda x + \Lambda \int_x^\infty \bar{F}(r) dr = \int_0^\lambda \bar{F}^{-1}(v/\Lambda) dv = U(\lambda) , \quad (2.24)
```

where \( x \) is any threshold value such that (2.21) holds for some \( p \). Thus, \( U \) depends only on \( \lambda \) and is given by (2.22). This completes the proof of the lemma.

Figures 2.8 and 2.9 illustrate (2.24) for the extreme case in which \( U'(\lambda) \) is piecewise constant, which corresponds to a discrete reward distribution (see Section 2.3.4).

**Theorem 2.7** A probabilistic reward-threshold rule, \( (x, p) \), is an individually optimal joining rule if and only if its associated arrival rate, given by (2.21), satisfies the condition

```
U'(\lambda-) \ge \pi(\lambda) \ge U'(\lambda) . \quad (2.25)
```