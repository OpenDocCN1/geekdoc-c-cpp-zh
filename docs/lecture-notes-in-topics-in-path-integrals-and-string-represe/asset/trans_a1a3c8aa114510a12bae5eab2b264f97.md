
请注意，通过 Minlos 定理，已严格证明（[4]）：

\(\exp \left\{ -\frac{1}{2} Tr\left( -\frac{i}{\hbar \delta x} \right)^{-1} (J) \right\} = \int_{D^\prime((0,1))} d_{- \frac{i}{\hbar \delta x} - \mu(X)} \exp \left\{ i X(J) \right\} .\)

(A-32)

上述显示公式是我们对本论文第 4 节最后评论的数学重述。

## 9.7 附录 B：量化波传播的遍历定理

在本附录 B 中，我们打算展示我们关于量子统计案例的结果，仅为了完整地阐述我们的思想和所提数学技术。

在量子理论中，运动方程是关于给定固定自伴哈密顿算子 \(\hat{H}_{op}(\hat{p}_i, \hat{q}_i)\) 的算子方程

\(\frac{d\hat{q}_i(t)}{dt} = \frac{i}{\hbar}[\hat{H}_{op}, \hat{q}_i](t)\) (B-1)

\(\frac{d\hat{p}_i(t)}{dt} = \frac{i}{\hbar}[\hat{H}_{op}, \hat{p}_i](t).\) (B-2)

附加初始算子条件

\(\hat{q}_i(0) = \hat{q}_i^{(0)}; \quad \hat{p}_i(0) = \hat{p}_i^{(0)}.\) (B-3)

完全按照本论文第 3 节的方法，时间演化量子力学算子 \(\hat{L}\) 的自伴无穷小生成元满足迹类算子 \(\hat{f}(\hat{p}_i, \hat{q}_i)\) 系统可观测量代数上的量子力学泊松括号。即

\(L(\hat{f}(\hat{p}_i, \hat{q}_i)) = \hat{f}([\hat{p}_i, \hat{q}_i], \hat{H}_{op}).\) (B-4)

再次对在范数拓扑下作用于迹类算子系统可观测量的线性泛函 \(\hat{\eta}_T\) 的算子核施加加性有界算子玻尔兹曼行为，对于由迹类算子 \(\hat{\mathcal{O}}(\hat{p}^i, \hat{q}^i)\) 描述的给定量子力学系统可观测量，得到 *N*-粒子量子力学遍历定理（[12], [13]）

\(\lim_{T \to \infty} \frac{1}{T} \left\{ \int_0^T Tr\{\hat{\mathcal{O}}(\hat{p}(t), \hat{q}(t))\} dt \right\}\)

\(= Tr_{(\mathcal{H} \otimes \mathcal{H} \otimes \dots \mathcal{H})_n} \left\{ e^{-\beta R(\hat{p}_i, \hat{q}_i)} \hat{\mathcal{O}}(\hat{p}_i, \hat{q}_i) \right\} Tr_{(\mathcal{H} \otimes \mathcal{H} \otimes \dots \mathcal{H})_n} \left\{ e^{-\beta R(\hat{p}_i, \hat{q}_i)} \right\}.\) (B-5)

对于与公式 (A-32)-(B-3) 相关的二次量化 Klein-Gordon 场，波场具有算子展开

\(\hat{U}(x,t) = \sum_{i=1}^N \hat{q}_i(t) \phi_i(x). \quad \text{(B-6)}\)

这里 \(\hat{q}_i(t)\) 是作用于 \(N\) 自由粒子希尔伯特空间 \((\mathcal{H} \otimes \mathcal{H} \dots . \mathcal{H})_N\) 的算子，\(\phi_i(x)\) 是 \(T_{(\Omega, \alpha, m^2)}\) 算子的特征函数（参见公式 (A-36)-(B-6)）。

如同在本论文正文中所做的那样，对于量子遍历定理，得到玻色子 Bell 泛函积分表示 [(11)]

