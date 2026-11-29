
设 \(v \in C_c^1(\Omega;\mathbb{R}^n)\) 满足 \(\|v\|_{L^\infty(\Omega;\mathbb{R}^n)} \le 1\)，我们计算如下：

$$\int_\Omega f^\varepsilon \operatorname{div} v \, dx = \sum_{k=0}^\infty \int_\Omega (f\varphi_k)_{\varepsilon_k} \operatorname{div} v \, dx = \sum_{k=0}^\infty \int_\Omega f\varphi_k \operatorname{div} v_{\varepsilon_k}$$
$$= \sum_{k=0}^\infty \int_\Omega f \operatorname{div}(\varphi_k v_{\varepsilon_k}) - \sum_{k=0}^\infty \int_\Omega f D\varphi_k \cdot v_{\varepsilon_k} = \Sigma_1 + \Sigma_2.$$

由于 \(\|\varphi_k v_{\varepsilon_k}\|_{L^\infty(\Omega;\mathbb{R}^n)} \le 1\) 且 \(\operatorname{spt}(\varphi_k v_{\varepsilon_k}) \subset U_k\)，

$$\Sigma_1 = \int_\Omega f \operatorname{div}(\varphi_0 v_{\varepsilon_0}) + \sum_{k=1}^\infty \int_\Omega f \operatorname{div}(\varphi_k v_{\varepsilon_k})$$
$$\le \|Df\|(\Omega) + \sum_{k=1}^\infty \|Df\|(U_k)$$
$$\le \|Df\|(\Omega) + N^2 \|Df\|(\Omega - C_0) \le \|Df\|(\Omega) + \varepsilon$$

依据引理 5.6.2、(3) 以及观察 5.6.1。条件 (c) 和等式 \(\sum_{k=0}^\infty D\varphi_k = 0\) 蕴含

$$\Sigma_2 = - \sum_{k=0}^\infty \int_\Omega f D\varphi_k \cdot v_{\varepsilon_k} + \sum_{k=0}^\infty \int_\Omega f D\varphi_k \cdot v$$
$$= \sum_{k=0}^\infty \int_\Omega \left[ -(f D\varphi_k)_{\varepsilon_k} + f D\varphi_k \right] \cdot v$$
$$\le \sum_{k=0}^\infty \|(f D\varphi_k)_{\varepsilon_k} - f D\varphi_k\|_{L^1(\Omega;\mathbb{R}^n)} < \varepsilon.$$

因此 \(\int_\Omega f^\varepsilon \operatorname{div} v \, dx \le \|Df\|(\Omega) + 2\varepsilon\)，由于 \(v\) 是任意的，

$$\mathbf{V}(f^\varepsilon,\Omega) \le \|Df\|(\Omega) + 2\varepsilon.$$

于是 \(f^\varepsilon \in BV(\Omega)\)，且由 $(*)$ 可知 \(\lim_{\varepsilon\to0} \|Df^\varepsilon\|(\Omega) = \|Df\|(\Omega)\)。 \(\square\)

## **5.7. 共面积公式**

W.H. Fleming 和 R. Rishel [34] 已经证明，函数 \(f \in L^1_{\mathrm{loc}}(\Omega)\) 的变差可以通过其水平集 \(\{f > t\}\) 的变差来计算。

**引理 5.7.1.** 存在 \(v_k \in C_c^1(\Omega;\mathbb{R}^n)\) 使得对 \(k=1,2,\ldots\) 有 \(\|v_k\|_{L^\infty(\Omega;\mathbb{R}^n)} \le 1\)，并且对于每个 \(f \in L^1_{\mathrm{loc}}(\Omega)\)，

$$\mathbf{V}(f,\Omega) := \sup \int_\Omega f(x) \operatorname{div} v_k(x) \, dx.$$

证明。由于 $C_c(\Omega)$ 在 $L^{\infty}$ 范数下是可分的，因此空间
$$B := \{\text{div } v : v \in C_c^1(\Omega;\mathbb{R}^n)\text{ 且 }\|v\|_{L^{\infty}(\Omega;\mathbb{R}^n)} \le 1\}$$
也是可分的。因此存在 $v_k \in C_c^1(\Omega;\mathbb{R}^n)$ 使得 $\|v_k\|_{L^{\infty}(\Omega;\mathbb{R}^n)} \le 1$，且集合 $\{\text{div } v_k : k \in \mathbb{N}\}$ 在 $B$ 中稠密。由于对于每个 $f \in L^{\infty}_{loc}(\Omega)$，

$$\phi : \varphi \mapsto \int_{\Omega} f(x)\varphi(x)\, dx : C_c(\Omega) \to \mathbb{R}$$

是 $C_c(\Omega)$ 中关于 $L^{\infty}$ 范数的连续线性泛函，集合 $\{\phi(\text{div } v_k) : k \in \mathbb{N}\}$ 在 $\phi(B)$ 中稠密，引理得证。

