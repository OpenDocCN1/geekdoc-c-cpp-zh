

在小斜率的线性近似（6.435a）中，单位法向量简化为（6.435b）：

|∇ζ|^2 = (∂_x ζ)^2 + (∂_y ζ)^2; N = { -∂_x ζ, -∂_y ζ, 1 }, { u_x(z), u_y(z) } = z { N_x, N_y }, (6.435a-c)

而水平或面内位移（6.435c）与到准线的距离以及单位法向量的对应分量成正比（6.435b）：

应变张量的面内分量（6.304c）为（6.436a）：

{ S_xx, S_yy, S_xy } = { ∂_x u_x, ∂_y u_y, 1/2 (∂_y u_x + ∂_x u_y) } = -z { ∂_x ζ, ∂_y ζ, ∂_x ζ ∂_y ζ } = -z { k_x, k_y, τ }, (6.436a-c)

并且：(i) 通过二阶导数（6.436）与位移（6.433c, d）相关；以及 (ii) 对于正应变（剪应变），与到准线的距离以及曲率（6.423a, b）[扭转（6.423c）]成正比。外平面剪应变为零（6.313a, b）=（6.437a, b），外平面正应变（6.313c；6.436a, b）≡（6.437c-f）：

S_xx = 0 = S_yz; S_zz = - σ/(1-σ) (S_xx + S_yy) = σ/(1-σ) (∂_x ζ + ∂_y ζ) = σ/(1-σ) (k_x + k_y) = σ/(1-σ) ∇^2 ζ, (6.437a-f)

与横向位移的拉普拉斯算子（6.432a）成正比，该拉普拉斯算子也出现在面积（6.438a-c）[体积（6.439a-c]变化中：

D_2 ≡ S_xx + S_yy = -z (∂_x ζ + ∂_y ζ) = -z ∇^2 ζ, (6.438a-c)

D_3 = D_2 + S_zz = z (σ/(1-σ) - 1) ∇^2 ζ = -z (1-2σ)/(1-σ) ∇^2 ζ. (6.439a-c)

直接胡克定律（6.306c-e；6.307a-c）应用于（6.436a-b；6.437a-f）规定了零（6.440a-c）和非零（6.440d-f）应力：

0 = T_xx = T_xz = T_yz; T_xy = - E z / (1+σ) ∂_y ζ, (6.440a-d)

{ T_xx, T_yy } = - E z / (1-σ^2) { ∂_x ζ + σ ∂_y ζ, ∂_y ζ + σ ∂_x ζ }. (6.440e, f)

由此得到了（问题252）板的弱线性弯曲的位移向量（6.432a；6.433a–d；6.435a–c）、应变（6.436a–c；6.437a–f）和应力（6.440a–f）张量。

## 6.7.8 弹性能量平衡与法向力的功

单位体积的弹性能量由（II.8.6b）≡（6.441a）给出：

2E_d = \sum_{i,j=1}^3 T_{ij}S_{ij} = \sum_{\alpha,\beta=1}^3 T_{\alpha\beta}S_{\alpha\beta} = T_{xx}S_{xx} + T_{yy}S_{yy} + 2T_{xy}S_{xy}
= \frac{E}{1-\sigma^2} \left[ S_{xx}(S_{xx} + \sigma S_{yy}) + S_{yy}(S_{yy} + \sigma S_{xx}) \right] + \frac{2E}{1+\sigma}(S_{xy})^2
= \frac{E}{1-\sigma^2} \left[ (S_{xx})^2 + (S_{yy})^2 + 2\sigma S_{xx}S_{yy} + 2(1-\sigma)(S_{xy})^2 \right]
= \frac{E}{1-\sigma^2} \left[ (S_{xx} + S_{yy})^2 + 2(1-\sigma) \left[ (S_{yy})^2 - S_{xx}S_{yy} \right] \right],
(6.441a–f)