\(\lim_{T \to \infty} \left\{ \int_0^T Tr \{ \hat{\mathcal{U}}(\hat{U}(x,t)) \} dt \right\}\)
\(= \lim_{N \to \infty} \left\{ \lim_{T \to \infty} \int_0^T Tr \{ \hat{\mathcal{U}}(\hat{q}_1(t), \dots, \hat{q}_N(t)) \} dt \right\}\)
\(= \frac{1}{2} \left\{ \int_{L^2((0,\beta] \times \mathbb{R}^D)} d(-\frac{d^2}{dt^2} + T_{\Omega, \alpha, m^2}^{-1}) \cdot \mu(\phi(x,t)) \right.\)
\(\left. \times \exp \left\{ - \left[ \int_0^\beta \left( \int_{\mathbb{R}^D} V(\phi(x,t)) d^D x \right) dt \right] \right\} \times \mathcal{O}(\phi(x,t)) \right\}. \quad \text{(B-7)}\)

这里柱测度 \(d(-\frac{d^2}{dt^2} + T_{\Omega, \alpha, m^2}^{-1}) \cdot \mu(\phi(x,t))\) 由其生成泛函定义

\(Z(j) = \exp \left\{ - \frac{1}{2} \left\langle j, \left( -\frac{d^2}{dt^2} + T_{\Omega, \alpha, m^2}^{-1} \right)^{-1} j \right\rangle_{L^2((0,\beta] \times \mathbb{R}^D)} \right\}\)
\(= \int_{(-\frac{d^2}{dt^2} + T_{\Omega, \alpha, m^2}^{-1})} d\mu(\phi(x,t)) \exp \{ i \langle \phi(x,t), j(x,t) \rangle_{L^2((0,\beta] \times \mathbb{R}^D)} \}. \quad \text{(B-8)}\)

请注意，我们有如下界

\(Tr_{L^2((0,\beta] \times \mathbb{R}^D)} \left\{ \left( -\frac{d^2}{dt^2} + T_{\Omega, \alpha, m^2}^{-1} \right)^{-1} \right\}\)
\(\le \sum_{n=0}^\infty \left[ \left( m^2 + \frac{n^2 \pi^2}{\beta^2} \right)^{-[2\alpha + \frac{D}{2}]} \right] \times \frac{1}{2} B \left( \frac{D}{2}, \alpha - \frac{D}{2} \right) < \infty \quad \text{(B-9)}\)

