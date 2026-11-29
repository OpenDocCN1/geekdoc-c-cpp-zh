
并证明 $\Gamma^*(CH(\Omega)^*)$ 在 $(C(\Omega;\mathbb{R}^n)^*,\mathfrak S^*)$ 中是序列闭的。为此，用 $M_c(\Omega;\mathbb{R}^n)$ 表示 $\Omega$ 中所有具有紧支集的 $\mathbb{R}^n$ 值测度构成的线性空间。对每个 $\mu\in M_c(\Omega;\mathbb{R}^n)$，

$$L_\mu:v\mapsto -\int_\Omega v\cdot d\mu:C(\Omega;\mathbb{R}^n)\to\mathbb{R}$$

是一个连续线性泛函，并且存在一个线性映射

$$\Lambda:\mu\mapsto L_\mu:M_c(\Omega;\mathbb{R}^n)\to C(\Omega;\mathbb{R}^n)^*$$

根据定理 10.5.5，求值映射

$$\mathfrak E:BV_c(\Omega)\to CH(\Omega)^*$$

是一个线性双射。映射 $\Gamma^*$、$\Lambda$、$\mathfrak E$ 以及

$$D:g\mapsto Dg:BV_c(\Omega)\to M_c(\Omega;\mathbb{R}^n)$$

由下面的交换图相联系：

$$\begin{array}{ccc}
BV_c(\Omega) & \xrightarrow{D} & M_c(\Omega;\mathbb{R}^n)\\
\downarrow{\scriptstyle \text{bijection }\mathfrak E} & & \downarrow{\scriptstyle \Lambda}\\
CH(\Omega)^* & \xrightarrow{\Gamma^*} & C(\Omega;\mathbb{R}^n)^*
\end{array}\qquad (11.3.3)$$

事实上，对 $g\in BV_c(\Omega)$ 和 $v\in C(\Omega;\mathbb{R}^n)$，定义等式 (10.5.3)、(10.5.4) 和 (11.3.2) 给出

$$\begin{aligned}
\langle(\Lambda\circ D)(g),v\rangle
&= \langle L_{Dg},v\rangle
= -\int_\Omega v\cdot d(Dg)
= \langle F_v,g\rangle\\
&= \langle \mathfrak E(g),F_v\rangle
= \langle \mathfrak E(g),\Gamma(v)\rangle
= \langle(\Gamma^*\circ\mathfrak E)(g),v\rangle.
\end{aligned}$$

对有界集 $B\subset C(\Omega;\mathbb{R}^n)$ 和 $S\in C(\Omega;\mathbb{R}^n)^*$，令

$$|S|_B:=\sup\{|\langle S,v\rangle|:v\in B\}$$

并注意 $|\cdot|_B$ 是半范数，它们定义了 $C(\Omega;\mathbb{R}^n)^*$ 中的强拓扑 $\mathfrak S^*$；参见 1.2 节。

进入实际证明，在 $CH(\Omega)^*$ 中选取 $\{\alpha_i\}$，使得 $\{\Gamma^*(\alpha_i)\}$ 在 $(C(\Omega;\mathbb{R}^n)^*,\mathfrak S^*)$ 中收敛到某个 $T\in C(\Omega;\mathbb{R}^n)^*$。定义 $g_i:=\mathfrak E^{-1}(\alpha_i)$，并由交换图 (11.3.3) 推出

$$\langle\Gamma^*(\alpha_i),v\rangle=-\int_\Omega v\cdot d(Dg_i)$$

对每个 $v\in C(\Omega;\mathbb{R}^n)$ 成立。由于收敛，序列 $\{\Gamma^*(\alpha_i)\}$ 在 $(C(\Omega;\mathbb{R}^n),\mathfrak S^*)$ 中有界。因此对每个有界集 $B\subset C(\Omega;\mathbb{R}^n)$，

$$\sup\left\{\left|\int_\Omega v\cdot d(Dg_i)\right|:v\in B\text{ and }i=1,2,\dots\right\}$$
$$=\sup\left\{\left|\langle\Gamma^*(\alpha_i),v\rangle\right|:v\in B\text{ and }i=1,2,\dots\right\}$$
$$=\sup\left\{\left|\Gamma^*(\alpha_i)\right|_B:i=1,2,\dots\right\}<\infty.$$

