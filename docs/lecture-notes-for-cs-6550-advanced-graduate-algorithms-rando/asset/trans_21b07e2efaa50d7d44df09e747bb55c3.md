

```
Solve vector programming (13.3), obtain vectors \(v_i\)
Draw random vector \(r\)
Set \(z_i = (v_i \cdot r)/T\)
if \(|z_i| \le 1\) then
    \(y_i \leftarrow z_i\)
else if \(z_i < -1\) then
    \(y_i \leftarrow -1\)
else
    \(y_i \leftarrow 1\)
return y
```

## 算法 13.1：二次规划问题的近似算法.

约束。请注意，\(\text{OPT}_{lin} \ge \text{OPT}\)，因为每个整数解对线性约束规划都是可行的。然而，\(\text{OPT} \ge \text{OPT}_{lin}\) 也是成立的，因为给定线性约束规划的最优解 \(\bar{y}\)，上述论证意味着存在一个值至少相同的整数解。因此，\(\text{OPT} = \text{OPT}_{lin}\)。

因此，给定任何值至少为 \(\alpha \text{OPT}_{lin}\) 的线性约束规划 (13.2) 的解 \(\bar{y}\)，我们可以在随机多项式时间内将其转换为规划 (13.1) 的整数解 \(\bar{x}\)，其期望值相同，因此值至少为 \(\alpha \text{OPT}_{lin} = \alpha \text{OPT}\)。因此，给定规划 (13.2) 的 \(\alpha\)-近似算法，我们可以获得规划 (13.1) 的随机 \(\alpha\)-近似算法。

我们现在给出规划 (13.2) 的一个 \(\Omega(1/\log n)\)-近似算法，根据引理 13.2，这将意味着原问题的一个 \(\Omega(1/\log n)\)-近似算法。我们现在令 OPT 表示带线性约束的规划 (13.2) 的最优值（引理的证明表明两个值相同）。我们使用与第 6.3 节中相同的向量规划松弛：

```
maximize \(\sum_{1 \le i \le j \le n} a_{ij}(v_i \cdot v_j)\) (13.3)
subject to
    \(v_i \cdot v_i = 1, \quad i = 1, \dots, n,\)
    \(v_i \in \Re^n, \quad i = 1, \dots, n.\)
```

令 \(Z_{VP}\) 为向量规划的最优值。如前所述，该规划是原始整数约束规划 (13.1) 的松弛，因此 \(Z_{VP} \ge \text{OPT}\)。我们的算法在多项式时间内找到向量规划 (13.3) 的最优解并得到向量 \(v_i\)。像往常一样，我们通过从 \(\mathcal{N}(0,1)\)（均值为 0、方差为 1 的正态分布）中绘制 \(r\) 的每个分量来找到一个随机向量 \(r\)。对于稍后选择的 \(T \ge 1\) 的值，我们令 \(z_i = (v_i \cdot r)/T\)。可能 \(z\) 是不可行的：如果 \(z_i > 1\) 或 \(z_i < -1\)，那么我们创建一个解 \(y\)，在发生这种情况时将 \(y_i\) 钳制到 1（或 -1）；换句话说，我们设置

```
y_i = \begin{cases}
z_i & \text{if } |z_i| \le 1 \\
-1 & \text{if } z_i < -1 \\
1 & \text{if } z_i > 1.
\end{cases}
```

我们返回 \(y\) 作为我们的解。该算法在算法 13.1 中总结。

我们将能够证明，乘积 \(z_i z_j\) 的期望值与内积 \(v_i \cdot v_j\) 相同，只是缩小了 \(T^2\) 倍。如果对于所有 \(i\) 都有 \(|z_i| \le 1\)，那么我们可以证明解 \(y\) 的期望值将是 \(Z_{VP}/T^2\)。然而，可能存在 \(|z_i| > 1\)。通过增大 \(T\)，我们降低这种情况发生的概率；我们可以证明，由 \(|z_i| > 1\) 的可能性引起的期望误差是 \(O(n^2 e^{-T^2} \text{OPT})\)。通过设置 \(T = \Theta(\sqrt{\ln n})\)，我们得到一个期望值至少为 \(Z_{VP}/\Theta(\ln n) \ge \text{OPT}/\Theta(\ln n)\) 减去误差项 \(O(\text{OPT}/n)\) 的解，这为足够大的 \(n\) 提供了所需的性能保证。