该级数在 \(\alpha > \frac{D}{2}$ 时收敛，如所假设。

量子案例的更详细分析将在其他地方发表。

## 9.8 附录 C：广义平稳随机过程遍历定理的严格数学证明

让我们首先考虑概率空间 \(\{\Omega, d\mu(\lambda), \lambda \in \Omega\}\) 上的广义意义连续平稳实值过程 \(\{X(t), -\infty < t < \infty\}\)。这里 \(\Omega\) 是事件空间，\(d\mu(\lambda)\) 是基础概率测度。

众所周知，上述广义平稳过程总可以用希尔伯特空间 \(\{L^2(\Omega), d\mu(\lambda)\}\) 上的单元群来表示。即 [在工程术语中，平方平均意义下]

\(X(t) = U(t)X(0) = \int_{-\infty}^{+\infty} e^{iut} d(E(u)X(0)) = e^{iHt}(X(0))\) (C-1)

这里我们使用了著名的谱 Stone 定理，将相关的时间平移单元群用谱过程 \(dE(u)X(0)\) 重写，其中 \(H\) 表示单元群 \(U(t)\) 的无穷小生成元。我们还假设由 \(X(t)\) 过程生成的 \(\sigma\)-代数是整个测度空间 \(\Omega\)，且 \(X(t)\) 是一个可分过程。

因此，让我们考虑希尔伯特（完备）空间 \(\{L^2(\Omega), d\mu(\lambda)\}\) 上的以下线性连续泛函——即 \(\Omega\) 上平方可积随机变量的空间

\(L(Y(\lambda)) = \lim_{T \to \infty} \frac{1}{2T} \int_{-T}^{T} dt E\{Y(\lambda) \overline{X(t, \lambda)}\}.\) (C-2)

通过直接应用 R.A.G.E. 定理，即：

\(\begin{aligned} L(Y(\lambda)) &= \int_{\Omega} d\mu(\lambda) Y(\lambda) \left\{ \lim_{T \to \infty} \frac{1}{2T} \int_{-T}^{T} dt e^{-iut} \overline{d(E(u)X_0(\lambda))} \right\} \\ &= \lim_{T \to \infty} \frac{1}{2T} \int_{-T}^{T} E\{Ye^{-iHt}\overline{X}\} dt \\ &= \int_{\Omega} d\mu(\lambda) Y(\lambda) \overline{dE(0)X(0, \lambda)} \\ &= E\{Y(\lambda) \overline{P_{\text{Ker}(H)}(X(0, \lambda))}\}. (C-3) \end{aligned}\)

这里 \(P_{\text{Ker}(H)}\) 是单元群无穷小生成元 \(H\) 的核上的（正交投影）（参见公式 (C-1)）。

通过直接应用希尔伯特空间上线性泛函的 Riesz 表示定理，可以看出 \(\overline{P_{\text{Ker}(H)}(X(0))} d\mu(\lambda)\) 是与遍历定理陈述相关的所寻求的时间独立遍历不变测度，即：对于任何平方可积的时间独立随机变量 \(Y(\lambda) \in L^2(\Omega, d\mu(\lambda))\)，我们有遍历结果 \((X(0, \lambda) = X(0)\)。

\(\lim_{T \to \infty} \frac{1}{2T} \int_{-T}^T dt E\{X(t)|\overline{Y}\} = E\{P_{\text{Ker}(H)} (X(0))|\overline{Y}\}.\) (C-4)

一般而言，对于任何实有限博雷尔函数，预期得到如下结果（此处未证明）

\(\lim_{T \to \infty} \frac{1}{2T} \int_{-T}^T dt E\{f(X(t))|\overline{Y}\} = E\{P_{\text{Ker}(H)} f(X(0))|\overline{Y}\}.\) (C-5)

对于自相关过程函数，对于固定的平移时间 \(\zeta\)（滞后时间），我们仍有如下结果，这是公式 (C-1) 或过程平稳性性质的直接后果

\(\lim_{T \to \infty} \frac{1}{2T} \int_{-T}^T dt E\{X(t)X(t+\zeta)\} = E\{X(0)X(\zeta)\}.\) (C-6)

需要注意的是，遍历时间平均公式 (C-4)-(C-6) 内部仍包含概率平均。请读者注意，为了得到通常的遍历型定理结果——即公式左侧没有概率平均 \(E\)——我们按[概率教科书中通常做法]分析下列单样本随机变量的概率收敛性[例如]

\(\eta_T = \frac{1}{2T} \int_{-T}^T f(X(t)) dt\) (C-7)

\(R_T(\zeta) = \frac{1}{2T} \int_{-T}^T dt X(t)X(t+\zeta).\) (C-8)

可以直接证明，如果 \(E\{f(X(t))f(X(t+\zeta))\}\) 是关于时间滞后的有界函数，或者，如果下面写出的方差在 \(T \to \infty$ 时趋于零

\(\sigma_T^2 = \lim_{T \to \infty} \frac{1}{4T^2} \int_{-T}^T dt_1 \int_{-T}^T dt_2 E\{X(t_1)X(t_1+\zeta)X(t_2)X(t_2+\zeta) - E\{X(t_1)X(t_1+\zeta)\}E\{X(t_2)X(t_2+\zeta)\}\} = 0,\) (C-9)

则由公式 (C-7)-(C-8) 给出的随机变量在 \(T \to \infty$ 时收敛到公式 (C-4)-(C-6) 的左侧，从而产生关于广义总体概率平均相等性的遍历定理
