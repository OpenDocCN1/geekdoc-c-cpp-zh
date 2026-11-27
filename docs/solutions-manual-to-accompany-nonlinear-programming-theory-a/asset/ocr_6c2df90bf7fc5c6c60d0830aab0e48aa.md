Note that the sequence $\{\lambda_n\}$ is bounded, and hence it must have a convergent subsequence. For notational simplicity and without loss of generality, assume that the sequence $\{\lambda_n\}$ itself converges, and let $\overline{\lambda}$ denote its limit. Then we can directly evaluate the limit $\overline{y}$ of $\{y_n\}$, that is $\overline{y} = \overline{\lambda} \overline{x} + (1-\overline{\lambda}) \overline{z}$. It remains to show that $\left\| \overline{y} \right\| \le \left\| \lambda \overline{x} + (1-\lambda) \overline{z} \right\|$ for any $\lambda \in [0,1]$. For this purpose, note that for each $n$ we have

```
\(\left\| y_n \right\| \le \left\| \lambda(x_n - \overline{x}) + (1-\lambda)(z_n - \overline{z}) + \lambda \overline{x} + (1-\lambda) \overline{z} \right\|\) for any \(\lambda \in [0,1]\).
```

By the Cauchy-Schwartz property of vector norms \(\left\| \cdot \right\|\), we thus obtain that, for each $n$, \(\left\| y_n \right\| \le \left\| \lambda(x_n - \overline{x}) \right\| + \left\| (1-\lambda)(z_n - \overline{z}) \right\| + \left\| \lambda \overline{x} + (1-\lambda) \overline{z} \right\|\) for any \(\lambda \in [0,1]\). Finally, by taking the limit as \(n \to \infty\) we obtain

```
\(\left\| \overline{y} \right\| \le \left\| \lambda \overline{x} + (1-\lambda) \overline{z} \right\|\) for any \(\lambda \in [0,1]\), which completes the proof. \(\square\)
```

# 7.8 We need to show that for any sequence \(\{x_n, z_n\} \to (\overline{x}, \overline{z})\), if \(\{y_n\} \to \overline{y}\), where for each $n$, $y_n$ satisfies

```
\(\left\| y_n - x_n \right\| \le z_n \text{ and } \left\| y_n \right\| \le \left\| w \right\|\) for any $w$ such that \(\left\| w - x_n \right\| \le z_n\), then
```

```
\(\left\| \overline{y} - \overline{x} \right\| \le \overline{z}\) (1)
```

and

```
\(\left\| \overline{y} \right\| \le \left\| w \right\|\) for any $w$ such that \(\left\| w - \overline{x} \right\| \le \overline{z}\). (2)
```

Since \(\left\| y_n - x_n \right\| \le z_n, \forall n\), taking limits as \(n \to \infty\), we have that (1) holds true. Hence, we need to establish (2). Note that we can assume that \(z_n \ge 0, \forall n\). In case \(\overline{z} = 0\), then (1) implies that \(\overline{y} = \overline{x}\) and any $w$ satisfying \(\left\| w - \overline{x} \right\| \le \overline{z}\) must also yield $w = \overline{x}$, and so (2) holds. Thus, suppose that \(\overline{z} > 0\). Now, by the definition of $y_n$, it follows that

```
$y_n \text{ solves } \min \frac{1}{2} \left\| w \right\|^2 : \frac{1}{2} \left\| w - x_n \right\|^2 \le \frac{z_n^2}{2}, \forall n.$ (3)
```

Since the KKT conditions are necessary and sufficient for the problem in (3) (with Slater’s constraint qualification holding for $n$ large