我们现在证明获得结果所需的主要引理。

## 引理 13.3:

$E[z_i z_j] = \frac{1}{T^2}(v_i \cdot v_j)$.

证明。我们想要计算 $E[z_i z_j] = \frac{1}{T^2} E[(v_i \cdot r)(v_j \cdot r)]$。向量规划的值在向量旋转下不变，且 $r$ 是球面对称的（根据事实 6.4），因此我们可以旋转向量使得 $v_i = (1, 0, \dots)$ 和 $v_j = (a, b, 0, \dots)$。然后对于 $r = (r_1, r_2, \dots, r_n)$，其中每个 $r_i$ 都从 $\mathcal{N}(0, 1)$ 中绘制，我们有 $v_i \cdot r = r_1$ 且 $v_j \cdot r = ar_1 + br_2$。因此

$E[z_i z_j] = \frac{1}{T^2} E[r_1(ar_1 + br_2)] = \frac{1}{T^2} (a E[r_1^2] + b E[r_1 r_2])$ .

因为 $r_1$ 从 $\mathcal{N}(0, 1)$ 中绘制，$E[r_1^2]$ 是 $r_1$ 的方差且为 1。因为 $r_1$ 和 $r_2$ 独立地从 $\mathcal{N}(0, 1)$ 中绘制，$E[r_1 r_2] = E[r_1] E[r_2] = 0$。因此

$E[z_i z_j] = \frac{a}{T^2} = \frac{1}{T^2}(v_i \cdot v_j)$.

算法的期望值为

$E \left[ \sum_{1 \le i,j \le n} a_{ij} y_i y_j \right] = \sum_{1 \le i,j \le n} a_{ij} E[y_i y_j]$ ,

而上面的引理表明

$\sum_{1 \le i,j \le n} a_{ij} E[z_i z_j] = \frac{1}{T^2} \sum_{1 \le i,j \le n} a_{ij} (v_i \cdot v_j) = \frac{1}{T^2} Z_{VP}$ .

