

![](img/2f28ef3b4818de10a3784331b7d186ff_266_0.png)

![](img/2f28ef3b4818de10a3784331b7d186ff_266_1.png)

![](img/2f28ef3b4818de10a3784331b7d186ff_266_2.png)

![](img/2f28ef3b4818de10a3784331b7d186ff_266_3.png)

图 4.33 动力系统奇点的指数是系数向量在系统路径绕原点一周时完成完整旋转的次数（a）；例如，指数或绕数在 (b) 中为 I = 2。奇点集合的指数是各奇点指数之和（c），因为路径可以细分为围绕每个奇点的子路径，所有内部路径相互抵消，因为它们沿相反方向被遍历两次。相对于原点的反演指定了无穷远处的指数（d）。

奇点或平衡点（4.491b）的指数是沿圆（4.491a）积分曲线切向量角度的积分除以 2π：

```
∂D: |z - z0| = r: 2πI ≡ ∫∂D dθ = ∫∂D d [arctan(v/u)] = ∫∂D (u dv - v du) / (u^2 + v^2), (4.491a, b)
```

使用了（II.7124a）：

```
d \left[ \arctan \left( \frac{v}{u} \right) \right] = \frac{d \left( \frac{v}{u} \right)}{1 + \frac{v^2}{u^2}} = \frac{\frac{u}{u} \frac{dv}{du} - \frac{v}{u^2}}{1 + \frac{v^2}{u^2}} = \frac{u dv - v du}{u^2 + v^2}.
(4.491c)
```

指数 I 与绕数重合；即，积分曲线切向量在绕奇点画圆时的转圈数，例如图 4.33b 中的 I = 2。

## 4.9.6 指数或绕数定理

如果一个域中存在多个奇点或平衡点，则它们的指数相互相加，如指数加法定理更精确地所述：自治系统（4.492a）具有一个连续可微的强迫向量场，该向量场在闭简单曲线 \(\partial D\) 上及其内部均不消失（4.492c），除了（4.492b）可能在有限点集 \(z_{\nu i}\) 处。

```
\{ \dot{x}, \dot{y} \} = \{ u, v \} \in C^1(|R^2) : D, \partial D - \sum_{\nu=1}^N z_{\nu} : u^2 + v^2 \neq 0 : \sum_{\nu=1}^N I_\nu = I = \frac{[\theta]}{2\pi}.
(4.492a-d)
```

然后（问题 152）每个点的指数之和等于（4.492d）域的指数，即沿域边界积分曲线切向量角度变化量的 1/2π 倍。仅需对两个奇点证明该定理（图 4.33c）。域由一条连接两条边界并使每侧各留一个奇点的曲线 AB 分割。每个奇点的指数为（4.493a, b）。

```
2\pi I_1 = \int_{ADRA} d\theta; 2\pi I_2 = \int_{ABCA} d\theta: 2\pi (I_1 + I_2) = \int_{ADB} d\theta + \int_{BA} d\theta + \int_{AB} d\theta + \int_{BCA} d\theta,
(4.493a-c)
```

它们的和为（4.493c）。沿 AB 沿相反方向的积分相互抵消（4.494a）：

```
\int_{AB} d\theta = - \int_{BA} d\theta: I_1 + I_2 = \frac{1}{2\pi} \int_{ADBCA} d\theta = \int_{\partial D} d\theta = I,
(4.494a, b)
```

(4.493c) 中其余两个积分加起来等于沿边界的积分（4.494b）。特别是，如果边界是一条闭积分曲线，则指数至少为 1，因为内部至少存在一个奇点或平衡点。前述定理可扩展到无穷远处奇点（小节 4.9.7）处的指数（小节 4.9.8）。

## 4.9.7 无穷远处奇点与反演/立体投影

无穷远处奇点可通过立体投影（第 19.2-19.3 节）或相对于原点（4.495a）对复数（4.489b）≡（4.495b）进行反演（4.495a）得到，蕴含（4.495d-g）：

\(\bar{z} \equiv \frac{1}{z}, \quad z \equiv x + iy = re^{i\phi}, \quad \bar{z} \equiv \bar{x} + i\bar{y} = \bar{r}e^{i\bar{\phi}} :\) (4.495a-c)

\(\bar{x} + i\bar{y} = \frac{1}{x + iy} = \frac{x - iy}{x^2 + y^2} = \frac{x - iy}{r^2}, \quad x + iy = \frac{\bar{x} - i\bar{y}}{\bar{r}^2},\) (4.495d, e)

\(r = |z| = |\bar{z}|^{-1} = \bar{r}^{-1}, \quad \bar{\phi} = \arg(\bar{z}) = -\arg(z) = -\phi.\) (4.495f, g)

