
**命题 5.7.5.** 设 $f \in BV_{\mathrm{loc}}(\Omega)$。集合 $E_t = \{f > t\}$ 属于 $BV_{\mathrm{loc}}(\Omega)$ 对于 $\mathcal{L}^1$ 几乎所有 $t \in \mathbb{R}$，且

$$
\|Df\|(B)=\int_{\mathbb{R}}\|D\chi_{E_t}\|(B)\, dt \tag{5.7.1}
$$

对于每个 $\|Df\|$ 可测集 $B \subset \Omega$ 成立。

**证明.** 对于开集 $U \subset \Omega$，共面积定理和 (5.1.1) 蕴含

$$
\int_{\mathbb{R}}\mathbf{V}(E_t,U)\, dt=\|D(f\lfloor U)\|(U)=\|Df\|(U), \tag{*}
$$

因为 $E_t \cap U = \{f\lfloor U > t\}$。寻找开集 $\Omega_1 \subset \Omega_2 \subset \cdots \subset \Omega$ 使得 $\Omega = \cup_{k=1}^{\infty}\Omega_k$。由上述等式

$$
\int_{\mathbb{R}}\mathbf{V}(E_t,\Omega_k)\, dt=\|Df\|(\Omega_k)<\infty
$$

对于 $k=1,2,\ldots$ 成立。存在一个 $\mathcal{L}^1$ 零测集 $N \subset \mathbb{R}$ 使得 $\mathbf{V}(E_t,\Omega_k)<\infty$ 对于每个 $t \in \mathbb{R}-N$ 和 $k=1,2,\ldots$ 成立。若 $U \subset \Omega$ 是开集，则 $U$ 是某个 $\Omega_k$ 的子集，我们看出

$$
\mathbf{V}(E_t,U) \le \mathbf{V}(E_t,\Omega_k)<\infty \tag{**}
$$

对于每个 $t \in \mathbb{R}-N$ 成立。换句话说，$E_t \in BV_{\mathrm{loc}}(\Omega)$ 对于所有 $t \in \mathbb{R}-N$ 成立，且 (*) 表明等式 (5.7.1) 对每个开集 $U \subset \Omega$ 成立。

若 $K \subset \Omega$ 是紧集，存在开集递减序列 $U_j \subset \Omega$ 使得 $K = \cap_{j=1}^{\infty}U_j$。那么对于每个 $t \in \mathbb{R}-N$，$\|D\chi_{E_t}\|(U_j)$ 是收敛于 $\|D\chi_{E_t}\|(K)$ 的递减序列，且由 (**) 得

$$
\int_{\mathbb{R}}\|D\chi_{E_t}\|(K)\, dt=\lim_{j}\int_{\mathbb{R}}\|D\chi_{E_t}\|(U_j)\, dt=\lim_{j}\|Df\|(U_j)=\|Df\|(K).
$$

若 $S \subset \Omega$ 是 $\|Df\|$ 零测集，利用定理 1.3.1 (1) 寻找开子集 $\{V_k\}$ 的递减序列，使得 $S$ 包含于 $V = \cap_{k=1}^{\infty}V_k$ 且对于 $k=1,2,\ldots$ 有 $\|Df\|(V_k)<1/k$。由于

$$
\int_{\mathbb{R}}\|D\chi_{E_t}\|(V_1)=\|Df\|(V_1)<\infty,
$$

$\|D\chi_{E_t}\|(V_1)<\infty$ 对于 $\mathcal{L}^1$ 几乎所有 $t \in \mathbb{R}$ 成立，因此

$$
\int_{\mathbb{R}}\|D\chi_{E_t}\|(V)\, dt=\lim_{k}\int_{\mathbb{R}}\|D\chi_{E_t}\|(V_k)=\lim_{k}\|Df\|(V_k)=0.
$$

因此 $\|D\chi_{E_t}\|(S)=0$ 对于 $\mathcal{L}^1$ 几乎所有 $t \in \mathbb{R}$ 成立。

设 $B \subset \Omega$ 为 $\|Df\|$ 可测。根据定理 1.3.1 (2)，存在 $B$ 的紧子集递增序列 $\{K_j\}$ 使得集合

$S=B-\bigcup_{j=1}^{n} K_{j}$ 是 $\|D f\|$ 零测集。由前几段可知，

