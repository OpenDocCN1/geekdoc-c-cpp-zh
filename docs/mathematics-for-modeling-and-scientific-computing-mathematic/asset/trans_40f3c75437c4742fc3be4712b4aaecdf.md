
我们设 \( U_\epsilon(x) = u_{\text{Init}}(x) - \zeta_\epsilon * u_{\text{Init}}(x) \)。我们可以计算

```
h \sum_j |U_\epsilon(x_j)| \le h \sum_j \left| h U_\epsilon(x_j) - \int_{x_j}^{x_{j+1}} U_\epsilon(y) \, dy \right| + \sum_j \int_{x_j}^{x_{j+1}} |U_\epsilon(y)| \, dy
\le \sum_j \int_{x_j}^{x_{j+1}} |U_\epsilon(x_j) - U_\epsilon(y)| \, dy + \int |U_\epsilon(y)| \, dy
\le \sum_j \int_{x_j}^{x_{j+1}} \int_0^1 |U'_\epsilon(x_j + \theta(y - x_j))| (y - x_j) \, d\theta \, dy
+ \epsilon \| \zeta(z) \|_{L^1} \| u_{\text{Init}} \|_{\text{BV}}
\le \sum_j \int_0^1 \int_{x_j + \theta(x_{j-1} - x_j)}^{x_j + \theta(x_{j+1} - x_j)} |U'_\epsilon(z)| \, dz \, d\theta \, h \, d\theta + \epsilon \| \zeta(z) \|_{L^1} \| u_{\text{Init}} \|_{\text{BV}}
\le h \| U_\epsilon \|_{\text{BV}} + \epsilon \| \zeta(z) \|_{L^1} \| u_{\text{Init}} \|_{\text{BV}} \le C(h + \epsilon) \| u_{\text{Init}} \|_{\text{BV}}.
```

此外，针对常规数据情况进行的收敛性分析确保

```
h \sum_j |u_{\epsilon,j}^n - u_\epsilon(t^n, x_j)| \le CTh \| \zeta_\epsilon * u_{\text{Init}} \|_{C^2} \le CTh \frac{\| u_{\text{Init}} \|_{\text{BV}}}{\epsilon}.
```

我们因此得到

```
h \sum_j |u_j^n - u(t^n, x_j)| \le C \| u_{\text{Init}} \|_{\text{BV}} \left( h + \epsilon + \frac{Th}{\epsilon} \right).
```

通过对关于 \(\epsilon\) 的右侧项进行最小化，我们由此得出

```
h \sum_j |u_j^n - u(t^n, x_j)| \le C \| u_{\text{Init}} \|_{\text{BV}} (h + \sqrt{Th}). \quad \square
```

让我们回到非均匀网格和有限体离散化的情况，即在当前情况下，假设速度 \(a\) 取正值，

```
u_j^{n+1} = u_j^n - \frac{\Delta t}{h_j} (a_{j+1/2} u_j - a_{j-1/2} u_{j-1}).
```

我们注意到，迎风格式不一致（在有限差意义下）。确实，通过使用 \(u\) 的泰勒展开，我们得到

```
\frac{u(t^{n+1}, x_j) - u(t^n, x_j)}{\Delta t} = \frac{1}{h_j} (a(x_{j+1/2}) u(t^n, x_j) - a(x_{j-1/2}) u(t^n, x_{j-1}))
= \frac{u(t^{n+1}, x_j) - u(t^n, x_j)}{\Delta t} + \frac{1}{h_j} (a(x_{j+1/2}) u(t^n, x_{j+1/2})
- a(x_{j-1/2}) u(t^n, x_{j-1/2}) + \frac{a(x_{j+1/2})}{h_j} (u(t^n, x_j) - u(t^n, x_{j+1/2}))
- \frac{a(x_{j-1/2})}{h_j} (u(t^n, x_{j-1}) - u(t^n, x_{j-1/2}))
= (\partial_t u + \partial_x (au))(t^n, x_j)
+ a(x_{j+1/2}) \partial_x u(t^n, x_{j+1/2}) \frac{x_j - x_{j+1/2}}{h_j}
- a(x_{j-1/2}) \partial_x u(t^n, x_{j-1/2}) \frac{x_j - x_{j-1/2}}{h_j} + R_j^n.
```

误差项 \(R_j^n\) 在 \(\Delta t, h \to 0\) 时趋于 0。然而，展开中的主导项为

```
a(x_{j+1/2}) \partial_x u(t^n, x_{j+1/2}) \frac{x_j - x_{j+1/2}}{h_j} - a(x_{j-1/2}) \partial_x u(t^n, x_{j-1/2}) \frac{x_{j-1} - x_{j-1/2}}{h_j}
```

