

外平面应变 (6.690d) ≡ (6.691a) 指定外平面位移 (6.662b)：

$$\partial_z u_z = S_{zz} = -\frac{2 A^2 \sigma}{(a^2 - b^2)^2} (x^2 + y^2) : u_z(x, y, z) = -2 A^2 \sigma z \frac{x^2 + y^2}{(a^2 - b^2)^2}.$$ (6.691a, b)

横向位移 (6.684a) 和面内应变 (6.690a–c) 通过 (6.66a–c) 得到 (6.692a–c)：

$$A^{-2} \partial_z u_z = -2 \frac{x^2}{a^4} + A^{-2} S_{zz} = -2 \frac{x^2}{a^4} + 2 \frac{x^2 - y^2}{(a^2 - b^2)^2} \sigma,$$ (6.692a)

$$A^{-2} \partial_y u_y = -2 \frac{y^2}{b^4} + A^{-2} S_{yy} = -2 \frac{y^2}{b^4} + 2 \frac{y^2 - x^2}{(a^2 - b^2)^2} \sigma,$$ (6.692b)

$$A^{-2} (\partial_x u_y + \partial_y u_x) = -4 \frac{xy}{a^2 b^2} + 2 A^{-2} S_{xy} = -4 \frac{xy}{a^2 b^2} - 8(1+\sigma) \frac{xy}{(a^2 - b^2)^2}.$$ (6.692c)

面内位移的导数由 (6.692a–c) 指定，误差为一个旋转 (6.693a)，将其代入 (6.692c) 得到 (6.693c, d)：

$$\partial_x u_y - \partial_y u_x = 2\Omega : B \equiv \frac{1}{a^2 b^2} + \frac{2(1+\sigma)}{(a^2 - b^2)} : \{ \partial_x u_y, \partial_y u_x \} = -2 B A^2 xy \pm \Omega,$$ (6.693a–d)

涉及常数 (6.693b)。因此，面内笛卡尔坐标下两个面内位移分量的四个空间导数 (6.692a, b; 6.693c, d) 指定了精确微分。

$$du_x = (\partial_x u_x) dx + (\partial_y u_x) dy = 2A^2 \left[ \left\{ \frac{x^2 - y^2 \sigma}{(a^2 - b^2)^2} - \frac{x^2}{a^4} \right\} dx - B x y dy \right] - \Omega dx,$$ (6.694a)

$$du_y = (\partial_x u_y) dx + (\partial_y u_y) dy = 2A^2 \left[ \left\{ \frac{y^2 - x^2 \sigma}{(a^2 - b^2)^2} - \frac{y^2}{b^4} \right\} dy - B x y dx \right] + \Omega dy.$$ (6.694b)

假设均匀旋转 (6.695a)，对 (6.694a, b) 积分可得到面内位移，误差为一个加常数：

$$\Omega = const: \quad u_x(x,y) = \frac{A^2 x}{3} \left[ \frac{2x^2 - 6y^2 \sigma}{(a^2 - b^2)} \frac{2x^2}{a^4} - 3B y^2 \right] - \Omega x,$$

$$u_y(x,y) = \frac{A^2 y}{3} \left[ \frac{2y^2 - 6x^2 \sigma}{(a^2 - b^2)} \frac{2y^2}{b^4} - 3B x^2 \right] - \Omega y.$$

(6.695a-c)

已证明 (问题 328)，各向同性弹性板强弯曲的非线性耦合方程 (6.656; 6.657) 对于半轴为 (a, b) 的非圆 (6.688a) 椭圆板成立，具体为：

- (i) 横向位移 (6.684a, b);
- (ii) 常数旋转 (6.695a) 情况下的面内位移 (6.689b, c);
- (iii-iv) 应力函数 (6.688c) 和非零应力 (6.689b);
- (v) 与横向和面内位移相关的非零总应变 (6.690a-d).

接下来将考虑与这些结果对应的边界条件和近似阶数（子节 6.9.6）（子节 6.9.7）。

