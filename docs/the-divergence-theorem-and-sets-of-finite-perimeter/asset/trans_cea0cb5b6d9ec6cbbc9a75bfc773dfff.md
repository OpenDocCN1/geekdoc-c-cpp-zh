

## 7.5. 利普希茨域

**证明。** 对于 \(z \in \mathbb{R}^n\)，令 \(z^\prime = \pi_n(z)\) 且 \(z_n = z \cdot e_n\)。固定 \(x \in \partial \Omega\)。在关于 \(x\) 进行适当旋转后，存在一个开圆柱体
$$C(x;r,h) = \pi_n[U(x,r)] \times (x_n - h, x_n + h)$$
以及一个利普希茨函数 \(g: \mathbb{R}^{n-1} \to \mathbb{R}\)，使得
$$\Omega \cap C(x;r,h) = \{y \in C(x;r,h) : g(y^\prime) < y_n\}.$$

令 \(L := \max\{1, \operatorname{Lip} g\}\)，并通过缩小 \(r\)，我们可以假设 \(h = 2Lr\)。若 \(C_{x,r} := C(x,r, 2Lr)\) 且 \(U_{x,r} := \pi_n[U(x,r)]\)，则
$$|g(y^\prime) - x_n| = |g(y^\prime) - g(x^\prime)| \le (\operatorname{Lip} g)|y^\prime - x^\prime| < Lr$$
对于每个 \(y^\prime \in U_{x,r}\) 成立。由此可知，对于每个 \(0 \le s < t \le r\)，交集 \(\Omega \cap C_{x,r}\) 包含开集
$$C_{x,r}(s,t) := \{y \in C_{x,r} : g(y^\prime) + s < y_n < g(y^\prime) + t\}.$$

我们使用利普希茨映射
$$\phi: y^\prime \mapsto \left(y^\prime, g(y^\prime)\right) : U_{x,r} \to \partial \Omega \cap C_{x,r},$$
$$\psi: (y^\prime,t) \mapsto \left(y^\prime, g(y^\prime) + t\right) : U_{x,r} \times (0,r) \to \Omega \cap C_{x,r}(0,r),$$
$$\sigma: (y,t) \mapsto \left(y^\prime, y_n + t\right) : (\partial \Omega \cap C_{x,r}) \times (0,r) \to \Omega \cap C_{x,r}(0,r),$$
以及对于 \(0 < \tau \le r\)，定义一个平移
$$\sigma^\tau: y \mapsto \left(y^\prime, y_n + \tau\right) : \partial \Omega \cap C_{x,r} \to \Omega \cap C_{x,r}(0,r).$$

注意 \(\phi\) 和 \(\psi\) 是满射利普希茨同胚，其雅可比行列式满足 \(1 \le J_\phi \le \beta\)，其中 \(\beta := \sqrt{1 + (\operatorname{Lip} g)^2}\)，且 \(J_\psi = J_{\psi^{-1}} = 1\)。下图

![](img/36b4c32b0578ddea9d7da17b31ad6c87_181_0.png)

是可交换的。给定 \(u: \Omega \to \mathbb{R}\) 和 \(0 < \tau < r\)，令 \(u^\tau := u \circ \sigma^\tau\)；显式为
$$u^\tau: y \mapsto u[y^\prime, g(y^\prime) + \tau] : \partial \Omega \cap C_{x,r} \to \mathbb{R}.$$

**第一部分。** \(f \in C^1(\Omega) \cap BV(\Omega)\)。

*情形 1a.* 令 \(0 < s < t < r\)，并注意到
$$|f^\tau(y) - f^s(y)| = \left|\int_s^t \frac{\partial f}{\partial x_n}[y^\prime, g(y^\prime) + \tau]\, d\tau\right|$$
$$\le \int_s^t \left|Df[y^\prime, g(y^\prime) + \tau]\right|\, d\tau = \int_s^t |(Df)^{*\tau}(y)|\, d\tau$$

对于每个 \(y \in \partial\Omega \cap C_{x,r}\) 成立。鉴于 [29, Section 3.3.3, Theorem 2] 和富比尼定理，上述不等式意味着

