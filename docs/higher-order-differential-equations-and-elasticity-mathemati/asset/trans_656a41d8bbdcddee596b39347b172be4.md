
提供热力学导数求值的一般方法：

\frac{\partial(A,B)}{\partial(C,B)} = \frac{\partial A}{\partial C} \frac{\partial B}{\partial B} - \frac{\partial A}{\partial C} \frac{\partial B}{\partial C} = \left(\frac{\partial A}{\partial C}\right)_B .
(5.126)

利用雅可比广义方法（5.124、5.125a、b）计算热力学导数的两个例子是非绝热系数（5.106c）（绝热声速（5.106a）：

\beta = \frac{\partial(p,V)}{\partial(S,V)} = \frac{\partial(p,V)}{\partial(T,V)} \frac{\partial(T,V)}{\partial(S,V)} = \left(\frac{\partial p}{\partial T}\right)_V \left(\frac{\partial T}{\partial S}\right)_V = \frac{T}{C_v} \left(\frac{\partial p}{\partial T}\right)_p ,
(5.127a)

c_s^2 = \frac{\partial(p,S)}{\partial(\rho,S)} = \frac{\partial(p,S)}{\partial(p,T)} \frac{\partial(p,T)}{\partial(\rho,S)}
= \left[ \left(\frac{\partial S}{\partial T}\right)_p / \left(\frac{\partial S}{\partial T}\right)_V \right] \left[ \left(\frac{\partial p}{\partial \rho}\right)_T = \frac{C_p}{C_v} \left(\frac{\partial p}{\partial \rho}\right)_T = \gamma \left(\frac{\partial p}{\partial \rho}\right)_T \right] ,
(5.127b)

其中使用了（5.99b、c）和（5.101a）；表达式（5.127a）[(5.127b)] 是（5.107a-c）[(5.107d-f)] 的替代形式。

## 5.5.24 任意物质与完美/理想气体

因此，状态方程（5.105a）的微分形式（5.105b）的系数涉及绝热声速（5.106a-c）\(\equiv\)（5.107a-c）\(\equiv\)（5.128a）[非绝热系数（5.106d-f）\(\equiv\)（5.128b）]：

c_s^2 = \gamma \left(\frac{\partial p}{\partial \rho}\right)_T , \quad \beta = \frac{T}{C_v} \left(\frac{\partial p}{\partial T}\right)_\rho .
(5.128a, b)

对于完美气体，使用（5.128a；5.111b）或（5.107c；5.111d）[(5.107f；5.117a) 或（5.128b；5.111c)] 将绝热声速（非绝热系数）简化为（5.129a）[(5.129b-d)]：

c_s^2 = \gamma RT , \quad \beta = -(1-\gamma) \frac{T}{V} \frac{\gamma-1}{R} \frac{p}{R} = \frac{p}{C_v} .
(5.129a-d)

对于理想气体（5.115a-c），（5.129a-d）中的系数均为常数，绝热声速（非绝热系数）的平方与温度（压力）成正比。接下来将比较绝热声速和等温声速（子节 5.5.25）。

## 5.5.25 绝热声速和等温声速

绝热（等温）声速是在恒定熵（5.106a）[温度（5.130a）] 下压力对质量密度的导数的平方根：

c_T^2 = \left(\frac{\partial p}{\partial \rho}\right)_T = RT = \frac{p}{\rho} = \frac{c_s^2}{\gamma}, \quad (5.130a-d)

并且：
- (i) 对于完美气体，（5.111b）简化为（5.129a）[5.130b) ≡（5.130c）]，因此它们的比值（5.130d）是绝热指数。*等温声速*（5.130b）类似于谐振子的固有频率（2.54a）≡（5.131a）：

\omega_0^2 = \frac{k}{m}; \quad \omega_0 \leftrightarrow c_s, \quad m \leftrightarrow \rho, \quad k \leftrightarrow p, \quad (5.131a-d)

替换（5.131b）：
- (i) 用质量密度替换质量（5.131c）；
- (ii) 用压力替换弹簧的弹性（5.131d）。

绝热声速（5.130d）将等温声速（5.131a）≡（5.130b）≡（5.130c）乘以绝热指数。声音由压缩和稀疏组成，因此：
- (i) 如果耗散很小或没有耗散，则绝热声速（5.107a-c；5.129a）是合适的，并且伴随相关的温度变化（5.117a-c；5.118a-c）；
- (ii) 如果耗散足够强，能在短于一个周期的时间尺度内平滑温度波动，则等温声速（5.130a-c）更合适。

等温声速由牛顿（1687 年）通过与谐振子（5.131a-d）的类比得到，该类比不需要热力学。绝热声速（泊松，1807 年）涉及传播介质的热力学性质。地球大气层（直到电离层以下）可以用理想双原子气体合理近似（子节 5.5.26）；由于耗散较弱，绝热声速是相关的。

## 5.5.26 海平面处的地球大气

