
命题可由以下等式推出

$$\lim_{A_k} \int_{A_k} \operatorname{div}_A v(x)\,dx = \int_A \operatorname{div}_A v(x)\,dx.$$

*情形 3。设* $A = \bigcup_{k} C_k$ *为任意 BV 集。若* $C_k := [-k,k]^n$ *对* $k = 1,2,\ldots$，*则*

$$\lim_{k} \left| \int_{\partial_*(A-C_k)} v \cdot \nu_{A-C_k}\,d\mathcal{H}^{n-1} \right| \le \|v\|_{L^\infty(A)} \operatorname{per}\mathbf{P}(A-C_k) = 0$$

由命题 4.6.11。由于

$$\lim_{k} \int_{A \cap C_k} \operatorname{div}_A(v(x))\,dx = \int_A \operatorname{div}_A v(x)\,dx,$$

应用情形 2 和定理 6.6.1 便完成证明。

### 命题 7.4.4（单位分解）

*设* $\mathbf{O}$ *为* $\mathbb{R}^n$ *的一族开子集。存在非负函数* $\varphi_k \in C_c^\infty(\mathbb{R}^n)$ *使得*

-   *对每个* $k \in \mathbb{N}$ *存在* $O \in \mathbf{O}$ *使得* $\operatorname{supp}\varphi_k \subset O$，
-   $\sum_{k \in \mathbb{N}} \varphi_k(x) = 1$ *对每个* $x \in \bigcup \mathbf{O}$，
-   *族* $\{\operatorname{supp}\varphi_k : k \in \mathbb{N}\}$ *是局部有限的。*

*证明。设* $\Omega = \bigcup \mathbf{O}$。*记* $\mathbf{U}$ *为所有开球* $U(x,r)$ *的族，其中* $x \in \Omega \cap \mathbb{Q}^n$、$r \in \mathbb{Q}_+$，*且对某个* $O \in \mathbf{O}$ *有* $U(x,r) \subset O$。*将* $\mathbf{U}$ *枚举为* $\{U_k : k \in \mathbb{N}\}$。*若* $U_k = U(x,r)$，*令* $V_k := U(x,r/2)$ *且* $B_k := B(x,2r/3)$。*磨光* $B_k$ *的示性函数* $\chi_{B_k}$，*我们得到函数* $\psi_k \in C_c^\infty(\mathbb{R}^n)$ *使得* $\chi_{V_k} \le \psi_k \le 1$ *且* $\operatorname{supp}\psi_k \subset U_k$。*令* $\varphi_1 := \psi_1$，*且对* $k = 1,2,\ldots$，*由公式定义* $\varphi_{k+1} \in C_c^\infty(\mathbb{R}^n)$

定义在 $\mathbb{R}^n$ 上且满足命题 7.4.4 的条件 (1)-(3) 的一族非负函数 $\{\varphi_k : k \in \mathbb{N}\}$ 称为从属于 $\mathbf{O}$ 的*单位分解*。我们的证明沿用 [64, 定理 6.20] 的证明；对于连续单位分解，它适用于任意可分度量空间。

### 定理 7.4.5

*设* $A \in \mathbf{BV}_{\mathrm{loc}}(\mathbb{R}^n)$，*并设* $v : \mathrm{cl}_A A \to \mathbb{R}^n$ *为有界容许向量场。则*

$$\int_A \mathrm{div}_{\mathrm{cl}_A A} v(x)\,dx = \int_{\partial_* A} v \cdot \nu_A\,d\mathcal{H}^{n-1} \quad \tag{7.4.1}$$

*只要* $\mathrm{div}_{\mathrm{cl}_A A} v \in L^1(A)$ *且* $v \upharpoonright \partial_* A \in L^1(\partial_* A, \mathcal{H}^{n-1}; \mathbb{R}^n)$。

**证明。** 若 $\mathrm{sp}\,v$ 是紧的，取开球 $U$ 使得 $\mathrm{sp}\,v \subset U$。当 $A$ 被替换为 $A-U$ 时，等式 (7.4.1) 显然成立；当 $A$ 被替换为 $A \cap U$ 时，由命题 7.4.3 它成立。定理由定理 6.6.1 推出。

若 $v$ 是任意的，用一族开球 $\mathbf{U}$ 覆盖 $\mathrm{cl}_A A$，并选取从属于 $\mathbf{U}$ 的单位分解 $\{\varphi_k : k \in \mathbb{N}\} \subset C_c^\infty(\mathbb{R}^n)$。若 $k \in \mathbb{N}$ 且 $v_k := (\varphi_k \upharpoonright \mathrm{cl}_A A)v$，则