引理 11.3.4 蕴含 $\sup\|Dg_i\|(\Omega)<\infty$，并且存在一个紧集 $K\subset\Omega$ 包含每个 $g_i$ 的支集。由定理 5.5.12，序列 $\{g_i\}$ 有一个子列，仍记为 $\{g_i\}$，使得对某个 $g\in BV_c(\Omega)$ 有 $\lim\|g-g_i\|_{L^1(\Omega)}=0$。此外，由命题 5.5.4，$Dg=\text{w-lim}\,Dg_i$。令 $\alpha:=\mathfrak E(g)$ 并选取 $v\in C(\Omega;\mathbb{R}^n)$。由于 $g$ 和所有 $g_i$ 的支集都包含在 $K$ 中，我们可以对 $v$ 应用弱收敛：

$$\langle T,v\rangle=\lim\langle\Gamma^*(\alpha_i),v\rangle=-\lim\int_\Omega v\cdot d(Dg_i)=$$
$$=-\int_\Omega v\cdot d(Dg)=\langle\Gamma^*(\alpha),v\rangle.$$

由 $v$ 的任意性，我们得到 $T=\Gamma^*(\alpha)$。$\square$

## **注 11.3.7.**

虽然我们在引理 11.3.6 的证明中并不需要这一点，但利用 Riesz 定理（定理 5.4.4），可以证明映射

$$\Lambda:\mu\mapsto L_\mu:M_c(\Omega;\mathbb{R}^n)\to C(\Omega;\mathbb{R}^n)^*$$

是双射 [27, 定理 4.10.1]。粗略地说，这意味着

$$D:BV_c(\Omega)\to M_c(\Omega;\mathbb{R}^n)\quad\text{and}\quad\Gamma^*:CH(\Omega)^*\to C(\Omega;\mathbb{R}^n)^*$$

是同一个映射的两种表示。一个几何上的理由支持我们这一含糊的断言。将 $C(\Omega;\mathbb{R}^n)$ 中的向量与相应的 $(n-1)$ 维微分形式等同起来，弱散度算子 $\Gamma$ 就变成了弱外导数。在此语境下，把 $BV_c(\Omega)$ 的元素解释为 $n$ 维法向流 [33, 4.5.1 节]，显然伴随映射 $\Gamma^*$ 就是边界算子 $D$。这一推理表明交换图 (11.3.3) 可能是可交换的。对它的实际验证是例行工作。

下面的定理是引理 11.3.1 和 11.3.6 的一个简单推论。

## **定理 11.3.8.**

*设 $L\in\mathcal{D}'(\Omega)$。方程 $\operatorname{div}v=L$ 有弱解 $v\in C(\Omega;\mathbb{R}^n)$ 当且仅当 $L$ 是 $\Omega$ 中的一个电荷（charge）。*

设 $f\in L^1_{\text{loc}}(\Omega)$。结合定理 11.3.8 和命题 10.1.4，我们立即看出方程 $\operatorname{div}v=f$ 有弱解 $v\in C(\Omega;\mathbb{R}^n)$。鉴于此以及定理 11.2.4，方程 $\operatorname{div}v=f$ 既有有界弱解，也有连续弱解。下一个定理表明它有一个同时有界且连续的解 $v$。证明的想法归功于 T. De Pauw。

## **定理 11.3.9.**

设 $f\in L^n(\Omega)$。存在 $\kappa=\kappa(n)>0$，使得方程 $\operatorname{div}v=f$ 有弱解 $v\in C(\Omega;\mathbb{R}^n)$ 满足

$$\|v\|_{L^\infty(\Omega;\mathbb{R}^n)}\le\kappa\|f\|_{L^n(\Omega)}.$$

**证明.** 避开平凡情形，设 $\|f\|_{L^n(\Omega)}>0$，并令

$$\|L_f\|:=\sup\{L_f(g):g\in BV_c(\Omega)\ \text{and}\ \|Dg\|(\Omega)\le1\}.$$

由 Hölder 不等式和 Sobolev 不等式，存在 $\beta=\beta(n)>0$，使得

$$L_f(g)=\int_\Omega fg\le\|f\|_{L^n(\Omega)}\|g\|_{L^{\frac{n}{n-1}}(\Omega)}\le\beta\|f\|_{L^n(\Omega)}\|Dg\|(\Omega)$$

对每个 $g\in BV_c(\Omega)$ 成立。因此 $\|L_f\|\le\beta\|f\|_{L^n(\Omega)}$，我们断言 $\|L_f\|>0$。事实上，$\|L_f\|=0$ 蕴含对每个 $\varphi\in\mathcal{D}(\Omega)$ 有 $\int_\Omega f\varphi=0$，从而 $f(x)=0$ 对几乎所有 $x\in\Omega$ 成立，这与我们的假设矛盾。

