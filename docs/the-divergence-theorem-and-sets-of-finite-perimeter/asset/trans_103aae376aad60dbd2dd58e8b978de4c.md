
等价地，$|Q_x \cap E| \le 2R\beta |D_X E|(Q_x)$。存在一个序列 $\{x_i\}$，使得 $\{Q_{x_i}\}$ 是一个几乎覆盖 $\mathbb{R}^n$ 的不相交族。因此

$$
|E| = \sum_{i=1}^{\infty} |Q_{x_i} \cap E| \le 2R\beta \sum_{i=1}^{\infty} |D_X E|(Q_{x_i}) \le 2R\beta \, V(E),
$$

而 $R$ 的选取给出 $|E| \le \gamma V(E)^{\frac{n-1}{n}}$，其中 $\gamma := 3^{\frac{1}{n}} \beta^{\frac{n-1}{n}}$。当 $(\chi_E)_{Q_x} > 1/2$ 时，不等式 $(*)$ 蕴含

$$
\frac{|Q_x - E|}{(2R)^n} = 1 - (\chi_E)_{Q_x} \le \frac{\beta}{(2R)^{n-1}} |D_X E|(Q_x),
$$

等价地，$|Q_x - E| \le 2R\beta |D_X E|(Q_x)$。按前一种情形继续推理，我们得到 $|\mathbb{R}^n - E| \le \gamma V(E)^{\frac{n-1}{n}}$。$\square$

**推论 5.9.7。** 设 $n \ge 2$。若 $E \subset \mathbb{R}^n$ 且 $P(E) < \infty$，则 $E$ 或 $\mathbb{R}^n - E$ 具有有限测度。

该推论可由命题 4.5.3 和注 4.6.8 推出。集合 $\mathbb{R}_+ \subset \mathbb{R}^1$ 表明该结论在一维时不成立。

**定理 5.9.8**（Sobolev 不等式）。设 $n \ge 2$，并令 $\gamma$ 为等周不等式中的常数。若 $f \in BV(\mathbb{R}^n)$，则

$$
\|f\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)} \le \gamma \|Df\|(\mathbb{R}^n).
$$

**证明。** 首先假设 $f \ge 0$。对 $t \in \mathbb{R}_+$，函数 $f_t := \min\{f,t\}$ 属于 $L^{\frac{n}{n-1}}(\mathbb{R}^n)$。事实上，

$$
\begin{aligned}
\int_{\mathbb{R}^n} [f_t(x)]^{\frac{n}{n-1}} dx
&= \int_{\{f<t\}} [f_t(x)]^{\frac{n}{n-1}} dx + \int_{\{f\ge t\}} [f_t(x)]^{\frac{n}{n-1}} dx \\
&\le \int_{\{f<t\}} f(x) dx + t^{\frac{n}{n-1}} |\{f \ge t\}| \\
&\le \left(1 + t^{\frac{n}{n-1}}\right) \int_{\mathbb{R}^n} f(x) dx < \infty.
\end{aligned}
$$

因此 $g : t \mapsto \|f_t\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)}$ 是定义在 $\mathbb{R}_+$ 上的递增实值函数，$g(0)=0$，且 $\lim_{t\to\infty} g(t) = \|f\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)}$。若 $h>0$，则

$$
\begin{aligned}
g(t+h) - g(t)
&= \|f_{t+h}\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)} - \|f_t\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)} \\
&\le \|f_{t+h} - f_t\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)}
\le \|h\mathbf{1}_{\{f>t\}}\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)} \\
&= h |\{f > t\}|^{\frac{n-1}{n}}.
\end{aligned}
$$

这连同等周不等式给出

$$
0 \le g'(t) \le |\{f > t\}|^{\frac{n-1}{n}} \le \gamma V(\{f > t\})
$$

对几乎所有 \(t\ge 0\)。由余面积定理（定理 5.7.3），

