

(ii) 第一个和第三个项（4.43a；4.44a；4.45a）在满足条件（4.43b）[(4.44b)] 时，会导致（4.41b）中出现振荡（4.43c, d）[单调（4.44c, d）]运动：

a + d = 0, \quad ad > bc: \quad \dot{x} + |\omega_0|^2 x = 0, \quad x(t) = x(0) \exp(\pm i |\omega_0| t), \quad (4.43a-d)

a + d = 0, \quad ad < bc: \quad \dot{x} - |\omega_0|^2 x = 0, \quad x(t) = x(0) \exp(\pm |\omega_0| \quad (4.44a-d)

a + d = 0, \quad ad = bc: \quad \dot{x} = 0, \quad x(t) = x(0) + t \dot{x}(0), \quad (4.45a-d)

中间情况（4.45b）对应匀速运动（4.45c, d）。因此，一级停滞点（4.35a-c）附近的轨迹对应于两个相同的广义振荡器的组合，它们是正交的（x, y）且耦合，并可以解耦（子节 4.2.3）。

## 4.2.3 分解为一对解耦坐标

广义振荡器的线性二阶微分方程（4.37a, b）具有两个特定积分 \(\zeta(t), \eta(t)\)，它们可以被称为解耦坐标，因为它们满足解耦的微分方程，不同于（4.35a-c）。广义振荡器的正交耦合坐标是解耦坐标的线性组合：

\(\begin{bmatrix} x(t) \\ y(t) \end{bmatrix} = \begin{bmatrix} C_1 & C_2 \\ D_1 & D_2 \end{bmatrix} \begin{bmatrix} \zeta(t) \\ \eta(t) \end{bmatrix}, \quad (4.46)\)

其中 \((C_1, C_2)\) 是任意积分常数，\((D_1, D_2)\) 是由与（4.35b, c）兼容性确定的 \(C_1, C_2\) 的函数；因此，解耦坐标 \(\zeta, \eta\) 指定了通常为斜的直线轴。奇异一阶一次微分方程（4.5b）的积分曲线对应于两个相同的正交耦合（4.35a-c）广义振荡器（4.37a, b），它们可以解耦为沿斜（4.46）轴 \((\zeta, \eta)\) 的运动，这两个轴始终不同，因为它们是广义自由振荡器的线性无关特定积分。特征多项式（4.40b）的判别式：

\(\Delta = 4(\lambda^2 - \omega_0^2) = (a + d)^2 - 4(ad - bc) = (a - d)^2 + 4bc, \quad (4.47)\)

与指定主轴的二次型或二项式（4.8c）的（4.47）\(\equiv\)（4.34a）\(\equiv\)（4.11a）相同；也就是说，解耦坐标沿主轴方向。因此出现相同的三种情况：(i)（4.8c）的双重实根对应于接触点（子节 4.1.4）和具有临界阻尼的广义振荡器（子节 4.2.4）；(ii)（4.8c）的两个不同实根对应于（子节 4.1.5）鞍点（子节 4.1.6）或焦点，或节点或单点（子节 4.1.7）以及具有超临界阻尼的广义振荡器（子节 4.2.5）；以及 (iii)（4.8c）的复共轭根对，对应于 [子节 4.1.8（4.1.9）] 未阻尼（亚临界阻尼）广义振荡器（子节 4.2.6）的中心（渐近点）。

## 4.2.4 临界阻尼和双重实根

在问题 80) 的情况 (i) 中，特征多项式（4.48b）的一个实双重根（4.48a）：

0 = \(\Delta = 4(\lambda^2 - \omega_0^2)\);
\(P_2(D) = D^2 + 2\lambda D + \lambda^2 = (D + \lambda)^2\), (4.48a, b)

线性无关的特定积分（2.85a, b）\(\equiv\)（4.49a, b）：

\(\zeta(t) = e^{-\lambda t}\),
\(\eta(t) = t e^{-\lambda t}\), (4.49a, b)