其中（6.440a–c）仅出现在面内应力和应变（6.441b, c）中，它们与（6.314a–c）相关，导致（6.441d–f）。杆的弱线性弯曲单位体积弹性能量由（问题253）给出：(i) 用面内应变表示的（6.441f）；(ii) 用曲率和扭转（6.436a）表示的（6.442a）；以及 (iii) 用横向位移的二阶导数（6.436b）表示的（6.442c）。

2E_d = \frac{z^2 E}{1-\sigma^2} \left[ (k_x + k_y)^2 + 2(1-\sigma)(\tau^2 - k_x k_y) \right]
= \frac{z^2 E}{1-\sigma^2} \left[ (\partial_x \zeta_x + \partial_y \zeta_y)^2 + 2(1-\sigma) \left[ (\partial_y \zeta_x)^2 - (\partial_x \zeta_y)(\partial_y \zeta_x) \right] \right].
(6.442a, b)

对板厚进行积分（6.412a）得到单位面积弹性能量（6.443a）≡（6.443b）：

2E_d = 2 \int_{-h/2}^{+h/2} E_d dz = \frac{h^3 E}{12(1-\sigma^2)} \left[ (\partial_x \zeta_x + \partial_y \zeta_y)^2 + 2(1-\sigma) \left[ (\partial_x \zeta_y)^2 - (\partial_x \zeta_y)(\partial_y \zeta_x) \right] \right]
= D \left[ (\nabla^2 \zeta)^2 + 2(1-\sigma) \left[ (\partial_x \zeta_y)^2 - (\partial_x \zeta_y)(\partial_y \zeta_x) \right] \right].
(6.443a–c)

其中引入了（6.443c）的抗弯刚度（6.413d）。薄板弱弯曲弹性能量的表达式（6.443b）≡（6.427b）在线性近似（6.423a-c）中一致，表明两种方法的等价性：(i) 从（6.411a-d）到（6.430a-c）的弯曲、耦合、转向和扭转力矩及横向力的平衡（子节6.7.1-6.7.6）；以及 (ii) 与横向挠度相关的应变和应力（子节6.7.7-6.7.8），从（6.432a-e）到（6.443a-c）导出弹性能量。方法(i)到达弹性能量所需时间更长，并直接（子节6.6.7）导出恒定（6.431a）抗弯刚度（6.413c, d）的平衡方程（6.431b-d）。方法(ii)更早到达弹性能量，并通过虚功原理（子节6.7.8）导出：(i-1) 适用于非均匀抗弯刚度的平衡方程（子节6.7.9-6.7.10），以及 (ii-2) 边界条件（子节6.7.11-6.7.12）。

## 6.7.9 虚功原理与弯曲向量

虚功原理（子节II.6.1.2-II.6.1.3；节III.2.2；子节III.4.2.4-III.4.2.7，6.6.2）指出，单位面积外加横向力的功与弹性能量的变化量平衡：

\(\int_D f \delta \zeta dA = \delta W = \delta \bar{E}_{id} = \int_D \bar{E}_{id} dA = \delta \int_D D \left[ \frac{1}{2} (\nabla^2 \zeta)^2 + (1-\sigma) \nabla \cdot C \right] dA,\) (6.444)

其中引入了：(i) 弯曲向量（6.445a）：

\(2C = e_x \left[ (\partial_x \zeta)(\partial_{xy} \zeta) - (\partial_x \zeta)(\partial_{yy} \zeta) \right] + e_y \left[ (\partial_x \zeta)(\partial_{yy} \zeta) - (\partial_y \zeta)(\partial_{xx} \zeta) \right],\) (6.445a)

\(\nabla \cdot C = (\partial_{xy} \zeta)^2 - (\partial_{xx} \zeta)(\partial_{yy} \zeta),\) (6.445b)

