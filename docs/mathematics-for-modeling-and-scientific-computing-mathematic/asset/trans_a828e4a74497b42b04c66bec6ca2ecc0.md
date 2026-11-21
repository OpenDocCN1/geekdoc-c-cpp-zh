

- 我们首先求解自由输运方程

```
\partial_t f + a(v)\partial_x f = 0
```

在时间区间 \([n\Delta t, (n+1)\Delta t]\) 上。为此，我们可以使用简单的迎风格式。由此，我们得到在时间和空间上完全离散的版本

```
f_j^*(v) = f_j^n(v) - \frac{\Delta t}{\Delta x}(a_+(v)(f_j^n - f_{j-1}^n)(v) + a_-(v)(f_{j+1}^n - f_j^n)(v))
```

其中我们写

```
a_\pm(v) = \frac{a(v) \pm |a(v)|}{2}
```

- 我们求解刚性方程

```
\partial_t f = \frac{1}{\varepsilon}(\chi_u(v) - f)
```

以 \(f^*\) 为初始数据。关键点在于，在此阶段宏观量 \(u(t,x)\) 不会被修改，因为对 \(v\) 积分得到

```
\partial_t \int f \, dv = \partial_t u = \frac{1}{\varepsilon} \int (\chi_u(v) - f) \, dv = 0.
```

因此，\(u\) 保持不变，由 \(u^*\) 给出。由此我们得到

```
f_j^{n+1}(v) = f_j^*(v)e^{-\Delta t/\varepsilon} + \chi_{u^*}(v)(1 - e^{-\Delta t/\varepsilon}),
```

其中 \(u_j^{n+1} = \int f_j^{n+1} \, dv = u_j^*\)。

当 \(\varepsilon \to 0\) 时，第二阶段退化为一个简单的投影

```
f_j^{n+1}(v) = \chi_{u^*}(v).
```

我们通过对变量 \(v\) 积分，从而得到守恒定律的数值格式（\(v\) 因此只是一个不进入最终格式的人工手段）：

```
u_j^{n+1} = \int f_j^*(v) \, dv
= \int \left( \chi_{u_j^*(v)} - \frac{\Delta t}{\Delta x} (a_+(v)(\chi_{u_j^*} - \chi_{u_{j-1}^*})(v) + a_-(v)(\chi_{u_{j+1}^*} - \chi_{u_j^*})(v)) \right) dv
= u_j^n - \frac{\Delta t}{\Delta x} (F_{j+1/2}^n - F_{j-1/2}^n)
```

其中数值通量定义为

```
$$F^n_{j+1/2} = \mathbb{F}(u^n_{j+1}, u^n_j) = \int (a_-(v)\chi_{u^n_{j+1}}(v) + a_+(v)\chi_{u^n_j}(v)) \, dv.$$
```

由此得到的格式确实是通量一致的（在定义 3.6 的意义上），因为

```
$$\mathbb{F}(u, u) = \int a(v)\chi_u(v) \, dv = A(u),$$
```

利用 $a_+(v) + a_-(v) = a(v)$ 这一事实。该公式定义了一个单调格式，因为

```
$$\mathbb{F}(u_1, u_2) = A_-(u_1) + A_+(u_2), \quad A^\pm(z) = [a(z)]_\pm$$
```

在第一个变量上单调递减，在第二个变量上单调递增。实际上，我们由此恢复了 Enquist-Osher 格式。

### 提议 3.9.- 在步长为 $\Delta x$ 的均匀网格上，我们假设稳定性条件

```
$$\sup |a(v)| \le \frac{\Delta t}{\Delta x}$$
```

得到满足。由此动能格式具有以下性质

- i) 最大原理：$\min_j u^0_j \le u^n_j \le \max u^0_j$.
- ii) 质量守恒：$\sum_j u^n_j = \sum_j u^0_j$.
- iii) 稳定性：对于所有凸函数 $\eta$，我们有
  $$
  \sum_j \eta(u^n_j) \le \sum_j \eta(u^0_j),
  $$

证明.- 通过回到格式的输运阶段，我们有

```
$$f^*_j(v) = f^n_j \left(1 - \frac{\Delta t}{\Delta x}|a(v)|\right) + \frac{\Delta t}{\Delta x} a_+(v) f^n_{j-1} - \frac{\Delta t}{\Delta x} a_-(v) f^n_{j+1}$$ [3.68]
```

