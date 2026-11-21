

因此，(4.92b) 的解 (4.98c) 是周期函数 (4.97) 与时间指数 (4.98a) 的乘积。在重合特征值 (4.96a) = (4.99a) 的第二种情况下，可得 (4.99b)：

$$s_+ = s_- = s_0 = \exp(b_0 \tau): \quad x_\pm(t) = \exp(b_0 t) \varphi_\pm(t), \quad (4.99a, b)$$

满足 (4.96b, c) = (4.100a, b)：

$$\varphi_\pm(t + \tau) = e^{-b_0 \tau} e^{-b_0 t} x_\pm(t + \tau) = e^{-b_0 t} x_\pm(t) = \varphi_\pm(t), \quad (4.100a)$$

$$e^{-b_0 t} [x_+(t) + x_-(t)] = \varphi_+(t) + \varphi_-(t); \quad (4.100b)$$

且函数 $\varphi_\pm$ 同样为周期函数。已证明，带有周期系数 (4.91a) 的线性二阶 (4.92a) 常微分方程 (4.91b) 具有（问题 92）解，这些解是周期函数与时间指数 (4.98c) 的乘积，具有不同的 *特征指数* (4.98b)，它们是 (4.94a) 的 *特征值* (4.98a)。如果特征值重合 (4.99a)，则单一特征指数 (4.99a) = (4.101a) 出现在 (4.99b) 中的解 (4.96b, c) = (4.101b, c)：

$$s_+ = s_- = s_0 = \exp(b_0 \tau): \quad x_\pm(t) = e^{b_0 t} \varphi_\pm(t), \quad x_\pm(t) = e^{b_0 t} [\varphi_\pm(t) + \varphi_\mp(t)], \quad (4.101a-c)$$

其中 $\varphi_\pm(t)$ 同样为周期 $\tau$ 的周期函数。

## 4.3.5 稳定性、不稳定性和无差别边界

在前述解中，周期函数是有界的 (4.102a)，这意味着大时下的增长由指数因子决定：

$$|\varphi_\pm(t)| = |\varphi_\pm(t + \tau)| \le M: \quad |x_\pm(t)| \le e^{b t} |\varphi_\pm(t)| \le M |e^{b t}|. \quad (4.102a, b)$$

特征指数可能是复数 (4.94a) = (4.94b)，且只有实部影响指数的模 (4.103b)：

$$b = \alpha + i \beta: \quad |e^{b t}| = |e^{\alpha t}| |e^{i \beta t}| = e^{\alpha t} = \exp[t \text{ Re } b]. \quad (4.103a, b)$$

因此，带有周期系数 (4.91a) 的线性二阶 (4.92a) 微分方程 (4.91b) 若特征指数互异 (4.104a) [相等 (4.105a)]，则具有通积分 (4.104b) [(4.105b)]：

$$b_+ \neq b_-: \quad x(t) = C_+ x_+(t) + C_- x_-(t) = C_+ e^{b_+ t} \varphi_+(t) + C_- e^{b_- t} \varphi_-(t), \quad (4.104a, b)$$

$$b_+ = b_- \equiv b_0: \quad x(t) = C_+ x_+(t) + C_- x_-(t) = e^{b_0 t} [(C_+ + C_-) \varphi_+(t) + C_- \varphi_-(t)], \quad (4.105a, b)$$

其中 \(\varphi_{\pm}(t)\) 为周期 (4.102a) 且周期为 \(\tau\) 的周期函数。大时下的极限：

$$
\text{Re}(b_+) \ge \text{Re}(b_-): \lim_{t \to \infty} |x(t)| = \begin{cases} = \infty & \text{if } \text{Re}(b_+) > 0: \text{不稳定性} \\ \neq 0, \infty & \text{if } \text{Re}(b_+) = 0: \text{无差别,} \\ = 0 & \text{if } \text{Re}(b_+) < 0: \text{稳定性,} \end{cases}
$$
(4.106a-d)