海平面处的地球大气可以用理想气体合理近似，其气体常数（5.111d）将如下计算，从摩尔开始：
- (i) 氮（氧）的摩尔，即阿伏伽德罗常数个原子的质量为（5.132a）[5.132b]：

\{M_N, M_O\} = \{14, 16\} \text{ g mole}^{-1}; \quad (5.132a, b)

- (ii) 空气由约 80%（20%）的双原子氮（氧）组成，导致一摩尔空气的（5.132c）：

M_{air} = 0.8 M_{N_2} + 0.2 M_{O_2} = (0.8 \times 2 \times 14 + 0.2 \times 2 \times 16) g mole^{-1} = 28.8 g mole^{-1}; (5.132c)

- (iii) 将（5.132c）代入（5.111d）确定空气的气体常数：

R_{air} = \frac{8316 g m^2 s^{-2} K^{-1} mole^{-1}}{28.8 g mole^{-1}} = 289 m^2 s^{-2} K^{-1}; (5.132d)

- (iv) 由于空气是双原子气体，绝热指数为（5.123c）\(\equiv\)（5.133a），对于海平面温度（5.133b）：

\gamma = 1.4, \quad T_0 = 15°C = 288 K; \quad c_s = \sqrt{\gamma R T_0} = 341 m s^{-1}, (5.133a-c)

这导出了（5.129a）中的绝热声速（5.133c）。关于非绝热系数，起点是海平面压力（5.134d），它对应于重力场（5.134c）中密度（5.134a）和高度（5.134b）的汞柱重量：

\rho_{Hg} = 13.6 g cm^{-3}, \quad h = 76 cm, \quad g = 981 cm s^{-2}:

p_0 = \rho_{Hg} h g = 1.01 \times 10^6 g cm^{-1} s^{-2} = 1.01 \times 10^5 kg m^{-1} s^{-2}. (5.134a-d)

非等熵系数（5.129c）由以下给出：

\beta = 0.4 \frac{p_0}{R} = 1.4 \times 10^3 kg m^{-1} K. (5.135)

因此，海平面处地球大气中的绝热声速（5.106a-c；5.107a-c；5.128a；5.129a）[非等熵系数（5.106d、e；5.107d、e；5.128b；5.129b-d）] 分别由（5.133c）[(5.135)] 给出。类似的计算可应用于其他高度，以获得热力学性质变化的剖面。

## 5.6 缺少斜率或一个变量的二阶方程

除了一阶微分方程（第 3 章和第 5.1-5.5 节）外，任何阶数的线性常系数（齐次幂系数）高阶微分方程也已被考虑 [第 1.3-1.5 节（1.6-1.8）]。已求解的一阶方程确实包括变系数线性方程和非线性方程。接下来考虑二阶方程（第 5.6 节）。二阶微分方程总可以归约为一阶微分方程（子节 5.6.1），该方程可能更易求解，也可能不更易求解。当二阶微分方程归约为一阶方程导致更容易积分时（例如通过求积），包括缺少：
- (i) 自变量（子节 5.6.2）；
- (ii) 也是斜率（子节 5.6.3）；
- (iii) 而是因变量（子节 5.6.4）。

### 5.6.1 从二阶微分方程归约到一阶微分方程

从一阶微分方程到二阶微分方程（5.136a）：

F(x, y, y', y'') = 0, \quad f(x, y; C_1, C_2) = 0. \quad (5.136a, b)

通用积分涉及（5.136b）两个任意积分常数。例如，质量为 \( m \) 的粒子的一维运动方程，其加速度（5.137b）由（5.137c）引起，力可能取决于时间 \( t \)、位置 \( x \) 和速度（5.137a）：

\dot{x} = \frac{dx}{dt}, \quad \ddot{x} = \frac{d^2x}{dt^2}, \quad m \ddot{x} = G(t, x, \dot{x}); \quad x = x(t; x_0, \dot{x}_0), \quad (5.137a-d)

解给出了给定初始位置 \( x_0 \) 和速度 \( \dot{x}_0 \) 时位置作为时间的函数（5.137d）。曲率 \( y'' \) 必须出现在（5.136a）中；为了使其成为二阶微分方程；该项可以写成（5.138a）的形式：

y'' \equiv \frac{dy'}{dx} = \frac{dy'}{dy} \frac{dy}{dx} = y' \frac{dy'}{dy}, \quad F\left(x, y, y', y' \frac{dy'}{dy}\right) = 0, \quad (5.138a, b)

这表明二阶微分方程（5.136a）的解总可以（标准 CVD）归约为一阶微分方程（5.139a）的解，随后（5.138b）进行求积（5.139b）：

y' = f(x; C_1): \quad y(x; C_1, C_2) = C_2 + \int^x f(\xi; C_1) \, d\xi. \quad (5.139a, b)

后者可能比前者更复杂；任何变系数线性二阶微分方程（3.98a）都可以转换为里卡蒂型非线性一阶微分方程（3.100）。其中一个可能比另一个更容易求解，但这并非显而易见：
- (i) 这种情况确实存在；
- (ii) 两者中哪个更简单。
