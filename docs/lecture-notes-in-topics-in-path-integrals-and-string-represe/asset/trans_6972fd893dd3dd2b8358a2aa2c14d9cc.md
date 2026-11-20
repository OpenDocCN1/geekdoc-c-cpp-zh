

## 10.5 附录 C

在这个有些“高级微积分”的附录中，我们详细展示了如何借助 L. Schwartz 分布理论，在常速波场中对 $R^3$ 上的标量波方程的经典柯西问题进行求解

$$
\frac{1}{C^2} \frac{\partial^2}{\partial t^2} U(x,t) = \Delta U(x,t) + F(x,t) \quad \in S'(R^3 \times R) \\
U(x,0) = f(x) \in S(R^3) \\
U_t(x,0) = g(x) \in S(R^3). \quad (C-1)
$$

由于傅里叶变换在快速衰减分布空间 $S'(R^3)$ 上是拓扑同构，人们很容易得到波场作为 $S'(R^3)$ 上分布的 $L^1_{loc}(R^3 \times R^+)$ 核。即：

$$
\mathcal{F}_{x \to k}[U(x,t)] := \hat{U}(k,t) \stackrel{S'(R^3)}{=} \hat{U}(k,t) \cos(Ct|k|) + \frac{\hat{g}(k) \sin(Ct|k|)}{C|k|} \\
-C^2 \left\{ \int_0^t \frac{\sin(C|k|(t-t'))}{C|k|} \hat{F}(k,t) \right\}. \quad (C-2)
$$

由于在 $S'(R^3)$ 意义下，我们有傅里叶变换公式

$$
\mathcal{F}^{-1} \left[ \frac{\sin(Ct|k|)}{C|k|} \right] \stackrel{S'(R^3)}{=} \frac{1}{2C|x|} \{ \delta(Ct-|x|) - \delta(Ct+|x|) \} := h_1(|x|,t) \quad (C-3)
$$

$$
\mathcal{F}^{-1}[\cos(Ct|x|)] \stackrel{S'(R^3)}{=} \sqrt{\frac{\pi}{2}} \frac{1}{C \cdot |x|} \frac{d}{dt} \{ \delta(|x|-Ct) - \delta(|x|+Ct) \} := h_2(|x|,t), \quad (C-4)
$$

经过人工忽略方程 (C-3)-(C-4) 中的“外出”部分后，得到通常公式

$$
U(x,t) \stackrel{S'(R^3)}{=} (f(x) * h_2^{ret}(|x|,t)) + (g(x) * h_1^{ret}(|x|,t)) \\
-C^2 \int_0^t dt' (F(x,t') * h_1^{ret}(|x|,t')). \quad (C-5)
$$

请注意，上述方程 (C-5) 中的等式必须在分布意义下理解 $S'(R^3)$（对于每个测试函数 $P(x) \in S(R^3)$ 和固定时间 $t$）。

现在值得指出的是，如果初始数据 \( f(x) \) 和 \( g(x) \) 分别被视为索博列夫空间 \( \mathcal{H}^2(R^3) \) 和 \( \mathcal{H}^1(R) \) 上的元素，则可以为方程 (C-2) 赋予点函数的数学意义。

```
\(\begin{aligned} \tilde{U}(k,t) &= (|k|^2 \hat{f}(k)) \left( \frac{\cos(Ct|k|)}{|k|^2} \right) \\ &+ |k| \hat{g}(k) \left( \frac{\sin(Ct|k|)}{|k|} \right) \\ &- C^2 \left\{ \int_0^t \frac{\sin(C|k|(t-t'))}{|k|^2} (|k| \hat{F}(k,t')) \right\}. \end{aligned}\)
(C-6)
```

现在在 \( L^2(R^3) \) 上，有傅里叶变换逆变换公式

```
\(\left( \mathcal{O}(a) \stackrel{D'(R)}{=} \begin{cases} 1 & \text{if } a \ge 0 \\ 0 & \text{if } a < 0 \end{cases} \right)\)
\(\mathcal{F}^{-1} \left[ \frac{\cos(Ct|k|)}{|k|^2} \right] = \frac{1}{2C|k|} \sqrt{\frac{2}{\pi}} \frac{d}{dt} \left( \frac{|x|+Ct}{2} - \left| \frac{|x|-Ct}{2} \right| \mathcal{O}(|x|-Ct) \right) := j_2(|x|,t)\)
(C-7)
```

```
\(\mathcal{F}^{-1} \left[ \frac{\sin(Ct|k|)}{|k|} \right] = \sqrt{\frac{1}{2\pi}} \frac{1}{C|x|} (1 - \mathcal{O}(|x|-Ct)) := j_1(|x|,t)\)
(C-8)
```

由此，我们得到了波场在 \( L^2(R^3) \) 上的解

```
\(\begin{aligned} U(x,t) \stackrel{L^2(R^3)}{=} & \int j_2(|x-x'|,t) \Delta f(x') d^3x' \\ &+ \int_{-\infty}^{\infty} j_1(|x-x'|,t) ((-\Delta)^{1/2} g)(x') d^3x' \\ &- C^2 \left\{ \int_0^t j_1(|x-x'|,t') ((-\Delta)^{1/2} H)(x',t') d^3x' dt' \right\}. \end{aligned}\)
(C-9)
```

请注意，如果 \( g(x) \in \mathcal{H}^2(R^3) \)，则可得到一个完整的 \( L^2(R^3) \) 解，因为现在

```
\(\mathcal{F}^{-1} \left[ \frac{\sin(Ct|k|)}{|k|^2} \right] = \sqrt{\frac{2}{\pi}} \frac{1}{C|x|} \left[ \frac{|x|+Ct}{2} - \left| \frac{|x|-Ct}{2} \right| \mathcal{O}(|x|-Ct) \right].\)
(C-10)
```

关于初始数据和输出在连续函数空间上的情况，请参见第二参考文献 [2] 中的球形平均法。

## 10.6 附录 D：因果传播子——迟相势

在这个简短的附录中，我们将从我们提出的路径积分表示方程 (9) 推导 \( R^3 \) 中的因果迟相势。

我们有如下方程链：

\(\begin{aligned} \tilde{G}(x, y, s) \\ &= \int_0^\infty \left\{ \int_{\mathcal{X}(0)=y}^{\mathcal{X}(\zeta)=x} D^d[X(\sigma)] \exp \left( -\frac{1}{2C_0^2} \int_0^\zeta \left(\frac{d\sigma}{d\sigma}\right)^2 d\sigma \right) \right. \\ &\quad \left. \times \exp \left( -S^2[\zeta] \right) \right\} d\zeta \\ &= \int_0^\infty \overbrace{\left( \frac{1}{2\pi C_0^2 \zeta} \right)^{3/2} \exp \left( -\frac{1}{2C_0^2 \zeta} (x-y)^2 \right) e^{-s\zeta^2}}^{:=\tilde{G}_s(x,y,s)} d\zeta \\ &= \left( \frac{1}{2\pi C_0^2} \right)^{3/2} \int_0^\infty \left\{ \zeta^{-3/2} e^{-s\zeta} e^{-\frac{1}{4C_0^2}} \right\} d\zeta \\ &= \frac{1}{(2\pi)^{3/2}} \cdot \frac{1}{(C_0)^3} \times \left\{ 2 \left( \frac{(x-y)^2}{2C_0^2 S^2} \right)^{-1/4} K_{-1/2} \left( 2 \sqrt{\frac{(x-y)^2}{2C_0^2} S^2} \right) \right\} \\ &= \frac{1}{(2\pi)^{3/2}} \cdot \frac{1}{C_0} \cdot \frac{1}{\sqrt{2\pi}} \cdot \frac{1}{|x-y|} \exp \left( \frac{-\sqrt{2}|x-y|S}{C_0} \right). \end{aligned}\)

由于上述逆拉普拉斯变换在 \( D'(R^+) \) 感义下成立

\(\mathcal{L}_{s \to t}^{-1}\{e^{-as}\} = \delta(t - a).\) (D-2)

我们得到主文中波方程 eq(6) 的最终迟相势

\(G(x, y, t) = \mathcal{L}_{s \to t}^{-1}(\tilde{G}(x, y, s)) = \frac{\delta(ct - |x - y|\sqrt{2})}{2\pi C_0|x - y|}.\) (D-3)

对于通常情况下的方程 (60)，其中纯拉普拉斯算子 \(( +\frac{1}{2}\Delta \rightarrow +\Delta )\)，人们得到最初由 Linard-Wiechert 导出的通常结果

\(\tilde{G}_s(x, y, \zeta) = \left(\frac{1}{2}\right)^{3/2} \left(\frac{1}{2\pi C_0^2}\right)^{3/2} \exp \left( -\frac{(x-y)^2}{4C_0^2} \right).\) (D-4)

\(G_{ret}(x, y, t) = \frac{\delta(C_0t - |x - y|)}{4\pi C_0|x - y|}\) (D-5)

## 10.7 附录 E：因果传播子——阻尼情况

让我们在波方程初值问题中考虑阻尼项的存在。即

```
\begin{cases} \frac{1}{c^2(x,t)} U_{tt} = \frac{1}{2} \Delta U - \nu U_t + F \\ U(x,0) = f(x) \in C_0(R^3) \\ U_t(x,0) = g(x) \in C_0(R^3). \end{cases}
```

这里 \(\nu \in R^+\) 表示阻尼常数。

通过与本说明中先前研究相同的程序，我们得到问题格林函数的固有时表示

```
\tilde{G}(x,y,s) = \left( \frac{1}{2\pi C_0^2} \right)^{3/2} \left\{ \int_0^\infty \zeta^{-3/2} \times \exp[-\zeta(s^2 + \nu s C_0^2)] \right. \times \exp \left( \frac{1}{\epsilon} \left( \frac{(|x-y|^2)}{2C_0^2} \right) \right) = \frac{1}{(2\pi)^{3/2}} \cdot \frac{1}{C_0^3} \times \left. 2 \left( \frac{|x-y|^2}{2C_0^2(x^2 + \nu s C_0^2)} \right)^{-1/4} \times K_{-1/2} \left[ \frac{\sqrt{2}}{C_0} |x-y|(s^2 + \nu C_0^2 s)^{1/2} \right] \right\}
```

通过注意 L. Schwartz 分布拉普拉斯变换结果

```
\mathcal{L}^{-1} \left[ e^{-a\sqrt{s^2+b^2}} \frac{D'(k^t)}{e} \right] e^{-\frac{1}{2}t} \left( -\frac{d}{da} \left( I_0 \left( \frac{b}{\sqrt{t^2-a^2}} \mathcal{O}(t-a) \right) \right) \right)
```

我们得到常介质波传播阻尼情况下因果格林函数的最终表达式

```
\tilde{G}(x,y,t) = \frac{A}{|x-y|} e^{-\frac{c^2\zeta}{4}} \left\{ \frac{d}{da} \left[ I_0 \left( \nu C_0^2 \sqrt{t^2-a^2} \right] \mathcal{O}(t-a) \right\}
```

这里常数 \(A\) 明确给出为

```
A = \left( \frac{1}{(2\pi)^{3/2}} \right) \left( \sqrt{\frac{\pi}{2}} \right) \left( \frac{2^{-\frac{1}{4}}}{C_0^2} \right)
```

## 10.8 参考文献

- 1. Barry Simon, Functional Integration and Quantum Physics, Academic Press, (1979).
  - M. Reed & B. Simon, Methods of Modern Mathematical Physics, Vol II, Academic Press, (1980).
  - Ya. A. Butko, M. Grothous and O. G. Smolyanov, Lagrangian Feynman formulae for second order parabolic equations in bounded and unbounded domains: Inf. Dim. Anal. Quant. Probability, Rel. Top V. 13, No 3, 377-392, (2010).

- 2. Luiz C.L. Botelho, Random Oper. Stoch. Equ 18, 301-325, (2010).
  - Lecture Notes in Applied Differential Equations of Mathematical Physics, World Scientific, (2008).

- 3. L.S. Schulman, Techniques and Applications of Path Integration, A. Wiley, Interscience, (1981).
  - R.B. Scholtmann, Geophysics. J. Int., 353-363, (1999).

- 4. Luiz C.L. Botelho, Int. J. Theor. Phys. 49, 1396-1404 (2010).
  - Methods of Bosonic Path Integrals Representations, Random Systems in Classical Physics, (2006).

- 5. Luiz C.L. Botelho, Physical Review 49E (2), R1003-R1004, (1994).
  - Mod. Phys. Lett B13 (11), 363-370, (1999).
  - J. Phys. A, Math Ycn 34 (12), L131-L137, (2001).
  - Mod. Phys. Lett 16B (21), 793-806, (2002).

- 6. Luiz C.L. Botelho, Modern Physics Letters 14B, No 3, 73-78, (2001).

- 7. Eugene Wony and Bruce Hajek, Stochastic Processes in Engineering Systems, Springer-Verlag, (1985).
  - Zeev Schuss, Theory and Applications of Stochastic Differential Equations, Wiley Series in Probability and Mathematical Statistics, John Wiley & Sons, New York, USA, (1980).