### 6.9.7 坡度、应力偶和转动力矩

半轴为 (a, b) 的椭圆板边界 (6.696a) 处，位移 (6.684a) ≡ (6.696b) 消失：

$$0 = \Phi(x,y) = \frac{x^2}{a^2} + \frac{y^2}{b^2} - 1 = - \frac{\zeta(x,y)}{A}: \quad \{ \partial_x \Phi, \partial_y \Phi \} = 2 \left\{ \frac{x}{a^2}, \frac{y}{b^2} \right\},$$

(6.696a-c)

二维梯度 (6.696c) 指定单位法向量：

$$\{ n_x, n_y \} = \frac{\nabla \Phi}{|\nabla \Phi|} = C \left[ \frac{x}{a^2}, \frac{y}{b^2} \right], \quad C = \left| \frac{x^2}{a^4} + \frac{y^2}{b^4} \right|^{-1/2}.$$

(6.697a-c)

横向位移的法向导数也可按以下方式计算：

$$\partial_n \zeta = n \cdot \nabla \zeta = n_x \partial_x \zeta + n_y \partial_y \zeta = -2AC \left( \frac{x^2}{a^4} + \frac{y^2}{b^4} \right) = - \frac{2A}{C} = -2A \left| \frac{x^2}{a^4} + \frac{y^2}{b^4} \right|^{1/2},$$

(6.698a)

$$\partial_n \zeta = n \cdot \nabla \zeta = -A \nabla \Phi \cdot \frac{\nabla \Phi}{|\nabla \Phi|} = -A |\nabla \Phi| = -2A \left| \frac{x^2}{a^4} + \frac{y^2}{b^4} \right|^{1/2};$$

(6.698b)

由于 (6.698a) ≡ (6.698b) 在 (6.696a) 处不为零，因此板不是夹紧的。使用 (6.685b)，应力偶 (6.422a–c; 6.423a–c) 由以下给出：

$$\left\{ M_{rs}, M_{ty}, M_z \right\} = 2AD \left[ \frac{1}{a^2} + \frac{\sigma}{b^2} \quad \frac{1}{b^2} + \frac{\sigma}{a^2} \quad 0 \right],$$ (6.699)

由此 (6.697a) 得到边界法向应力偶：

$$M_n = M \cdot n = M_x n_x + M_y n_y = 2ACD \left( \frac{x}{a} + \frac{y}{b} + \sigma \frac{x+y}{a^2 b^2} \right),$$ (6.700a–c)

在 (6.696a) 处该值不为零，因此板既非支撑、也非铰接、也非自由。

横向位移的常数拉普拉斯算子 (6.685c) 意味着转动力矩 (6.430a) 为零 (6.6701a)，因此边界法向增强转动力矩 (6.682c) 简化为第二项 (6.701b)：

$$N = D \nabla (\nabla^2 \zeta) = 0; \quad h^{-1} \bar{N}_n = T \cdot \nabla \zeta = T_s \partial_s \zeta + T_t \partial_t \zeta,$$ (6.701a, b)

并涉及应力向量。从应力 (6.689b) 和外向单位法向量 (6.697a, b) 可得 (6.368a) 应力向量的笛卡尔分量：

$$T_x = T_{xx} n_x + T_{xy} n_y = \frac{2EA^2 C}{(a^2 - b^2)^2} \left( \frac{x^2}{a^2} - \frac{2xy}{b^2} \right),$$ (6.702a)

$$T_y = T_{yx} n_x + T_{yy} n_y = \frac{2EA^2 C}{(a^2 - b^2)^2} \left( \frac{y^2}{b^2} - \frac{2x^2 y}{a^2} \right).$$ (6.702b)

面内应力向量 (6.702a, b) 在横向位移梯度 (6.685a) 上的投影指定了 (6.703) 边界法向增强转动力矩的分量：

