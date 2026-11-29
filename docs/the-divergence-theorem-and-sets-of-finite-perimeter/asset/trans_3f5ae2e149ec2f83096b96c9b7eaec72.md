
存在 $0 < \varepsilon < r$ 使得 $\|Df\|_{\bar{\Omega} \cap \text{cl } \mathcal{C}_{x,r}(0, \varepsilon)} < \eta$。应用命题 5.5.4，找到 $p \in \mathbb{N}$，使得对每个整数 $k \ge p$ 都有 $\|Df_k\|_{\bar{\Omega} \cap \text{cl } \mathcal{C}_{x,r}(0, \varepsilon)} < \eta$。将整数 $p$ 取得更大，我们可以假设只要 $k, j \ge p$，就有 $\|f_k - f_j\|_{L^1(\Omega)} \le \varepsilon \eta$。因此，对所有整数 $k, j \ge p$，

$$\|T_x f_k - T_x f_j\|_{L^1(\partial \Omega \cap \mathcal{C}_{x,r}, \mathcal{H}^{n-1})} \le 3 \beta \eta .$$

由于 $\eta$ 是任意的，存在 $T_x f \in L^1(\partial \Omega \cap \mathcal{C}_{x,r}, \mathcal{H}^{n-1})$ 使得

$$\lim \|T_x f_k - T_x f\|_{L^1(\partial \Omega \cap \mathcal{C}_{x,r}, \mathcal{H}^{n-1})} = 0. \quad (\dagger\dagger)$$

### 情形 2b

选取 $z \in \partial \Omega \cap \mathcal{C}_{x,r}$，使得下列条件成立：

$$T_x f(z) := \lim T_{x_k} f_k(z), \quad (1)$$

$$\lim_{s \to 0} \frac{|\Omega \cap B_s|}{s^n} = \frac{1}{2} \alpha(n), \quad (2)$$

$$\lim_{s \to 0} \frac{\mathcal{H}^{n-1}(\partial \Omega \cap B_s)}{s^{n-1}} = \alpha(n-1), \quad (3)$$

$$\lim_{s \to 0} \frac{\|Df\|_{(\Omega \cap B_s)}}{s^{n-1}} = 0, \quad (4)$$

$$\lim_{s \to 0} \frac{1}{\mathcal{H}^{n-1}(\bar{B}_s \cap \partial \Omega)} \int_{B_s \cap \partial \Omega} |T_x f(z) - Tf(y)| \, d\mathcal{H}^{n-1}(y) = 0. \quad (5)$$

鉴于 $ (\dagger\dagger)$、推论 6.4.4 和引理 7.5.2，等式 $ (1)\text{--}(4)$ 对 $\mathcal{H}^{n-1}$ 几乎所有的 $z \in \partial \Omega \cap \mathcal{C}_{x,r}$ 成立。等式 $ (5)$ 也同样成立。事实上，将推论 6.2.4 应用于 Radon 测度 $\mathcal{H}^{n-1} \lfloor_{\partial \Omega}$ 以及 $T_x f$ 的零延拓 $\overline{T_x f}$，我们可推出 $\mathcal{H}^{n-1}$ 几乎所有的 $z \in \partial \Omega \cap \mathcal{C}_{x,r}$ 都是 $T_x f$ 的 Lebesgue 点。

