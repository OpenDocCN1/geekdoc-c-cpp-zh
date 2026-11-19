

对所有 $t > 0$，$y \in U$，以及 $h \in T_U(x)$，
$$
\frac{\|y - x - th\|}{t} \ge \frac{d_U(x + th)}{t} \ge 0.
$$

由于 $h \in T_U(x)$，存在数列 $t_n \searrow 0$ 和 $\{y_n\} \subset U$，使得 $(y_n - x)/t_n \to h$。因此，对于任意 $\varepsilon > 0$ 和 $\rho > 0$，存在 $t_n$（其中 $0 < t_n < \rho$）和 $y_n \in U$，使得
$$
\varepsilon > \left\| \frac{y_n - x}{t_n} - h \right\| \ge \inf_{0 < \varepsilon' < \rho} \inf_{y \in U} \left\| \frac{y - x - th}{t} \right\| = \inf_{0 < \varepsilon' < \rho} \frac{d_U(x + th)}{t} \ge 0
$$
$$
\Rightarrow \forall \varepsilon > 0, \forall \rho > 0, \quad 0 \le \inf_{0 < \varepsilon' < \rho} \frac{d_U(x + th)}{t} < \varepsilon
$$
$$
\Rightarrow \forall \varepsilon > 0, \quad 0 \le \liminf_{\rho \searrow 0} \frac{d_U(x + th)}{t} = \inf \sup_{\rho > 0, 0 < t < \rho} \frac{d_U(x + th)}{t} < \varepsilon
$$

且下极限为 0。反之，考虑满足以下条件的 $h$：
$$
0 = \liminf_{\rho \searrow 0} \frac{d_U(x + th)}{t} = \liminf_{\rho \searrow 0} \inf_{0 < t < \rho, y \in U} \left\| \frac{y - x - th}{t} \right\|
$$

并构造如下数列：取 $0 < \rho_1 < 1$，使得
$$
\inf_{0 < \varepsilon' < \rho_1} \inf_{y \in U} \left\| \frac{y - x - th}{t} \right\| < \frac{1}{2^2}.
$$

在第 $n$ 步，取 $0 < \rho_n < 1/n$，使得
$$
\inf_{0 < \varepsilon' < \rho_n} \inf_{y \in U} \left\| \frac{y - x - th}{t} \right\| < \frac{1}{2^{n+1}}.
$$

对每个 $n$，关联点 $t_n$（其中 $0 < t_n < \rho_n$）和 $y_n \in U$，使得
$$
\inf_{0 < \varepsilon' < \rho_n} \inf_{y \in U} \left\| \frac{y - x - th}{t} \right\| \le \left\| \frac{y_n - x - t_n h}{t_n} \right\| \le \inf_{0 < \varepsilon' < \rho_n} \left\| \frac{y - x - th}{t} \right\| + \frac{1}{2^{n+1}}
$$
$$
\Rightarrow \left\| \frac{y_n - x}{t_n} - h \right\| < \frac{1}{2^{n+1}} + \frac{1}{2^{n+1}} = \frac{1}{2^n} \text{ and } 0 < t_n < 1/n.
$$

因此，根据定义，$h \in T_U(x)$。要证明 $T_U(x)$ 是闭集，考虑 $T_U(x)$ 闭包中的 $h$ 并证明 $h \in T_U(x)$。设 $\{h_n\} \subset T_U(x)$ 为满足 $h_n \to h$ 和
$$
\liminf_{\rho \searrow 0} \frac{d_U(x + th_n)}{t} = 0.
$$

的数列。但是，由于 $d_U$ 是 Lipschitz 常数为 1，
$$
0 \le \frac{d_U(x + th)}{t} \le \frac{d_U(x + th_n)}{t} + \frac{\|d_U(x + th) - d_U(x + th_n)\|}{t}
$$
$$
\le \frac{d_U(x + th_n)}{t} + \|h - h_n\|
$$
$$
\Rightarrow 0 \le \liminf_{\rho \searrow 0} \frac{d_U(x + th)}{t} \le \liminf_{\rho \searrow 0} \frac{d_U(x + th_n)}{t} + \|h - h_n\| = \|h - h_n\|.
$$

所以，当 $n$ 趋于无穷大时，下极限为 0 且 $h \in T_U(x)$。

性质 (4.4) 根据元素 $h \in T_U(x)$ 的定义成立：存在数列 $\{t_m > 0 : m \ge 1\}$，使得当 $m$ 趋于无穷大时 $t_m \to 0$，并且对于每个 $m$，存在点 $x_m \in U$ 使得

$$
\frac{x_m - x}{t_m} \to h \Rightarrow \frac{1}{t_m}(x_m - x) \in \mathbb{R}^+(U-x) \Rightarrow h \in S_U(x) = \overline{\mathbb{R}^+(U-x)}
$$

且必然有 $T_U(x) \subset S_U(x)$。

(ii) 根据定义，$U \subset \overline{U}$ 蕴含 $T_U(x) \subset T_{\overline{U}}(x)$ 和 $S_U(x) \subset S_{\overline{U}}(x)$。设 $h \in T_{\overline{U}}(x)$。对于每个 $m \ge 1$，存在数列 $t_m$（其中 $0 < t_m < 1/m$）和 $y_m \in \overline{U}$，使得

$$
\left\| \frac{y_m - x}{t_m} - h \right\| < 1/(2m).
$$

由于 $y_m \in \overline{U}$，存在 $x_m \in U$ 使得

$$
\|x_m - y_m\| < t_m / (2m).
$$

因此我们构造了数列 $\{t_m\}$（其中 $0 < t_m < 1/m$）和 $\{x_m\} \subset U$，使得

$$
\forall m \ge 1, \left\| \frac{x_m - x}{t_m} - h \right\| \le \left\| \frac{y_m - x}{t_m} - h \right\| + \left\| \frac{y_m - x_m}{t_m} \right\| < 1/m.
$$

因此，$h \in T_U(x)$ 且 $T_{\overline{U}}(x) \subset T_U(x)$。对于另一个锥，只需注意 $\mathbb{R}^+(U-x) \subset \mathbb{R}^+(\overline{U}-x) \subset \mathbb{R}^+(\overline{U}-x)$。

(iii) 根据第 2 章定理 7.1(i)，$\mathbb{R}^n$ 的凸子集的闭包是凸的。结合部分 (i)，现在只需证明当 $U$ 为凸集时，对于任意 $x \in \overline{U}$（根据第 2 章定理 7.1(i)，$\overline{U}$ 为凸集），有 $S_U(x) \subset T_U(x)$。我们进行如下构造。对于每个 $y \in U$ 和 $\lambda > 0$，取 $t_0 = \min\{1, \lambda^{-1}\}$，并对每个 $t \in ]0, t_0]$，令 $x(t) = x + t\lambda(y-x)$。由于 $0 < t\lambda < 1$ 且 $\overline{U}$ 为凸集，故 $x(t) = (1-t\lambda)x + t\lambda y \in \overline{U}$。最后，

$$
\frac{x(t) - x}{t} = \lambda(y-x) \text{ (independent of } t\text{).}
$$

根据注解 4.1，对于所有 $\lambda > 0$ 和 $y \in U$，有 $\lambda(y-x) \in T_U(x)$。因此，

$$
\mathbb{R}^+(U-x) = \{\lambda(y-x) : \lambda > 0, y \in U\} \subset T_{\overline{U}}(x) = T_U(x)
$$

根据部分 (ii)。将此结果与部分 (i) 的结果结合，得到

$$
\mathbb{R}^+(U-x) \subset T_U(x) \subset \overline{\mathbb{R}^+(U-x)} = S_U(x)
$$

并且，始终根据部分 (i)，$T_U(x)$ 是闭集，故得到

$$
\overline{\mathbb{R}^+(U-x)} \subset T_U(x) \subset \overline{\mathbb{R}^+(U-x)} \Rightarrow T_U(x) = S_U(x).
$$

我们还知道根据部分 (i)，$T_U(x)$ 是原点处的闭锥。还需证明它是凸的。这等价于证明 $C = \mathbb{R}^+(U-x)$ 是凸的，因为 $S_U(x)$ 是 $C$ 的闭包，而凸集的闭包也是凸的（根据第 2 章定理 7.1(i)）。

回到定理 3.1，$C$ 满足第一个条件。确实，对于所有 $\lambda > 0$ 和 $s \in C$，存在 $\alpha > 0$ 和 $y \in U$ 使得 $s = \alpha(y - x)$。对于 $\lambda > 0$，这意味着 $\lambda s = \lambda \alpha(y - x) = (\lambda \alpha)(y - x) \in \mathbb{R}^+(U - x) = C$。至于第二个条件，我们必须证明对于 C 中的所有 $y_1$ 和 $y_2$，它们的和属于 C。存在 $\lambda_1 > 0, \lambda_2 > 0$ 和 $x_1, x_2 \in U$ 使得 $y_1 = \lambda_1(x_1 - x)$ 和 $y_2 = \lambda_2(x_2 - x)$。由于 $\lambda_1 + \lambda_2 > 0$，则根据 U 的凸性，

$$
y_1 + y_2 = \lambda_1(x_1 - x) + \lambda_2(x_2 - x)
$$
$$
= (\lambda_1 + \lambda_2) \left[ \frac{\lambda_1}{\lambda_1 + \lambda_2} x_1 + \frac{\lambda_2}{\lambda_1 + \lambda_2} x_2 - x \right] \in \mathbb{R}^+(U - x).
$$

根据定理 3.1，$C$ 是凸的，且其闭包 $S_U(x)$ 也是凸的。$\square$

## 4.3 ▶ Clarke 切锥及其他切锥

Bouligand 锥不是在必要最优性条件语境下可使用的唯一近似锥。关于此类锥的相当完整的描述可见 J.-P. AUBIN 和 H. FRANKOWSKA 的著作 [1, Chap. 4]。例如，Clarke 切锥

$$
C_U(x) \stackrel{\text{def}}{=} \left\{ h \in \mathbb{R}^n : \limsup_{\substack{\lambda \searrow 0 \ x' \in \overline{U} \to x}} \frac{d_U(x' + th)}{t} = 0 \right\},
$$
(4.7)

中间锥或邻近锥

$$
T_U^b(x) \stackrel{\text{def}}{=} \left\{ h \in \mathbb{R}^n : \lim_{\lambda \searrow 0} \frac{d_U(x + th)}{t} = 0 \right\},
$$
(4.8)

以及 Dubovitskii–Miliutin 锥$^7$

$$
D_U(x) \stackrel{\text{def}}{=} \{ h \in \mathbb{R}^n : \exists B_\epsilon(h), \epsilon > 0, \forall k \in B_\epsilon(h) \text{ and } \forall 0 < t < \epsilon, \ x + tk \in U \}
$$
$$
\Rightarrow \forall x \in \text{int } U, \quad D_U(x) = \mathbb{R}^n \quad \text{and} \quad \forall x \in \partial U, \quad D_U(x) = \overline{\text{co}} T_U(x).
$$

所以 $D_U(x)$ 是一个开锥且 $D_U(x) \subset T_U^b(x) \subset T_U(x)$。

### 定理 4.2. 设 $U \subset \mathbb{R}^n$ 非空且 $x \in \overline{U}$。

- (i) $C_U(x)$、$T_U^b(x)$ 和 $T_U(x)$ 是原点处的闭锥，且

  $$
  C_U(x) \subset T_U^b(x) \subset T_U(x).
  $$
  (4.9)

  此外，$C_{\overline{U}}(x) = C_U(x)$，$T_{\overline{U}}^b(x) = T_U^b(x)$，且 $T_{\overline{U}}(x) = T_U(x)$。

- (ii) $C_U(x)$ 是原点处的闭凸锥。

- (iii) 若 U 为凸集，则 $C_U(x) = T_U^b(x) = T_U(x)$。