$$h^{-1} \bar{N}_n = \frac{4EA^2 C}{(a^2 - b^2)^2} \left( \frac{x^4}{a} + \frac{y^4}{b} - \frac{4x^2 y^2}{a^2 b^2} \right) = \frac{4EA^2 C}{(a^2 - b^2)^2} \left[ \left( \frac{x^2}{a} - \frac{y^2}{b} \right)^2 - \frac{2x^2 y^2}{a^2 b^2} \right]$$

$$= - \frac{4EA^2 C}{(a^2 - b^2)^2} \left( \frac{x^2}{a} - \frac{y^2}{b} - \frac{xy \sqrt{2}}{ab} \right) \left( \frac{x^2}{a} - \frac{y^2}{b} + \frac{xy \sqrt{2}}{ab} \right),$$ (6.703)

该值非零但很小 \(O(A^2)\)，因此近似满足自由边界条件之一 (6.683g)。

假设板的横向位移 (6.684a) ≡ (6.402a) 如同膜一样，会导致 (问题 329) 在椭圆边界 (6.696a) 处出现：

- (i) 精确零横向位移 (6.696b);
- (ii–iii) 零转动力矩 (6.701a) 和小量 [O(A^2)] 增强转动力矩 (6.703);
- (iv–v) 一阶 O(A) 法向坡度 (6.698a, b) 和应力偶 (6.700a–c).

因此，在一般边界条件中：(iii) 对于夹紧板和 (6.683b, c) [铰接板 (6.683d, e)]，第一个条件由零满足，第二个条件为 O(A)，表明最低阶未满足；(iii) 对于自由边界 (6.683f, g)，第一个条件为 O(A)，第二个条件为 O(A^2)，同样最低阶未满足。在 (6.683a–g) 的五个不同边界条件中：

- (a) 仅零位移 (6.685a) ≡ (6.683c) 精确满足 (6.696b);
- (b) 增强转动力矩 (6.683g) 不为零 (6.703) 但很小 O(A^4);
- (c) 然而数学条件 (a) 和 (b) 在物理上不兼容。

位移 (6.684a, b) = (6.403a) 适用于无刚度的膜，不能期望将其推广到具有刚度的受力板的弯曲。这是一个风险示例：先验选择的横向位移（或应力函数）虽满足耦合非线性微分方程 (6.656; 6.657)，但可能无法满足一组自洽的边界条件 (6.683a–g)；边界条件中 O(A) 的误差表明，严格来说该“解”是不自洽的，或“最好”只能被视为低阶近似、数量级估计或尺度定律。为先验保证满足耦合微分方程 (6.656; 6.657) 和任意近似阶数下自洽的边界条件集 (6.683a–g)，必须使用扰动展开（子节 6.9.8），例如具有径向对称性（子节 6.9.9）。如果单位面积横向力和面内应力是半径的多项式（子节 6.9.10），则可对所有阶数获得精确解析解（子节 6.9.11）。一个示例是重圆板在均匀压缩（子节 6.9.13）下，在其夹紧边缘（子节 6.9.14）处，弯曲与拉伸的非线性耦合（子节 6.9.9）在最低非线阶（子节 6.9.12）的情况，具体指定：

- (i) 应力函数、应力、应变和面内位移（子节 6.9.15）;
- (ii) 横向位移、坡度、应力偶和转动力矩（子节 6.9.16）.

因此，对厚板强屈曲的一种先验暂定（假设（子节 6.9.17））方法与（无）边界条件不一致风险和低（高）近似阶数进行了比较，以椭圆（圆）板为例 [子节 6.9.6–6.9.7 (6.9.8–6.9.17)]。

### 6.9.8 横向位移和应力函数的扰动展开

横向位移 (6.704a) [应力函数 (6.704b)] 的扰动展开：

$${\zeta, \Theta} = \epsilon {\zeta_1, \Theta_1} + \epsilon^2 {\zeta_2, \Theta_2} + ... + \epsilon^n {\zeta_n, \Theta_n} + ....$$ (6.704a, b)