为

```
-a \partial_x u(t^n, x_j) \frac{1}{2} (\frac{h_j}{2} - \frac{h_{j-1}}{2}) = -a \partial_x u(t^n, x_j) \frac{1}{2} (1 - \frac{h_{j-1}}{h_j}).
```

对于一般网格，这一项不会抵消，也不会趋于 0。

尽管在任意网格上有限体格式在有限差意义下不一致，我们仍将能够通过采用非常不同的视角（此处针对 \(a(t,x) = c > 0\) 的情况）来建立 FV 格式在 \(L^2\) 范数下的收敛性。我们引入算子 \(A_h\)，它将 \(u = (u_1, ..., u_{N_h}) \in \mathbb{R}^{N_h}\) 关联到 \(\mathbb{R}^{N_h}\) 中的一个向量，其坐标由以下给出

```
[A_h u]_j = -c \frac{1}{h_j} (u_j - u_{j-1}),
```

采用约定 \(u_0 = u_{N_h}\)（周期性条件）。对于 \(\tau > 0\)，我们有

```
[(I + \tau A_h) u]_j = (1 - c \frac{\tau}{h_j}) u_j + c \frac{\tau}{h_j} u_{j-1}
```

这在 \(0 < \tau \le \frac{kh}{c}\) 时表现为 \(u_j\) 和 \(u_{j-1}\) 的凸组合。在这种情况下，我们因此有

\(||| 1 + \tau A_h ||| \le 1.\)

作为结果，我们也有

\(e^{t A_h} = e^{-\tau} e^{(t+\tau) A_h} = e^{-\tau} \sum_{n=0}^\infty \frac{\tau^n}{n!} (1 + t/\tau A_h)^n\)

通过取 \(\tau \ge tc/kh\)，它满足

\(||| e^{t A_h} ||| \le e^{-\tau} \sum_{n=0}^\infty \frac{\tau^n}{n!} = 1.\)

我们首先关注半离散问题，考虑 \(t \mapsto \tilde{u}(t) \in \mathbb{R}^{N_h}\) 是以下问题的解

\(\frac{d}{dt} \tilde{u}(t) = A_h \tilde{u}(t), \quad \tilde{u}_j(0) = \int_{x_{j-1/2}}^{x_{j+1/2}} u_{init}(y) \, dy.\)

我们因此有 \(\tilde{u}(t) = e^{t A_h} \tilde{u}(0)\) 并设定

\(\tilde{u}_h(t, x) = \sum_{j=1}^{N_h} \tilde{u}_j(t) \mathbf{1}_{x_{j-1/2} \le x < x_{j+1/2}}.\)

我们计算

\(\frac{1}{2} \frac{d}{dt} \int |\tilde{u}_h - u|^2 \, dx = \frac{1}{2} \frac{d}{dt} \left\{ \int |\tilde{u}_h| \, dx + \int |u|^2 \, dx - 2 \int \tilde{u}_h u \, dx \right\}\)
\(= \frac{1}{2} \frac{d}{dt} \sum_{j=1}^{N_h} h_j |\tilde{u}_j|^2 + 0 - \frac{d}{dt} \left( \sum_{j=1}^{N_h} \tilde{u}_j \int_{x_{j-1/2}}^{x_{j+1/2}} u \, dx \right)\)
\(= - \sum_{j=1}^{N_h} c \tilde{u}_j (\tilde{u}_j - \tilde{u}_{j-1}) + \sum_{j=1}^{N_h} \frac{c}{h_j} (\tilde{u}_j - \tilde{u}_{j-1}) \int_{x_{j-1/2}}^{x_{j+1/2}} u \, dx + \sum_{j=1}^{N_h} \tilde{u}_j \int_{x_{j-1/2}}^{x_{j+1/2}} c \partial_2 u \, dx\)

= - \frac{c}{2} \sum_{j=1}^{N_h} (\tilde{u}_j - \tilde{u}_{j-1})^2 \\
+ \underbrace{c \sum_{j=1}^{N_h} (\tilde{u}_j - \tilde{u}_{j-1}) u(t, x_{j-1/2}) + c \sum_{j=1}^{N_h} \tilde{u}_j (u(t, x_{j+1/2}) - u(t, x_{j-1/2}))}_{=0} \\
+ c \sum_{j=1}^{N_h} \frac{\tilde{u}_j - \tilde{u}_{j-1}}{h_j} \left( \int_{x_{j-1/2}}^{x_{j+1/2}} u dx - h_j u(t, x_{j-1/2}) \right) .