这导致直接（4.496a）逆（4.496b）坐标变换（4.496c, d）：

\(\{\bar{x}, \bar{y}\} = \bar{r}^{-2} \{x, -y\}, \quad \{x, y\} = \bar{r}^{-2} \{\bar{x}, -\bar{y}\}, \quad r\bar{r} = 1, \quad \phi + \bar{\phi} = 0,\) (4.496a-d)

相应的直接（4.497a）[逆（4.497b）]变换矩阵：

\(\frac{\partial(\bar{x}, \bar{y})}{\partial(x, y)} = \begin{bmatrix} \frac{\partial \bar{x}}{\partial x} & \frac{\partial \bar{x}}{\partial y} \\ \frac{\partial \bar{y}}{\partial x} & \frac{\partial \bar{y}}{\partial y} \end{bmatrix} = \bar{r}^{-4} \begin{bmatrix} y^2 - x^2 & -2xy \\ 2xy & y^2 - x^2 \end{bmatrix},\) (4.497a)

\(\frac{\partial(x, y)}{\partial(\bar{x}, \bar{y})} = \begin{bmatrix} \frac{\partial x}{\partial \bar{x}} & \frac{\partial x}{\partial \bar{y}} \\ \frac{\partial y}{\partial \bar{x}} & \frac{\partial y}{\partial \bar{y}} \end{bmatrix} = \bar{r}^{-4} \begin{bmatrix} \bar{y}^2 - \bar{x}^2 & -2\bar{x}\bar{y} \\ 2\bar{x}\bar{y} & \bar{y}^2 - \bar{x}^2 \end{bmatrix},\) (4.497b)

例如：

\(\frac{\partial r}{\partial x} = \frac{\partial}{\partial x} \left( (x^2 + y^2)^{1/2} \right) = |x^2 + y^2|^{-1/2} = \frac{x}{r},\) (4.497c)

\(\frac{\partial \bar{x}}{\partial x} = \frac{1}{r^2} - \frac{2x}{r^3} \frac{\partial r}{\partial x} = \frac{r^2 - 2x^2}{r^4} = \frac{y^2 - x^2}{r^4},\) (4.497d)

\(\frac{\partial \bar{x}}{\partial y} = -\frac{2x}{r^3} \frac{\partial r}{\partial y} = -\frac{2xy}{r^4}.\) (4.497e)

坐标变换（4.496a, b）和偏导数（4.497a, b）将自治动力系统（4.1a, b）变换为：

```
\(\dot{\bar{x}} = \frac{d\bar{x}}{dt} = \frac{\partial \bar{x}}{\partial x} \frac{dx}{dt} + \frac{\partial \bar{x}}{\partial y} \frac{dy}{dt} = \frac{(y^2 - x^2)\dot{x} - 2xy\dot{y}}{r^4} = (\bar{y}^2 - \bar{x}^2)u + 2x\bar{y}v, \quad (4.498a)\)
```

```
\(\dot{\bar{y}} \equiv \frac{d\bar{y}}{dt} = \frac{\partial \bar{y}}{\partial x} \frac{dx}{dt} + \frac{\partial \bar{y}}{\partial y} \frac{dy}{dt} = \frac{2xy\dot{x} + (y^2 - x^2)\dot{y}}{r^4} = -2x\bar{y}u + (\bar{y}^2 - \bar{x}^2)v, \quad (4.498b)\)
```

变换为（4.498a, b）≡（4.498c, d）：

```
\(\frac{d\bar{x}}{dt} \equiv (\bar{y}^2 - \bar{x}^2)u + 2x\bar{y}v \equiv \bar{u}, \quad \frac{d\bar{y}}{dt} = -2x\bar{y}u + (\bar{y}^2 - \bar{x}^2)v \equiv \bar{v}. \quad (4.498c, d)\)
```

因此（问题 153）原点处的反演（4.495a-c）通过（4.496a-d; 4.497a, b）将自治动力系统（4.1a, b）变换为无穷远处的（4.498c, d）。

## 4.9.8 无穷远处奇点处的指数与角度

由（4.498c, d）可知，强迫向量在反演（4.495a）≡（4.499a）下的变换如（4.499b）：

```
\(\bar{z} = \frac{1}{z} : \quad \bar{w} = \bar{u} + i\bar{v} = (\bar{y}^2 - \bar{x}^2)(u + iv) + 2xy(v - iu) = [(\bar{y}^2 - \bar{x}^2) - 2i\bar{x}\bar{y}](u + iv) = -(\bar{x} + i\bar{y})^2 w = -\bar{z}^2 w; \quad (4.499a, b)\)
```

使用（4.500a, b）得到（4.500c）：

