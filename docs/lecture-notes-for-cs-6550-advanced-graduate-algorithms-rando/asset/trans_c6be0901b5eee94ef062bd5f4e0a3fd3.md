

\(\overline{\Phi}(x) = 1 - \Phi(x)\)。该定理的陈述要求 \(A\) 是一个可测集；我们不会定义这意味着什么，但如果一个集合是可数个半空间的并集，则它是可测的。

## 定理 15.32：给定一个可测集 \(A \subseteq \Re^n\)，令 \(\alpha \in [-\infty, +\infty]\) 使得 \(\mu(A) = \Phi(\alpha)\)。则 \(\mu(A_\gamma) \ge \Phi(\alpha + \gamma)\)。

我们现在可以从上述定理推导出引理 15.26；为方便起见，我们在此重述该引理。

## 引理 15.26：对于任意一组长度最多为 \(k\)、且以至少 \(\beta \le 1/2\) 的概率具有至少 \(\rho\) 投影的路径，相同的路径以至少 \(1 - e^{-\lambda^2/2}\) 的概率具有至少 \(\rho - \gamma\sqrt{k\Delta}\) 的投影，其中适用于任意 \(\lambda \ge 0\) 和任意 \(\gamma \ge \sqrt{2 \ln(1/\beta)} + \lambda\)。

证明。选取某个 \(i\)，使其为长度最多为 \(k\) 的一组路径的终点。令 \(A\) 为随机向量 \(r\) 的集合，使得存在 \(j \in \Gamma_k(i)\) 且 \((v_i - v_j) \cdot r \ge \rho\)。我们注意到集合 \(A\) 是可测的，因为它由半空间的并集定义（即，\(A = \bigcup_{j \in \Gamma_k(i)} \{r \in \Re^n : (v_i - v_j) \cdot r \ge \rho\}\)）。选取任意 \(r' \in A_\gamma\)；必存在某个 \(r \in A\) 使得 \(\|r - r'\| \le \gamma\)。由于路径长度最多为 \(k\)，我们知道 \(\|v_i - v_j\|^2 \le k\Delta\)。那么 \((v_i - v_j) \cdot r' = (v_i - v_j) \cdot r + (v_i - v_j) \cdot (r' - r) \ge \rho - \|r' - r\| \|v_i - v_j\| \ge \rho - \gamma\sqrt{k\Delta}\)。

因此，给定 \(A_\gamma\) 中的随机向量，我们得到了所需的投影；我们现在确定从 \(A_\gamma\) 中抽取随机向量的概率。

根据假设，\(\mu(A) \ge \beta\)，且 \(\beta \le 1/2\)。因此，如果我们选择 \(\alpha\) 使得 \(\beta = \Phi(\alpha)\)，由于正态分布关于 0 对称，我们知道 \(\alpha \le 0\)。同样，由对称性可知 \(\Phi(\alpha) = \overline{\Phi}(-\alpha)\)。应用引理 15.23，我们知道 \(\beta = \overline{\Phi}(-\alpha) \le e^{-(-\alpha)^2/2}\)，因此 \(-\alpha \le \sqrt{2 \ln(1/\beta)}\)。由于 \(\Phi\) 是非递减函数，如果我们选择 \(\alpha'\) 使得 \(\mu(A) = \Phi(\alpha') \ge \beta = \Phi(\alpha)\)，则 \(\alpha \le \alpha'\)。根据定理 15.32，我们知道 \(\mu(A_\gamma) \ge \Phi(\alpha' + \gamma) \ge \Phi(\alpha + \gamma)\)，因此我们所需要做的就是给出 \(\Phi(\alpha + \gamma)\) 的一个下界。根据假设，\(\gamma \ge \sqrt{2 \ln(1/\beta)} + \lambda \ge -\alpha + \lambda\)，因此 \(\alpha + \gamma \ge \lambda \ge 0\)。于是，由引理 15.23，

\(\mu(A_\gamma) \ge \Phi(\alpha + \gamma) = 1 - \overline{\Phi}(\alpha + \gamma) \ge 1 - e^{-(\alpha+\gamma)^2/2} \ge 1 - e^{-\lambda^2/2},\)

如所期望。

我们最后给出引理 15.19 的证明，该引理保证以常数概率，集合 \(L\) 和 \(R\) 是 \(\alpha\)-大的。我们在此重述该引理，并填入各常数的具体值。

## 引理 15.33（引理 15.19）：如果不存在 \(i \in V\) 使得 \(|B(i, \frac{1}{4})| \ge \frac{n}{4}\)，则集合 \(L = \{i \in V : (v_i - v_0) \cdot r \ge \sigma\}\) 和 \(R = \{i \in V : (v_i - v_0) \cdot r \le -\sigma\}\) 以至少 \(a/32\) 的概率是 \(\alpha\)-大的，其中 \(a = \frac{1}{\pi} \arccos(31/32)\)，\(\sigma = \alpha^2/2^{14}\)，\(\alpha = a/128\)。

证明。我们首先证明，存在 \(\Omega(n^2)\) 对顶点 \(i, j\)，它们之间的距离至少为 \(1/4\)，且到 \(o\) 的距离也至少为 \(1/4\)。首先，我们声称，由于算法选择了 \(o \in V\)，故 \(|B(o, 4)| \ge \frac{3n}{4}\)。由于 \(o\) 最大化了 \(|B(o, 4)|\)，如果情况并非如此，则对于任何 \(j \in V\)，超过四分之一的顶点到 \(j\) 的距离至少为 4，从而得到

\(\sum_{i,j \in V} d(i,j) = \sum_{i \in V} \left( \sum_{j \in V} d(i,j) \right) > n \cdot \frac{n}{4} \cdot 4 = n^2.\)

