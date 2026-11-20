

其中 $Z$ 是不变遍历测度归一化因子（通过显式考虑 eq. (9.40) 右侧被积函数给出，其中 $\tilde{F}_N(q_1, \dots, q_N) \equiv 1$）。

此时，我们可以安全地对 eq. (9.40) 右侧的柱测度取 \( N \to \infty \) 的极限。由于算子 \( T_\Omega \) 是 \( L^2(\mathbb{R}^N) \) 上的迹类算子（当 \( \alpha > \frac{N}{2} \) 时），因此根据 Minlos 定理，它在 \( L^2(\mathbb{R}^N) \) 上定义了一个 \( \sigma \)-测度（[4]）。

因此，我们有以下无穷维结果：

\(\lim_{N \to \infty} \left\{ \lim_{T \to \infty} \left[ \frac{1}{T} \int_0^T \tilde{F}_N(q_1(t), \dots, q_N(t)) dt \right] \right\}\)
\( = \int_{R^D} \left\{ \int_{L^2(R^D)} d\tau_{(0,m,\alpha)} \mu(\varphi(x)) \cdot e^{-\beta \int_D V(\varphi(x)) d^D x} F(\phi(x)) \right\} . \quad (9.40-a)\)

可以直观地论证，左侧严格的数学对象是我们哈密顿系统无穷粒子极限下的物理遍历极限，并将其作为我们的定义：

\(\lim_{N \to \infty} \left\{ \lim_{T \to \infty} \left[ \frac{1}{T} \int_0^T \tilde{F}_N(q_1(t), \dots, q_N(t)) dt \right] \right\}\)
\((\text{形式上}) \equiv \lim_{T \to \infty} \left[ \frac{1}{T} \int_0^T \left\{ \lim_{N \to \infty} \tilde{F}_N(q_1(t), \dots, q_N(t)) \right\} dt \right]\)
\((\text{物理定义}) \equiv \lim_{T \to \infty} \left[ \frac{1}{T} \int_0^T \left( \int_{R_D} F(U(x,t)) d^D x \right) dt \right] . \quad (9.41)\)

交换上述 \((N,T)\) 极限的精确数学条件在该领域仍是一个开放问题（[5]）。

在 \( N=1 \) 和 \( \alpha=1 \) 且在 \( C^2([0,\ell] \times R^+) \) 上具有指数截断多项式 Klein-Gordon 方程且质量消失 \( m^2=0 \) 的重要情况下，对于 \( 0 \le x \le \ell$（通常的波方程）

\(\frac{\partial^2 U(x,t)}{\partial^2 t} = \frac{d^2}{dx} (U(x,t)) + \left( \frac{\delta V(U)}{\delta U} \right) (x,t)\)
\( U(0,t) = U(\ell,t) = 0 \)
\( U(x,0) = f(x) \in C^2([0,\ell]); f^{(3)}(x) \)
\( \in L^2([0,\ell]); f(0) = f(\ell) = 0; f^{(2)}(0) = f^{(2)}(\ell) = 0 \)

$$U_t(x, 0) = g(x) \in C^1([0, \ell]); g^{(2)}(x) \in L^2([0, \ell]); g(0) = g(\ell) = 0. \quad (9.42)$$

这里，指数截断相互作用（一个 Lipschitz 函数）由以下给出（$\varepsilon \in \mathbb{R}^1$）

$$V(U(x, t)) = \sum_{j=1}^M (\lambda_j^2)^2 \exp(-\varepsilon(U(x, t))^2)(U(x, t))^{2j}, \quad (9.43)$$

可以将二维 Klein-Gordon 波方程上的 $T_{(\Omega, a, m^2)}$ 算子替换为通常的一维算子 $-\frac{d^2}{dx^2}$，但现在定义在 $H^2(\Omega)$ 上。

这因此导出了重要结果：相关的 Von-Neumann-Birkhoff 不变测度由通常的 Wiener-Kac 路径测度给出，该测度定义在带有标记固定点 $X(0) = X(1) = x$ 的闭 Wiener 轨迹上

$$\lim_{T \to \infty} \left[ \frac{1}{T} \left( \int_{\mathbb{R}} F(U(x, t)) dx \right) dt \right] \int_0^t dx \left\{ \int \frac{\text{Wiener closed trajectories}}{\{C([0, 1]), X(0) = X(1) = X(1) = x\}} d\text{Wiener}_\mu[X(\sigma)] \times \exp \left\{ -\beta \int_0^1 V(X(\sigma)) d\sigma \right\} F(X(\sigma)) \right\} \quad (9.44)$$

需要注意的是，可以考虑 $m=0$ 的情况，因为带有 Dirichlet 边界条件的算子 $\left(-\frac{d^2}{dx^2}\right)^{-1}$ 是 $L^2(\Omega)$ 上的正迹类算子，其中 $\Omega$ 是 $R^1$ 上的任意闭区间。

关于一般空间 $\mathbb{R}^D$ 中具有紧闭域 $\Omega$ 的自由振动相关的 $2m$ 阶强非负椭圆算子 $A$ 的一般情况（满足条件 $U$）（[6]），我们仍然有上述相同的结果

$$U_{tt} = - \left\{ (I \Omega)(A)^+ + m^2]^{-1} I \Omega)^{-1} U \right\} (x, t) + \frac{\delta V(U)}{\delta U} (x, t) \quad U(x, 0) = f(x) \in C^2(\Omega) \cap C^1(\overline{\Omega}) \quad U_t(x, 0) = g(x) \in C^3(\Omega) \cap C^1(\overline{\Omega}). \quad (9.45)$$

