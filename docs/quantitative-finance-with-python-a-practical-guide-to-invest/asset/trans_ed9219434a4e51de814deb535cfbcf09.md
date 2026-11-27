
在第二行中，我们只是代入了风险中性看涨期权定价公式。接下来，我们将使用 Fubini 定理交换积分顺序，得到：

\(\Psi(\nu) = -e^{-\int_0^T r_u du} \int_{-\infty}^{+\infty} q(s) \left\{ \int_{-\infty}^s e^{i\nu k} (e^s - e^k) dk \right\} ds \quad (9.25)\)

请注意，在交换积分顺序时，积分限需要进行修改。乍一看，内层积分似乎可以解析计算。然而，进一步检查揭示了一个问题，该问题源于特征函数的周期性。为了说明这一点，让我们来看看内层积分：

\(\int_{-\infty}^s e^{i\nu k} (e^s - e^k) dk = e^s \int_{-\infty}^s e^{i\nu k} dk - \int_{-\infty}^s e^{(i\nu+1)k} dk \quad (9.26)\)

关注第一项，我们有：

\(\int_{-\infty}^s e^{i\nu k} dk = \frac{1}{i\nu} e^{i\nu s} - \frac{1}{i\nu} e^{i\nu(-\infty)} \quad (9.27)\)

