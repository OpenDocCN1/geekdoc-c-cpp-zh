
对应的位移为：

\(\zeta_{vn}(x) = A \cosh(ax) + B \sinh(ax) + C \cosh(ax) + D \sinh(ax), \quad (6.239)\)

铰支边界条件 (6.36a, b) \(\equiv\) (6.240a, c) 导致 (6.240b, c):

\(0 = \zeta_{vn}(0) = A + C, \quad 0 = \zeta''_{vn}(0) = a^2 A + a^2 C; \quad b_* \neq b_-, a_* \neq a_-, \quad (6.240a-f)\)

由于 (6.237a) 蕴含 (6.240e, f)，(6.241a, b) 成立，将 (6.239) 简化为 (6.241c):

\(A = 0 = C: \quad \zeta_{vn}(x) = B \sinh(ax) + D \sinh(ax). \quad (6.241a-c)\)

第二组铰支边界条件 (6.36c, d) \(\equiv\) (6.242a, b) 导致 (6.242c):

\(\zeta_{vn}(L) = 0 = \zeta''_{vn}(L): \begin{bmatrix} \sinh(aL) & \sinh(aL) \\ a^2 \sinh(aL) & a^2 \sinh(aL) \end{bmatrix} \begin{bmatrix} B \\ D \end{bmatrix} = 0. \quad (6.242a-c)\)

(6.242c) 中矩阵的行列式不为零 (6.243a, b):

\(a_* \neq a_- : E_{vn} = (a^2 - a_*^2) \sinh(aL) \sinh(aL) \neq 0, \quad B=0=D, \quad \zeta_{vn}(x) = 0, \quad (6.243a-e)\)

这意味着 (6.243c, d) 并因此 (6.241a) 无挠度 (6.243e) \(\equiv\) (6.237e)。如果保持弹簧为吸引性 (小节 6.3.7) 并将牵引改为压缩 (情况 VIII)，则可能发生屈曲 (小节 6.3.9).

## 6.3.9 受轴向压缩占优势且弹簧为吸引性的梁

在情况 VIII 中，占优势的 (6.244a) 轴向压缩 (6.244b) 与吸引性弹簧 (6.244c) 导致 (6.195a-c) \(\equiv\) (6.244d, e)，特征多项式 (6.195c) \(\equiv\) (6.196a, b) 的根 (6.197a, b) \(\equiv\) (6.238c; 6.244f, g) 为双共轭虚根:

VIII: \(T^2 > 4 k' EI, \quad T < 0, \quad k' > 0: \quad 0 = \zeta'''' - \frac{T}{EI} \zeta'' + \frac{k'}{EI} \zeta, \quad (6.244a-d)\)

\(0 = \zeta'''' + p^2 \zeta'' + r^4 \zeta, \quad b_\pm = \frac{-p^2 \pm s^2}{2} < 0, \quad a_{\pm \pm} = \pm i a_*. \quad (6.244e-g)\)

对应的位移为:

$$\zeta_{vm}(x) = A \cos(ax) + B \sin(ax) + C \cos(ax) + D \sin(ax). \quad (6.245)$$

铰支边界条件 (6.36a, b) = (6.246a, c) 导致 (6.246b, d):

$$0 = \zeta_{vm}(L) = A + C, \quad 0 = \zeta''_{vm}(L) = -a_1^2 A - a_2^2 C; \quad (6.246a-d)$$

利用 (6.240f) 由 (6.246b, d) 推导出 (6.247a, b)，将 (6.245) 简化为 (6.247c):

$$A = 0 = C: \quad \zeta_{vm}(x) = B \sin(ax) + D \sin(ax). \quad (6.247a-c)$$

第二组铰支边界条件 (6.36c, d) \(\equiv\) (6.248a, b) 导致 (6.248c):

$$\zeta_{vm}(L) = 0 = \zeta''_{vm}(L): \quad \begin{bmatrix} \sin(aL) & \sin(aL) \\ a^2 \sin(aL) & a^2 \sin(aL) \end{bmatrix} \begin{Bmatrix} B \\ D \end{Bmatrix} = 0. \quad (6.248a-c)$$

如果 (6.248c) 中矩阵的行列式消失 (6.249b)，则可能发生屈曲 (6.249a):

$$(B, D) \neq (0, 0): \quad E_{vm} = (a_1^2 - a_2^2) \sin(aL) \sin(aL) = 0, \quad (6.249a, b)$$

当等价条件 (6.250a, b) 之一成立时，即为这种情况:

$$\sin(a_2 L) = 0, \quad a_2 L = n \pi; \quad a_1 L = \pi, \quad (6.250a-c)$$

(6.250b) 中的最小根为 (6.250c)，对应:

$$\frac{\pi^2 EI}{L} = EI(a_1)^2 = EIb_1 = - \frac{T + \sqrt{T^2 - 4k'EI}}{2}, \quad (6.251)$$

此处使用了 (6.238c, d; 6.192a, 6.193a)。(6.248c) 中的条件 (6.250c) \(\equiv\) (6.252a) 导致 (6.252b):

$$a_1 L = \pi: \quad B = 0, \quad \zeta_{vm}(x) = D \sin(a_1 L) = D \sin\left(\frac{\pi x}{L}\right), \quad (6.252a-d)$$

弹性线形状 (6.247c) 简化为 (6.252c) \(\equiv\) (6.252d) \(\equiv\) (6.40a)。已证明 (问题 216) 位移 (6.40a, b)，斜率 (6.41a–d) 和弯矩 (6.42a, b) 适用于情况 VIII 中占优势的 (6.244a) 轴向压缩 (6.244b) 与吸引性弹簧 (6.244c) 的均匀梁线性屈曲。占优势轴向拉力的情况还包括情况 VIII (VIII) 中带吸引性弹簧的牵引 (压缩) [小节 6.3.8] (6.3.9)] 以及情况 IX 中带排斥性弹簧 (小节 6.3.10)。

## 6.3.10 受轴向拉力占优势且弹簧为排斥性的梁

情况 IX 中占优势轴向拉力 (6.253a) 与排斥性弹簧 (6.253b) 导致 (6.195a–c) ≡ (6.253c, d)

$$IX: \quad T^2 > 4k'EI, \quad k' < 0: \quad 0 = \zeta'''' - \frac{|T|}{EI} \text{sgn}(T)\zeta'' - \frac{|k'|}{EI}\zeta, \quad (6.253a-c)$$

$$\zeta'''' - p^2 \text{sgn}(T)\zeta'' - r^4\zeta = 0. \quad (6.253d)$$

在此情况 IX 中，特征多项式 (6.195c) ≡ (6.196a, b) 具有根 (6.197a) ≡ (6.254b)，其中 (6.254a) 蕴含 (6.254c, d):

$$l^2 \equiv |p^2 + 4r^4|^{1/2} > p^2, \quad 2b_\pm = (p^2 \pm l^2)/2, \quad b_+ > 0 > b_-, \quad a_\pm = \pm a_+, \quad a_- = \pm i a_-. \quad (6.254a-f)$$

因此 (6.254c) 为一对实对称 (6.254e) 根，(6.254d) 为一对虚对称 (6.254f) 根。对应的位移为:

$$\zeta_{ex}(x) = A \cosh(a_+x) + B \sinh(a_+x) + C \cos(a_-x) + D \sin(a_-x). \quad (6.255)$$

(6.255) 与 (6.215) 的相似性，将 \(a_\pm\) 替换为 \(r\)，暗示屈曲是可能的，如下文所证实。铰支边界条件 (6.36a, b) \(\equiv\) (6.256a, c) 导致 (6.256b, d):

$$0 = \zeta_{ix}(L) = A + C, \quad 0 = \zeta''_{ix}(0) = a_+^2 A - a_-^2 C; \quad (6.256a-d)$$

利用 (6.240f) 由 (6.256b, d) 推导出 (6.257a, b)，将位移 (6.255) 简化为 (6.257c):

$$A = 0 = C: \quad \zeta(x) = B \sinh(a_+x) + D \sin(a_-x). \quad (6.257a-c)$$

第二组铰支边界条件 (6.36c, d) \(\equiv\) (6.258a, b) 导致 (6.258c):

\(\zeta_{ix}(L) = 0 = \zeta_{ix}'(L): \begin{bmatrix} \sinh(aL) & \sin(aL) \\ a^2 \sinh(aL) & -a^2 \sin(aL) \end{bmatrix} \begin{bmatrix} B \\ D \end{bmatrix} = 0.\) (6.258a-c)

如果 (6.258c) 中矩阵的行列式消失 (6.259b)，则可能发生屈曲 (6.259a):

\((B, D) \neq (0, 0): E_{ix} = (a^2 + a^2)\sinh(aL)\sin(aL) = 0, \sin(aL) = 0.\) (6.259a-c)

导致 (6.259c) \(\equiv\) (6.250c) 相同的结果 (6.251; 6.252a-d)。已证明 (问题 217) 位移 (6.40a, b)、斜率 (6.41a-d) 和弯矩 (6.42a, b) 适用于情况 IX 中带排斥性弹簧 (6.253b) 与占优势轴向拉力 (6.253a) 的均匀梁线性屈曲，其中 (6.251) 可能是牵引或压缩。剩下的唯一情况 X 是轴向拉力被弹簧的弹性所占优势，且弹簧必须为吸引性 (小节 6.3.11)。

## 6.3.11 受吸引性弹簧占优势且轴向拉力的梁

在情况 X 中，轴向拉力被弹簧 (6.260a) 占优势，后者必须为吸引性 (6.260b)，导致 (6.195a-c) \(\equiv\) (6.260c, d):

X: \(4k'EI > T^2, k' > 0: 0 = \zeta'''' - \frac{|T|}{EI} \text{sgn}(T)\zeta'' + \frac{|k'|}{EI}\zeta,\) (6.260a-c)

\(0 = \zeta'''' - p^2 \text{sgn}(T)\zeta'' + r^4\zeta.\) (6.260d)

特征多项式 (6.195c) \(\equiv\) (6.196a, b) 具有根 (6.197a, b; 6.238a) \(\equiv\) (6.261b)，因为 (6.260a) 蕴含 (6.261a):

\(p^4 < 4r^4: b_\pm = \frac{p^2 \pm is^2}{2} = w^2 e^{2i\theta}; a_{\pm\pm} = \pm w e^{\pm i\theta} = \pm w (\cos \phi \pm i \sin \theta).\) (6.261a-d)

根 (6.261b) 可写成形式 (6.261c)，导致 (6.261d)，其中：(i) 由 (6.261a; 6.238c) 推导出 (6.262a) 蕴含 (6.262b):

\(s^4 = 4r^4 - p^4: w^4 = |b_\pm|^2 = \frac{p^4 + s^4}{4} = r^4 = \frac{k'}{EI},\) (6.262a, b)

\(2\phi = \pm \arg(b_\pm) = \arctan\left(\frac{s^2}{p^2}\right) = \arctan\left(\sqrt{\frac{4r^4}{p^4} - 1}\right) = \arctan\left(\sqrt{\frac{4k' EI}{T^2} - 1}\right). (6.262c)\)

根 (6.261d) 对应位移:

\(\zeta_x(x) = \exp(xw \cos \phi) [A \cos(xw \sin \phi) + B \sin(xw \sin \phi)] + \exp(-xw \cos \phi) [C \cos(xw \sin \phi) + D \sin(xw \sin \phi)]. (6.263)\)

(6.263) 与 (6.207) 的相似性暗示屈曲不可能，如下文所证。

铰支边界条件 (6.36a, b) \(\equiv\) (6.264a, c) 导致 (6.264b, d):

\(0 = \zeta_x(0) = A + C, \quad 0 = \zeta_x''(0) = (A + C)w^2 \cos(2\phi) + (B - D)w^2 \sin(2\phi), (6.264a, b)\)

此处使用了:

\(\left[ \exp(\pm xw \cos \phi) \cos(xw \sin \phi) \right]^{\prime\prime} = w^2 \exp(\pm xw \cos \phi) \{ (\cos^2 \phi - \sin^2 \phi) \cos(xw \sin \phi) \mp 2 \cos \phi \sin \phi \sin(xw \sin \phi) \} = w^2 \exp(\pm xw \cos \phi) [\cos(2\phi) \cos(xw \sin \phi) \mp \sin(2\phi) \sin(xw \sin \phi)] = w^2 \exp(\pm xw \cos \phi) \cos(2\phi \mp xw \sin \phi), (6.265a)\)

\(\left[ \exp(\pm xw \cos \phi) \sin(xw \sin \phi) \right]^{\prime\prime} = w^2 \exp(\pm xw \cos \phi) \{ (\cos^2 \phi - \sin^2 \phi) \sin(xw \sin \phi) \pm 2 \cos \phi \sin \phi \cos(xw \sin \phi) \} = w^2 \exp(\pm xw \cos \phi) [\cos(2\phi) \sin(xw \sin \phi) \pm \sin(2\phi) \cos(xw \sin \phi)] = w^2 \exp(\pm xw \cos \phi) \sin(xw \sin \phi \pm 2\phi). (6.265b)\)

由 (6.264b, d) 推导出 (6.266a, b)，将 (6.263) 简化为 (6.266c):

\(A = -C, B = D: \quad \zeta_x(x) = 2A \sinh(xw \cos \phi) \cos(xw \sin \phi) + 2B \cosh(xw \cos \phi) \sin(xw \sin \phi), (6.266a-c)\)