我们因此使用柯西-施瓦茨不等式和杨不等式 \(ab \le \frac{1}{4}a^2 + b^2\) 来估计

\frac{1}{2} \frac{d}{dt} \int |\tilde{u}_h - u|^2 dx + c \sum_{j=1}^{N_h} (\tilde{u}_j - \tilde{u}_{j-1})^2 \\
\le c \sum_{j=1}^{N_h} \left( \frac{1}{h_j} \int_{x_{j-1/2}}^{x_{j+1/2}} u dx - u(t, x_{j-1/2}) \right)^2 \\
\le c \sum_{j=1}^{N_h} \left( \frac{1}{h_j} \int_{x_{j-1/2}}^{x_{j+1/2}} (u(t,x) - u(t, x_{j-1/2})) dx \right)^2 \\
\le \sum_{j=1}^{N_h} \frac{c}{h_j^2} \left( \int_{x_{j-1/2}}^{x_{j+1/2}} \int_0^1 \partial_x u(t, x_{j-1/2} + \theta(x - x_{j-1/2})) (x - x_{j-1/2}) d\theta dx \right)^2 \\
\le \sum_{j=1}^{N_h} \frac{c}{h_j^2} \int_0^1 \int_{x_{j-1/2}}^{x_{j+1/2}} |\partial_x u(t, x_{j-1/2} + \theta(x - x_{j-1/2}))|^2 dx d\theta \\
\times \int_0^1 \int_{x_{j-1/2}}^{x_{j+1/2}} (x - x_{j-1/2})^2 dx d\theta \\
\le \frac{c}{3} \sum_{j=1}^{N_h} h_j \int_0^1 \int_{x_{j-1/2}}^{x_{j+1/2}} |\partial_x u(t, x_{j-1/2} + \theta(x - x_{j-1/2}))|^2 dx d\theta \\
\le \frac{c}{3} \sum_{j=1}^{N_h} h_j \int_0^1 \int_{x_{j-1/2}}^{x_{j+1/2}} |\partial_x u(t, z)|^2 dz d\theta \le \frac{c}{3} \| \tilde{u}_h \|_{H^1}^2 h .

我们已建立存在 \( C > 0 \)，使得对于 \( 0 \le t \le T \)

\(\|(\tilde{u}_h - u)(t)\|_{L^2} \le \|(\tilde{u}_h - u)(0)\|_{L^2} + C\|u_t^2\|_{H^1} \sqrt{Th}.\)

为了结束，还剩下半离散模型与数值模型之间误差的评估。现在，我们有

\(\tilde{u}_j(t^{n+1}) = \tilde{u}_j(t^n) + \int_{t^n}^{t^{n+1}} [A_h \tilde{u}_j](s) \, ds\)
\(= \tilde{u}_j(t^n) + \Delta t [A_h \tilde{u}_j](t^n) + \left[ A_h \int_{t^n}^{t^{n+1}} (\tilde{u}(s) - \tilde{u}(t^n)) \, ds \right]_j.\)

由此可知 \( e_j^n = u_j^n - \tilde{u}_j(t^n) \) 满足

\( e_j^{n+1} = e_j^n + \Delta t [A_h e^n]_j + \eta_j^n \)

其中

\(\eta_j^n = [A_h r^n]_j, \quad r_j^n = \int_{t^n}^{t^{n+1}} (\tilde{u}_j(s) - \tilde{u}_j(t^n)) \, ds.\)

递归论证立即得出

\( e^n = ((\mathbb{I} + \Delta t A_h)^n e^0 + \Delta t \sum_{k=0}^{n-1} ((\mathbb{I} + \Delta t A_h)^{n-1-k} A_h r^k. \)

我们因此被引导去评估算子的范数

\( B_m = ((\mathbb{I} + \Delta t A_h)^m A_h. \)

稳定性约束导致参数的要求

\( \lambda = \frac{c \Delta t}{kh} \)

是 \( ]0, 1[ \) 的一个元素。我们因此有

\( B_m = \left( (1 - \lambda) \mathbb{I} + \lambda \left( \mathbb{I} + \frac{kh}{c} A_h \right) \right)^m A_h \)
\( = \sum_{\ell=0}^m C_m^\ell (1 - \lambda)^{m-\ell} \lambda^\ell \left( \mathbb{I} + \frac{kh}{c} A_h \right)^\ell \left( \mathbb{I} + \frac{kh}{c} A_h - \mathbb{I} \right) \frac{c}{kh}.