\[\|f\|_{L^{\frac{n}{n-1}}(\mathbb R^n)} = \int_0^\infty g'(t)\,dt \le \gamma \int_0^\infty \mathbf V(\{f>t\})\,dt = \gamma \mathbf V(f).\]

若 $f$ 是任意的，则注 5.7.4 蕴含

\[\|f\|_{L^{\frac{n}{n-1}}(\mathbb R^n)} \le \|f^+\|_{L^{\frac{n}{n-1}}(\mathbb R^n)} + \|f^-\|_{L^{\frac{n}{n-1}}(\mathbb R^n)} = \gamma \mathbf V(f^+) + \gamma \mathbf V(f^-) = \gamma \mathbf V(f) = \|Df\|(\mathbb R^n). \quad \square\]

以下推论改进了推论 5.5.11。

**推论 5.9.9。** 若 \(f\in BV(\mathbb R^n)\) 具有紧支集，则

\[\|f\|_{L^1(\mathbb R^n)} \le \gamma [\operatorname{spt} f]^{\frac1n} \|Df\|(\mathbb R^n)\]

其中 \(\gamma=\gamma(n)>0\)。

证明。选取包含 \(\operatorname{spt} f\) 的开集 \(U\subset\mathbb R^n\)。若 \(n\ge 2\)，则 Hölder 不等式与 Sobolev 不等式给出

\[\|f\|_{L^1(\mathbb R^n)} = \|f\|_{L^1(U)} \le \|1\|_{L^{\frac{n}{n-1}}(U)} \|f\|_{L^n(U)} = |U|^{\frac1n} \|f\|_{L^{\frac{n}{n-1}}(U)} \le \gamma(n) |U|^{\frac1n} \|Df\|(\mathbb R^n)\]

其中 \(\gamma(n)\) 是等周不等式中的常数。令 \(n=1\)。若 \(g\in C_c^1(\mathbb R)\)，则 \(g(t)=\int_{-\infty}^t g'\)。因此 \(|g(t)|\le \int_{\mathbb R}|g'|\)，且

\[\|g\|_{L^1(U)} \le |U| \int_U |g'| = |U|\cdot \|Dg\|(U)\]

只要 \(\operatorname{spt} g\subset U\)。据此，由定理 5.6.3，\(\|f\|_{L^1(U)}\le |U|\cdot \|Df\|(U)\)，因为 \(f\llcorner U\) 属于 \(BV(U)\)。因此取 \(\gamma(1)=1\)，

\[\|f\|_{L^1(U)} \le \gamma(n) |U|^{\frac1n} \|Df\|(\mathbb R^n)\]

在每个维数 \(n\ge 1\) 时成立。该推论由 \(U\) 的任意性以及定理 1.3.1，(1) 推出。\(\square\)

**例 5.9.10。** 假设 \(n\ge 2\)，并令 \(\Omega\) 是一个有界集，它是互不相交的开球 \(U_k=U(x_k,k^{-2})\)，\(k=1,2,\ldots\) 的并。对每个 \(x\in U_k\)，令 \(f(x)=k^{2n-2}\)，由此定义函数 \(f\in BV(\Omega)\)。由于

\[\int_{U_k} f^{\frac{n}{n-1}}(x)\,dx = \alpha(n) > 0,\]

可见 \(\|f\|_{L^{\frac{n}{n-1}}(U)}=\infty\)。假设 \(f\) 有延拓 \(g\in BV(\mathbb R^n)\)。由推论 5.8.5，我们可以假设 \(g\) 具有紧支集，于是由 Sobolev 不等式得到矛盾：

\[\infty = \|f\|_{L^{\frac{n}{n-1}}(U)} \le \|g\|_{L^{\frac{n}{n-1}}(\mathbb R^n)} \le \gamma \|Dg\|(\mathbb R^n) < \infty.\]

**定理 5.9.11（Poincaré 不等式）。** 设 $n \ge 2$，并令 $\Omega$ 是凸的、有界的且中心对称的。存在 $\theta > 0$，使得
$$\|f - (f)_U\|_{L^{\frac{n}{n-1}}(U)} \le \theta \|Df\|(U)$$
对每个 $U = x + \Omega_r$ 和每个 $f \in BV(U)$ 成立。

证明。若 $g$ 是 $\Omega$ 中的 $BV$ 函数，则 $g - (g)_\Omega$ 也是。由定理 5.8.3，$g - (g)_\Omega$ 具有紧支集的延拓 $h \in BV(\mathbb{R}^n)$，使得
$$\|h\|_{BV(\mathbb{R}^n)} \le \kappa \|g - (g)_\Omega\|_{BV(\Omega)}$$

其中 $\kappa > 0$ 是与 $g$ 无关的常数。由 Sobolev 不等式和引理 5.9.2，我们得到

$$\begin{aligned}
\|g - (g)_\Omega\|_{L^{\frac{n}{n-1}}(\Omega)} &= \|h\|_{L^{\frac{n}{n-1}}(\mathbb{R}^n)} \le \gamma \|Dh\|(\mathbb{R}^n) \\
&\le \gamma \|h\|_{BV(\mathbb{R}^n)} \le \gamma \kappa \|g - (g)_\Omega\|_{BV(\Omega)} \\
&= \gamma \kappa \big[ \|g - (g)_\Omega\|_{L^1(\Omega)} + \|Dg\|(\Omega) \big] \\
&\le \gamma \kappa (\beta + 1) \|Dg\|(\Omega).
\end{aligned}$$

这里 $\gamma = \gamma(n) > 0$ 和 $\beta > 0$ 是与 $g$ 无关的常数，常数 $\theta := \gamma\kappa(\beta + 1)$ 也与 $g$ 无关。

令 $U = x + \Omega_r$ 且 $f \in BV(U)$。由平移不变性，我们可以假设 $x = 0$。对于映射 $\phi : x \mapsto rx : \Omega \to \Omega_r$，类似于推论 5.9.3 证明中使用的尺度论证表明 $g = f \circ \phi$ 属于 $BV(\Omega)$，且 $\|Dg\|(\Omega) \le r^{n-1} \|Df\|(\Omega_r)$。因此由上一段，

$$\|g - (g)_\Omega\|_{L^{\frac{n}{n-1}}(\Omega)} \le \theta \|Dg\|(\Omega) \le r^{-n+1} \|Df\|(\Omega_r)$$

成立。由于面积定理给出

$$\|g - (g)_\Omega\|_{L^{\frac{n}{n-1}}(\Omega)} = \|(f - (f)_{\Omega_r})\|_{L^{\frac{n}{n-1}}(\Omega)} = r^{-n+1} \|f - (f)_{\Omega_r}\|_{L^{\frac{n}{n-1}}(\Omega_r)},$$

Poincaré 不等式得证。$\square$

**定理 5.9.12（相对等周不等式）。** 设 $n \ge 2$，并令 $\Omega$ 是有界的、凸的且中心对称的。存在 $\eta > 0$，使得
$$\min\{|U \cap E|, |U - E|\}^{\frac{n-1}{n}} \le \eta |D\chi_{E \cap U}|(U)$$
对每个 $U = x + \Omega_r$ 和每个满足 $E \cap U \in BV(U)$ 的集合 $E \subset \mathbb{R}^n$ 成立。

证明。由引理 5.9.4 取 $p = \frac{n}{n-1}$，以及 Poincaré 不等式，
$$\min\{|U \cap E|, |U - E|\}^{\frac{n-1}{n}} \le 2\| \chi_E - (\chi_E)_U \|_{L^{\frac{n}{n-1}}(U)} \le 2\theta \|D\chi_{E \cap U}\|(U)$$
其中 $\theta > 0$ 是 Poincaré 不等式中出现的常数。$\square$

**推论 5.9.13。** 设 $n \ge 2$，并令 $U \subset \mathbb{R}^n$ 是开球或立方体的内部。存在 $\kappa = \kappa(n) > 0$，使得
$$\|f - (f)_U\|_{L^{n/(n-1)}(U)} \le \kappa \|Df\|(U),$$
$$\min\{|U \cap E|, |U - E|\}^{\frac{n-1}{n}} \le \kappa \|D\chi_{E\cap U}\|(U)$$
对每个 $f \in BV(U)$ 和每个满足 $E \cap U \in BV(U)$ 的集合 $E \subset \mathbb{R}^n$ 成立。

**证明。** 令 $\kappa$ 为与球 $U = U(0,1)$ 和立方体 $Q = (0,1)^n$ 分别关联的 Poincaré 不等式与相对等周不等式中的常数 $\theta_U, \theta_Q$ 以及 $\eta_U, \eta_Q$ 中的最大者。由于 $\mathbb{R}^n$ 中每个开球都具有 $x + U_r$ 的形式，每个开立方体都具有 $x + Q_r$ 的形式，该推论由定理 5.9.11 和 5.9.12 推出。$\square$

考虑 $U_s := (-s,s)$ 和 $E_{s,t} := (0,s+t)$（$s,t \in \mathbb{R}_+$）表明，当 $n = 1$ 时相对等周不等式不提供直接信息。关于等周不等式的更详细处理，我们参见 [75, 第 5.11 节] 和 [1, 第 3.4 节]。

**引理 5.9.14。** 若 $E \in BV_{\mathrm{loc}}(\Omega)$，则对每个 $x \in \partial_* E \cap \Omega$，
$$\limsup_{r\to 0} \frac{\|D\chi_E\|[B(x,r)]}{r^{n-1}} > 0.$$

**证明。** 选取 $x \in \partial_* E \cap \Omega$，并注意数
$$t := \limsup_{r\to 0} \frac{|B(x,r)\cap E|}{|B(x,r)|} \quad \text{且} \quad s := \limsup_{r\to 0} \frac{|B(x,r)-E|}{|B(x,r)|}$$
是正的。由推论 5.9.13，

$$\frac{\|D\chi_E\|[U(x,r)]}{r^{n-1}} \ge \frac{\alpha(n)^{\frac{n-1}{n}}}{\kappa} \min\left\{ \frac{|B(x,r)\cap E|}{|B(x,r)|}, \frac{|B(x,r)-E|}{|B(x,r)|} \right\}^{\frac{n-1}{n}}$$
只要 $U(x,r) \subset \Omega$。因此
$$\limsup_{r\to 0} \frac{\|D\chi_E\|[B(x,r)]}{r^{n-1}} \ge \limsup_{r\to 0} \frac{\|D\chi_E\|[U(x,r)]}{r^{n-1}}$$
$$= \frac{\alpha(n)^{\frac{n-1}{n}}}{\kappa} \min\{t,s\}^{\frac{n-1}{n}} > 0. \quad \square$$

**定义 5.9.15。** 若 $\mu$ 和 $\nu$ 是开集 $\Omega \subset \mathbb{R}^n$ 中的测度，我们称 $\nu$ *关于 $\mu$ 绝对连续*，并写作 $\nu \ll \mu$，如果对 $\Omega$ 中的每个 $E$，$\mu(E) = 0$ 蕴含 $\nu(E) = 0$。若 $\nu$ 是 $\Omega$ 中的 $\mathbb{R}^m$ 值测度，只要 $\|\nu\| \ll \mu$，我们称 $\nu$ 关于 $\mu$ 绝对连续，并再次写作 $\nu \ll \mu$。$\Omega$ 中相对于 $\Omega$ 内的 Lebesgue 测度 $\mathcal{L}^n$ *绝对连续* 的测度或 $\mathbb{R}^m$ 值测度称为 *绝对连续的*。