这里 $A$ 应满足 Garding 强制性条件，并由以下显式给出

$$A = \sum_{|p| \le m \atop |q| \le m} (-1)^{|p|} D_x^p (A_{pq} D_x^q) \quad (9.46)$$

Garding 条件如下：

\(\text{Real}(Au, u)_{L^2(\Omega)} \ge C_0(\Omega)||u||_{H^{2m}(\Omega)}.\) (9.47)

此时，指出这一点似乎很重要：即使无穷体积极限 \(\chi_\Omega(x) \to 1$ 在 Klein-Gordon 波方程 eq. (9.32a) 上是直接的，这与动力学算子为 \((-\Delta_\Omega)^\alpha(1 - P_{\text{ker}(\Delta_\Omega)})$ 的情况截然不同；该算子由自伴拉普拉斯算子的通常谱幂定义，投影出零模式（$\Omega$ 上的调和函数向量空间）；相关的 Birkhoff-Neumann 遍历不变测度上的无穷体积极限是高度非平凡的，因为在无穷体积情况下（如果存在的话）其支持将完全是 L. Schwartz 分布空间（[4], [7], [8], [9]）以及本论文的附录 A）。

同样的评论也适用于 \(\alpha \to 1$ 的极限。

因此，我们推测 \(\alpha \to 1$ 和 \(\chi_\Omega(x) \to 1$ 的极限应仅在遍历平均中取取，这通常是在构造性场理论中所期望的（[9], [10]）（参见 eq. (9.39) 右侧，定理 6），并且仅在考虑无穷重整化问题之后（[9], [10], [11]）。

## 9.5 班纳赫空间中的遍历定理及其在随机-朗格文动力系统中的应用

在本补充章节 5 中，我们打算通过分析带有多项式项并由白色噪声搅拌驱动的某些形式扩散方程，来介绍我们研究无穷维动力系统长时遍历行为的方法（[5]）。

为了开展此类研究，让我们介绍作者在班纳赫空间 \(X$ 上关于收缩自伴半群 \(T(t)\) 的 R.A.G.E 定理的推广。因此，我们有以下定理。

**定理 7.** 设 \(f \in X$。我们有遍历推广定理

\(\lim_{T \to \infty} \frac{1}{T} \int_0^T dt(e^{-tA}f) = P_{\text{ker}(A)}(f)\) (9.48)

其中 \(A$ 是 \(T(t)$ 的无穷小生成元。

**证明：** 作为第一步，应通过拉普拉斯变换（Hille-Yosida - Dunford 谱演算）将 eq. (9.48) 重写为关于“\(A$ 的解像算子”的形式

\lim_{T \to \infty} \frac{1}{T} \int_0^T dt \left\{ \frac{1}{2\pi i} \int_{-i\infty}^{i\infty} dz e^{zt} ((z+A)^{-1} f) \right\}. (9.49)

现在可以直接应用 Fubini 定理来交换 eq. (9.49) 中积分顺序（dt, dz），从而得到结果

\lim_{T \to \infty} \frac{1}{T} \int_0^T dt (e^{-tA} f) = \lim_{z \to 0+} ((z+A)^{-1} f). (9.50)

eq. (9.50) 中积分的 \(z \to 0-\) 极限（因为 \(\text{Real}(z) \subset \rho(A) \subset (-\infty, 0)$）可以通过对拉普拉斯变换应用鞍点技术来计算。我们有以下结果

\lim_{z \to 0-} ((z+A)^{-1} f)
= \lim_{z \to 0-} \int_0^\infty e^{-zt} (e^{-tA} f) dt
= \lim_{t \to \infty} (e^{-tA} f) = P_{ker(A)}(f). (9.51)

让我们将上述定理应用于朗格文方程。让我们考虑与以下朗格文方程相关的福克-普朗克方程

\frac{dq^r}{dt}(t) = - \frac{\partial V}{\partial q_r}(q^r(t)) + \eta^r(t) (9.52)

其中 \(\{\eta^r(t)\}$ 表示白噪声随机时间过程，代表我们的机械系统与温度为 \(T$ 的热储层之间的热耦合。其二点函数由“涨落-耗散”定理给出

\(\langle \eta^r(t)\eta^q(t')\rangle = kT \delta(t - t').\) (9.53)

与 eq. (9.52) 相关的福克-普朗克方程具有以下显式形式

\frac{\partial P}{\partial t} (q^r, \dot{q}^r; t) = +(kT) \Delta_q P(q^r, \dot{q}^r; t) + \nabla_q \cdot (\nabla_q V \cdot P(q^r, \dot{q}^r; t)) (9.54)

\lim_{t \to 0+} P(q^r, \dot{q}^r; t) = \delta^{(N)}(q^r - \dot{q}^r). (9.55)

注意，我们可以将一个收缩半群与班纳赫空间 \(L^1(\mathbb{R}^{2N})$ 中的初值问题 eq. (9.55) 关联起来，即：

\int P(q^r, \dot{q}^r, t) f(q^r) dq^r = (e^{-tA} f). (9.56)