$$\int_A \mathrm{div}_{\mathrm{cl}_A A} v_k(x)\,dx = \int_{\partial_* A} v_k \cdot \nu_A\,d\mathcal{H}^{n-1} \quad (*)$$

由命题 2.3.5 和证明的第一部分。由于族 $\{\mathrm{sp}\,\varphi_k\}$ 是局部有限的且 $\sum_{k \in \mathbb{N}} v_k = v$，我们有

$$\mathrm{div}_{\mathrm{cl}_A A} v(x) = \mathrm{div}_{\mathrm{cl}_A A}\left[\sum_{k \in \mathbb{N}} v_k(x)\right] = \sum_{k \in \mathbb{N}} \mathrm{div}_{\mathrm{cl}_A A} v_k(x)$$

在每个 $x \in \mathrm{int}_A A$ 处，只要 $v$ 在该点相对可微。若 $\mathrm{div}_{\mathrm{cl}_A A} v$ 和 $v \upharpoonright \partial_* A$ 分别属于 $L^1(A)$ 和 $L^1(\partial_* A, \mathcal{H}^{n-1}; \mathbb{R}^n)$，则对等式 $(*)$ 求和即得定理。$\square$

## 7.5. Lipschitz 区域

我们证明 Lipschitz 区域中的 BV 函数具有边界值。利用这一结果，我们证明分量是 BV 函数的向量场的散度定理。

### 命题 7.5.1

*设* $\Omega \subset \mathbb{R}^n$ *为开集，并设* $f, f_k \in BV(\Omega)$，$k = 1,2,\dots$。*若* $\lim \|f_k - f\|_{L^1(\Omega)} = 0$ *且* $\lim \|Df_k\|(\Omega) = \|Df\|(\Omega)$，*则*

$$\lim \int_{\Omega} v \cdot Df_k = \int_{\Omega} v \cdot d(Df)$$

*对每个有界的* $v \in C(\overline{\Omega}; \mathbb{R}^n)$。

**证明。** 取 $\varepsilon > 0$，并找到开集 $U \Subset \Omega$ 使得对 $B := \Omega \setminus U$ 有 $\|Df\|(B) \le \varepsilon$。于是由命题 5.5.4，$\limsup_{k\to\infty} \|Df_k\|(B) \le \|Df\|(B) < \varepsilon$。

首先假设 $v \in C^1(\Omega; \mathbb{R}^n)$ 且 $\beta := \|v\|_{L^\infty(\Omega; \mathbb{R}^n)} < \infty$。选取函数 $\varphi \in C_c^1(\mathbb{R}^n)$ 使得 $\chi_U \le \varphi \le 1$ 且 $\operatorname{spt}\varphi \Subset \Omega$，并计算：

$$
\begin{aligned}
\int_\Omega v \cdot Df_k
&= \int_\Omega \varphi v \cdot Df_k + \int_\Omega (1-\varphi)v \cdot Df_k \\
&= -\int_\Omega f_k\,\operatorname{div}(\varphi v) + \int_B (1-\varphi)v \cdot Df_k \\
&\le -\int_\Omega f_k\,\operatorname{div}(\varphi v) + \beta \|Df_k\|(B), \\
-\lim_{k\to\infty}\int_\Omega f_k\,\operatorname{div}(\varphi v)
&= -\int_\Omega f\,\operatorname{div}(\varphi v) = \int_\Omega \varphi v \cdot d(Df) \\
&= \int_\Omega v \cdot d(Df) + \int_B (\varphi-1)v \cdot d(Df) \\
&\le \int_\Omega v \cdot d(Df) + \beta \|Df\|(B).
\end{aligned}
$$

将这些不等式与 $(*)$ 和 $(**)$ 结合，可得

$$\limsup_{k\to\infty} \int_\Omega v \cdot Df_k \le \int_\Omega v \cdot d(Df) + 2\beta\varepsilon.$$

由于同样的不等式对 $-v$ 也成立，$\varepsilon$ 的任意性给出

$$\limsup_{k\to\infty} \left| \int_\Omega v \cdot Df_k - \int_\Omega v \cdot d(Df) \right| \le \varepsilon\left(\|Df\|(\Omega) + 2\beta\right).$$

若 $v \in C(\Omega; \mathbb{R}^n)$ 有界，使用推论 1.1.2 将 $v \restriction U$ 延拓为向量场 $u \in C_c(\mathbb{R}^n; \mathbb{R}^n)$，并令