其中 $f^n_j(v) = \chi_{u^n_j}(v)$。如果 $v \ge 0$ 且 $v \ge \sup\{u^n_j, u^n_{j-1}, u^n_{j+1}\}$，则该公式中出现的所有函数 $\chi$ 都消失：$f^n_j = f^n_{j-1} = f^n_{j+1} = 0$，因此 $f^*_j = 0$。当 $v \le 0$ 且 $v \le \inf\{u^n_j, u^n_{j-1}, u^n_{j+1}\}$ 时，结论相同。当 $v \ge 0$，$u^n_j, u^n_{j-1}, u^n_{j+1} \ge 0$ 且 $v \le \sup\{u^n_j, u^n_{j-1}, u^n_{j+1}\}$ 时，则 $f_j^n = f_{j-1}^n = f_{j+1}^n = 1$，因此 $f_j^* = 1 - \frac{\Delta t}{\Delta x} |a(v)| + \frac{\Delta t}{\Delta x} (a_+(v) - a_-(v)) = 1$。当 $v \le 0$，$u_j^n - u_{j-1}^n \le 0$ 且 $v \ge \inf\{u_j^n, u_{j-1}^n, u_{j+1}^n\}$ 时，采用同样的方法，得到 $f_j^* = -1$。在所有其他情况下，$f_j^*$ 表现为函数 $\chi_{u_j^n}$、$\chi_{u_{j-1}^n}$ 和 $\chi_{u_{j+1}^n}$ 的凸组合，这是稳定性条件的结果。最大原理通过对变量 $v$ 积分得出。iii) 中所述的稳定性是引理 3.9 的结果。事实上，一方面，我们有

\(\int \eta'(v) f_j^{n+1}(v) dv = \int \eta'(v) \chi_{u_j^{n+1}}(v) dv = \eta(u_j^{n+1})\)

另一方面，根据引理 3.9

\(\eta(u_j^{n+1}) = \eta(u_j^n) = \int \eta'(v) \chi_{u_j^n}(v) dv \le \int \eta'(v) f_j^n(v) dv,\)

因为 $f_j^n(v) \in [-1, +1]$ 带有 $v$ 的符号且 $\int f_j^n(v) dv = u_j^n$。我们通过回到表达式 (3.68) 并对 $j$ 求和来得出结论。

## 3.4.3.2. 欧拉方程的动能格式：单原子情况

欧拉方程写为

\(\partial_t \begin{pmatrix} \rho \\ \rho u \\ \rho E \end{pmatrix} + \partial_x \begin{pmatrix} \rho u \\ \rho u^2 + p \\ (\rho E + p)u \end{pmatrix} = 0\)

其中，在单原子情况下，压强 $p$ 和能量 $E$ 由以下关系定义：

$p = \rho \theta, \quad E = \frac{u^2}{2} + e, \quad e = \frac{\rho \theta}{2} = \frac{p}{2}.$

这个系统至少从形式上可以看作是以下 BGK 方程在 $\epsilon \to 0$ 极限下的对应（这些渐近体系的数学分析见 [SAI 09]）：

\(\partial_t f_\epsilon + v \partial_x f_\epsilon = \frac{1}{\epsilon} (M[f_\epsilon] - f_\epsilon),\)

其中 $M[f_\epsilon]$ 是麦克斯韦态

$M[f_\epsilon](v) = \frac{\rho_\epsilon}{\sqrt{2\pi \theta_\epsilon}} \exp \left( - \frac{|v - u_\epsilon|^2}{2\theta_\epsilon} \right)$

通过以下关系与 \( f_\varepsilon \) 相关联

\[ \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} M[f_\varepsilon](v) \, dv = \left( \begin{matrix} \rho_\varepsilon \\ \rho_\varepsilon u_\varepsilon \\ \rho_\varepsilon u_\varepsilon^2 + \rho_\varepsilon \theta_\varepsilon \end{matrix} \right) = \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} f_\varepsilon(v) \, dv. \]

实际上，首先模型强加守恒性质

\[ \partial_t \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} f_\varepsilon(v) \, dv + \partial_x \int v \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} f_\varepsilon(v) \, dv = 0 \]