表明实部较大的指数 (4.106a) 决定：(i) 若其为负则稳定 (4.106d)；(ii) 若其为正则不稳定 (4.106b)；(iii) 若其值为零则无差别 (4.106c)。接下来将对无阻尼线性变振荡器（子节 4.3.2）重新考虑这些结果，表明（子节 4.3.6）仅出现情况 (i) 和 (iii)。

## 4.3.6 线性变振荡器的稳定性

前述结果 (4.104a, b; 4.105a, b) 适用于无阻尼 (4.86b) 线性变振荡器，在特征值互异 (4.107a) 的情况下，其两项可用特征值 (4.107b) 写为 (4.107c)：

$$
b_+ \neq b_-: \quad \exp(b_+t)\varphi_+(t) = s_+^{t/\tau}\varphi_+(t), \quad s_+ = \exp(b_+\tau). \quad (4.107a-c)
$$

位移的通积分为 (4.108b) [(4.109b)]，适用于互异 (4.108a) [相等 (4.109a)] 特征值：

$$
s_+ \neq s_-: \quad x(t) = C_+s_+^{t/\tau}\varphi_+(t) + C_-s_-^{t/\tau}\varphi_-(t) = C_+x_+(t) + C_-x_-(t), \quad (4.108a, b)
$$

$$
s_+ = s_- \equiv s_0: \quad x(t) = s_0^{t/\tau} \left[ (C_+ + C_-)\varphi_+(t) + C_-\varphi_-(t) \right] = C_+x_+(t) + C_-x_-(t). \quad (4.109a, b)
$$

由于 \(x_+\) 满足微分方程 (4.86b) \(\equiv\) (4.110a, b)，可得 (4.110c)：

$$
\ddot{x}_+ + \omega^2 x_+ = 0: \quad 0 = x_+\ddot{x}_- - x_-\ddot{x}_+ = \frac{d}{dt}(x_+\dot{x}_- - x_-\dot{x}_+), \quad (4.110a-c)
$$

这意味着 Wronskian (1.40c) 为常数 (4.111a)：

$$
const \equiv E = x_+(t)\dot{x}_-(t) - x_-(t)\dot{x}_+(t) = x_+(t+\tau)\dot{x}_-(t+\tau) - x_-(t+\tau)\dot{x}_+(t+\tau) = s_+s_-E; \quad (4.111a-c)
$$

将 $t$ 替换为 $t + \tau$ 时 Wronskian 不变 (4.111b)，且 (4.95b, c) 推导出 (4.111c)。由 (4.111c) $\equiv$ (4.112a) 可知特征值的乘积为 1：

$s_+ s_- = 1; \quad \{s_+, s_-\} = \{s_+^*, s_-^*\} \quad \text{or} \quad \{s_+, s_-\} = \{s_-^*, s_+^*\}; \quad (4.112a-c)$

此外，由于微分方程 (4.86b) 具有实系数，$x_\pm$ 和 $x_\pm^*$ 均为解，因此两组特征值 $s_+$ 必须与 $s_+^*$ 重合，从而导致 (4.112b) 或 (4.112c)。在第一种情况下，$s_+$ 为实数 (4.113a)，若它们互异，则其中一个大于 1 (4.113b, c)，因此 (4.108b) 在大 $t$ 时发散，导致不稳定：

$s_+ = s_+^*; \quad s_- < 1, \quad s_+ = \frac{1}{s_-} > 1, \quad \lim_{t \to \infty} s_+^{1/t} = \infty, \quad b_+ > 0 > b_-, \quad (4.113a-e)$

对应 (4.107c) 到 (4.113e) $\equiv$ (4.106b)。在第二种情况下，$s_\pm$ 为共轭复数 (4.114a)，因此 (4.112c) 具有单位模 (4.114b, c)，使得 (4.108b) 在大 $t$ 时有限 (4.114d)：

