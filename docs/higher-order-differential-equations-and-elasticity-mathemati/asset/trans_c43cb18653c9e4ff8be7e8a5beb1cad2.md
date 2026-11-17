

引入了系数 (6.627c)，在可能发生屈曲时，该系数对于压缩 \( P < 0 \) 为正。特征多项式 (6.627b) 的根为 (6.628a-c)：

```
\( (\vartheta_z)^2 = \frac{m^2\pi^2}{a^2} \pm \frac{m\pi k^2}{a}, \quad \vartheta_{\pm z} = \pm \sqrt{\vartheta_z} = \pm \frac{m\pi}{a} \sqrt{1 \pm \frac{k^2 a}{m\pi}}. \quad (6.628a-c) \)
```

若满足条件 (6.629a)，则根 (6.628a-c) 为两对实数且互异的对称根：

```
\( 0 < \frac{k^2 a}{m\pi} < 1: \qquad -P \le \frac{\pi^2 m^2 E h^2}{12(1-\sigma^2)a^2} \equiv -P_{cr}, \quad (6.629a, b) \)
```

这意味着 (6.629b)：(i) 对于任何拉力 \( P > 0 \) 成立，且 (ii) 将压缩 \( P < 0 \) 限制在临界值 \( P_{cr} \)。在特征多项式 (6.627b) 的两对互异对称实根 (6.628a-c) 的情况 (6.629a, b) 下，板的直接线形状是实指数 (6.627a) 的线性组合，可（子节 1.3.3）用双曲正弦和余弦替换：

```
\( \Phi_m(y) = C_+ \cosh(\vartheta_+ y) + C_- \sinh(\vartheta_+ y) + C'_- \cosh(\vartheta_- y) + C''_- \sinh(\vartheta_- y), \quad (6.630) \)
```

