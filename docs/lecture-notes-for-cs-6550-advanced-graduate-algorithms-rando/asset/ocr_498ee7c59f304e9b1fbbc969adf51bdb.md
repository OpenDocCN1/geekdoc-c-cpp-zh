$u_i(\bar{y})$, so that $\mu_i = E[Y] = u_i(y^*)$. By applying Corollary 5.28, we obtain that $u_i(\bar{y}) \ge (1 - \delta_i)u_i(y^*)$ with probability at least

$$1 - e^{-\mu_i \delta_i^2 / 2} \ge 1 - e^{-u_i(y^*) \frac{c \ln n}{u_i(y^*)}} = 1 - n^{-c}.$$

Thus with probability at least $1 - n^{-c+1}$, $u_i(\bar{y})$ is close to $u_i(y^*)$ for all $i \in V$. Then we have that the value of the cut obtained by randomized rounding is

$$
\begin{aligned}
\sum_{i=1}^n u_i(\bar{y})\bar{y}_i &\ge \sum_{i=1}^n (1 - \delta_i)u_i(y^*)\bar{y}_i \\
&\ge \sum_{i=1}^n \left(u_i(y^*) - \sqrt{(2c \ln n)u_i(y^*)}\right) \bar{y}_i \\
&\ge \sum_{i=1}^n \left(\hat{u}_i(x^*) - \epsilon n - \sqrt{2cn \ln n}\right) \bar{y}_i,
\end{aligned}
$$

where the last inequality follows by the linear programming constraints of (12.6), since $u_i(y^*) = \sum_{j:(i,j) \in E} (1 - y_j^*) \ge \hat{u}_i(x^*) - \epsilon n$. Then since $\sum_{i=1}^n \bar{y}_i \le n$, we have that

$$
\sum_{i=1}^n u_i(\bar{y})\bar{y}_i \ge \sum_{i=1}^n \hat{u}_i(x^*)\bar{y}_i - \epsilon n^2 - n\sqrt{2cn \ln n}.
$$ (12.7)

We would now like to bound the value of the term $\sum_{i=1}^n \hat{u}_i(x^*)\bar{y}_i$ and show that it is close to OPT. Note that its expected value is $\sum_{i=1}^n \hat{u}_i(x^*)y_i^*$, which is just the objective function value of the linear program, and hence close to OPT by Lemma 12.15. Let $Z = \max_i \hat{u}_i(x^*)$. We will show via a Chernoff bound that with high probability.

$$
\sum_{i=1}^n \hat{u}_i(x^*)\bar{y}_i \ge \sum_{i=1}^n \hat{u}_i(x^*)y_i^* - \sqrt{2cZ \ln n \sum_{i=1}^n \hat{u}_i(x^*)y_i^*}.
$$

Let $\delta = \sqrt{\frac{2cZ \ln n}{\sum_{i=1}^n \hat{u}_i(x^*)y_i^*}} > 0$, let $X_i = \hat{u}_i(x^*)\bar{y}_i / Z$, and let $X = \sum_{i=1}^n X_i$, so that $\mu = E[X] = \frac{1}{Z} \sum_{i=1}^n \hat{u}_i(x^*)y_i^*$. Note that since we have scaled by $Z$, either $X_i = 0$ or some value no greater than 1. Then by Corollary 5.28,

$$
\begin{aligned}
\text{Pr} \left[ \frac{1}{Z} \sum_{i=1}^n \hat{u}_i(x^*)\bar{y}_i \ge (1 - \delta) \frac{1}{Z} \sum_{i=1}^n \hat{u}_i(x^*)y_i^* \right] &\ge 1 - e^{-\delta^2 \sum_{i=1}^n \hat{u}_i(x^*)y_i^* / 2Z} \\
&= 1 - n^{-c}.
\end{aligned}
$$

Thus with high probability we have that

$$
\begin{aligned}
\sum_{i=1}^n \hat{u}_i(x^*)\bar{y}_i &\ge (1 - \delta) \sum_{i=1}^n \hat{u}_i(x^*)y_i^* \\
&= \left( 1 - \sqrt{\frac{2cZ \ln n}{\sum_{i=1}^n \hat{u}_i(x^*)y_i^*}} \right) \sum_{i=1}^n \hat{u}_i(x^*)y_i^* \\
&= \sum_{i=1}^n \hat{u}_i(x^*)y_i^* - \sqrt{2cZ \ln n \sum_{i=1}^n \hat{u}_i(x^*)y_i^*}.
\end{aligned}
$$