$$
\begin{aligned}
\int_{\mathbb{R}}\|D \chi_{E_{t}}\|(B) \, dt &= \lim _{j} \int_{\mathbb{R}}\|D \chi_{E_{j}}\|\left(K_{j}\right) \\
&= \lim _{j}\|D f\|\left(K_{j}\right)=\|D f\|(B).
\end{aligned}
$$

最后，若 $B\subset\Omega$ 是任意 $\|D f\|$ 可测集，我们对集合 $B\cap\Omega_{k}, k=1,2,\ldots$ 应用上一段的结果。 $\square$

## 5.8. 有界凸区域

若 $\Omega$ 有界且凸，空间 $B V(\Omega)$ 表现出额外的有用性质。此类性质对更大的开集族也依然成立 [1, 75]，例如对紧边界的利普希茨区域（见下文第 7.5 节）。然而，针对有界且凸的开集进行专门化已足够满足我们当前的任务，并简化了证明。

**引理 5.8.1.** *设 $\Omega$ 有界且凸，且 $g\in B V(\Omega)$。存在序列 $\left\{g_{k}\right\}$ 属于 $C^{\infty}(\Omega)\cap L i p(\Omega)$ 使得 $$\lim \|g_{k}-g\|_{L^{1}(\Omega)}=0 \text { 且 } \lim \|D g_{k}\|(\Omega)=\|D g\|(\Omega).$$*

**证明.** *平移 $\Omega$，我们可以假设 $0\in\Omega$。由定理 5.6.3 可知，存在序列 $\left\{f_{k}\right\}$ 属于 $C^{\infty}(\Omega)$ 使得 $$\lim \|f_{k}-g\|_{L^{1}(\Omega)}=0 \text { 且 } \lim \|D f_{k}\|(\Omega)=\|D g\|(\Omega). \quad(*)$$对于 $k=1,2,\ldots$ 和 $x\in\mathbb{R}^{n}$，令 $\phi_{k}(x):=k x /(k+1)$ 且 $\Omega_{k}:=\phi_{k}^{-1}(\Omega)$。由于 $\Omega$ 凸且有界，$\Omega\Subset\Omega_{k}$ 且函数 $h_{k} : x\to f_{k}\left[\phi_{k}(x)\right]:\Omega_{k}\to\mathbb{R}$ 属于 $C^{\infty}(\Omega_{k})$。因此 $g_{k}:=h_{k}\restriction\Omega$ 属于 $C^{\infty}(\Omega)\cap Lip(\Omega)$。特别地 $g_{k}\in L^{1}(\Omega)$，因为 $\Omega$ 有界。对于 $k=1,2,\ldots$，

$$
\begin{aligned}
\|f_{k}-g_{k}\|_{L^{1}(\Omega)} &= \int_{\Omega}\left|f_{k}(x)-f_{k}\left(\frac{k}{k+1} x\right)\right| d x \\
&= \int_{\Omega}\left|\int_{0}^{1} \frac{d}{d t} f_{k}\left(\frac{k+t}{k+1} x\right) d t\right| d x \\
&\leq \frac{1}{k+1} \int_{0}^{1}\left(\int_{\Omega}\left|x\right|\cdot\left|D f_{k}\left(\frac{k+t}{k+1} x\right)\right| d x\right) d t \\
&\leq \frac{1}{k+1} \int_{0}^{1}\left(\frac{k+1}{k+t}\right)^{n+1} d t\left(\int_{\Omega}\left|y\right|\cdot\left|D f_{k}\left(y\right)\right| d y\right) \\
&\leq \frac{1}{k+1}\cdot\left(\frac{k+1}{k}\right)^{n+1} d(\Omega)\|D f_{k}\|(\Omega),
\end{aligned}
$$

$$
\begin{aligned}
\|D g_{k}\|(\Omega) &= \int_{\Omega} |D[f_k(kx/(k+1))]| dx \\
&= ((k+1)/k)^{n-1} \int_{\phi_k(\Omega)} |Df_k(x)| dx \\
&\le ((k+1)/k)^{n-1} \|Df_k\|(\Omega)
\end{aligned}
$$

由富比尼定理和变量代换定理可知。这些不等式、(*) 以及命题 5.1.7 蕴含 $\lim \|g_k - g\|_{L^1(\Omega)} = 0$ 且