**推论 5.7.2.** *如果 $f$ 是定义在 $\Omega$ 上的可测函数，则*

$$t \mapsto \mathbf{V}(\{f > t\}, \Omega) : \mathbb{R} \to [0,\infty]$$

*是* $\mathcal{L}^1$ *可测函数。*

证明。集合 $E := \{(x,t) \in \Omega \times \mathbb{R} : f(x) - t > 0\}$ 是 $\mathbb{R}^{n+1}$ 的一个 $\mathcal{L}^{n+1}$ 可测子集。由于

$$\{(x,t) \in \Omega \times \mathbb{R} : \chi_{\{f>t\}}(x) > s\} = \begin{cases} \emptyset & \text{若 } s \ge 1, \\ E & \text{若 } 0 \le s < 1, \\ \Omega \times \mathbb{R} & \text{若 } s < 0. \end{cases}$$

$(x,t) \mapsto \chi_{\{f>t\}}(x) : \Omega \times \mathbb{R} \to \mathbb{R}$ 是一个 $\mathcal{L}^{n+1}$ 可测函数。给定 $v \in C_c^1(\Omega;\mathbb{R}^n)$ 和 $k \in \mathbb{N}$，函数 $(x,t) \mapsto \chi_{\{f>t\}}(x)\,\text{div}\,v(x)$ 属于 $L^1(\Omega \times [-k,k],\mathcal{L}^{n+1})$。由 Fubini 定理，函数

$$F : t \mapsto \int_{\Omega} \chi_{\{f>t\}}(x)\,\text{div}\,v(x)\, dx,$$

*在 $[-k,k]$ 中* $\mathcal{L}^1$ *几乎处处有定义，并且是* $\mathcal{L}^1$ *可测的。由于 $k$ 是任意的，* $F$ *是一个* $\mathcal{L}^1$ *可测函数，对几乎所有* $t \in \mathbb{R}$ *有定义，推论由引理 5.7.1 得出。*

**定理 5.7.3**（共面积公式） *如果 $f \in L^{1\infty}_{loc}(\Omega)$，则*

$$\mathbf{V}(f, \Omega) = \int_{\mathbb{R}} \mathbf{V}(\{f > t\}, \Omega)\, dt.$$

证明。*情形 1.* 设 $f \in C^1(\Omega)$ 且 $\|Df\|(\Omega) < \infty$。则

$$g : t \mapsto \int_{\{f<t\}} |Df(x)|\, dx$$

*是一个单调递增的实值函数，* $\lim_{t \to -\infty} g(t) = 0$ *，并且*

$$\int_{\mathbb{R}} g'(t)\, dt \le \lim_{t \to \infty} g(t) = \int_{\Omega} |Df(x)|\, dx = \|Df\|(\Omega).$$ $(*)$

存在一个 $L^1$ 零测集 $N \subset \mathbb{R}$ 使得 $|\{f=t\}|=0$ 且对于每个 $t\in\mathbb{R}-N$，$g'(t)$ 存在。固定 $t\in\mathbb{R}-N$，对 $h>0$ 定义

$$\varphi_h(s):=\begin{cases}0 & \text{若 } s\le t,\\1 & \text{若 } s\ge t+h,\\(s-t)/h & \text{若 } t<s<t+h.\end{cases}$$

选取 $v\in C_c^1(\Omega;\mathbb{R}^n)$ 使得 $\|v\|_{L^\infty(\Omega;\mathbb{R}^n)}\le 1$。由于 $\varphi_h\circ f\in Lip(\Omega)$ 且 $t\in\mathbb{R}-N$，分部积分给出