问题在于，在 \(-\infty$ 处的第二项定义不明确，而且当然不会消失。从根本上说，这是函数 \(f(u) = e^{iu}$ 的周期性造成的，我们在 9.3.1 节中见过这一点。因此，积分不收敛，我们无法继续。幸运的是，正如我们接下来将看到的，引入阻尼因子 \(\alpha$ 将迫使积分收敛。

为了继续，让我们定义一个形式为 \(e^{\alpha k}$ 的阻尼因子，其中 \(\alpha$ 是我们将要指定的阻尼因子，而 \(k$ 如前所述是行权价的对数。这导致了一个被乘以所定义阻尼因子的阻尼看涨期权价格，即：

\(\tilde{C}_T(k) = e^{\alpha k} C_T(k) \quad (9.28)\)

接下来，我们继续如前所述，计算阻尼期权价格的傅里叶变换：

\(\begin{aligned} \Psi(\nu) &= \int_{-\infty}^{+\infty} e^{i\nu k} \tilde{C}_T(k) dk \\ &= e^{-\int_0^T r_u du} \int_{-\infty}^{+\infty} e^{(i\nu+\alpha)k} \left\{ \int_k^{+\infty} (e^s - e^k) q(s) ds \right\} dk \\ &= e^{-\int_0^T r_u du} \int_{-\infty}^{+\infty} q(s) \left\{ \int_{-\infty}^s e^{(i\nu+\alpha)k} (e^s - e^k) dk \right\} ds \end{aligned}\)

在第二行中，我们只是代入了看涨期权价格的定义，而在最后一行我们再次调用了 Fubini 定理来交换积分顺序，并相应地更新了积分限。再次检查内层积分，我们现在有：

\(\int_{-\infty}^s e^{(i\nu+\alpha)k} (e^s - e^k) dk = \int_{-\infty}^s e^{(i\nu+\alpha)k} e^s dk - \int_{-\infty}^s e^{(i\nu+\alpha+1)k} dk\)

令人鼓舞的是，我们可以看到，如果设置 \(\alpha > 0$，那么两个原函数项在 \(-\infty$ 处都会消失，并且积分收敛：

\(\int_{-\infty}^s e^{(i\nu+\alpha)k} (e^s - e^k) dk = \frac{e^{(\alpha+i\nu)s} e^s}{(\alpha+i\nu)} - \frac{e^{(\alpha+i\nu+1)s}}{(\alpha+i\nu+1)}\)
\(= \frac{e^{(\alpha+i\nu+1)s}}{(\alpha+i\nu)(\alpha+i\nu+1)}\)
(9.29)

接下来，将内层积分的解 (9.29) 代入我们对 \(\Psi(\nu)$ 的方程中，得到：

\(\Psi(\nu) = e^{-\int_0^T r_u du} \int_{-\infty}^{+\infty} q(s) \left\{ \frac{e^{(\alpha+i\nu+1)s}}{(\alpha+i\nu)(\alpha+i\nu+1)} \right\} ds\)
\(= \frac{e^{-\int_0^T r_u du}}{(\alpha+i\nu)(\alpha+i\nu+1)} \int_{-\infty}^{+\infty} q(s) e^{(\alpha+i\nu+1)s} ds\)
(9.30)

请注意，我们现在只剩下一个积分，而且这个剩余积分与 \(q(s)$ 的特征函数密切相关。事实上，如果我们提取一个 \(i$，我们会看到这个积分简化为对特征函数的调用：

\(\Psi(\nu) = \frac{e^{-\int_0^T r_u du}}{(\alpha+i\nu)(\alpha+i\nu+1)} \int_{-\infty}^{+\infty} q(s) e^{i(\nu-i(\alpha+1))s} ds\)
(9.31)

应当指出，在进行此代换时使用了恒等式 \(i^2 = -1$。我们现在可以看到，剩余积分只是在 \(\nu - (\alpha + 1)i$ 处计算的 \(q(s)$ 的特征函数。

重要的是，如果我们将此代回 (9.31)，我们现在已经用密度 \(q(s)$ 的特征函数 \(\Phi(\nu)$ 导出了看涨期权价格的傅里叶变换：

\(\Psi(\nu) = \frac{e^{-\int_0^T r_u du}}{(\alpha+i\nu)(\alpha+i\nu+1)} \Phi(\nu - (\alpha+1)i)\)
(9.32)

特别是，如果我们知道 \(q(s)$ 的特征函数，正如我们所假设的，并且正如我们在第 8 章中看到的情况经常发生，那么我们可以计算看涨期权价格的傅里叶变换 \(\Psi(\nu)$。

当然，我们想要计算的是看涨期权价格 \(C_T(k)$，而不是看涨期权价格的傅里叶变换。但我们也学到了，我们可以使用傅里叶反演来从其傅里叶变换恢复函数。我们知道阻尼看涨期权价格可以写成：

\(\Psi(\nu) = \int_{-\infty}^{+\infty} e^{i\nu k} \tilde{C}_T(k) dk\)
\(= \int_{-\infty}^{+\infty} e^{\alpha k} e^{ik\nu} C_T(k) dk\)
(9.33)

求解看涨期权价格 \(C_T(k)$，我们得到：

\(C_T(k) = \frac{e^{-\alpha k}}{2\pi} \int_{-\infty}^{+\infty} e^{-i\nu k}\Psi(\nu) \, d\nu,\)

其中 \(\Psi(\nu)$ 已计算为：

\(\Psi(\nu) = \frac{e^{-i \int_0^T r_u du}}{(\alpha + i\nu)(\alpha + i\nu + 1)} \Phi(\nu - (\alpha + 1)i)\)

检查 (9.16)，我们可以看到 (9.34) 中的这个剩余积分是阻尼看涨期权价格的逆傅里叶变换，我们已将其表述为资产价格对数的特征函数。

最后，由于我们有兴趣提取一个期权价格，它是一个实值函数，而且我们知道对于实值函数，其傅里叶变换的实部是偶函数，虚部是奇函数。由于我们只关心函数的实部，因为我们要找的是期权价格，我们可以将函数视为偶函数。这意味着零点以上和以下的面积将相同，我们可以用以下公式替换 (9.34)：

\(C_T(k) = \frac{e^{-\alpha k}}{\pi} \int_0^{+\infty} e^{-i\nu k}\Psi(\nu) \, d\nu,\)

其中 \(\Psi(\nu)$ 为：

\(\Psi(\nu) = \frac{e^{-i \int_0^T r_u du}}{(\alpha + i\nu)(\alpha + i\nu + 1)} \Phi(\nu - (\alpha + 1)i)\)

请记住，\(\alpha > 0$ 是 FFT 期权定价方法的一个参数阻尼因子。对于欧洲看跌期权也存在类似的推导。事实上，我们发现，为了定价看跌期权，我们只需指定 \(\alpha < 0$。

在本节中，我们导出了看涨期权价格与资产对数密度的特征函数之间的关系。如果我们希望为额外的支付推导相应的公式，我们需要重新推导支付与基础特征函数之间的类似关系。在某些情况下，这可能是可行的，例如，对于欧洲看跌期权和数字期权；然而，在其他情况下，例如路径依赖期权，这将是不可能的。在下一节中，我们将考虑使用特征函数和 FFT 进行数字期权定价的情况。

### 9.3.3 通过变换进行数字期权定价

在上一节中，我们展示了如何使用变换技术用特征函数推导欧洲看涨期权的定价公式。这些技术的一个特点是，需要为每个期权支付推导新的定价公式。沿着这个思路，让我们来看看一个略有修改的支付：欧洲数字看跌期权。

如果资产在到期时低于行权价，欧洲数字看跌期权支付 1，否则支付 0。从数学上讲，欧洲数字看跌期权的支付可以表示为：

\(D_T(K) = \mathbb{E}\left[e^{-\int_0^T r_u du} 1_{\{S_T < K\}}\right]\)
\(= \int_{-\infty}^K f(S) dS\)
\(= \int_{-\infty}^k q(s) ds\)

在最后一步中，我们应用了与之前尝试相同的变量变换，使得

\(s = \log(S_T)\)
\(k = \log(K)\)

敏锐的观察者可能会注意到，数字期权的定价方程与基础风险中性分布的累积分布函数（CDF）非常相似，事实证明这是真的。正如我们所看到的，并且正如我们将在第 12 章中进一步探讨的那样，数字期权是一种买卖基础风险中性分布 CDF 的方式。

此外，让我们加入一个阻尼因子 \(e^{\alpha k}$ 以确保内层定价积分收敛。阻尼数字期权的价格可以写成：

\(\tilde{D}_T(k) = e^{\alpha k} D_T(k)\)
\(= e^{\alpha k} \int_{-\infty}^k q(s) ds\)

如果我们省略这个阻尼因子，我们会发现 \(\infty$ 和 \(-\infty$ 处的项不会消失，因此积分不收敛，就像我们在之前的欧洲期权示例中看到的那样。

考虑阻尼数字期权价格的傅里叶变换：

\(\Psi(\nu) = \int_{-\infty}^{+\infty} e^{i\nu k} \tilde{D}_T(k) dk\)
\(= e^{-\int_0^T r_u du} \int_{-\infty}^{+\infty} e^{(i\nu+\alpha)k} \left\{ \int_{-\infty}^k q(s) ds \right\} dk\)
\(= e^{-\int_0^T r_u du} \int_{-\infty}^{+\infty} q(s) \left\{ \int_s^{+\infty} e^{(i\nu+\alpha)k} dk \right\} ds\)

在最后一行中，我们再次使用 Fubini 定理 [196] 来交换积分顺序。同样，请注意在这样做时积分限的变化。如果我们尝试计算内层积分，我们可以看到，如果我们的阻尼因子 \(\alpha < 0$，那么 \(\infty$ 处的项会消失，积分收敛。

计算这个内层积分，我们得到：

\(\Psi(\nu) = -\frac{e^{-\int_0^T r_u du}}{(i\nu + \alpha)} \int_{-\infty}^{+\infty} q(s) e^{(i\nu+\alpha)s} ds\)