其散度（6.445b）等于（6.443c）中方括号内的最后一项。因此，在弱线性弯曲下的弹性板（问题254）具有：(i) 单位体积弹性能密度 \(E_p\)（6.441f）=（6.442b）；(ii) 单位面积弹性能密度 \(\bar{E}_p\)（6.443c），通过（6.443b）将(i)在板厚方向积分得到（6.443a）；以及 (iii) 整个板的总弹性能 \(\bar{E}_t\)（6.444；6.445a），通过对其面积积分指定。（6.444）中弹性能量的变化将产生体积积分和面积积分。面积积分指定板弯曲的一般边界条件（子节6.7.11-6.7.12）。（6.444）中的体积积分影响力平衡（子节6.7.9-6.7.10）。（6.444）右边的变化量为：

\(\int_D f \delta \zeta dA = \int_D D(\nabla^2 \zeta) \delta(\nabla^2 \zeta) dA + \int_D D(1-\sigma) \left[ \delta(\nabla \cdot C) \right] dA,\) (6.447)

其中仅改变板的准线位移 \(\delta \zeta\)，而不改变板的物理性质 \(\delta D = 0 = \delta \sigma\)。

弯曲向量（6.445a）的散度（6.445b）的变化量出现在（6.447）右边的第二项中，并由（6.448a）=（6.448b）给出：

\(\delta(\nabla \cdot C) = 2 (\partial_{xy} \zeta) \delta(\partial_{xy} \zeta) - (\partial_{xx} \zeta) \delta(\partial_{yy} \zeta) - (\partial_{yy} \zeta) \delta(\partial_{xx} \zeta)\)
\(= \partial_x [ (\partial_{xy} \zeta) \partial_y (\delta \zeta) - (\partial_{yy} \zeta) \partial_x (\delta \zeta) ] + \partial_y [ (\partial_{xy} \zeta) \partial_x (\delta \zeta) - (\partial_{xx} \zeta) \partial_y (\delta \zeta) ]\)
\(= \nabla \cdot I ,\)
(6.448a-c)

即，变形向量（6.448d）的散度（6.448c）：

I \equiv e_i [ (\partial_{xy} \zeta) \partial_i (\delta \zeta) - (\partial_{yy} \zeta) \partial_x (\delta \zeta) ] + e_y [ (\partial_{xy} \zeta) \partial_x (\delta \zeta) - (\partial_{xx} \zeta) \partial_y (\delta \zeta) ] ;
(6.448d)

弯曲（6.445a）与变形（6.448b）向量之间的类比（问题255）适用于梯度的替换（6.448f）：

2C \leftrightarrow I: \quad \nabla \zeta = \{ \partial_x \zeta, \partial_y \zeta \} \leftrightarrow \nabla (\delta \zeta) = \{ \partial_x (\delta \zeta), \partial_y (\delta \zeta) \} , \quad (6.448e, f)

保持二阶导数不变。将（6.448c）代入（6.447）得到：

\int_D f \delta \zeta dA = \int_D D(\nabla^2 \zeta) \delta(\nabla^2 \zeta) dA + \int_D D(1 - \sigma) (\nabla \cdot I) dA , \quad (6.449)

涉及变形向量（6.448d）。

## 6.7.10 变形向量与平衡方程

散度的性质（6.450a）等价于（6.450b）：

\nabla \cdot (\lambda B) = \lambda (\nabla \cdot B) + B \cdot \nabla \lambda \quad \Leftrightarrow \quad \partial_i (\lambda B_i) = \lambda \partial_i B_i + B_i \partial_i \lambda , \quad (6.450a, b)

应用于（6.450c, d）它导出（6.450e）：

\lambda = D(\nabla^2 \zeta), \quad B = \nabla (\delta \zeta) : \quad (6.450c, d)

\nabla \cdot [ D(\nabla^2 \zeta) \nabla (\delta \zeta) ] = D(\nabla^2 \zeta) \nabla \cdot [ \nabla (\delta \zeta) ] + \nabla (\delta \zeta) \cdot \nabla [ D(\nabla^2 \zeta) ] ; \quad (6.450e)

