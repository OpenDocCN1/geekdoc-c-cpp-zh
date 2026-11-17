

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_154_0.png)

图 6.4 位移弹簧可用于抑制屈曲；也就是说，通过将其例如放置在悬臂（固定和/或铰支）梁的端部（d）[中部（a、b、c）]来增加临界屈曲载荷。

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_154_1.png)

图 6.5 通过相对于图 6.4 反转弹簧的位置，可促进梁的屈曲，即降低临界屈曲载荷。

or clamped-pinned [子节 6.2.5 (6.2.10)] beams. The relation between the resilience of the translational (rotary) spring and the critical buckling load is obtained (subsection 6.2.11) in all eight cases; it is analyzed in more detail for the cantilever beam (subsection 6.2.12): (i) starting with all the buckling modes in the absence of springs (subsection 6.2.13); (ii) proceeding to consider the effects of springs by analytical methods (subsection 6.2.14); then (iii) alternative graphical methods are presented for rotary (translational) springs [subsection 6.2.15 (6.2.16)]. These results apply to buckling modes of all orders (subsection 6.2.17), beyond the lowest critical buckling load.

或铰支-固定 [子节 6.2.5 (6.2.10)] 梁。位移（转动）弹簧的弹性系数与临界屈曲载荷之间的关系在所有八种情况下均已求得（子节 6.2.11）；对于悬臂梁（子节 6.2.12）进行了更详细的分析：（i）从无弹簧情况下的所有屈曲模态入手（子节 6.2.13）；（ii）接着通过解析方法考虑弹簧的影响（子节 6.2.14）；（iii）然后为转动（位移）弹簧提出了替代图解方法 [子节 6.2.15 (6.2.16)]。这些结果适用于所有阶数的屈曲模态（子节 6.2.17），而不仅限于最低临界屈曲载荷。

### 6.2.1 位移弹簧的弹性系数参数

A translational spring with translational resilience k exerts a force proportional to the displacement (6.116) and if placed at the tip or free end balances the transverse force given by (6.15d) for the linear deflection of a uniform beam:

具有位移弹性系数 k 的位移弹簧对位移产生与其成正比的力（6.116），若放置在端部或自由端，则可平衡均匀梁线性挠度所给出的横向力（6.15d）：

```
$k \zeta(L) = EI \zeta'''(L) - T \zeta'(L). \quad (6.116)$
```

The ratio to the constant (6.10b) beam stiffness of minus the constant (6.10a) compressive tension (the resilience of the linear spring) defines the square of the buckling parameter (6.10c) [cube of the translational resilience parameter (6.117a)], both with the dimensions of inverse length:

（6.10a）压缩张力的负值与（6.10b）梁刚度常数之比，定义了屈曲参数（6.10c）的平方 [位移弹性系数参数（6.117a）的立方]，两者均具有逆长度的量纲：

```
$q^3 \equiv \frac{k}{EI} : \quad \zeta'''(L) + p^2 \zeta'(L) = q^3 \zeta(L). \quad (6.117a, b)$
```

The boundary condition (6.116) balancing (problem 194) the restoring force of a linear spring of resilience k against the linear transverse force of a uniform beam under tension (problem 194), can be written (6.117b), in terms of the buckling (6.10c) and resilience (6.117a) parameters, both with dimensions of inverse length.

边界条件（6.116）平衡（问题 194）中弹性系数为 k 的线性弹簧的恢复力与受拉均匀梁的线性横向力（问题 194），可以用屈曲（6.10c）和弹性系数（6.117a）参数表示为（6.117b），两者均具有逆长度的量纲。

### 6.2.2 端部带有位移弹簧的悬臂梁

The boundary conditions coincide with those for a cantilever beam with a free end (6.63a-c) = (6.118a-c) except that the transverse force, instead of being zero (6.63d), is balanced by the restoring force of the translational spring (6.117b) = (6.118d):

边界条件与自由端悬臂梁的边界条件（6.63a-c）=（6.118a-c）一致，区别在于横向力不再为零（6.63d），而是由位移弹簧的恢复力（6.117b）=（6.118d）平衡：

```
$\zeta_4(0) = 0 = \zeta_4'(0), \quad \zeta_4''(L) = 0, \quad \zeta_4'''(L) + p^2 \zeta_4'(L) = q^3 \zeta_4(L). \quad (6.118a-d)$
```

The clamping boundary conditions at the base (6.118a, b) lead (6.18) to the linear transverse displacement (6.27c), to which are applied the boundary conditions (6.118c, d) at the tip, leading to:

基座处的固定端边界条件（6.118a, b）通过（6.18）导出线性横向位移（6.27c），再对其施加端部边界条件（6.118c, d），得到：