定义 $\rho, \rho'$ 和 $\rho''$，使得条件 $(\dagger)$ 成立。由情形 1b，对 $k = 1, 2, \dots$，有 $\int_{\Omega \cap B_{\rho'}} |T_x f_k(z) - f_k(y)| \, dy \le \rho \int_{\partial \Omega \cap B_{\rho'}} |T_x f_k(z) - T_x f_k(y)| \, d\mathcal{H}^{n-1}(y)$ $+ \rho \beta \|Df_k\|_{(\Omega \cap B_{\rho'})}$。若 $k \to \infty$，条件 $ (1)$ 和命题 5.5.4 给出 $\int_{\Omega \cap B_{\rho'}} |T_x f(z) - f(y)| \, dy \le \rho \int_{\partial \Omega \cap B_{\rho'}} |T_x f(z) - T_x f(y)| \, d\mathcal{H}^{n-1}(y)$ $+ \rho \beta \|Df\|_{(\Omega \cap B_{\rho'})}.$

利用该不等式和等式 $ (2)\text{--}(5)$，我们计算

$$\lim_{\rho'' \to 0} \frac{1}{|\Omega \cap B_{\rho''}|} \int_{\Omega \cap B_{\rho''}} |T_x f(z) - f(y)| \, dy = 0$$

对 $\mathcal{H}^{n-1}$ 几乎所有的 $z \in \partial \Omega \cap C_{x,r}$。对所有这样的点 $z$，

$$
T_{z}f(z) = \lim_{s \to 0} \frac{1}{|\Omega \cap B_{s}|} \int_{\Omega \cap B_{s}} f(y) \, dy
$$

由注记 6.2.5。由于前一等式的右端不依赖于 $x$，$T_{x,f}(z)$ 也不依赖于 $x$。因此我们用 $Tf$ 代替 $T_{x,f}$，定理的第一部分得证。

### 情形 2c

假设 $f \in L^{1}(\Omega)$ 且 $\partial \Omega$ 是紧的。则 $Tf$ 属于 $L^{1}(\partial \Omega, \mathcal{H}^{n-1})$。选取 $v \in C(\text{cl } \Omega; \mathbb{R}^{n}) \cap \text{Adm}(\text{cl } \Omega; \mathbb{R}^{n})$，使得 $\text{div} \, v$ 属于 $L^{\infty}(\Omega)$，并注意到 $f \, \text{div} \, v$、$v$ 和 $(Tf) \, v \cdot v_{\Omega}$ 分别属于 $L^{1}(\Omega)$、$L^{1}(\Omega, Df; \mathbb{R}^{n})$ 和 $L^{1}(\partial \Omega, \mathcal{H}^{n-1})$。若某个 $C_{x,r}$ 包含 $\text{sp} \, v$，则由情形 1c，

$$ \int_\Omega f k \, \text{div} \, v + \int_\Omega v \cdot Df_k = \int_{\partial\Omega} (Tf_k) \, v \cdot v_\Omega \, d\mathcal{H}^{n-1} $$

对 $k = 1, 2, \dots$。鉴于定理 2.3.9，若 $\text{sp} \, v \Subset \Omega$，这仍然成立。由情形 2a 和命题 7.5.1 可推出

$$ \int_\Omega f \, \text{div} \, v + \int_\Omega v \cdot d(Df) = \int_{\partial\Omega} (Tf) \, v \cdot v_\Omega \, d\mathcal{H}^{n-1} $$

只要 $\text{sp} \, v \Subset \Omega$ 或对某个 $x \in \partial \Omega$ 有 $\text{sp} \, v \subset C_{x,r}$。注意，我们必须使用命题 7.5.1；因为 $\text{sp} \, v \subset C_{x,r}$ 并不意味着 $v \in C_{c}(\Omega; \mathbb{R}^{n})$，我们不能使用命题 5.5.4。

设 $\{\varphi_{j} : j \in \mathbb{N}\} \subset C^{\infty}(\mathbb{R}^{n})$ 是从属于开集族 $\{\Omega\} \cup \{C_{x,r_{x}} : x \in \partial \Omega\}$ 的单位分解；参见命题 7.4.4。由命题 2.3.5，每个 $v_{j} = v(\varphi_{j} \upharpoonright \text{cl } \Omega)$ 都是可容许的，并且要么对某个 $x \in \partial \Omega$ 有 $\text{sp} \, v_{j} \subset C_{x,r_{x}}$，要么 $\text{sp} \, v_{j} \Subset \Omega$。因此

$$ \int_\Omega f \, \text{div} \, v_j + \int_\Omega v_j \cdot d(Df) = \int_{\partial\Omega} (Tf) \, v_j \cdot v_\Omega \, d\mathcal{H}^{n-1} $$

对 $j = 1, 2, \dots$。由于对每个 $x \in \text{cl } \Omega$ 有 $v(x) = \sum_{j \in \mathbb{N}} \varphi_{j}(x)$，并且由于对每个 $v$ 可微的 $x \in \Omega$ 有 $\text{div} \, v(x) = \sum_{j \in \mathbb{N}} \text{div} \, \varphi_{j}(x)$，等式 (7.5.2) 成立：

$$
\begin{aligned}
\int_\Omega f \, \text{div} \, v + \int_\Omega v \cdot d(Df) &= \sum_{j\in\mathbb{N}} \left( \int_\Omega f \, \text{div} \, v_j + \int_\Omega v_j \cdot d(Df) \right) \\
&= \sum_{j\in\mathbb{N}} \left( \int_{\partial\Omega} (Tf) \, v_j \cdot v_\Omega \, d\mathcal{H}^{n-1} \right) \\
&= \int_{\partial\Omega} (Tf) \, v \cdot v_\Omega \, d\mathcal{H}^{n-1}. \quad \square
\end{aligned}
$$

定理 7.5.3 中定义的函数 $Tf$ 称为 $f$ 的*迹*。我们将 $Tf$ 视为 $f$ 的边界值。

## 引理 7.5.4

设 $\Omega \subset \mathbb{R}^n$ 是开集，$f \in BV(\Omega)$，且 $\varphi \in C^1(\Omega)$。若 $\varphi$ 和 $D\varphi$ 有界，则 $f\varphi \in BV(\Omega)$ 且

$$\|D(f\varphi)\|(\Omega) \le \|\varphi\|_{L^\infty(\Omega)} \|Df\|(\Omega) + \|f\|_{L^1(\Omega)} \|D\varphi\|_{L^\infty(\Omega)}.$$

**证明。** 由定理 5.6.3，存在序列 $\{f_i\}$ 在 $C^\infty(\Omega) \cap BV(\Omega)$ 中，使得 $\lim \|f_i - f\|_{L^1(\Omega)} = 0$ 且 $\lim \|Df_i\|(\Omega) = \|Df\|(\Omega)$。于是 $\lim \|f_i\varphi - f\varphi\|_{L^1(\Omega)} = 0$，并且命题 5.1.7 蕴含

$$
\begin{aligned}
V(f\varphi, \Omega) &\le \liminf_i \|D(f_i\varphi)\|(\Omega) \\
&= \liminf_i \int_\Omega |\varphi| Df_i + f_i D\varphi \\
&\le \liminf_i \left[ \|\varphi\|_{L^\infty(\Omega)} \|Df_i\|(\Omega) + \|f_i\|_{L^1(\Omega)} \|D\varphi\|_{L^\infty(\Omega)} \right] \\
&= \|\varphi\|_{L^\infty(\Omega)} \|Df\|(\Omega) + \|f\|_{L^1(\Omega)} \|D\varphi\|_{L^\infty(\Omega)} < \infty.
\end{aligned}
$$

特别地，$f\varphi \in BV(\Omega)$。$\square$

## 定理 7.5.5

设 $\Omega \subset \mathbb{R}^n$ 是具有紧边界的 Lipschitz 区域。存在常数 $\gamma > 0$，使得

$$\|Tf\|_{L^1(\partial\Omega, \mathcal{H}^{n-1})} \le \gamma \|f\|_{BV(\Omega)}$$

对每个 $f \in BV(\Omega)$。

**证明。** 由于 $|Tf| \le T|f|$，我们可以假设 $f \ge 0$。选取 $x \in \partial\Omega$，并找到圆柱 $C_x = C(x; r, h)$ 和 Lipschitz 函数 $g: \mathbb{R}^{n-1} \to \mathbb{R}$，使得

$$\Omega \cap C_x = \{y \in C_x : g(y') < y_n\}$$

其中 $y_n = y \cdot e_n$ 且 $y' = \pi_n(y)$。令 $\beta := \sqrt{1 + (\text{Lip } g)^2}$，并由推论 6.4.4、(1) 推出对 $\mathcal{H}^{n-1}$ 几乎所有的 $y \in \partial\Omega \cap C_x$ 有 $-e_n \cdot \nu_\Omega(y) \ge 1/\beta$。若 $\text{spt } f \subset C_x$，则由 (7.5.1) 有 $\text{spt } Tf \subset \partial\Omega \cap C_x$。因此，将等式 (7.5.2) 应用于 $f$ 和 $v = -e_n$，我们得到

$$
\begin{aligned}
\int_{\partial\Omega} Tf \, d\mathcal{H}^{n-1} &\le \beta \int_{\partial\Omega} (Tf)(-e_n) \cdot \nu_\Omega \, d\mathcal{H}^{n-1} \\
&= \beta \int_{\Omega} (-e_n) \cdot dDf \le \beta \|Df\|(\Omega).
\end{aligned}
$$

若 $f \in BV(\Omega)$ 是任意的，设 $\{\varphi_k : k \in \mathbb{N}\} \subset C_c^\infty(\mathbb{R}^n)$ 是从属于族 $\{C_x : x \in \partial\Omega\}$ 的单位分解。对 $k = 1, 2, \dots$，

$$
\begin{aligned}
\int_{\partial\Omega} T(\varphi_k f) \, d\mathcal{H}^{n-1} &\le \beta \|D(\varphi_k f)\|(\Omega) \\
&\le \|Df\|(\Omega) + \|f\|_{L^1(\Omega)} \|D\varphi_k\|_{L^\infty(\Omega)} \quad (*)
\end{aligned}
$$

由引理 7.5.4 和证明的第一部分。由于 $\partial\Omega$ 是紧的，且族 $\{\text{spt } \varphi_k : k \in \mathbb{N}\}$ 是局部有限的，存在 $p \in \mathbb{N}$ 和 $\partial\Omega$ 的邻域 $U$，使得对所有整数 $k > p$ 有 $\text{spt } \varphi_k \cap U = \emptyset$。由等式 (7.5.1)，

$$g \mapsto T g : BV(\Omega) \to L^1(\partial\Omega, \mathcal{H}^{n-1})$$