$$
\limsup \|D g_{k}\|(\Omega) \le \lim \|D f_{k}\|(\Omega) = \|D g\|(\Omega) \le \liminf \|D g_{k}\|(\Omega). \quad\square
$$

回顾 (5.1.2) 中定义的 $BV(\Omega)$ 上的范数

$$
\|f\|_{BV(\Omega)} = \|f\|_{L^1(\Omega)} + \|Df\|(\Omega)
$$

对每个 $f \in BV(\Omega)$ 成立。

**引理 5.8.2.** 设 $\Omega$ 凸，且 $U \subset \mathbb{R}^n$ 为开集使得 $\Omega \subset U$。存在常数 $\kappa > 0$ 使得每个 $g \in Lip(\Omega)$ 都有延拓 $h \in Lip(\mathbb{R}^n)$ 满足以下条件：

- (i) $\text{spt } h \subset U$，
- (ii) $\|h\|_{L^{\infty}(\mathbb{R}^n)} \le \|g\|_{L^{\infty}(\Omega)}$，
- (iii) $\|h\|_{BV(\mathbb{R}^n)} \le \kappa\|g\|_{BV(\Omega)}$。

**证明.** 选取 $z \in \Omega$，令 $\phi : \overline{\Omega} - \{z\} \to \mathbb{R}^n - \Omega$ 为从 $z$ 关于 $\partial\Omega$ 的径向反射。更精确地：对于 $x \in \Omega - \{z\}$，从 $z$ 发出且经过 $x$ 的射线

$$
\ell_x := \{z + t(x-z) : t \in \mathbb{R}_+\}
$$

与 $\partial\Omega$ 唯一相交于点 $x'$，且令 $\phi(x) := 2x' - x$。存在紧集 $K \subset \Omega$ 使得 $z \in \text{int } K$ 且开集 $V := \overline{\Omega} \cup \phi(\Omega - K)$ 满足 $\Omega \subset V \subset U$。限制 $\psi = \phi | (\Omega - K)$ 是从 $\Omega - K$ 到 $V - \overline{\Omega}$ 的利普希茨同胚。由于 $g$ 有延拓到 $\overline{\Omega}$ 的利普希茨函数（仍记为 $g$），

$$
g_1(x) := \begin{cases} g(x) & \text{if } x \in \overline{\Omega}, \\ g[\psi^{-1}(x)] & \text{if } x \in V - \overline{\Omega} \end{cases}
$$

定义了 $V$ 上的利普希茨函数 $g_1$，它延拓了 $g$ 且满足

$$
\|g_1\|_{L^{\infty}(V)} \le \|g\|_{L^{\infty}(\Omega)},
$$
$$
\|g_1\|_{L^1(V)} \le \beta\|g\|_{L^1(\Omega)}, \quad \|Dg_1\|_{L^1(V)} \le \beta\|Dg\|_{L^1(\Omega)} \quad (*)
$$

其中 $\beta > 0$ 是仅依赖于 $\text{Lip}(\psi)$ 的常数。选取开集 $V_1, V_2$ 使得 $\Omega \subset V_1 \subset V_2 \subset V$，并寻找 $\phi \in C^1(\mathbb{R}^n)$ 满足 $\chi_{V_1} \le \phi \le \chi_{V_2}$。我们立刻看出由公式定义的 $h : \mathbb{R}^n \to \mathbb{R}$

$$
h(x) := \begin{cases} g_1(x)\phi(x) & \text{if } x \in V, \\ 0 & \text{if } x \in \mathbb{R}^n - V \end{cases}
$$

是 $g$ 的利普希茨延拓，满足 (i) 和 (ii)。由不等式 (*) 得

$$
\begin{aligned}
\|h\|_{BV(\mathbb{R}^n)} &\le \|g_1\|_{L^1(V)} + \|D\varphi\|_{L^\infty(V)}\|g_1\|_{L^1(V)} + \|Dg_1\|_{L^1(V)} \\
&\le \beta [1 + \|D\varphi\|_{L^\infty(V)}] \|g\|_{L^1(\Omega)} + \beta \|Dg\|_{L^1(\Omega)} \\
&\le \kappa \|g\|_{BV(\Omega)}
\end{aligned}
$$

其中 $\kappa := \beta[1+\|D\varphi\|_{L^\infty(\mathbb{R}^n)}]$。