其中常数 \( C_+, C_-, C'_-, C''_- \) 由边界条件确定。

## 6.8.19 板的临界屈曲应力

边界条件 (6.624a-c) 意味着函数 (6.630) 必须是偶函数 (6.631a)，因此 (6.630) 中的双曲正弦被抑制 (6.631b, c)，从而使位移 (6.625b) 变为直接线的位移 (6.631d)：

```
\(\Phi_m(y) = \Phi_m(-y): \quad C_- = 0 = C'_-,\)
\(\zeta_m(x, y) = [C_+ \cosh(\vartheta_+ y) + C'_- \cosh(\vartheta_- y)] \sin\left(\frac{m\pi x}{a}\right). \quad (6.631a-d)\)
```

将 (6.631d) 代入边界条件 (6.624a-c) 得到：

```
\( 0 = \left( \vartheta_z^2 - \frac{m^2 \pi^2 \sigma}{a^2} \right) C_+ \cosh\left(\vartheta_+ \frac{b}{2}\right) + \left( \vartheta_z^2 - \frac{m^2 \pi^2 \sigma}{a^2} \right) C'_- \cosh\left(\vartheta_- \frac{b}{2}\right),\)
\( 0 = \vartheta_+ \left( \vartheta_z^2 - \frac{m^2 \pi^2}{a^2} \right) C_+ \sinh\left(\vartheta_+ \frac{b}{2}\right) + \vartheta_- \left( \vartheta_z^2 - \frac{m^2 \pi^2}{a^2} \right) C'_- \sinh\left(\vartheta_- \frac{b}{2}\right), \quad (6.632a, b) \)
```

即，等价于矩阵方程组：

\(\begin{bmatrix} (\mu_+^2 - \sigma) \cosh(\vartheta_+ \frac{b}{2}) & (\mu_-^2 - \sigma) \cosh(\vartheta_- \frac{b}{2}) \\ \mu_+(\mu_+^2 - 1) \sinh(\vartheta_+ \frac{b}{2}) & \mu_-(\mu_-^2 - 1) \sinh(\vartheta_- \frac{b}{2}) \end{bmatrix} \begin{Bmatrix} C_+ \\ C'_- \end{Bmatrix} = 0,\)

使用参数：

\(\mu_\pm^2 \equiv \left(\frac{\vartheta_\pm a}{m \pi}\right)^2 = 1 \pm \frac{k^2 a}{m \pi} = 1 \pm \sqrt{\frac{12(1-\sigma^2) P a^2}{m^2 \pi^2 h^2 E}}.\)

非平凡解 (6.631d) 要求积分常数不能同时为零 (6.633a)，这意味着 (6.633) 中矩阵的行列式必须为零 (6.633b)：

\((C_+, C'_-) \neq (0, 0): \quad \mu_-(\mu_-^2 - 1)(\mu_+^2 - \sigma) \cosh(\vartheta_+ \frac{b}{2}) \sinh(\vartheta_- \frac{b}{2}) = \mu_+(\mu_+^2 - 1)(\mu_-^2 - \sigma) \cosh(\vartheta_- \frac{b}{2}) \sinh(\vartheta_+ \frac{b}{2}).\)

使用 (6.634b) 得到 (6.636a)，因此条件 (6.635b) 可改写为 (6.636b)：

\(\mu_+^2 - 1 = 1 - \mu_-^2: \quad 0 = \mu_+(\mu_-^2 - \sigma) \tanh(\vartheta_+ \frac{b}{2}) + \mu_-(\mu_+^2 - \sigma) \tanh(\vartheta_- \frac{b}{2}).\)

此外，(6.636a) 或 (6.634a) 蕴含 (6.637a)，这证实了 (6.636b) 为：

\(\mu_+^2 + \mu_-^2 = 2: \quad 0 = \mu_+(\mu_-^2 - \sigma) \tanh\left(\frac{m \pi \mu_+ b}{2a}\right) + \mu_-(2 - \mu_-^2 - \sigma) \tanh\left(\frac{m \pi \mu_- b}{2a}\right) \equiv G(\mu_-).\)

仅是 \(\mu_-\) 的函数 (6.637b)。

由 (6.637b) 得出不等式：

```
\( G(0) = -\sqrt{2}\sigma \tanh \left( \frac{m \pi b}{a \sqrt{2}} \right) \le 0 \le 2 \sqrt{(1 - \sigma) \tanh \left( \frac{m \pi b \sqrt{\sigma}}{2a} \right)} = G \left( \sqrt{\sigma} \right),\)

(6.638)
```

这表明 \( G \) 在 \( \mu_- = 0 \) 和 \( \mu_- = \sqrt{\sigma} \) 处符号相反，因此两者之间必有一个根 (6.639a)：

```
\( 0 \le \mu_-^2 \le \sigma; \quad 2 - \sigma \le \mu_+^2 = 1 + \frac{k^2 a}{m \pi} \le 2,\)

(6.639a, b)
```

关系 (6.637a) 随即蕴含 (6.639b)，即在 \( 2 - \sigma \) 和 2 之间还有另一个根。将 (6.634b) 代入 (6.639a) \(\equiv\) (6.640a)，并由 (6.627c) 得到 (6.640b)：

```
\( 1 - \sigma \le \frac{k^2 a}{m \pi} \le 1; \quad (1 - \sigma)^2 \le -\frac{12(1 - \sigma^2) Pa^2}{m^2 \pi^2 h^2 E} \le 1,\)

(6.640a, b)
```

这表明，边长为 \( x = 0, a \) (\( y = \pm b / 2 \))、在压缩 \( P < 0 \)（自由）下的矩形板（图 6.28b）的屈曲载荷介于以下界限之间：

```
\( -P_b \equiv \frac{m^2 \pi^2 E h^2}{12a^2} \frac{1 - \sigma}{1 + \sigma} \le -P \le \frac{m^2 \pi^2 E h^2}{12(1 - \sigma^2) a^2} = -P_{cr}.\)

(6.641a, b)
```

对于梁（6.642a, b），两个界限重合 (6.642c)，其第 \( m \) 阶模态的临界屈曲载荷为 (6.642d)：

```
\( \sigma = 0, a = L: \quad -P = \frac{\pi^2 E h^3 m^2}{12a^2} = \frac{\pi^2 E I m^2}{L^2} = -T_{3,m},\)

(6.642a-e)
```

这与两端铰支梁的基模 \( m = 1 \) 的 (6.642e) \(\equiv\) (6.221) 结合 (6.39d) 一致。对于板，临界屈曲载荷是 (6.641a) 中的下界。上界 (6.642b) 等同于 (6.629b)，是特征多项式实根 (6.628a-c) 的假设 (6.629a) 的结果，导致直接线的屈曲形状 (6.631d)。若超过上界 (6.641b)，则直接线的形状会改变（子节 6.8.20）。

## 6.8.20 屈曲板直接线的形状

两个受拉支撑边和两个自由边的矩形板（图 6.29b）根据特征多项式 (6.628a–c) 和特征多项式 (6.627b) 的根分为三种情况（表 6.8）：(i) 在拉力情况 I (6.643a) 中，根为两对互异的复共轭根，不发生屈曲 (6.643b)，类似于表 6.7 中连续弹簧支撑梁（子节 6.3.11）的情况 X；(ii) 在弱压缩情况 II (6.629a, b) 中，根为两对互异的实对称根，导致在范围 (6.641a, b) 内的压缩下发生屈曲，直接线形状由 (6.631d) 指定；(iii) 在强压缩情况 III 中，超过 (6.643c) 的上界时总是发生屈曲 (6.643d)：

```
P > 0: \quad \zeta_I(x, y) = 0; \quad -P \ge -P_{cr}; \quad \zeta_{II}(x, y) \neq 0, \quad (6.643a-d)
```

如下所示。若不满足条件 (6.629a) (6.644a)，则超过上界 (6.641b) (6.644b)，且 (6.628c) 意味着特征多项式 (6.627b) 具有一对实对称根 (6.644c, d) 和一对虚共轭根 (6.644e)：

```
k^2 a > m\pi: \quad -P \ge -P_{cr}, \quad \partial_x^2 > 0 > \partial_y^2, \quad \partial_{x\pm} = \pm |\partial_x|, \quad \partial_{y\pm} = \pm j |\partial_y|. \quad (6.644a-e)
```

| 情况 | I | II | III |
| :--- | :--- | :--- | :--- |
| 拉伸类型 | \( P > 0 \) 拉力 | \( -P \le -P_{cr} \) 弱压缩 | \( -P \ge -P_{cr} \) 强压缩 |
| 平方根 | (6.228a–c) 复数 | \( (\partial_x)^2 > 0 \), \( \partial_{x\pm} = \pm |\partial_x| \) | \( \partial_y^2 > 0 > \partial_x^2 \), \( \partial_{x\pm} = \pm |\partial_x| \), \( \partial_{y\pm} = \pm j |\partial_y| \) |
| 条件 | \( k^4 < 0 \) | \( 0 < \frac{k^2 a}{m\pi} < 1 \) | \( \frac{k^2 a}{m\pi} > 1 \) |
| 类型 | 两对互异的复共轭根 | 两对互异的实对称根 | 一对实对称根和一对虚共轭根 |
| 屈曲载荷 | \( x \) (6.643b) | (6.641a, b) | (6.653a, b) |
| 直接线形状 | (6.631d) | | (6.646) |
| | \( k^* = \frac{12(1-\sigma^2)P}{h^2 E}; P_{cr} = -\frac{\pi^2 m' E h^2}{12(1-\sigma^2)a^2} \) | | |

注：在两对相对边分别为固定端和受正应力的矩形板（图 6.29b）情况下，屈曲发生或不发生有三种情况。

