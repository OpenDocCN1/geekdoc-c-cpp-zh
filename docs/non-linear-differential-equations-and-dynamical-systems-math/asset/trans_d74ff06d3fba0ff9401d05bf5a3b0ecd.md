

证明使用斯托克斯（1875）或旋度环路定理（III.5.210a, b）≡（3.150a, b）：

\(\bar{X} \in c^1(|D|): \int_D (\nabla \wedge \bar{X}).d\bar{S} = \int_{\partial D} \bar{X}.d\bar{x}, \quad (3.150a, b)\)

该定理适用于由闭正则曲线（3.150b）界定的平面区域内连续可微向量（3.150a）。零旋度（3.149b）≡（3.151a）的可积性条件，根据斯托克斯定理（3.150a, b）蕴含（3.151b）：

\(\nabla \wedge \bar{X} = 0: \quad 0 = \int_D (\nabla \wedge \bar{X}).d\bar{S} = \int_{\partial D} \bar{X}.d\bar{x} = \int_{\partial D} d\Phi; \quad (3.151a, b)\)

由（3.151b）可知，被积式是一个全微分（3.152）≡（3.145b）：

\(d\Phi = \bar{X}.dx = Xdx + Ydy = 0, \quad (3.152)\)

且（3.152）由（3.146c）满足。已证明，具有连续可微系数向量（3.153a）的微分式（3.145b）≡（3.153b）为全微分（标准 LXVI）的充要条件是旋度为零（3.149b）≡（3.153c）：

\(X, Y \in c^1(|R^2|): \quad 0 = Xdx + Ydy = d\Phi \Leftrightarrow \Omega = \frac{\partial Y}{\partial x} - \frac{\partial X}{\partial y} = 0 \Leftrightarrow \Phi(x, y) = C; \quad (3.153a-d)\)

在这种情况下，通过将函数（3.153d）设为任意常数来确定一般积分，该函数是二次连续可微的（3.148a）。例如，方程（3.154a）：

\(0 = 2y^3xdx + 3x^2y^2dy = d(x^2y^3), \quad x^2y^3 = C, \quad (3.154a, b)\)

具有一般积分（3.154b）。可以验证，对于具有系数（3.155a, b）的微分式（3.154a）≡（3.154b）：

\(X = 2xy^3, \quad Y = 3x^2y^2: \quad \frac{\partial Y}{\partial x} = 6xy^2 = \frac{\partial X}{\partial y}, \quad (3.155a-c)\)

可积性条件（3.148c）≡（3.155c）得到满足。

## 3.8.2 全微分的形式积分

在无法通过检查标准全微分方程（3.145b）来识别积分（3.146b, c）的情况下，可以通过形式积分（3.147b, c）得到它。方程（3.147b）导出（3.156a）[(3.156b)]：

\(\Phi(x, y) = \int X(x, y) dx + u(y) = \int Y(x, y) dy + v(x), \quad (3.156a, b)\)

涉及任意函数 \(u(y)\) [或 \(v(x)\)]，该函数通过代入（3.147c）[(3.147b)] 得到（3.157a）[(3.157b)]：

\(\frac{du}{dy} = \frac{\partial \Phi}{\partial y} - \int \frac{\partial X}{\partial y} dx = Y - \int \frac{\partial Y}{\partial x} dx, \quad \frac{dv}{dx} = \frac{\partial \Phi}{\partial x} - \int \frac{\partial Y}{\partial x} dy = X - \int \frac{\partial Y}{\partial x} dy.\)
(3.157a, b)

因此，如果微分式（3.145b）是全微分（3.147b, c），则其一般积分（3.146c）可以从涉及任意函数 \(u(y)\) [或 \(v(x)\)] 的求积式（3.156a）[(3.156b)] 中得到，该任意函数满足（3.157a）[(3.157b)]。

例如，两个变量的一阶微分方程或微分式：

\(y \log ye^{-x}(1+x)dx + xe^x(1+\log y)dy = 0, \quad (3.158)\)