**定理 5.8.3.** 设 $U\subset \mathbb{R}^n$ 为开集，且 $\Omega\subset U$ 凸。存在常数 $\kappa>0$ 使得每个 $g\in BV(\Omega)$ 都有延拓 $h\in BV(\mathbb{R}^n)$ 满足 $\operatorname{spt} h \subset U$ 且 $\|h\|_{BV(\mathbb{R}^n)} \le \kappa\|g\|_{BV(\Omega)}$。

**证明.** 选取开集 $V$ 使得 $\Omega \Subset V \Subset U$。结合引理 5.8.1 和 5.8.2，寻找序列 $\{h_k\}$ 属于 $Lip(\mathbb{R}^n)$ 使得

- (i) $\lim \|h_k - g\|_{L^1(\Omega)}=0$ 且 $\lim \|Dh_k\|(\Omega)=\|Dg\|(\Omega)$，
- (ii) $\operatorname{spt} h_k \subset V$ 且对于 $k=1,2,\dots$ 有 $\|h_k\|_{BV(\mathbb{R}^n)} \le \kappa \|h_k\|_{BV(\Omega)}$。

由此可知 $\sup \|Dh_k\|(\mathbb{R}^n)<\infty$。由定理 5.5.12，序列 $\{h_k\}$ 存在子序列（仍记为 $\{h_k\}$）在 $L^1(\mathbb{R}^n)$ 中收敛到函数 $h\in BV(\mathbb{R}^n)$。结合 (i) 可知 $\{h_k\}$ 的子序列在 $\mathbb{R}^n$ 中几乎处处收敛到 $h$，且在 $\Omega$ 中几乎处处收敛到 $g$。通过对零测集重新定义 $h$，我们得到 $\operatorname{spt} h \subset U$ 且 $h\lfloor \Omega = g$。此外，

$$
\begin{aligned}
\|h\|_{BV(\mathbb{R}^n)} &= \|h\|_{L^1(\mathbb{R}^n)} + \|Dh\|(\mathbb{R}^n) \\
&\le \liminf \|h_k\|_{L^1(\mathbb{R}^n)} + \liminf \|Dh_k\|(\mathbb{R}^n) \\
&\le \liminf \|h_k\|_{BV(\mathbb{R}^n)} \\
&\le \kappa \lim \|h_k\|_{BV(\Omega)} = \kappa \|g\|_{BV(\Omega)}
\end{aligned}
$$

由命题 5.1.7 可知。 $\square$

**推论 5.8.4.** 设 $\Omega$ 有界且凸，且 $\{f_k\}$ 是 $BV(\Omega)$ 中的序列使得 $\sup_k \|f_k\|_{BV(\Omega)}<\infty$。存在 $\{f_k\}$ 的子序列在 $L^1(\Omega)$ 中收敛到函数 $f\in BV(\Omega)$。

**证明.** 选取开集 $U$ 使得 $\Omega \Subset U \subset \mathbb{R}^n$。利用定理 5.8.3，寻找 $h_k\in BV(\mathbb{R}^n)$ 使得 $h_k\lfloor \Omega = f_k$，$\operatorname{spt} h_k \subset U$，且 $\sup \|Dh_k\|(\mathbb{R}^n)<\infty$。

由定理 5.5.12，存在子序列 $\{h_{k_j}\}$ 和 $h\in BV(\mathbb{R}^n)$ 使得 $\lim \|h - h_{k_j}\|_{L^1(\mathbb{R}^n)}=0$。现在显然 $\{f_{k_j}\}$ 和 $f:=h\lfloor \Omega$ 满足推论的断言。 $\square$

**推论 5.8.5.** 设 $\Omega$ 有界。若 $f\in BV(\Omega)$ 有延拓到 $\mathbb{R}^n$ 的 $BV$ 函数，则它也有延拓到 $\mathbb{R}^n$ 的紧支 $BV$ 函数。

**证明.** 假设 $g\in BV(\mathbb{R}^n)$ 延拓 $f$，并选取包含 $\overline{\Omega}$ 的球 $U(0,r)$。

由定理 5.8.3，存在 $h\in BV(\mathbb{R}^n)$ 使得 $h\lfloor U = g\lfloor U$ 且 $\operatorname{spt} h \subset U(0,r+1)$。显然 $h$ 是 $f$ 所需的延拓。 $\square$