$$\beta := \max\{\|v\|_{L^\infty(\Omega; \mathbb{R}^n)}, \|u\|_{L^\infty(\mathbb{R}^n; \mathbb{R}^n)}\}.$$

对 $u$ 作磨光，可得 $w \in C^1(\mathbb{R}^n; \mathbb{R}^n)$ 使得 $\|w\|_{L^\infty(\mathbb{R}^n; \mathbb{R}^n)} \le \beta$ 且 $\|v-w\|_{L^\infty(U; \mathbb{R}^n)} < \varepsilon$。我们得到

命题由 $\varepsilon$ 的任意性推出，因为

$$\lim \int_{\Omega} w \cdot Df_k = \int_{\Omega} w \cdot d(Df)$$

由证明的第一部分应用于 $w|_{\Omega}$。

### 引理 7.5.2

设 $\Omega \subset \mathbb{R}^n$ 为开集。若 $f \in BV(\Omega)$，则

$$\lim_{r \to 0} \frac{\|Df\|[\Omega \cap B(x,r)]}{r^{n-1}} = 0$$

对 $\mathcal{H}^{n-1}$ 几乎所有的 $x \in \partial \Omega$。

**证明。** 对 $\beta > 0$，令 $A_\beta$ 为所有满足下式的 $x \in \partial \Omega$ 的集合

$$\limsup_{r \to 0} \frac{\|Df\|[\Omega \cap B(x,r)]}{r^{n-1}} > \beta.$$

给定 $\delta > 0$ 和 $x \in A_\beta$，找到 $0 < r_x < \delta$ 使得

$$\|Df\|[\Omega \cap B(x,r_x)] > \beta r_x^{n-1}.$$

由 Vitali 定理，存在 $x_i \in A_\beta$ 使得球 $B(x_i,r_{x_i})$ 互不相交且 $A_\beta \subset \bigcup_i B(x_i,5r_{x_i})$。因此

$$\mathcal{H}^{n-1}_{10\delta}(A_\beta) \le \sum_i \alpha(n-1)(5r_{x_i})^{n-1}$$

$$\le 5^{n-1}\beta^{-1}\alpha(n-1)\sum_i \|Df\|[\Omega \cap B(x_i,r_{x_i})] \le \gamma \|Df\|(\Omega_\delta)$$

其中 $\gamma = 5^{n-1}\beta^{-1}\alpha(n-1)$ 且 $\Omega_\delta = \Omega \cap B(\partial \Omega,\delta)$。由于 $\|Df\|(\Omega) < \infty$ 且 $\bigcap_{\delta > 0} \Omega_\delta = \emptyset$，我们推出

$$\mathcal{H}^{n-1}(A_\beta) = \lim_{\delta \to 0} \mathcal{H}^{n-1}_{10\delta}(A_\beta) \le \gamma \lim_{\delta \to 0} \|Df\|(\Omega_\delta) = 0.$$

引理成立，因为

$$\left\{x \in \partial \Omega : \limsup_{r \to 0} \frac{\|Df\|[\Omega \cap B(x,r)]}{r^{n-1}} > 0\right\} = \bigcup_{k=1}^{\infty} A_{1/k}.$$

### 定理 7.5.3

设 $\Omega \subset \mathbb{R}^n$ 为 Lipschitz 区域。若 $f \in BV_{\mathrm{loc}}(\Omega)$，则

$$Tf : x \mapsto \lim_{r \to 0} \frac{1}{|\Omega \cap B(x,r)|} \int_{\Omega \cap B(x,r)} f(y)\,dy : \partial \Omega \to \mathbb{R} \quad (7.5.1)$$

对 $\mathcal{H}^{n-1}$ 几乎所有的 $x \in \partial \Omega$ 有定义，且属于 $L^1_{\mathrm{loc}}(\partial \Omega, \mathcal{H}^{n-1})$。若 $f \in BV(\Omega)$ 且 $\partial \Omega$ 是紧的，则

$$\int_{\partial \Omega} (Tf)v \cdot \nu_\Omega\,d\mathcal{H}^{n-1} = \int_{\Omega} f(x)\operatorname{div}v(x)\,dx + \int_{\Omega} v \cdot d(Df) \quad (7.5.2)$$

对每个满足 $\operatorname{div}v \in L^\infty(\Omega)$ 的连续 $v \in \mathrm{Adm}(\mathrm{cl}\,\Omega; \mathbb{R}^n)$。
