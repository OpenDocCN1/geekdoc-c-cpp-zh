It follows that \(\mathbf{E}[Z] \le (1 + \frac{\lambda^2}{2})^n\). Note then that for \(\lambda = \frac{1}{\sqrt{n}}\),

```
\mathbf{Pr}(Z \ge (1+\lambda)t^{\sqrt{n}}) \le \frac{\mathbf{E}[Z]}{(1+\lambda)^{t\sqrt{n}}}
= \frac{(1 + \frac{\lambda^2}{2})^n}{(1+\lambda)^{t\sqrt{n}}}
= \frac{(1 + \frac{t^2}{2n})^n}{(1 + \frac{t}{\sqrt{n}})^{t\sqrt{n}}}
\le \frac{e^{t^2/2}}{e^{t^2}} = e^{-t^2/2}.
```

where we are cheating on the denominator of \(\le\) inequality.

# 3.1.3 Chernoff Inequality

Now that we have given an intuition on the proof we can move to the rigorous proof.

Let \(X_1, \cdots, X_n\) be Independent Bernoulli R.V.s where \(0 \le X_i \le 1\) Let \(X = \sum_{i=1}^n X_i\) and \(\mu = \mathbf{E}[X]\) For all \(0 < \epsilon \le 1\)

```
\mathbf{Pr}(X \ge \mu(1 + \epsilon)) \le e^{-\mu(\epsilon^2/3)}
\mathbf{Pr}(X \le \mu(1 - \epsilon)) \le e^{-\mu(\epsilon^2/2)}
```

We want to know :

```
\mathbf{Pr}(X \ge \mu(1 + \epsilon))
```

Note as \(X\) is non-negative, we can choose an arbitrary t, then we exponentiate both sides and raise both sides to the power t for some arbitrary t,

```
\mathbf{Pr}(e^X \ge e^{\mu(1+\epsilon)})
\mathbf{Pr}(e^{tX} \ge e^{t\mu(1+\epsilon)})
```

We know the applying Markov's inequality:

```
\mathbf{Pr}(e^{tX} \ge e^{t\mu(1+\epsilon)}) \le \frac{\mathbf{E}[e^{tX}]}{e^{t\mu(1+\epsilon)}} (A)
```

Because the \(X_i = \text{Bernoulli}(p_i)\) and \(1 + x \le e^x\) then

```
\mathbf{E}[e^{tX_i}] = p_i e^t + (1 - p_i) = 1 + p_i(e^t - 1) \le e^{p_i(e^t - 1)}
```

Then the moment generating function:

```
\mathbf{E}[e^{tX}] \le \prod_{i=1}^n e^{p_i(e^t - 1)} = e^{\mu(e^t - 1)} (B)
```

Let's substitute B in A: