

例如，线性二阶微分方程 (5.140a)：

$$
y'' = xy' + y, \quad \frac{dy'}{dy} = x + \frac{y}{y'}, \quad (5.140a, b)
$$

它等价于非线性一阶方程 (5.140b)；后者可以写成 (5.141a) 的形式：

$$
dy' = xdy + \frac{y}{y'}dy = xdy + ydx = d(xy), \quad y' = C_1 + xy, \quad (5.141a, b)
$$

它具有一阶积分 (5.141b)。这是一个线性一阶方程 (5.77b) ≡ (3.27)，其解为 (3.31a, b; 3.20b) 即 (5.142)：

$$
y = \exp\left(\frac{x^2}{2}\right) \left\{ C_1 + \int^x e^{-\xi^2/2} d\xi \right\}; \quad (5.142)
$$

这指定了二阶微分方程 (5.140a) 的一般积分 (5.142)。

## 5.6.2 缺少自变量的二阶微分方程

如果二阶微分方程 (5.136a) 省略（标准 CVIII）自变量 (5.143a)，则相应的 (5.138a) 一阶微分方程为 (5.143b)：

$$
0 = F(y, y', y'') = F\left(y, y', y'\frac{dy'}{dx}\right), \quad m x'' = G(x, x'), \quad (5.143a-c)
$$

对应于质量为 m 的粒子在不依赖时间但可能依赖位置和速度的力作用下的一维运动 (5.143c)。微分方程 (5.143b) 具有形式为 (5.144a) 的一般积分：

$$
y' = f(y; C_1): \quad x + C_2 = \int dx = \int \frac{dy}{y'} = \int^y \frac{d\xi}{f(\xi; C_1)}; \quad (5.144a, b)
$$

因此，单次求积 (5.144b) 给出了二阶微分方程 (5.143a) 的一般积分。因此，如果二阶微分方程 (5.136a) ≡ (5.137b) 省略（标准 CVIII）自变量 (5.143a)，则一般积分由 (5.144b) 给出，用一阶方程 (5.143b) 的解 (5.144a) 表示。

作为省略自变量 (5.143a) 的二阶微分方程示例，考虑 (5.145a)：

$$
\frac{y''}{y'} = 2y, \quad \frac{dy'}{dy} = 2y, \quad y' + C_1^2 = y^2, \quad (5.145a-c)
$$

其相关的一阶方程为 (5.145b)，导出一阶积分 (5.145c)，单次求积 (5.155a)：

$$
x + \frac{C_2}{C_1} = \int \frac{dy}{y'} = \int \frac{dy}{\sqrt{y^2 - C_1^2}} = \frac{1}{C_1} \operatorname{arc\,th} \left( \frac{y}{C_1} \right), \quad (5.146a)
$$

指定一般积分：

$$
y = C_1 \operatorname{th} \left\{ C_1 \left[ x + \frac{C_2}{C_1} \right] \right\} = C_1 \operatorname{th} \left( C_1 x + C_2 \right), \quad (5.146b)
$$

为二阶微分方程 (5.145a) 的一般积分。

## 5.6.3 自变量和斜率均缺失

如果二阶微分方程 (5.136a) \(\equiv\) (5.136b) 不仅省略斜率 (5.143a) \(\equiv\) (5.143b) 还省略（标准 CIX）自变量 (5.147a) \(\equiv\) (5.147a) \(\equiv\) (5.147b)：

$$
h(y) = y'' = y' \frac{dy'}{dy}, \quad m x'' = G(x), \quad (5.147a-c)
$$

它对应于仅依赖位置的力作用下的一维运动 (5.147c)。(5.147b) 的一阶积分为 (5.148a)，可解 (5.148b) 得 \(y'\)：

$$
y'^2 - C_1 = 2 \int h(\xi) d\xi; \quad y' = \left| C_1 + 2 \int h(\xi) d\xi \right|^{1/2} = \frac{dy}{dx}; \quad (5.148a-c)
$$

对 (5.148c) 进一步积分可得：

$$
x + C_2 = \int dx = \int \frac{dy}{y'} = \int \left| C_1 + 2 \int h(\xi) d\xi \right|^{-1/2} d\eta, \quad (5.149)
$$

即，(5.147a) 的一般积分 (5.149)。因此，将曲率表示为仅依赖因变量的函数的二阶微分方程 (5.147a)（标准 CIX）可通过两次求积 (5.149) 求解。

作为示例，考虑常系数二阶方程 (5.150a)：

$$
y'' + y = 0, \quad x + C_2 = \int^y [C_1^2 - \xi^2]^{-1/2} d\xi = \arcsin \left( \frac{y}{C_1} \right), \quad (5.150a, b)
$$

其解 (5.149) 为 (5.150b)；解可以写成 (5.151a) 的形式：

$$
y = C_1 \sin(x + C_2) = C \cos(x - \delta), \quad \{C_1, C_2\} = \left\{ C \frac{\pi}{2}, -\delta \right\}, \quad (5.151a-d)
$$

这等价于 (5.151b)，使用替代积分常数 (5.151c, d)。一般积分 (5.151a) 对应：(i) 在 \(\alpha = 0, \beta = 1, \delta = \beta\) 时对应 (1.74a; 1.81)；(ii) 在 \(\omega_0 = 1, y = x, x = t, \delta = \alpha\) 时对应谐振子 (2.54a; 2.55b)。迄今已考虑了省略自变量 x（情况 I）的二阶方程的两个实例 (5.143a; 5.147a)；如果在 (5.136a) 中省略斜率（情况 II），通常没有简化；即，方程 (5.152a) \(\equiv\) (5.152b) 通常与 (5.136a) \(\equiv\) (5.136b) 同样难以求解：

$$
0 = F(x, y, y'') = F\left(x, y, y' \frac{dy'}{dy}\right); \quad m x'' = G(t, x), \quad (5.152a-c)
$$

等价地说，如果力 (5.137c) 不依赖速度 (5.152e)，则运动方程的积分不会显著简化。剩余情况（III）是因变量缺失，将在下一节（小节 5.6.4）中讨论。

## 5.6.4 缺少因变量的二阶微分方程

在情况（III）中，对于不含因变量（标准 CX）的二阶微分方程 (5.153a)，解归结为一阶方程 (5.153b) 的解加上一次求积 (5.153c)

$$
0 = F(x, y', y'') = F(x, w, w'), \quad w \equiv y'; \quad (5.153a-c)
$$

这对应于质点在不依赖位置的力作用下的一维运动 (5.154a)：

$$
m x'' = G(x', t), \quad m v' = G(v,t), \quad v = x', \quad (5.154a-c)
$$

导出速度 (5.154c) 的一阶微分方程 (5.154b)。如果在二阶微分方程 (5.136a) 中因变量和斜率均缺失 (5.155a) 且曲率显式（标准 CXI），则解通过两次求积 (5.155b) 得出：

$$
y'' = h(x), \quad y(x) = C_1 + C_2 x + \int^x d\xi \int^\xi d\eta \ h(\eta) d\eta, \quad (5.155a, b)
$$

这对应于 (5.156a) 质点的一维运动：

$$
m x'' = G(t), \quad x = x_0 + v_0 t + \int^t d\xi \int^\xi d\eta \ G(\eta) d\eta, \quad (5.156a, b)
$$

在力仅依赖时间的最简单情况 (5.156b) 下。

不含因变量的 (5.153a) 型二阶微分方程示例为 (5.157a) = (5.157b)：

$$
x = y' \frac{dy'}{dx}, \quad y'^2 = C_1 + x^2: \quad y - \frac{C_2}{2} = \int^x \sqrt{C_1 + \xi^2} d\xi, \quad (5.157a-d)
$$

具有一阶积分 (5.157c)，导出 (5.157d)。积分 (5.157d) 通过变量代换 (5.158c) 计算（5.158c, d）：

$$
\xi = \sqrt{C_1} \sinh \alpha, d\xi = \sqrt{C_1} \cosh \alpha d\alpha:
$$

$$
\int^x \sqrt{C_1 + \xi^2} d\xi = C_1 \int \cosh^2 \alpha d\alpha = C_1 \int \frac{1 + \cosh(2\alpha)}{2} d\alpha \quad (5.158a-c)
$$

$$
= C_1 \left[ \frac{\alpha}{2} + \frac{\sinh(2\alpha)}{4} \right] = C_1 \left[ \frac{\alpha}{2} + \frac{\cosh \alpha \sinh \alpha}{2} \right].
$$

将 (5.158c) 代入 (5.157d) 并使用 (5.158a) = (5.159a-c)：

$$
\alpha = \text{arg sinh} \left( \frac{x}{\sqrt{C_1}} \right), \quad \sinh \alpha = \frac{x}{\sqrt{C_1}}, \quad \cosh \alpha = \left| 1 + \frac{x^2}{C_1} \right|^{1/2}, \quad (5.159a-c)
$$

得出：

$$
2y = C_2 + x\sqrt{x^2 + C_1} + C_1 \text{arcsinh}\left(\frac{x}{\sqrt{C_1}}\right), \quad (5.160)
$$

作为 (5.157a) 的一般积分。不含因变量和斜率的 (5.155a) 型二阶微分方程为 (5.161a)：

$$
y'' = \frac{1}{x^2}, \quad y' = -\frac{1}{x} + C_1, \quad y = -\log x + C_1 x + C_2, \quad (5.161a-c)
$$

其一般积分通过两次求积 (5.161b, c) 得到。

## 5.7 降阶至较低阶的 N 阶方程

二阶微分方程通过求积和/或降阶为一阶微分方程的求解方法（第 5.6 节）也可应用于 N 阶微分方程，前提是某些低阶导数不存在（第 5.7 节）。最简单的扩展是不含低阶导数的 2(N) 阶微分方程，可通过 2(N) 次求积求解 [小节 5.6.4 (5.71)]。如果在 N 阶微分方程中，唯一的低阶导数是 N-1 阶（N-2 阶），则可将其降为一阶（二阶）微分方程，随后进行 N-1（N-2）次求积 [小节 5.7.2 (5.74)]。如果不存在自变量，还可进一步简化（小节 5.7.3）。类似地，如果出现的最低导数为 N-P 阶，则 N 阶微分方程可降为 P 阶微分方程加上 N-P 次求积（小节 5.7.5）。

### 5.7.1 仅涉及自变量的 N 阶微分方程

将求解二阶微分方程的方法（第 5.6 节）扩展到 N 阶方程的第一个实例是：除了 N 阶导数外，仅存在自变量的情况。(5.155a) 的推广是仅涉及自变量的（标准 CXII）N 阶微分方程 (5.162a)：

$$
y^{(N)}(x) = f(x): \quad y(x) = \sum_{i=0}^{N-1} C_{i+1} x^i + \int dx_1 \int dx_2 \dots \int dx_N f(x_N), \quad (5.162a, b)

