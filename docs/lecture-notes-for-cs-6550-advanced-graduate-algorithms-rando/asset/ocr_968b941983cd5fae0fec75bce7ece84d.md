For \( k \in \{1, ..., n\} \) and integer \( l \ge 0 \), define a random variable

```
X_{k,l} = \begin{cases} 1 & \text{if } zeros(h(k)) \ge l \\ 0 & \text{otherwise} \end{cases}
```

Let

```
Y_l = \sum_{k: f_k > 0} X_{k,l}
```

If \( 2^{l+1/2} \) is the output of algorithm 1, then

```
z \ge l \Leftrightarrow Y_l > 0 \\ z \le l - 1 \Leftrightarrow Y_l = 0
```

For a fixed \( l \), \( X_{1,l}, ..., X_{n,l} \) are pairwise independent due to the construction of \( h \) from last section.

```
\mathbb{E}(X_{k,l}) = \text{Pr}[zeros(h(k)) \ge l] = \frac{1}{2^l}
```

and

```
var(X_{k,l}) = \mathbb{E}(X_{k,l}^2) - \mathbb{E}(X_{k,l})^2 \le \mathbb{E}(X_{k,l}^2) = \frac{1}{2^l}
```

```
\mathbb{E}(Y_l) = \mathbb{E}(\sum_{k: f_k > 0} X_{k,l}) = \sum_{k: f_k > 0} \mathbb{E}(X_{k,l}) = \frac{d}{2^l}
```

```
\text{Var}(Y_l) = \text{Var}(\sum_{k: f_k > 0} X_{k,l}) = \sum_{k: f_k > 0} \text{Var}(X_{k,l})
```

Linearity of variance holds over pairwise independent variables too. So, \( var(Y_l) \le \frac{d}{2^l} \).

By Markov's inequality,

```
\text{Pr}(Y_l > 0) = \text{Pr}(Y_l \ge 1) \\ \le \frac{\mathbb{E}(Y_l)}{1} \\ \le d2^{-l}
```

Using Chebyshev's inequality,

```
\text{Pr}(Y_l = 0) \le \text{Pr}(|Y_l - \mathbb{E}[Y_l]| \ge d2^{-l}) \\ \le \frac{\text{Var}(Y_l)}{(d2^{-l})^2} \\ = \frac{2^l}{d}
```

We want \( \frac{d}{3} \le d \le 3d \). Let \( a \) be the smallest integer such that \( 2^{a+1/2} \ge 3d \) and let \( b \) be the largest integer