具有（3.145b）系数：

\(X = y \log ye^{-x}(1+x), \quad Y = xe^x(1+\log y), \quad (3.159a, b)\)

表明它满足可积性条件（3.148c）：

\(\frac{\partial Y}{\partial x} = e^x(1+x)(1+\log y) = \frac{\partial X}{\partial y}, \quad (3.160)\)

因此是一个全微分。积分（3.156a）由以下给出：

\(\Phi(x, y) = y \log y \int e^{-x}(1+x)dx + u(y) = y \log ye^{-x} + u(y), \quad (3.161)\)

其中函数 \(u(y)\) 满足（3.157a），导出（3.162a）：

\(\frac{du}{dy} = (1+\log y)\{xe^{-x} - \int e^{-x}(1+x)dx\} = 0; \rightarrow u = C = 0, \quad (3.162a-c)\)

因此是一个常数 \(u = C\)；常数可取任意值，例如零（3.162c），因此（3.158）的一般积分（3.161）由（3.163）给出：

\(\Phi(x, y) = x e^y \log y = C; \qquad (3.163)\)

可以验证，（3.163）的微分式为（3.158）。示例 10.8 中讨论了另外三个全微分。

## 3.8.3 全微分与非全微分之间的变换

乘以任意函数 \(\lambda(x, y)\) 后，微分式（3.145b）的解保持不变；这种乘法可能将全微分变为非全微分，因为如果 \((X, Y)\) 满足可积性条件（3.148c），则通常 \((\lambda X, \lambda Y)\) 不满足；反之亦然，即如果 \((X, Y)\) 不满足可积性条件（3.148c），则可以找到一个函数 \(\lambda\) 使得 \((\lambda X, \lambda Y)\) 满足。该函数称为 **积分因子**，在讨论其一般性质（子节 3.8.4–3.8.5）并给出示例（子节 3.8.6–3.8.11）之前，将重新考察前两个全微分（3.154a, b）和（3.158, 3.163）。两个变量中的全微分（3.154a）[(3.158)] 等价于一阶微分方程（3.164a）[(3.165a)]：