这与向量规划约束 \(\sum_{i,j \in V} d(i,j) = \sum_{i,j \in V} ||v_i - v_j||^2 = n^2\) 相矛盾。因此，必须有 \(|B(o,4)| \ge 3n/4\)。令 \(A = B(o,4) - B(o,1/4)\)。根据假设，\(|B(o,1/4)| < n/4\)，因此 \(|A| \ge n/2\)。然后，由于对于任何 \(i \in V\)，\(|B(i, \frac{1}{4})| < \frac{n}{4}\)，对于任何 \(i \in A\)，存在至少 \(n/4\) 个其他顶点 \(j \in A\)，使得 \(d(i,j) > 1/4\) 且 \(d(j,o) > 1/4\)。这证明了，顶点对 \(i,j \in A\) 且 \(d(i,j) > 1/4\) 的不同对数至少为 \(n^2/16 \ge \binom{n}{2}\)。

我们现在希望证明，\(A\) 的一个常数比例分别出现在 \(L\) 和 \(R\) 中。我们说，顶点 \(i\) 和 \(j\) 被随机向量 \(r\) 分离，如果 \((v_i - v_o) \cdot r \ge 0\) 且 \((v_j - v_o) \cdot r < 0\)，或者反之；我们也可以说 \(i\) 和 \(j\) 是一对分离对。根据引理 6.7 的证明，对于给定的 \(i,j \in A\) 且 \(d(i,j) > 1/4\)，\(i\) 和 \(j\) 被分离的概率为 \(\theta_{ij}/\pi\)，其中 \(\theta_{ij}\) 是两个向量 \(v_i - v_o\) 和 \(v_j - v_o\) 之间的夹角。根据余弦定理，我们知道

\(\cos \theta_{ij} = \frac{||v_i - v_o||^2 + ||v_j - v_o||^2 - ||v_i - v_j||^2}{2||v_i - v_o||||v_j - v_o||}.\)

当 \(||v_i - v_o||\) 和 \(||v_j - v_o||\) 取最大值且 \(||v_i - v_j||\) 取最小值时，夹角最小；我们知道，对于 \(i,j \in A\)，有 \(i,j \in B(o,4)\)，因此 \(||v_i - v_o||^2 \le 4\) 且 \(||v_j - v_o||^2 \le 4\)，并且根据我们对 \(i,j\) 的选择，\(||v_i - v_j||^2 > 1/4\)。因此，\(\cos \theta_{ij} \le (8 - 1/4)/8 = 1 - 1/32\)，即 \(\theta_{ij} \ge \arccos(1 - 1/32)\)，当 \(i,j \in A\) 且 \(d(i,j) > 1/4\) 时，\(i\) 和 \(j\) 被随机向量分离的概率至少为某个（较小的）常数 \(a = \frac{1}{\pi} \arccos(31/32)\)。因此，被随机向量分离的 \(i,j \in A\) 的不同对数的期望值至少为 \(\frac{a}{2} \binom{n}{2}\)。

我们现在要给出 \(A\) 中被分离的不同对数少于 \(\frac{a}{16} \binom{n}{2}\) 的概率的上界。如果 \(P\) 是 \(A\) 中不同对的总数（因此 \(P \le \binom{n}{2}\)），则该概率等于 \(A\) 中未被分离的不同对数至少为 \(P - \frac{a}{16} \binom{n}{2}\) 的概率。令 \(X\) 为给出 \(A\) 中未分离对数的随机变量；根据上文，\(E[X] \le P - \frac{a}{8} \binom{n}{2}\)。使用马尔可夫不等式（引理 5.25），

\(\begin{aligned} \Pr \left[ X \ge P - \frac{a}{16} \binom{n}{2} \right] \le \frac{E[X]}{P - \frac{a}{16} \binom{n}{2}} \\ \le \frac{P - \frac{a}{8} \binom{n}{2}}{P - \frac{a}{16} \binom{n}{2}} \\ \le \frac{\binom{n}{2}(1 - \frac{a}{8})}{\binom{n}{2}(1 - \frac{a}{16})} \\ \le \frac{1 - a/8}{1 - a/16} \le 1 - a/16. \end{aligned}\)

如果 \(A\) 中被分离的对数确实至少为 \(\frac{a}{16} \binom{n}{2}\)，则随机超平面的每一侧必须至少有 \(a(n-1)/32 \ge an/64\) 个 \(A\) 中的顶点；也就是说，必须至少有 \(an/64\) 个顶点 \(i \in A\) 满足 \((v_i - v_o) \cdot r \ge 0\)，且至少有 \(an/64\) 个顶点 \(i \in A\) 满足 \((v_i - v_o) \cdot r < 0\)。因此，以至少 \(a/16\) 的概率，随机超平面的每一侧至少有 \(an/64\) 个 \(A\) 中的顶点。

将引理 15.23 应用于 \(i \in A\) 的向量 \(v_i - v_o\)，由于 \(||v_i - v_o||^2 \ge 1/4\)，我们有 \(\Pr[||(v_i - v_o) \cdot r|| \le \sigma] \le 2\sigma / ||v_i - v_o|| \le 4\sigma\)。令 \(Y\) 为表示满足 \(|(v_i - v_o) \cdot r| \le \sigma\) 的顶点 \(i \in A\) 数量的随机变量，因此 \(E[Y] \le 4\sigma n\)。再次应用马尔可夫不等式，\(\Pr[Y \ge an/128] \le E[Y]/(an/128) \le 4\sigma n / (an/128) = 512\sigma/a\)。如果我们设置 \(\sigma = a^2/(32 \cdot 512) = a^2/2^{14}\)，则该概率最多为 \(a/32\)。