令 $\kappa=3\beta$，只需证明非空凸集

$$A:=\{v\in C(\Omega;\mathbb{R}^n):\|v\|_{L^\infty(\Omega;\mathbb{R}^n)}<3\|L_f\|\},$$
$$B:=\{w\in C(\Omega;\mathbb{R}^n):T(w)=L_f\}$$

有非空交集。为导出矛盾，假设交集 $A\cap B$ 为空。由于 $A$ 是开集，Hahn-Banach 定理蕴含存在 $T\in C(\Omega;\mathbb{R}^n)^*$ 和 $\gamma\in\mathbb{R}$，使得

$$\langle T,v\rangle<\gamma\le\langle T,w\rangle$$

对每个 $v\in A$ 和每个 $w\in B$ 成立；参见 [64, 定理 3.4, (a)]。由于 $0\in A$，可见 $\gamma>0$。

*断言.* $\Gamma^{-1}(0)\subset T^{-1}(0)$。

*证明.* 选取 $u\in\Gamma^{-1}(0)$ 和 $w\in B$。注意对每个 $t\in\mathbb{R}$，$w+tu$ 都属于 $B$。因此对所有 $t\in\mathbb{R}$ 有 $T(w)+tT(u)=T(w+tu)\ge\gamma$。除非 $T(u)=0$，否则这是不可能的。

由该断言，存在 $S\in CH(\Omega)^*$ 使得图

![](img/36b4c32b0578ddea9d7da17b31ad6c87_241_0.png)

可交换。由于求值映射 $\mathfrak E:BV_c(\Omega)\to CH(\Omega)^*$ 是双射（定理 10.5.5），存在 $g\in BV_c(\Omega)$ 使得 $\mathfrak E(g)=S$。由 (10.5.3)，

$$-\int_\Omega v\cdot d(Dg)=\langle F_v,g\rangle=\langle\mathfrak E(g),F_v\rangle=\langle S,\Gamma(v)\rangle=\langle T,v\rangle\qquad(*)$$

对每个 $v\in C(\Omega;\mathbb{R}^n)$ 成立。若 $w\in B$，则

$$\gamma\le\langle T,w\rangle=\langle S,\Gamma(w)\rangle=\langle S,L_f\rangle$$
$$=\langle\mathfrak E(g),L_f\rangle=\langle L_f,g\rangle\le\|L_f\|\cdot\|Dg\|(\Omega).\tag{**}$$

现在选取 $u\in C_c^1(\Omega;\mathbb{R}^n)$ 使得 $\|u\|_{L^\infty(\Omega;\mathbb{R}^n)}\le1$，并注意向量场 $v:=2\|L_f\|u$ 属于 $A\cap C_c^1(\Omega;\mathbb{R}^n)$。根据 (*)，

$$2\|L_f\|\int_\Omega g\,\operatorname{div}u=\int_\Omega g\,\operatorname{div}v=-\int_\Omega v\cdot d(Dg)=\langle T,v\rangle<\gamma.$$

由于 $u$ 是任意的，$\|Dg\|(\Omega)\le\gamma/(2\|L_f\|)<\gamma/\|L_f\|$，这与 (**) 矛盾。$\Box$

## **注 11.3.10.**

以下是若干总结性评论。

- 1. 最近 P. Bouafia [8] 证明不存在连续映射
  $$F\mapsto v_F:CH(\Omega)\to C(\Omega;\mathbb{R}^n)$$
  使得对每个 $F\in CH(\Omega)$，$v_F$ 都是 $\operatorname{div}v=F$ 的弱解。
- 2. 若 $p>n$ 且 $f\in L^p(\Omega)$ 具有紧支集，则 $\operatorname{div}v=f$ 有比连续性更强的正则性解。例如，
  $$|v(x)-v(y)|\le|x-y|^\alpha$$
  对所有 $x,y\in\Omega$ 和 $0<\alpha<1-(n/p)$ 成立；参见 [45, 定理 11.2]。另一方面，D. Preiss [57] 构造了一个函数 $f\in C_c(\Omega;\mathbb{R}^n)$，使得 $\operatorname{div}v=f$ 没有局部 Lipschitz 的弱解。
- 3. 关于与定理 11.3.8 相关的更多结果，我们参见 [10, 23, 24, 25]。
