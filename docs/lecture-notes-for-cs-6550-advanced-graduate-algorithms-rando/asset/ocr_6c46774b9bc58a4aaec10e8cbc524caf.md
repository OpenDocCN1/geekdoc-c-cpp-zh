# 4.1.3 Analysis

Claim 4.3 Assume p is the median returned by Algorithm 1.

```
$Pr[p \text{ is } \epsilon - \text{approximate median}] \ge 1 - \delta$
```

This means p is an $(\epsilon, \delta) - \text{approximation of the median.}$

Proof: Divide S into 3 parts:

```
$S_L = \{y \in S : rank(y) \le \frac{m}{2} - \epsilon m\}$
$S_M = \{y \in S : \frac{m}{2} - \epsilon m < rank(y) < \frac{m}{2} + \epsilon m\}$
$S_U = \{y \in S : rank(y) \ge \frac{m}{2} + \epsilon m\}$
```

If both $|R \cap S_L| < \frac{t}{2}$ and $|R \cap S_U| < \frac{t}{2}$ hold, then $p = r_t \in S_M$, which means p is $\epsilon - \text{approximate median.}$ We will only show $|R \cap S_L| < \frac{t}{2}$. The other inequality will follow by an analogous argument.

Set random variables $X_i$ to indicate whether element $r_i$ is belong to $S_L$, and X to the summation of $X_i$.

```
$X_i = \begin{cases} 1, & \text{if } r_i \in S_L; \\ 0, & \text{otherwise.} \end{cases}$
$X = \sum_{i=1}^t X_i$
$E[X_i] = \frac{\frac{m}{2} - \epsilon m}{m} = \frac{1}{2} - \epsilon$
\(\mu = E[X] = t(\frac{1}{2} - \epsilon)\)
```

Now we can use Chernoff bounds

```
$Pr[X \ge \frac{t}{2}] = Pr[X \ge \mu + \epsilon t]$
$\le Pr[X \ge \mu(1 + 2\epsilon)]$
$\le e^{-(2\epsilon)^2 (\frac{1}{2} - \epsilon)t}$
$\le e^{-\frac{4}{3} \epsilon^2 t}$
$\le \frac{\delta}{2}$
```

Hence,

```
$Pr[|R \cap S_L| \ge \frac{t}{2}] \le \frac{\delta}{2}$
```

Similarly,

```
$Pr[|R \cap S_U| \ge \frac{t}{2}] \le \frac{\delta}{2}$
$Pr[|R \cap S_L| \le \frac{t}{2} \text{ and } |R \cap S_U| \le \frac{t}{2}] \le \frac{\delta}{2} + \frac{\delta}{2} = \delta$
```

```
$Pr[p \text{ is } \epsilon - \text{approximate median}] \ge 1 - \delta$
```