为了将算法的期望值与半定规划的值联系起来，我们考虑每个 \(i, j\) 之间 \(z_i z_j\) 和 \(y_i y_j\) 的差。让我们将此差表示为 \(\Delta_{ij} = z_i z_j - y_i y_j$。在下一个引理中，我们看到这个差在 \(-T^2\) 中是指数级小的。

## 引理 13.4:

$|E[\Delta_{ij}]| \le 8e^{-T^2}$ .

我们暂时推迟此引理的证明。给定该引理，我们能够获得算法性能保证的证明。

## 定理 13.5：当 \(n\) 足够大时，算法 13.1 是二次规划 (13.2) 的一个随机 \(\Omega(1/\log n)\)-近似算法，前提是所有 \(i\) 都有 \(a_{ii} = 0$。

证明。通过引理 13.3，我们有 \(E[z_i z_j] = \frac{1}{T^2}(v_i \cdot v_j)$。那么算法的期望值为
\[
E \left[ \sum_{1 \le i,j \le n} a_{ij} y_i y_j \right] = \sum_{1 \le i,j \le n} a_{ij} E[y_i y_j]
= \sum_{1 \le i,j \le n} a_{ij} E[z_i z_j] - \sum_{1 \le i,j \le n} a_{ij} E[\Delta_{ij}]
= \frac{1}{T^2} \sum_{1 \le i,j \le n} a_{ij} (v_i \cdot v_j) - \sum_{1 \le i,j \le n} a_{ij} E[\Delta_{ij}]
= \frac{1}{T^2} Z_{VP} - \sum_{1 \le i,j \le n} a_{ij} E[\Delta_{ij}]
\ge \frac{1}{T^2} Z_{VP} - \left| \sum_{1 \le i,j \le n} a_{ij} E[\Delta_{ij}] \right|
\ge \frac{1}{T^2} Z_{VP} - \sum_{1 \le i < j \le n} |a_{ij} + a_{ji}| \cdot |E[\Delta_{ij}]|
\ge \frac{1}{T^2} Z_{VP} - 8e^{-T^2} \sum_{1 \le i < j \le n} |a_{ij} + a_{ji}|,
\]

其中最后一个不等式源自引理 13.4。使用引理 13.1，我们知道 \(\sum_{1 \le i < j \le n} |a_{ij} + a_{ji}| \le n^2 \cdot \text{OPT}$，因此算法的期望值至少为
\[
\frac{1}{T^2} Z_{VP} - 8n^2 e^{-T^2} \text{OPT} \ge \left( \frac{1}{T^2} - 8n^2 e^{-T^2} \right) \text{OPT}.
\]

然后如果我们设置 \(T = \sqrt{3 \ln n}$，算法的期望值至少为
\[
\left( \frac{1}{3 \ln n} - \frac{8}{n} \right) \text{OPT}.
\]

对于 \(n\) 大于 \(e^8 \ge 128\)，我们有 \(1/4 \ln n \ge 8/n$，因此算法的期望值至少为 \((\frac{3}{4} - \frac{1}{4}) \frac{\text{OPT}}{\ln n} = \frac{\text{OPT}}{2 \ln n}$。这证明了当 \(n\) 足够大时，该算法是一个 \(\Omega(1/\log n)$-近似算法。

最后，我们转向引理 13.4 的证明。

### 引理 13.4 的证明。

令 \(X_i\) 为事件 \(y_i = z_i$，\(X_j\) 为事件 \(y_j = z_j$。为了记号简洁，我们将条件于 \(X_i\) 的期望写作 \(E_i$，条件于 \(\bar{X}_i\) 的期望写作 \(E_{-i}$，条件于 \(X_i \wedge X_j\) 的期望写作 \(E_{i,j}$，以此类推。那么
\[
|E[\Delta_{ij}]| \le |E_{i,j}[\Delta_{ij}] \Pr[X_i \wedge X_j]| + E_{-i,j}[|\Delta_{ij}|] \Pr[\bar{X}_i \wedge \bar{X}_j]
+ E_{i, \neg j}[|\Delta_{ij}|] \Pr[X_i \wedge \bar{X}_j] + E_{\neg i, j}[|\Delta_{ij}|] \Pr[\bar{X}_i \wedge X_j]. \quad (13.4)
\]

观察到
\[
E_{\neg i}[|\Delta_{ij}|] \Pr[\bar{X}_i] = E_{\neg i, j}[|\Delta_{ij}|] \Pr[\bar{X}_i \wedge X_j] + E_{\neg i, \neg j}[|\Delta_{ij}|] \Pr[\bar{X}_i \wedge \bar{X}_j]
\]

和

$$E_{-j}[\Delta_{ij}] \Pr[\bar{X}_j] = E_{i,\neg j}[\Delta_{ij}] \Pr[\bar{X}_i \wedge \bar{X}_j] + E_{\neg i,\neg j}[\Delta_{ij}] \Pr[\bar{X}_i \wedge \bar{X}_j].$$

因此，由于 \(E_{\neg i,\neg j}[\Delta_{ij}] \Pr[\bar{X}_i \wedge \bar{X}_j]$ 是非负的，(13.4) 的右边最多为

$$|E_{ij}[\Delta_{ij}] \Pr[\bar{X}_i \wedge \bar{X}_j]| + E_{\neg i}[\Delta_{ij}] \Pr[\bar{X}_i] + E_{\neg j}[\Delta_{ij}] \Pr[\bar{X}_j].$$

我们现在对这些各项进行界定。给定 \(X_i \wedge X_j$（即 \(y_i = z_i$ 和 \(y_j = z_j$），\(\Delta_{ij} = 0$，因此 \(E_{ij}[\Delta_{ij}] = 0$。根据对称性，\(E_{\neg i}[\Delta_{ij}] \Pr[\bar{X}_i] = E_{\neg j}[\Delta_{ij}] \Pr[\bar{X}_j]$，因此我们只需要界定 \(E_{\neg i}[\Delta_{ij}] \Pr[\bar{X}_i]$。为此，我们回顾正态分布 \(\mathcal{N}(0, 1)$ 的密度函数 \(p(x)$ 为

$$p(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2},$$

其累积分布函数为 \(\Phi(x)$。我们令 \(\overline{\Phi}(x) = 1 - \Phi(x) = \int_x^\infty p(s) ds$。我们还从引理 13.3 的证明中回顾，我们可以假设 \(v_i = (1, 0, \dots)$，\(v_j = (a, b, 0, \dots)$，其中 \(|a| \le 1$ 和 \(|b| \le 1$，因为 \(v_j$ 是单位向量。此外，\(r = (r_1, r_2, \dots, r_n)$，其中每个 \(r_i$ 独立地从 \(\mathcal{N}(0, 1)$ 中绘制。由于事件 \(\bar{X}_i$ 在 \(|z_i| > 1$，即 \(|v_i \cdot r| > T$ 时发生，我们有

$$\Pr[\bar{X}_i] = 2\overline{\Phi}(T).$$

另外，使用 \(|y_i y_j| \le 1$，

$$E_{\neg i}[\Delta_{ij}] \Pr[\bar{X}_i] \le E_{\neg i}[|y_i y_j| + |z_i z_j|] \Pr[\bar{X}_i] \le 2\overline{\Phi}(T) + E_{\neg i}[|z_i z_j|].$$

由于 \(z_i z_j = \frac{1}{T^2}(v_i \cdot r)(v_j \cdot r) = r_1(ar_1 + br_2)$，且 \(\bar{X}_i$ 意味着 \(|v_i \cdot r| > T$，我们有

$$\begin{aligned} E_{\neg i}[|z_i z_j|] &= \frac{1}{T^2} \int_T^\infty \int_{-\infty}^\infty |r_1(ar_1 + br_2)| p(r_1) p(r_2) dr_2 dr_1 \\ &+ \frac{1}{T^2} \int_T^\infty \int_{-\infty}^\infty |r_1(ar_1 + br_2)| p(r_1) p(r_2) dr_2 dr_1 \\ &= \frac{2}{T^2} \int_T^\infty \int_{-\infty}^\infty |ar_1^2 + br_1 r_2| p(r_1) p(r_2) dr_2 dr_1 \\ \le \frac{2}{T^2} \int_T^\infty |a| r_1^2 p(r_1) dr_1 + \frac{2}{T^2} \left( \int_T^\infty |br_1| p(r_1) dr_1 \right) \left( \int_{-\infty}^\infty |r_2| p(r_2) dr_2 \right). \end{aligned}$$

我们现在对每一项进行界定。使用分部积分，并且由于 \(|a| \le 1$，我们得到

$$\begin{aligned} \int_T^\infty |a| r^2 p(r) dr \le \frac{1}{\sqrt{2\pi}} \int_T^\infty r^2 e^{-r^2/2} dr \\ = \frac{1}{\sqrt{2\pi}} \left( -r e^{-r^2/2} \Big|_T^\infty + \int_T^\infty e^{-r^2/2} dr \right) \\ = \frac{1}{\sqrt{2\pi}} T e^{-T^2/2} + \overline{\Phi}(T). \end{aligned}$$

另外，由于 \(|b| \le 1$，

$$\int_T^\infty |br| p(r) dr \le \frac{1}{\sqrt{2\pi}} \int_T^\infty r e^{-r^2/2} dr = -\frac{1}{\sqrt{2\pi}} e^{-r^2/2} \Big|_T^\infty = \frac{1}{\sqrt{2\pi}} e^{-T^2/2},$$

和

$$\int_{-\infty}^\infty |r| p(r) dr = 2 \int_0^\infty r p(r) dr = -\frac{2}{\sqrt{2\pi}} e^{-r^2/2} \Big|_0^\infty = \frac{2}{\sqrt{2\pi}}.$$