$$
\begin{aligned}
\|f^* - f\|_{L^1(\partial\Omega\cap C_{x,r},\mathcal{H}^{n-1})}
&= \int_{\partial\Omega\cap C_{x,r}} |f^*(y)-f(y)|\,d\mathcal{H}^{n-1}(y) \\
&\le \int_{\partial\Omega\cap C_{x,r}} \left(\int_0^1 |(Df)^*[\phi(y)]|\,d\tau\right)d\mathcal{H}^{n-1}(y) \\
&= \int_{C_{x,r}} \left(\int_0^1 |(Df)^*[\phi(y)]|\,d\tau\right)J_\phi(y)\,dy \\
&\le \beta\int_{C_{x,r}(s,t)} |Df[\psi(y',\tau)]|\,dy'\,d\tau \\
&= \beta\int_{C_{x,r}(s,t)} |Df(y)|\,dy = \beta\|Df\|_{C_{x,r}(s,t)}.
\end{aligned}
\tag{*}
$$

由于 \(\bigcap_{t\in(0,1)} C_{x,r}(s,t)=\emptyset\)，且 \(L^1(\partial\Omega\cap C_{x,r},\mathcal{H}^{n-1})\) 是一个完备空间，存在 \(T_x f\in L^1(\partial\Omega\cap C_{x,r},\mathcal{H}^{n-1})\) 满足

$$
\lim_{t\to0}\|T_x f-f\|_{L^1(\partial\Omega\cap C_{x,r},\mathcal{H}^{n-1})}=0.
\tag{**}
$$

此外，固定 \(0<t<r\) 并在 \((*)\) 中令 \(s\to0\)，我们得到

$$
\|T_x f-f\|_{L^1(\partial\Omega\cap C_{x,r},\mathcal{H}^{n-1})}\le \beta\|Df\|_{C_{x,r}(0,t]}.
\tag{***}
$$

*情形 1b.* 给定 \(\rho>0\)，定义

$$
\rho'=\rho\sqrt{1+4L^2}\quad\text{且}\quad\rho''=\frac{\rho}{1+L}.
$$

固定点 \(z\in C_{x,r}\cap\partial\Omega\)，对于 \(s>0\) 令 \(B_s=B(z,s)\)。选取 \(\rho>0\) 使得 \(B_{\rho''}\subset C_{x,r}\)。注意 \(\rho'\) 是使 \(C_{x,r}\subset B_{\rho'}\) 成立的最小半径，并观察

$$
\Omega\cap B_{\rho''}\subset C_{x,r}(0,\rho)\subset\Omega\cap B_{\rho'}.
\tag{\dagger}
$$

若 \(0<s<\rho\)，则通过类似 \((*)\) 的计算，

$$
\|f^*-f\|_{L^1(\partial\Omega\cap C_{x,r},\mathcal{H}^{n-1})}\le\beta\|Df\|_{C_{x,r}(s,t]}.
$$

鉴于 \((†)\)，固定 \(t\) 使得 \(0<t<\rho\)，并令 \(s\to0\)，我们得到

$$
\|T_x f-f\|_{L^1(\partial\Omega\cap C_{x,r},\mathcal{H}^{n-1})}\le\beta\|Df\|_{\Omega\cap B_{\rho'}}.
\tag{\ddagger}
$$

结合 \((†)\)、富比尼定理、[29, Section 3.3.3, Theorem 2] 和 \((‡)\)，

$$
\int_{\Omega \cap B_{\rho'}} |T_x f(z) - f(y)| \, dy \le \int_{C_{x,r}(0,t)} |T_x f(z) - f(y)| \, dy
$$

*情形 1c.* 选取连续的 \(v \in \mathrm{Adm}(c\Omega; \mathbb{R}^n)\)，使得 \(\mathrm{div}\ v\) 属于 \(L^\infty(\Omega)\) 且 \(\mathrm{spt}\ v \subset C_{x,t}\)。选择 \(0 < t < r\) 并令

$$
C^t := \Omega \cap C_{x,r} \setminus C_{x,r}(0,t).
$$

现在 \(f|_{C^t}\) 是连续的、有界的且可容许的，并且 \(\mathrm{div}(fv)\) 属于 \(L^1(\Omega)\)。根据命题 7.4.3，

最后一个等式成立，因为 \((fv)^t = (fv) \circ \sigma^t\)，其中 \(\sigma^t\) 是沿 \(e_n\) 方向平移 \(t\)。由于 \(v\) 是连续的，对于所有 \(y \in \partial \Omega \cap C_{x,r}\)，有 \(\lim_{t \to 0^+} v^t(y) = v(y)\)。令 \(t \to 0\)，等式 \((***)\) 和广义控制收敛定理 [29, Section 1.3, Theorem 4] 得到

$$
\int_{\Omega \cap C_{x,r}} \mathrm{div}(fv) = \int_{\partial \Omega \cap C_{x,r}} (T_x f) v \cdot \nu_{\Omega} \, d\mathcal{H}^{n-1}.
$$

由于 \(\mathrm{spt}\ v \subset C_{x,t}\)，上述等式展开为

$$
\int_\Omega f \, \mathrm{div}\ v + \int_\Omega v \cdot D f = \int_\Omega (T_x f) v \cdot \nu_{\Omega} \, d\mathcal{H}^{n-1}.
$$

**第二部分.  \(f \in BV_{loc}^*(\Omega)。**

*情形 2a.* 根据定理 5.6.3，存在序列 \(\{f_k\}\) 属于 \(C^1(\Omega)\)，使得 \(\lim \|f_k - f\|_{L^1(\Omega)} = 0\) 且 \(\lim \|Df_k\|(\Omega) = \|Df\|(\Omega)\)。固定 \(0 < \varepsilon < r\)，对于每个 \(y \in \partial\Omega \cap C_{x,r}\)，定义

$$
F_k(y) := \frac{1}{\varepsilon} \int_0^\varepsilon (f_k)^t(y) \, dt.
$$

根据富比尼定理和不等式 \((***)\)，

$$
\begin{aligned}
\int_{\partial\Omega \cap C_{x,r}} |T_xf_k(y) - F_k(y)| \, d\mathcal{H}^{n-1}(y)
&= \int_{\partial\Omega \cap C_{x,r}} \left| \frac{1}{\varepsilon} \int_0^\varepsilon [T_xf_k(y) - (f_k)^t(y)] \, dt \right| \, d\mathcal{H}^{n-1}(y) \\
&\le \frac{1}{\varepsilon} \int_0^\varepsilon \|T_xf_k - (f_k)^t\|_{L^1(\partial\Omega \cap C_{x,r}, \mathcal{H}^{n-1})} \, dt \\
&\le \frac{\beta}{\varepsilon} \int_0^\varepsilon \|Df_k\|[C_{x,r}(0,t)] \, dt \\
&\le \beta \|Df_k\|[C_{x,r}(0,\varepsilon)].
\end{aligned}
$$

此外，[29, Section 3.3.3, Theorem 2] 和富比尼定理得到

$$
\begin{aligned}
\int_{\partial\Omega \cap C_{x,r}} |F_k(y) - F_j(y)| \, d\mathcal{H}^{n-1}(y)
&= \frac{1}{\varepsilon} \int_{\partial\Omega \cap C_{x,r}} \left| \int_0^\varepsilon [(f_k)^t(y) - (f_j)^t(y)] \, dt \right| \, d\mathcal{H}^{n-1}(y) \\
&= \frac{1}{\varepsilon} \int_{U_{x,r}} \left( \int_0^\varepsilon [(f_k)^t(\psi(y')) - (f_j)^t(\psi(y'))] \, dt \right) J_\psi(y') \, dy' \\
&\le \frac{\beta}{\varepsilon} \int_{U_{x,r} \times (0,\varepsilon)} \left| f_k[\psi(y',t)] - f_j[\psi(y',t)] \right| \, dy' \, dt \\
&= \frac{\beta}{\varepsilon} \int_{C_{x,r}(0,\varepsilon)} |f_k(y) - f_j(y)| \, dy \\
&\le \frac{\beta}{\varepsilon} \|f_k - f_j\|_{L^1(\Omega)}.
\end{aligned}
$$

结合上述两个不等式与

$$
|T_xf_k - T_xf_j| \le |T_xf_k - F_k| + |F_k - F_j| + |F_j - T_xf_j|,
$$

我们得到

$$
\begin{aligned}
&\|T_xf_k - T_xf_j\|_{L^1(\partial\Omega \cap C_{x,r}, \mathcal{H}^{n-1})} \\
&\quad \le \beta \|Df_k\|[C_{x,r}(0,\varepsilon)] + \frac{\beta}{\varepsilon} \|f_k - f_j\|_{L^1(\Omega)} + \beta \|Df_j\|[C_{x,r}(0,\varepsilon)]
\end{aligned}
$$

对于 \(k, j = 1,2, \ldots\) 和 \(0 < \varepsilon < r\) 成立。现在选择 \(\eta > 0\)。由于

$$
\bigcap \{\Omega \setminus \mathrm{cl}\, C_{x,r}(0,\varepsilon) : 0 < \varepsilon < r \} = \emptyset,
$$