分别满足一阶和二阶微分方程：

0 = \((D + \lambda)\zeta = \dot{\zeta} + \lambda\zeta\),
0 = \((D + \lambda)^2\eta = \ddot{\eta} + 2\lambda\dot{\eta} + \lambda^2\eta\); (4.50a, b)

尽管解耦方程（4.50a, b）的阶数相加为 1 + 2 = 3，但它们是相关的，系统（4.35a-c）的实际阶数仍保持为（4.36）二阶。

将（4.49a, b）代入（4.46）的第一行得到（4.51a）：

\(x(t) = (C_1 + C_2 t)e^{2\lambda t}\), (4.51a)

\(by(t) = \dot{x} - ax = \left[C_2 - (\lambda + a)C_1\right]e^{2\lambda t} - C_2(\lambda + a)te^{2\lambda t}\), (4.51b)

将（4.51a）代入（4.35b）得到（4.51b）。将（4.51b）与（4.46）的第二行进行比较，确定常数：

\(\left[\begin{array}{ c }
D_1 \\
D_2
\end{array}\right] = \frac{1}{b}\left[\begin{array}{ c c }
-\lambda - a & 1 \\
0 & -\lambda - a
\end{array}\right]\left[\begin{array}{ c }
C_1 \\
C_2
\end{array}\right]\). (4.52)

将解耦坐标（4.49a, b）代入（4.51a, b）指定了斜解耦轴 \(\zeta, \eta\) 相对于正交耦合轴 x, y 的方向：

\(\left[\begin{array}{ c }
x(t) \\
y(t)
\end{array}\right] = \frac{1}{b}\left[\begin{array}{ c c }
C_1 b & C_2 b \\
C_2 - C_1(\lambda + a) & -C_2(\lambda + a)
\end{array}\right]\left[\begin{array}{ c }
\zeta(t) \\
\eta(t)
\end{array}\right]\). (4.53)

消去解耦坐标（4.49a, b）之间的参数时间 \(t\) 得到：

\(-\lambda t = \log \zeta : \qquad -\lambda \eta(t) = \zeta(t) \log \{ \zeta(t) \}, \qquad (4.54a, b)\)

积分曲线（4.54b）对应（问题 80）到（4.13c），在（子情况 I）处与主轴 \(\zeta\) 相切于变点接触点（图 4.1a）；这适用于解耦斜坐标（4.49a, b）和耦合正交广义振荡器（4.53），在（4.48a）中具有临界阻尼或在（4.41a, b）中 \(\omega_0 = \lambda\)。

## 4.2.5 超临界阻尼和不同实根

在特征多项式（4.40b）具有不同实根的情况 (ii) 中：

\(\Delta > 0: \quad P_2(D) = (D-r)(D-s), \quad r,s = \frac{a+d \pm \sqrt{\Delta}}{2}, \quad (4.55a, b)\)

特定积分（4.56a, b）：

\(\zeta(t) = e^{rt}, \eta(t) = e^{st}: \quad \dot{\zeta} = r\zeta, \quad \dot{\eta} = s\eta, \quad (4.56a-d)\)

满足解耦的、实的、一阶微分方程（4.56c, d）。将（4.56a, b）代入（4.46）的第一行得到（4.57a）：

\(x(t) = C_1 e^{rt} + C_2 e^{st}, \quad by(t) = \dot{x} - ax = C_1(r-a)e^{rt} + C_2(s-a)e^{st}; \quad (4.57a, b)\)

将（4.57a）代入（4.35b）得到（4.57b）。将（4.57b）与（4.46）的第二行进行比较，确定（4.58a）中的常数 \((D_1, D_2)\)：