```
\left[ \begin{array}{ c c } \cos(pL) & \sin(pL) \\ q^3[1-\cos(pL)] & -p^3+q^3[pL-\sin(pL)] \end{array} \right] \left[ \begin{array}{ c } C \\ D \end{array} \right] = 0. \quad (6.119)
```

A non-trivial solution (6.29c) requires that (A, D) do not vanish simultaneously, and implies that the determinant of the matrix vanishes, leading to:

非平凡解（6.29c）要求 (A, D) 不同时为零，这意味着矩阵的行列式为零，从而得到：

```
p^3 \cos(pL)=q^3\left[pL \cos(pL)-\sin(pL)\right]; \quad (6.120)
```

this is the relation T(k) between the critical buckling load (6.10c) and the resilience of the spring (6.117a).

这就是临界屈曲载荷（6.10c）与弹簧弹性系数（6.117a）之间的关系 T(k)。

The absence of a spring (6.121a) simplifies (6.120) to (6.121b) whose smallest root is (6.121c):

无弹簧情况（6.121a）将（6.120）简化为（6.121b），其最小根为（6.121c）：

```
q=0: \quad \cos(pL)=0, \quad pL=\frac{\pi}{2}, \quad T_1(0)=-\frac{\pi^2}{4} \frac{EI}{L^2}, \quad (6.121a-d)
```

and specifies the critical buckling load (6.121d) in agreement with (6.65d). The critical buckling load (6.121d) is modified by the presence of the spring because (6.121c) is not a root of (6.120) if q != 0. In the presence of the spring, the critical buckling load is given by (6.120) = (6.122):

并规定了临界屈曲载荷（6.121d），与（6.65d）一致。由于弹簧的存在，临界屈曲载荷（6.121d）发生了修改，因为当 q != 0 时，（6.121c）不是（6.120）的根。在有弹簧的情况下，临界屈曲载荷由（6.120）=（6.122）给出：

```
p^3=q^3 \left[pL-\tan(pL)\right]. \quad (6.122)
```

The critical buckling load (6.121d) is increased (6.123b) by a factor of four to that of a pinned beam (6.123a) = (6.39c) corresponding to (6.10c) to (6.123c):

临界屈曲载荷（6.121d）按（6.123b）增加了四倍，达到铰支梁（6.123a）=（6.39c）对应（6.10c）至（6.123c）的值：

```
T_1(k_x)=-\frac{\pi^2 EI}{L^2}=4T_1(0): \quad pL=\pi; \quad q^3=\frac{p^3}{L}=\frac{\pi^2}{L^3}, \quad k_x=\frac{\pi^2 EI}{L^3}, \quad (6.123a-e)
```

(6.123c) corresponds (6.122) to (6.123d) the spring resilience (6.117a) given by (6.123e); that is, positive because the spring opposes bending. Conversely, the critical buckling load (6.121d) is reduced (6.124a) by a quarter to (6.124b) for (6.124c):

（6.123c）对应（6.122）到（6.123d）中由（6.123e）给出的弹簧弹性系数（6.117a）；即为正值，因为弹簧抵抗弯曲。反之，临界屈曲载荷（6.121d）按（6.124a）减小四分之一至（6.124b），适用于（6.124c）：

```
T_4(k_x)=-\frac{\pi^2 EI}{16L^2}=\frac{T_4(0)}{4}; \quad pL=\frac{\pi}{4}, \quad (6.124a-c)
```

$q^3 = \frac{p^3}{pL-1} = \frac{1}{16L^3} \cdot \frac{\pi^3}{\pi-4}, \quad k_b = -\frac{\pi^3 EI}{16(4-\pi)L^3}, \quad (6.124d, e)$

(6.124c) corresponds (6.122) to (6.124d) leading (6.117a) to a negative spring resilience (6.124e) showing that the spring favors the bending.

（6.124c）对应（6.122）到（6.124d），导致（6.117a）得到负的弹簧弹性系数（6.124e），表明弹簧有利于弯曲。

The relation between the buckling load and spring resilience (6.122) ≡ (6.125c) can be put into a dimensionless form (6.125a, b):

屈曲载荷与弹簧弹性系数之间的关系（6.122）≡（6.125c）可以写成无量纲形式（6.125a, b）：

$\alpha \equiv pL = L \sqrt{\frac{-T}{EI}}, \quad \beta \equiv q^3 L^3 = \frac{kL^3}{EI}; \quad \alpha^3 = \beta(\alpha - \tan \alpha), \quad (6.125a-c)$

that is plotted in Panel 6.3a. Using the leading terms of the power series for the tangent (17.33b) ≡ (6.126a) implies (6.126b):