\(y' = - \frac{2xy^3}{3x^3 y^2} = - \frac{2y}{3x}, \qquad (3.164a, b)\)

\(y' = - \frac{e^x (1+x) y \log y}{x e^x (1+\log y)} = - \left(1 + \frac{1}{x}\right) \frac{y \log y}{1 + \log y}, \qquad (3.165a, b)\)

可简化为（3.164b）[(3.165b)]。后者导出微分式（3.166a）[(3.167a)]：

\(2y \, dx + 3x \, dy = 0: \quad \frac{\partial Y}{\partial x} = 3 \neq 2 = \frac{\partial X}{\partial y}, \qquad (3.166a, b)\)

\(\left(1 + \frac{1}{x}\right) y \log y \, dx + (1 + \log y) \, dy = 0: \quad \frac{\partial Y}{\partial x} = 0 \neq \left(1 + \frac{1}{x}\right) (1 + \log y) = \frac{\partial X}{\partial y}, \qquad (3.167a, b)\)

它们不再是全微分（3.166b）[(3.167b)]，因为它们不满足可积性条件（3.148c）；因此，通过除以公因式来简化全微分形式可能会使其变为非全微分。

反之，将非全微分乘以合适的积分因子可能使其成为全微分，从而导出一般积分。例如，微分式：

\(0 = d\Phi = \tan y \, dx + \tan x \, dy,\)

是非全微分，因为系数（3.169a, b）不满足可积性条件（3.148c）：

\(\{X, Y\} = \{\tan y, \tan x\}: \quad \frac{\partial Y}{\partial x} = \sec^2 x \neq \sec^2 y = \frac{\partial X}{\partial y}.\)

乘以积分因子（3.169a）：

\(\lambda = \cos x \cos y: \quad 0 = \lambda d\Phi = \cos x \sin y \, dx + \cos y \sin x \, dy,\)

非全微分形式（3.168）变为（3.169b），它是一个全微分（3.170a）：

\(0 = \lambda d\Phi = d(\sin x \sin y), \quad \sin x \sin y = C,\)

并导出（3.168）的一般积分（3.170b）。这就提出了两个变量非全微分积分因子存在性的问题，将在下一节（子节 3.8.4）中证明：

## 3.8.4 非全微分积分因子的存在性

任何显式微分方程（3.145b），即使是非全微分，也可以写成形式：

\(\frac{dy}{dx} = -\frac{X(x,y)}{Y(x,y)}.\)

它有一个解（3.146c），蕴含（3.146b），因此：

\(\frac{dy}{dx} = -\frac{\partial \Phi / \partial x}{\partial \Phi / \partial y}.\)

令（3.171）≡（3.172）相等，导出：

\(\frac{X}{Y} = \frac{\partial \Phi / \partial x}{\partial \Phi / \partial y}, \quad \frac{1}{X} \frac{\partial \Phi}{\partial x} = \frac{1}{Y} \frac{\partial \Phi}{\partial y} \equiv \lambda,\)

这等价于（3.173b）；公共比值（3.173c）称为 **积分因子**，因为它从非全微分（3.174a）导出全微分（3.174b）。

\(\frac{\partial Y}{\partial x} \neq \frac{\partial X}{\partial y} : \quad \lambda(X dx + Y dy) = \frac{\partial \Phi}{\partial x} dx + \frac{\partial \Phi}{\partial y} dy = d\Phi.\) (3.174a, b)

由此可见，非全微分（3.174a）（3.145b）具有一个积分因子 \(\lambda\)，满足（3.173b, c），通过乘法导出全微分（3.174b），指定一般积分（3.146e）。可以预期，由于微分式（3.145b）涉及两个函数（X, Y）：i）单个函数 \(\Phi\) 不能导出全微分，除非满足可积性条件（3.148c）；以及（ii）两个函数（\(\lambda, \Phi\)）可以导出全微分（3.174b），正如刚刚证明的，此外还有无数种 \(\lambda\) 的选择，如下一节所示（子节 3.8.5–3.8.6）。

## 3.8.5 积分因子的偏微分方程

为了确定 **积分因子** 满足的方程，将（3.173b, c）代入（3.148a, b）=（3.175a, b），导出（3.175c）：

\(\Phi \in c^1(|R^2): \quad 0 = \frac{\partial^2 \Phi}{\partial x \partial y} - \frac{\partial^2 \Phi}{\partial y \partial x} = \frac{\partial}{\partial x}(\lambda Y) - \frac{\partial}{\partial y}(\lambda X),\) (3.175a–c)

这等价于（3.175c）=（3.176b）：

\(\lambda \in c^1(|R^2): \quad \Omega \equiv \frac{\partial Y}{\partial x} - \frac{\partial X}{\partial y} = \frac{1}{\lambda} \left( X \frac{\partial \lambda}{\partial y} - Y \frac{\partial \lambda}{\partial x} \right) = \left( X \frac{\partial}{\partial y} - Y \frac{\partial}{\partial x} \right) \log \lambda,\) (3.176a, b)

其中积分因子必须是连续可微的（3.176a）。因此，非全微分（3.177c）（3.177a, b）：

\(X, Y \in c^1(|R^2): \quad 0 = X(x,y)dx + Y(x,y)dy, \quad \Omega = \frac{\partial Y}{\partial x} - \frac{\partial X}{\partial y} \neq 0,\) (3.177a–c)

具有一个可微的（3.176a）积分因子（3.174a, b），满足偏微分方程（3.176b）。偏微分方程（3.176b）通常比非全微分（3.145b）更复杂；然而，只需要（3.176b）的一个特解，越简单越好，即可得到（3.145b）的一般积分。如果（3.145b）是全微分（3.153c），则积分因子（3.176b）可以是任意常数；由此可见，积分因子不是唯一的，如下一节所示。