其次，当 \(\varepsilon \to 0\) 时，我们期望 \( f_\varepsilon \) 松弛到这样的麦克斯韦态 \( M \)。通过在这些关系中用 \( M(v) = \sqrt{\frac{\rho}{2\pi\theta}} \exp \left( - \frac{|v-u|^2}{2\theta} \right) \) 替换 \( f_\varepsilon \)，我们确实得到了欧拉系统。

我们再次写出一个分步格式：

- 输运阶段，其中我们求解 \( (\partial_t + v\partial_x)f = 0 \)。通过使用迎风通量，我们得到

\[ f_J^{n+1}(v) = f_J^n(v) - \frac{\Delta t}{\Delta x} \left( v_+ (f_J^n - f_{J-1}^n) + v_- (f_{J+1}^n - f_J^n) \right). \]

- 投影阶段，其中我们求解刚性方程 \( \partial_t f = \frac{1}{\varepsilon} (M[f] - f) \)，数据为 \( f^* \)。在此阶段，宏观量 \(\rho, u, \theta\) 不被修改，因为

\[ \partial_t \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} f(v) \, dv = 0. \]

因此我们有

\[ \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} f(v) \, dv = \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} f(v) \, dv \]

且 \( M[f] = M[f^*]\)。由此我们得到

\[ f_J^{n+1}(v) = f_J^n(v) e^{-\Delta t/\varepsilon} + M[f_J^n](v) (1 - e^{-\Delta t/\varepsilon}). \]

当 \(\varepsilon \to 0\) 时，第二阶段归约为对麦克斯韦态的投影

\[ f_J^{n+1}(v) = M[f_J^n](v). \]

我们由此得到欧拉方程的以下格式：通过写

$M_j^n(v) = \frac{\rho_j^n}{\sqrt{2\pi\theta_j^n}} \exp \left( - \frac{|v - u_j^n|^2}{2\theta_j^n} \right)$

我们得到

$\begin{pmatrix} \rho_j^{n+1} \\ \rho_j^{n+1}u_j^{n+1} \\ \rho_j^{n+1}E_j^{n+1} \end{pmatrix} = \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} M_j^{n+1}(v) \, dv = \begin{pmatrix} \rho_j^n \\ \rho_j^n u_j^n \\ \rho_j^n E_j^n \end{pmatrix} \\ -\frac{\Delta t}{\Delta x} \int \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} (v_+(M_j^n - M_{j-1}^n)(v) + v_-(M_{j+1}^n - M_j^n)(v)) \, dv.$

我们可以将其改写为涉及数值通量的形式。我们设

$\mathscr{U}_j^n = \begin{pmatrix} \rho_j^n \\ \rho_j^n u_j^n \\ \rho_j^n E_j^n \end{pmatrix}$

我们有

$\mathscr{U}_j^{n+1} = \mathscr{U}_j^n - \frac{\Delta t}{\Delta x} (F_{j+1/2}^n - F_{j-1/2}^n)$

其中

$F_{j+1/2}^n = \int_{-\infty}^0 v \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} M_{j+1}^n \, dv + \int_0^{+\infty} v \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} M_j^n \, dv = \mathbb{F}(\mathscr{U}_j^n, \mathscr{U}_j^n).$

该格式是一致的，因为

$\mathbb{F}(\mathscr{U}, \mathscr{U}) = \int v \begin{pmatrix} 1 \\ v \\ v^2 \end{pmatrix} \frac{\rho}{\sqrt{2\pi\theta}} e^{-|v-u|^2/(2\theta)} \, dv = \begin{pmatrix} \rho u \\ \rho u^2 + p \\ \rho u^3 + 3p\rho \end{pmatrix}.$

之前的构造似乎相当自然，BGK 方程和麦克斯韦平衡态具有物理基础，源于用统计物理术语描述气体（见 [SAI09]）。然而，从数值角度来看，使用不同的平衡态可能有益，这能使格式具有更好的性质。特别是，在变量 $v$ 中具有紧支撑的状态提供某些优势。我们设

$\mathscr{M}(\rho, u, \theta)(v) = \frac{\rho}{2\sqrt{3\theta}} \mathbf{1}_{|v-u| \le \sqrt{3\theta}}.$