```
\(w = R e^{i\phi}, \bar{w} = R e^{i\phi}, \bar{R} e^{i\bar{\phi}} = \bar{w} = -\bar{z}^2 w = -\bar{r}^2 e^{2i\bar{\phi}} R e^{i\phi} = \bar{r}^2 R e^{i(\pi + \bar{\phi} + 2\bar{\phi})}, \quad (4.500a-c)\)
```

这规定了角度（4.501b, c）之间的关系，以 \(2\pi\) 的倍数（4.501a）为准：

```
\(\bar{\theta} - \theta = \pi - 2\phi = 2\bar{\phi} - \pi. \quad (4.501a-c)\)
```

两个关系（4.499b）≡（4.502a）[(4.501b) ≡（4.502b)] 可直接从复数形式得到：

```
\(\bar{w} \equiv \frac{d\bar{z}}{dt} = \frac{d}{dt} \left( \frac{1}{z} \right) = -\frac{1}{z^2} \frac{dz}{dt} = -\bar{z}^2 w, \quad (4.502a)\)
```

```
\(\bar{\theta} = \arg(\bar{w}) = \pi - 2\arg(z) + \arg(w) = \pi + \theta - 2\phi. \quad (4.502b)\)
```

绕环路一周时，\(\phi\) 在（4.503a）中变化 \(2\pi\)，\(\overline{\phi}\) 变化 \(-2\pi\)，因为（4.503b）无穷远处的环路沿相反方向描述（4.496d）。由于 \(\theta\) 在（4.503c）中增加 \(\Theta\)，则 \(\overline{\theta}\) 减少（4.503d）：

```
[\phi] = 2\pi = -[\overline{\phi}], \quad [\theta] \equiv \Theta, \quad [\overline{\theta}] = -2\pi; \quad -2\pi\overline{I} - \Theta = -4\pi, \quad (4.503a-e)
```

将（4.503b-d）代入（4.501b）≡（4.502b）得到（4.503e）。因此，无穷远点的指数为（4.504a），其中 \([\theta]\) 是沿平面有限部分中无穷远逆点周围环路的角度 \(\theta\) 的变化量：

```
\overline{\Theta} \equiv [\overline{\theta}] \equiv -2\pi I = \Theta - 4\pi = 2\pi I - 4\pi; \quad 2 = I + \overline{I} = \overline{I} + \sum_{n=1}^N J_n. \quad (4.504a, b)
```

将（4.492d）代入（4.504a）得到（4.504b）绕数定理：包括无穷远点在内的所有奇点处的指数之和（问题 154）为 2（4.504b）。

## 4.9.9 极点及其他奇点处的指数

改变时间符号（4.505a）也会改变强迫向量（4.505b）的符号，从而使其角度增加 \(\pi\)（4.505c）：加上常数（4.505d）不改变角度的变化量（4.505e）也不改变指数（4.505f）：

```
t \rightarrow -t, \quad \{u, v\} \rightarrow \{-u, -v\}, \quad \theta \rightarrow \theta + \pi; \quad t \rightarrow t + t_0: \quad [\theta] \rightarrow [\theta], \quad I \rightarrow I. \quad (4.505a-f)
```

因此，指数无法区分源与汇，也无法区分点与稳定或不稳定平衡。指数的一些典型值（问题 155）：(i-iv) 一个 \(2^N\)- 极点具有指数 \(I = N+1\)，例如四极点 \(N = 2\) 时 \(I = 3\)（图 4.34a），偶极 \(N = 1\) 时 \(I = 2\)（图 4.34b），单极点 \(N = 0\) 时 \(I = 1\)，如源/汇（图 4.34c）和涡旋（图 4.34d）时 \(I = 1\)；(v-vi) 后者对应于中心（图 4.34d），其指数为 \(I = 1\)，如同切点（图 4.34e）和拐点（图 4.34f）；(vii) 螺旋（图 4.34g）也具有单位指数 \(I = 1\)；(viii) 零指数 \(I = 0\) 是普通点（图 4.34h）；(ix) 鞍点（图 4.34i）具有负指数 \(I = -1\)。前述陈述可如下证明：(i) 普通点（图 4.34h）不涉及方向变化，因此指数为零 \(I = 0\)；(ii) 绕鞍点（图 4.34f）一周时，强迫向量沿相反方向，因此为负单位 \(I = -1\)；(iii) 正单位指数 \(I = 1\) 对应于螺旋（图 4.34g）、中心或涡旋（图 4.34d）、拐点（图 4.34f）或切点（图 4.34e）以及源（图 4.34c）或汇的一次完整旋转；(iv) 偶极（图 4.34b）涉及两次旋转，因此指数 \(I = 2\)；(v) 四极点（图 4.34a）有