\(\begin{bmatrix} D_1 \\ D_2 \end{bmatrix} = \frac{1}{b} \begin{bmatrix} r-a & 0 \\ 0 & s-a \end{bmatrix} \begin{bmatrix} C_1 \\ C_2 \end{bmatrix}, ; \begin{bmatrix} x(t) \\ y(t) \end{bmatrix} = \frac{1}{b} \begin{bmatrix} C_1 b & C_2 b \\ C_1(r-a) & C_2(s-a) \end{bmatrix} \begin{bmatrix} \zeta(t) \\ \eta(t) \end{bmatrix}; \quad (4.58a, b)\)

此外，（4.57a, b) = (4.58b) 指示了斜解耦轴 \((\zeta, \eta)\) 相对于正交耦合轴 \((x, y)\) 的方向。消去（4.56a, b）之间的时间 \(t\)：

\(\zeta(t) = (e^t)^r = (\eta^{1/s})^r = \{ \eta(t) \}^{r/s}, \quad (4.59)\)

指定了斜解耦轴 \(\zeta, \eta\) 中的积分曲线（4.59），对应于正交耦合轴 \(x, y\) 中的（4.23a, b），导致以下四种具有超临界阻尼的耦合广义振荡器的情况：(子情况 II) 如果（4.60a）[(4.61a)] 积分曲线在原点处与 $\eta$ 轴 ($\zeta$ 轴) 相切（4.60a）[(4.61b)]；也就是说，（问题 81）一个 **节点** (Figure 4.1b):

r > s: \lim_{\eta \to 0} \frac{d\zeta}{d\eta} = \lim_{\eta \to 0} \frac{r}{s} [\eta(t)]^{r/s - 1} = 0, \quad (4.60a, b)

s > r: \lim_{\eta \to 0} \frac{d\eta}{d\zeta} = \lim_{\eta \to 0} \frac{s}{r} [\zeta(t)]^{r/s - 1} = 0; \quad (4.61a, b)

(子情况 III) 如果（4.62a）（问题 82）积分曲线是直线（4.62b），以各个方向通过原点；也就是说，一个 **焦点** (Figure 4.1c):

r = 0 \neq s: \zeta(t) = 1 \neq \eta(t); \quad s = 0 \neq r: \eta(t) = 0 \neq \zeta(t); \quad (4.62a, b; 4.63a, b)

(子情况 IV) 如果（4.63a）积分曲线是（4.63b）平行于 $\eta$ 轴的直线，且仅通过原点一次；也就是说（问题 83），一个 **单点** (Figure 4.1d)；(子情况 V) 在所有先前的情况 (II, III, IV) 中，假设 $r, s$ 具有相同的符号 $rs > 0$，而（问题 84）如果它们具有相反符号（4.64d）：

rs < 0: \lim_{\eta \to 0} \zeta = \infty, \quad \lim_{\zeta \to 0} \eta = \infty, \quad \{ \zeta, \eta \} \neq \{0, 0\}, \quad (4.64a-d)

所有积分曲线都有（4.64b, c）作为渐近线 $\zeta, \eta$ 轴，且没有一条通过（4.65d）原点；也就是说，一个 **鞍点** (Figure 4.1e)。

## 4.2.6 亚临界阻尼和复根

在特征多项式具有复共轭根的情况 (iii) 中：

\(\Delta < 0: \quad P_2(D) = (D + \lambda)^2 + \delta^2, \quad \delta = \frac{\sqrt{-\Delta}}{2}, \quad (4.65a-c)\)

特定积分（4.66a, b）：

\zeta, \eta(t) = \exp(-\lambda t \pm i\delta t); \quad \dot{\zeta} = (i\delta - \lambda)\zeta, \quad \dot{\eta} = -(i\delta + \lambda)\eta \quad (4.66a-d)

满足一阶解耦方程，具有复共轭系数（4.66c, d）。可以使用实解耦坐标代替（4.66a, b）：

\(\phi(t) = e^{-\lambda t} \cos(i\delta t), \quad \psi(t) = e^{-\lambda t} \sin(i\delta t). \quad (4.67a, b)\)

