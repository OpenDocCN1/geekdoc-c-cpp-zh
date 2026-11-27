

- (1) \( Y' \) 上向量丛的短正合列
  \[
  0 \to q^*K \to q^*p^*F \to q^*\mathcal{O}_{M'}(-D) \to 0,
  \]
- (2) 截面 \( r^*t_p \)，其中 \( r: Y' \to Y \) 为投影，
- (3) \( q^*p^*F \) 的余截面 \( r^*p^*\sigma \) 和 \( q^*\mathcal{O}_{M'}(-D) \) 的余截面 \( q^*s_D \)，其中
  \( s_D : \mathcal{O}_{M'}(-D) \to \mathcal{O}_{M'} \) 是由 \( D \) 定义的同态。

注意，\( K \) 的全空间嵌入于 \( Y' \)。将上述数据限制到 \( K \) 的全空间，并配合范式截面 \( t_K \)，诱导出分裂原理。它证明了 (3.3)（参见 [12, 第 2.4.2 节]）。

因此，我们有

\[
(3.5) \quad [M]^{vir} = td(F|_X) \cdot \text{Ch}_X^\wedge(p^*\sigma, t_{F|})[C_M].
\]

## 4. Gromov-Witten 理论中的应用

### 4.1. Gromov-Witten 理论中虚循类的比较

我们从现在起假设基域 \( \mathbf{k} \) 为 \( \mathbb{C} \)。

设 \( l_1, \dots, l_t \) 为正整数，设 \( s_1, \dots, s_t \) 为 \( \mathbb{P}^n \) 上线丛 \( \mathcal{O}_{\mathbb{P}^n}(l_1), \dots, \mathcal{O}_{\mathbb{P}^n}(l_t) \) 的截面，且 \( n+1 \ge c \)。设 \( E \) 为线丛 \( \mathcal{O}_{\mathbb{P}^n}(-l_1) \oplus \cdots \oplus \mathcal{O}_{\mathbb{P}^n}(-l_t) \) 的直和。假设 \( E^\vee \) 的截面 \( s = (s_1, \dots, s_t) \) 是正则的。设 \( Q := Z(s) \subset \mathbb{P}^n \)。注意，\( s \) 通过一个配对诱导出函数 \( w_s : \text{tot} E \to \mathbb{A}^1 \)，其中 \( \text{tot} E \) 表示 \( E \) 的全空间。由于 \( s \) 是正则的，我们有 \( Z(s) = Z(dw_s) \)。

考虑 \( \mathcal{M}_{g,k}(Q,d) \)，即到 \( Q \) 的属 \( g \)、次数 \( d \) 带 \( k \) 个标记点的稳态映射的模空间。它相对于光滑 Artin 栈 \( \mathfrak{B}\mathfrak{u}\mathfrak{n}_{g,k}^{n+1} \) 具有一个自然的完美阻碍理论，后者参数化带 \( k \) 个标记点的属 \( g \) 预稳定曲线 \( C \) 以及 \( C \) 上的 \( \mathbb{C}^* \)-丛（或等价地，线丛）\( L \)。设 \( \mathfrak{C}, \mathcal{L} \) 分别为 \( \overline{\mathcal{M}}_{g,k}(Q,d) \) 上的通用曲线和 \( \mathfrak{C} \) 上的通用线丛。设 \( \pi : \mathfrak{C} \to \overline{\mathcal{M}}_{g,k}(Q,d) \) 为投影。一个相对完美阻碍理论由以下锥的对偶给出

\(\mathbb{R}\pi_* f^* ds : \mathbb{R}\pi_*(\mathcal{L}^{\otimes n+1}) \to \mathbb{R}\pi_*(\mathcal{O}_C \otimes \mathcal{L}^{\otimes l})\)

在 \( D^b(\overline{\mathcal{M}}_{g,k}(Q,d)) \) 中，其中 \( ds : \mathcal{O}_{\mathbb{P}^1}(1)^{\otimes n+1} \to \mathbb{T}_{\mathbb{P}^1} \xrightarrow{ds} E^\vee|_{p_1} \to E^\vee \) 为复合，且 \( f : \mathfrak{C} \to Q \) 为通用态射。注意 \( f^*\mathcal{O}_{\mathbb{P}^1}(1) \cong \mathcal{L} \)，且 \( Cone(\mathbb{R}\pi_* f^* ds) \) 是局部自由层的两项复形（详情见 [7]）。由于 \( \mathfrak{B}\mathfrak{u}\mathfrak{n}_{g,k}^{n+1} \) 是光滑的，锥 \( Cone(\mathbb{R}\pi_* f^* ds)[-1] \to \mathbb{T}_{\mathfrak{B}\mathfrak{u}\mathfrak{n}_{g,k}^{n+1}/\overline{\mathcal{M}}_{g,k}(Q,d)} \) 诱导出一个绝对完美阻碍理论。它创建了一个虚基本类

\([\overline{\mathcal{M}}_{g,k}(Q,d)]^{vir} \in A_{n+1-\sum_i l_i + d(n-(n-2)(1-g)+k)}(\overline{\mathcal{M}}_{g,k}(Q,d))_Q.\)

假设 \( (n+1-\sum_i l_i)d + (n-c-2)(1-g)+k \ge 0 \)。

让我们考虑 \( \overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d) \)，即到 \( \mathbb{P}^n \) 的属 \( g \)、次数 \( d \) 带 \( k \) 个标记点和 \( p \)-纤维的稳态映射的模空间。更精确地，

\(\overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p := \{((C, \boldsymbol{x}, L, u)p)|((C, \boldsymbol{x}, L, u) \in \overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d), p \in \Gamma(C, \underline{\omega} \otimes L^{\otimes -l_i} \otimes \omega_C)\},\)

其中 \( \omega_C \) 是 \( C \) 的对偶层。滥用符号，设 \( \pi : \mathfrak{C} \to \overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p, \mathcal{L} \) 分别为通用曲线和 \( \mathfrak{C} \) 上的通用线丛。相对于 \( \mathfrak{B}\mathfrak{u}\mathfrak{n}_{g,k}^{n+1} \) 的一个相对完美阻碍理论的对偶由以下给出

\(\mathbb{R}\pi_*(\mathcal{L}^{\otimes n+1}) \oplus \mathbb{R}\pi_*(\mathcal{O} \otimes L^{\otimes -l_i} \otimes \omega_C)\)，它是 \(D^b(\overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p)\) 中局部自由层的两项复形。我们可以按如下方式定义一个余截面：对于 \((u, p) := (C; \mathbf{x}, L, u, p) \in \overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p\)，定义一个线性同态

\(\mathbb{R}^1 \pi_* (\mathcal{L}^{\oplus n+1} \oplus \oplus_i \mathcal{L}^{\otimes -l_i} \otimes \omega_C)|_{(u,p)} \cong H^1(L^{\oplus n+1} \oplus \oplus_i L^{\otimes -l_i} \otimes \omega_C)\)
\(\to H^0(\omega_C) \cong H^0(\omega_C) \cong \mathbb{C}\)
\((u', p') \mapsto s(u) \cdot p' + \sum_j \frac{\partial s}{\partial u_j}|_{u=u'} \cdot u' \cdot p .\)

它诱导出一个余截面

\(\sigma' : \mathbb{R}^1 \pi_* (\mathcal{L}^{\oplus n+1} \oplus \oplus_i \mathcal{L}^{\otimes -l_i} \otimes \omega_C) \to \mathcal{O}_{\overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p}\)

设 \([A \xrightarrow{d} F]\) 为 \(\mathbb{R}\pi_* (\mathcal{L}^{\oplus n+1} \oplus \oplus_i \mathcal{L}^{\otimes -l_i} \otimes \omega_C)\) 由局部自由层给出的两项复形表示。设 \(\sigma : F \to \mathcal{O}_{\overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p}\) 为复合

\(\sigma : F \to F/d(A) \cong \mathbb{R}^1 \pi_* (\mathcal{L}^{\oplus n+1} \oplus \oplus_i \mathcal{L}^{\otimes -l_i} \otimes \omega_C) \xrightarrow{\sigma'} \mathcal{O}_{\overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p}\)

它诱导出 \(\sigma \circ d = 0\) 且 \(Z(\sigma) = \overline{\mathcal{M}}_{g,k}(Q, d) \subset \overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d) \subset \overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p\)，其中第二个浸入是通过取 \(p=0\) 得到的。因此，它带有一个余截面定位虚基本类

\([\overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p]^{vir} \in A_{(n+1-\sum l_i, l+(n-c-2)(1-g)+k)}(\overline{\mathcal{M}}_{g,k}(Q, d))_{\mathbb{Q}}\)

在 [12] 中，我们有以下循类等价：

### 定理 4.1 ([12]). 以下等式成立

\([\overline{\mathcal{M}}_{g,k}(Q, d)]^{vir} = (-1)^{-cg+\sum d_i l_i} [\overline{\mathcal{M}}_{g,k}(\mathbb{P}^n, d)^p]^{vir}\)

在 \(A_{(n+1-\sum l_i, l+(n-c-2)(1-g)+k)}(\overline{\mathcal{M}}_{g,k}(Q, d))_{\mathbb{Q}}\) 中。

注 4.2. 在 [12] 中，定理 4.1 是在更一般的设置下证明的。具体来说，设 \(V\) 为 \(\mathbb{C}\) 上的向量空间，设 \(G\) 为在 \(V \) 上作用的线性约化群。设 \(\theta : G \to \mathbb{C}^*\) 为一个特征，使得 \(V\) 中相对于 \(\theta\) 的每个半稳定点都是稳定的，即 \(V^s(\theta) = V^{ss}(\theta)\)。设 \(E := [(V^* \times V^\vee)/G]\) 为 \(V //_\theta G\) 上的向量丛，其中 \(V^\vee\) 是一个合适的 \(G\)-表示空间。

设 \(w \in ((\text{Sym}^{n+1} V^\vee) \otimes G^\vee)^G\) 为一个 \(G\)-不变多项式，其中 Sym 表示（分级）对称代数。它诱导出一个截面 \(s : \mathcal{O}_{V //_\theta G} \to E^\vee\) 和一个函数 \(w_s : \text{tot} E \to \mathbb{A}^1\)。假设 \(dw_s \in \Omega_{tot E}^1\) 的零点集（或等价地，\(w_s\) 的临界点集）作为光滑闭子模方案位于零截面 \(V // G\) 上，其共维为 \(\text{rank} V^\vee\)。这意味着 \(Z(s) = Z(dw_s)\)。设 \(Q\) 表示 \(Z(s) = Z(dw_s) \subset V // G\)。

对于 \(\varepsilon \in Q_{dw}\)，构造了到 \(Q\) 的属 \(g \)、次数 \(d \) 带 \( k \) 个标记点的 \(\varepsilon\)-稳定准映射的模空间 \(Q_{g,k}^\varepsilon(Q, d)\)，并且它带有一个虚基本类

\([Q_{g,k}^\varepsilon(Q, d)]^{vir} \in A_{c_1(Q), d + (\dim Q - 3)(1-g) + k}(Q_{g,k}^\varepsilon(Q, d))_{\mathbb{Q}}\)

（详情见 [6]）。此外，构造了到 \(V //_\theta G\) 的属 \(g \)、次数 \(d \) 带 \( k \) 个标记点和 \( p \)-场的 \(\varepsilon\)-稳定准映射的模空间 \(Q_{g,k}^\varepsilon(V //_\theta G, d)^p\)，并且它带有一个余截面定位虚基本类

\([Q_{g,k}^\varepsilon(V //_\theta G, d)^p]^{loc} \in A_{c_1(Q), d + (\dim Q - 3)(1-g) + k}(Q_{g,k}^\varepsilon(Q, d))_{\mathbb{Q}}\)