$$\int_\Omega (\varphi_h\circ f)\,\mathrm{div}\,v=-\int_\Omega (\varphi_h'\circ f)Df\cdot v=-\frac{1}{h}\int_{\{t<f<t+h\}}Df\cdot v\le \frac{1}{h}\int_{\{t\le f<t+h\}}|Df|=\frac{g(t+h)-g(t)}{h}$$

对所有 $h>0$。令 $h\to 0$，我们得到

$$\begin{aligned}g'(t)&\ge \lim_{h\to 0}\int_\Omega (\varphi_h\circ f)\,\mathrm{div}\,v\\&=\lim_{h\to 0}\int_{\{t<f<t+h\}}\frac{f-t}{h}\,\mathrm{div}\,v+\lim_{h\to 0}\int_{\{f\ge t+h\}}\mathrm{div}\,v\\&\ge -\lim_{h\to 0}\int_{\{t<f<t+h\}}|\mathrm{div}\,v|+\int_{\{f\ge t\}}\mathrm{div}\,v=\int_{\{f>t\}}\mathrm{div}\,v.\end{aligned}$$

由于 $v$ 是任意的，对于每个 $t\in\mathbb{R}-N$，$g'(t)\ge \mathbf{V}(\{f>t\},\Omega)$。由此及 $(*)$ 可得

$$\int_{\mathbb{R}} \mathbf{V}(\{f>t\},\Omega)\,dt\le \int_{\mathbb{R}} g'(t)\,dt\le \mathbf{V}(f,\Omega).$$

*情形 2.* 设 $f\in L^1_{\mathrm{loc}}(\Omega)$。由定理 5.6.3，存在序列 $\{f_k\}$ 属于 $C^\infty(\Omega)$ 使得

$$\lim \|f_k-f\|_{L^1(\Omega)}=0\quad\text{且}\quad\lim \|Df_k\|(\Omega)=\mathbf{V}(f,\Omega).\qquad (**)$$

如果 $t$ 位于值 $f_k(x)$ 和 $f(x)$ 之间，则

$$|\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|=1;$$

否则 $|\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|=0$。因此

$$\int_{\mathbb{R}} |\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|\,dt=|f_k(x)-f(x)|,$$

并且对于 $k=1,2,\ldots$，Fubini 定理给出

$$\begin{aligned}\int_\Omega |f_k(x)-f(x)|\,dx&=\int_\Omega\left(\int_{\mathbb{R}}|\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|\,dt\right)dx\\&=\int_{\mathbb{R}}\left(\int_\Omega |\chi_{\{f_k>t\}}(x)-\chi_{\{f>t\}}(x)|\,dx\right)dt.\end{aligned}$$

由 (**），存在 $\{f_k\}$ 的子序列（仍记为 $\{f_k\}$），使得

$$\lim \|\chi_{\{f_k>t\}}-\chi_{\{f>t\}}\|_{L^1(\Omega)} = 0$$

对 $L^1$ 几乎所有 $t \in \mathbb{R}$ 成立。鉴于命题 5.1.7，

$$\mathbf{V}(\{f>t\},\Omega) \leq \liminf\mathbf{V}(\{f_k>t\},\Omega)$$

对 $L^1$ 几乎所有 $t \in \mathbb{R}$ 成立。Fatou 引理和情形 1 得出

$$\begin{align*} \int_{\mathbb{R}} \mathbf{V}(\{f>t\},\Omega) \, dt \leq \liminf \int_{\mathbb{R}} \mathbf{V}(\{f_k>t\},\Omega) \, dt \\ \leq \lim \|Df_k\|(\Omega) = \mathbf{V}(f,\Omega). \end{align*}$$

为了完成论证，注意对于每个 $x \in \Omega$，$\quad$ (1)

$$f^+(x) = \int_0^\infty \chi_{[0,f^+(x))}(t) \, dt = \int_0^\infty \chi_{(f^+>t)}(x) \, dt. $$

给定 $v \in C_c^1(\Omega; \mathbb{R}^n)$ 使得 $\|v\|_{L^\infty(\Omega; \mathbb{R}^n)} \leq 1$，Fubini 定理蕴含

$$\begin{align*} \int_{\Omega} f^+(x) \, \mathrm{div}\, v(x) \, dx &= \int_{\Omega} \left(\int_0^\infty \chi_{(f^+>t)}(x) \, dt\right) \, \mathrm{div}\, v(x) \, dx \\ &= \int_0^\infty \left(\int_{\Omega} \chi_{(f^+>t)}(x) \, \mathrm{div}\, v(x) \, dx\right) \, dt \\ &\leq \int_0^\infty \mathbf{V}(\{f^+>t\},\Omega) \, dt. \end{align*}$$

由于 $v$ 是任意的，$\mathbf{V}(f^+,\Omega) \leq \int_0^\infty \mathbf{V}(\{f^+>t\},\Omega) \, dt$。类似地

$$\begin{align*} \mathbf{V}(f^-,\Omega) \leq \int_0^\infty \mathbf{V}(\{f^- > t\},\Omega) \, dt \\ = \int_{-\infty}^0 \mathbf{V}(\{f< t\},\Omega) \, dt = \int_{-\infty}^0 \mathbf{V}(\{f> t\},\Omega) \, dt, \end{align*}$$

因为 $\{f<t\} \cup \{f=t\} = \Omega-\{f>t\}$，且对于所有除了可数多个 $t \in \mathbb{R}$ 之外的 $t$，都有 $|\{f=t\}|=0$；参见命题 5.1.2 和引理 4.5.5。鉴于 (1)，定理得证：

$$\begin{align*} \int_{\mathbb{R}} \mathbf{V}(\{f>t\},\Omega) \, dt \leq \mathbf{V}(f,\Omega) \leq \mathbf{V}(f^+,\Omega) + \mathbf{V}(f^-,\Omega) \\ = \int_{\mathbb{R}} \mathbf{V}(\{f> t\},\Omega) \, dt. \end{align*}$$

**备注 5.7.4.** 上一个证明中的最后一个不等式表明

$$\mathbf{V}(|f|,\Omega) \leq \mathbf{V}(f^+,\Omega) + \mathbf{V}(f^-,\Omega) = \mathbf{V}(f,\Omega)$$