如图 6.3a 所示。利用正切函数幂级数的主项（17.33b）≡（6.126a）可得（6.126b）：

$\tan \alpha = \alpha + \frac{\alpha^3}{3} + O(\alpha^5); \quad \lim_{\alpha \to 0} \beta = \lim_{\alpha \to 0} \frac{\alpha^2}{\alpha - \tan \alpha} = -3. \quad (6.126a, b)$

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_157_0.png)

PANEL 6.3
A translational spring can be placed so as to oppose (favor) bending of a beam under compression [Figure 6.4 (5)] thus increasing (decreasing) the critical buckling load.

图 6.3
位移弹簧可布置以抑制（促进）受压梁的弯曲 [图 6.4 (5)]，从而增加（减小）临界屈曲载荷。

This proves that (problem 195) the cantilever beam will buckle without an axial load (6.127a) corresponding to (6.126b) ≡ (6.127b, c):

这证明了（问题 195）悬臂梁在无轴向载荷情况下会屈曲（6.127a），对应于（6.126b）≡（6.127b, c）：

```
$T_k(k_c) = 0: \quad \alpha = 0, \quad \beta = -3, \quad k_c = -\frac{3EI}{L^3}, \quad (6.127a-d)$
```

If the spring resilience (6.117a) is (6.127d). The plot of (6.125c) in Panel 6.3a includes the preceding three cases (6.121a-d, 6.122a-e, 6.127a-d) as well as intermediate values, and concerns a cantilever beam. The shape of the elasticity of the buckled, clamped-free beam with translational spring at the free end is given to within a multiplying constant by (6.128b):

若弹簧弹性系数（6.117a）为（6.127d）。图 6.3a 中（6.125c）的图包括前述三种情况（6.121a-d, 6.122a-e, 6.127a-d）以及中间值，并涉及悬臂梁。带有自由端位移弹簧的屈曲固定-自由梁的弹性线形状，以乘数常数为准，由（6.128b）给出：

```
$D = -C \cot(pL): \quad \zeta_4(x) = C \left[ \cos(px) - 1 + \frac{p x - \sin(px)}{\tan(pL)} \right], \quad (6.128a, b)$
```

that is obtained by substituting (6.128a) in (6.27c); the first line of (6.119) coincides with (6.128a). The same method applies to other cases of support, for example a beam clamped at both ends that is considered next (subsection 6.2.3).

通过将（6.128a）代入（6.27c）得到；（6.119）的第一行与（6.128a）一致。同样的方法适用于其他支承情况，例如下一节将讨论的两端固定梁（子节 6.2.3）。

### 6.2.3 中部带有位移弹簧的固定梁

Since the beam is clamped at the end $x=0$, the equation of the elastica (6.27c) remains valid. The shape of the elastica is symmetric and thus the slope vanishes at the middle (6.129a) where the translational spring (6.117b) is applied (6.129b):

由于梁在端部 x=0 处固定，弹性线方程（6.27c）仍然有效。弹性线形状对称，因此中部（6.129a）的斜率为零，位移弹簧（6.117b）作用于此处（6.129b）：

```
$\zeta'_1\left(\frac{L}{2}\right) = 0, \quad \zeta'''_1\left(\frac{L}{2}\right) + p^2 \zeta'_1\left(\frac{L}{2}\right) = q^3 \zeta_1\left(\frac{L}{2}\right). \quad (6.129a, b)$
```

Substituting the shape of the elastica (6.27c) in the boundary conditions (6.129a, b) leads to the system of equations:

将弹性线形状（6.27c）代入边界条件（6.129a, b）得到方程组：

```
\(\begin{bmatrix} -\sin\left(\frac{pL}{2}\right) & \cos\left(\frac{pL}{2}\right) - 1 \\ q^3 \left[ 1 - \cos\left(\frac{pL}{2}\right) \right] & -p^3 + q^3 \left[ \frac{pL}{2} - \sin\left(\frac{pL}{2}\right) \right] \end{bmatrix} \begin{Bmatrix} C \\ D \end{Bmatrix} = 0. \quad (6.130)\)
```

The relation between the critical buckling load and spring resilience is specified by the vanishing of the determinant of the matrix in (6.130), leading to:

临界屈曲载荷与弹簧弹性系数之间的关系由（6.130）中矩阵行列式为零来确定，从而得到：

```
$p^3 \sin\left(\frac{pL}{2}\right) = q^3 \left[ \frac{pL}{2} \sin\left(\frac{pL}{2}\right) + 2 \cos\left(\frac{pL}{2}\right) - 2 \right]. \quad (6.131)$
```