$s_+ = s_+^*; \quad 1 = s_+ s_- = s_+^* s_+ = |s_+|^2 = |s_-|^2, \quad \lim_{t \to \infty} |s_+|^{1/t} = 1, \quad \text{Re}(b_\pm) = 0, \quad (4.114a-e)$

对应 (4.107c) 到无差别 (4.114e) $\equiv$ (4.106c)。在第二种情况下，具有单位模 (4.114b) 的特征值 (4.114a) 可写成形式 (4.114f)，从而得到振荡且有界的解 (4.108b) $\equiv$ (4.114g)：

$s_\pm = \exp(\pm i \psi); \quad x(t) = C_+ \varphi_+(t) \exp(i \psi t / \tau) + C_- \varphi_-(t) \exp(-i \psi t / \tau). \quad (4.114f, g)$

若特征值重合，则由 (4.113a-c) 可知它们均为 1，$s_+ = 1$，且 (4.107c) 意味着 $b_0 = 0$，因此为无差别 (4.106c)。已证明，对于线性无阻尼变振荡器 (4.86b)，位移 (4.108b) (4.109b) 伴随（问题 93）互异（相等）特征值意味着存在两种可能情况：(i) 若特征值或特征指数为实数且互异，则不稳定 (4.113a-c)；(ii) 否则为无差别，即对于共轭复数 (4.114a-e) 或重合特征值或特征指数。特征指数的确定在（子节 4.3.8）中说明，以求得 Mathieu 方程 (4.89) 的精确解（子节 4.3.9），该过程涉及三角级数（子节 4.3.7）。

## 4.3.7 Mathieu (1873) 函数的三角级数展开

Mathieu 方程 (4.89) 的解可采用三角级数形式求取：

\( w(\theta) = \sum_{m=0}^{\infty} A_m \cos(m\theta) + \sum_{m=1}^{\infty} B_m \sin(m\theta), \qquad (4.115) \)

这与傅里叶级数 (II.5.188b) \(\equiv\) (4.115b) 相似，但比傅里叶级数 (II.5.188b) 更一般，因为系数可能不满足系数公式 (II.5.189a, b; II.5.190a, b)。将三角级数 (4.115) 代入 Mathieu 方程 (4.89) 得到：

\( 0 = \sum_{m=0}^{\infty} \left[ (a - m^2) \cos(m\theta) - 2q \cos(m\theta) \cos(2\theta) \right] A_m + \sum_{m=1}^{\infty} \left[ (a - m^2) \sin(m\theta) - 2q \sin(m\theta) \cos(2\theta) \right] B_m . \qquad (4.116) \)

利用恒等式 (II.5.88a) \(\equiv\) (4.117a) 和 (II.5.88c) \(\equiv\) (4.117b)：

\( 2 \cos(m\theta) \cos(2\theta) = \cos[(m+2)\theta] + \cos[(m-2)\theta] , \qquad (4.117a) \)

\( 2 \sin(m\theta) \cos(2\theta) = \sin[(m+2)\theta] + \sin[(m-2)\theta] , \qquad (4.117b) \)

得到：

\( 0 = \sum_{m=-2}^{\infty} \left[ (a - m^2) A_m - q(A_{m+2} + A_{m-2}) \right] \cos(m\theta) + \sum_{m=1}^{\infty} \left[ (a - m^2) B_m - q(B_{m+2} + B_{m-2}) \right] \sin(m\theta) . \qquad (4.118) \)

为了使三角级数消失，所有方括号内的项必须消失，从而得到系数的递推公式。

## 4.3.8 周期为 \(\pi/2\pi\) 的偶/奇 Mathieu 函数

(4.118) 中系数的消失导致四种情况：(i) 余弦（正弦）的系数 \(A_m (B_m)\) 导致关于变量 \(\theta\) 为偶（奇）函数的解；(ii) 系数通过步长为 2 相关联

