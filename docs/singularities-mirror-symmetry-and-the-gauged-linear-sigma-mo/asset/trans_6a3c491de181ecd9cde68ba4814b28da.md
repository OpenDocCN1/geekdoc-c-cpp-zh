

余切复形在基变换下是稳定的。对于笛卡尔图

\[
\begin{array}{ccc}
X' & \longrightarrow & X \\
\downarrow & & \downarrow \\
Y' & \longrightarrow & Y,
\end{array}
\]

我们有 \(Lu^* \mathbb{L}_{X/Y}^\cdot = \mathbb{L}_{X'/Y'}^\cdot\)。

我们如何理解余切复形？事实上，对于下一小节中的变形-阻碍理论，我们不需要余切复形的所有信息；相反，我们只需要一个截断部分：\(\mathbb{L}^{\ge -1}\)。Lichtenbaum-Schlessinger 复形为 \(\mathbb{L}^{\ge -1}\) 提供了显式描述。

让我们在局部设置中描述它 [见 [**H**]]。设 \(A \to B\) 为环的同态。选择一个多项式环 \(R = A[x]\)，其中 \(x = \{x_\alpha\}\) 是一组自由变量，使得 \(B\) 作为 \(A\)-代数是 \(R\) 的商环。设 \(I\) 为 \(R \to B\) 的核，设 \(F\) 为带有满射 \(j: F \to I\) 的自由 \(R\)-模，并设 \(Q\) 为映射 \(j\) 的核：

\(0 \to I \to R \to B \to 0, \quad 0 \to Q \to F \xrightarrow{j} I \to 0.\)

设 \(F_0\) 为由 \(a, b \in F\) 中的 \(j(a)b - j(b)a\) 生成的 \(F\) 的子模。由于 \(j(F_0) = 0\)，我们有 \(F_0 \subset Q\)。定义 \(L_0 = \Omega_{R/A} \otimes_R B\)，令 \(L_1 = F \otimes_R B = F/IF\)，并令 \(L_2 = Q/F_0\)。设 \(d^{-2}: L_2 \to L_1\) 为由映射 \(Q \to F\) 诱导的映射，并设 \(d^{-1}: L_1 \to L_0\) 为由 \(j\) 诱导的映射 \(L_1 = F/IF \to I/I^2\) 与微分 \(I/I^2 \to \Omega_{R/A} \otimes_R B = L_0\) 的复合。则 \(d^{-1} \circ d^{-2} = 0\)，因此我们得到一个复形

\(L^\bullet: L_2 \to L_1 \to L_0.\)

可以通过令 \(L^{-i} = L_i\) 来使用共体学下标。我们使用 \(L_i\) 是为了遵循 [**H**] 中的记法。

我们可以验证所有模 \(L_i\) 都是 \(B\)-模，且所有映射都是 \(B\)-模的同态。

在 \(L^\bullet\) 的构造中，\(R\)、\(F\) 和映射 \(j\) 的不同选择会给出不同的 \(L^\bullet\)。然而，对于任何 \(B\)-模 \(M\)，对于所有 \(i\)，控制变形和阻碍的群 \(h^i(\text{Hom}_B(L^\bullet, M))\) 与 \(R\)、\(F\) 和 \(j\) 的选择无关（参见 [**H**] 中的 §33）。

如果我们令 \(X = \text{Spec}(B)\)、\(Y = \text{Spec} A\)，并且形态 \(X \to Y\) 由同态 \(A \to B\) 诱导，那么 \(\mathbb{L}_{X/Y}^\cdot\) 与 \(L^\bullet\) 同构。

例 3.1. 设 \(A \to B\) 为满射。我们可以取 \(R = A\)，因此 \(L_0 = 0\)。将精确序列

\(0 \to Q \to F \to I \to 0\)

与 \(B\) 张量，我们得到一个精确序列

\(Q \otimes_A B \to F \otimes_A B \to I/I^2 \to 0.\)

由于映射 \(Q \otimes_A B \to F \otimes_A B\) 可以分解为通过满射 \(Q \otimes_A B \to Q/F_0\)，我们得到一个精确序列

\(L_2 \xrightarrow{d^{-2}} L_1 \to I/I^2 \to 0.\)

因此 \(\text{Coker}(d^{-2}) = I/I^2\)。

对于方案的闭浸入 \( Z \hookrightarrow X\)，上述讨论是其局部版本。设 \(\mathcal{I}\) 为 \(Z\) 在 \(X\) 中的理想层。根据上述讨论，我们有

$$
\mathbb{L}^\bullet_{Z/X}^{-1} = [\text{Coker}(d^{-2}) \to L^0] = \mathcal{I}/\mathcal{I}^2[1].
$$

例 3.2. 设 \(k\) 为一个域。考虑一个有限生成 \(k\)-代数 \(B\) 和环同态 \(A = k \to B\)。设 \(R = k[x_1, \dots, x_n]\) 使得 \(B = R/I\)。对于同态 \(A \to B\)，我们有相应的复形

$$
L_2 \xrightarrow{d^{-2}} L_1 \to L_0,
$$

其中 \(L_0 = \Omega_R \otimes_R B\) 和一个精确序列

$$
Q \otimes_A B \to F \otimes_A B \to I/I^2 \to 0.
$$

因此，\(\text{Coker}(d^{-2}) = I/I^2\)，并且

$$
\mathbb{L}^\bullet_{B/A}^{-1} = [I/I^2 \to \Omega_R \otimes_R B].
$$

因此，对于 \(k\) 上的有限类型仿射方案 \(X\)，设 \(X\) 是光滑仿射方案 \(W\) 的闭子方案。设 \(\mathcal{I}\) 为 \(X\) 在 \(W\) 中的理想层。那么截断余切复形为

$$
\mathbb{L}^\bullet_X^{-1} = [\mathcal{I}/\mathcal{I}^2 \to \Omega_W|_X].
$$

## 3.2. 余切复形与变形-阻碍理论。

设 \(X\) 为一个紧致光滑流形。我们知道 \(H^2(X, T_X)\) 是 \(X\) 上复结构变形的阻碍空间。当 \(H^2(X, T_X) = 0\) 时，复结构模空间的切空间是 \(H^1(X, T_X)\)。因此切触丛 \(T_X\)，或等价地，Kähler 微分层 \(\Omega_X\)，控制着 \(X\) 的变形-阻碍。

当 \(X\) 为奇异时，余切复形 \(\mathbb{L}^\bullet_X\) 控制着 \(X\) 的变形-阻碍（参见 [Ill71]）。

设 \(X\) 为域 \(k\) 上的有限类型方案。设 \(T\) 和 \(\overline{T}\) 为方案，并设 \(T\) 为带有理想层 \(\mathcal{J}\) 的 \(\overline{T}\) 的闭子方案，使得 \(\mathcal{J}^2 = 0\)。考虑将形态 \(g: T \to X\) 提升为形态 \(\bar{g}: \overline{T} \to X\)：

![](img/7f7c40051ee673381f85912431adc094_87_0.png)

根据图中的形态和例 3.1 中的计算，我们得到

- (1) 形态 \(g\) 给出 \(g^*\mathbb{L}^\bullet_X \to \mathbb{L}^\bullet_T\)。
- (2) 形态 \(T \to \overline{T}\) 给出 \(\mathbb{L}^\bullet_T \to \mathbb{L}^\bullet_{T/\overline{T}}\)。
- (3) 由于 \(\mathcal{J}^2 = 0\)，我们得到 \(\mathbb{L}^\bullet_{T/\overline{T}} \to \mathbb{L}^\bullet_{T/\overline{T}}[-1] = \mathcal{J}[1]\)。

将这三个形态结合起来，我们得到一个形态

$$g^*\mathbb{L}_{\mathbf{X}}^{\bullet} \to \mathcal{J}[1],$$

或者等价地，我们得到

$$\omega(g) \in \text{Hom}(g^*\mathbb{L}_{\mathbf{X}}^{\bullet}, \mathcal{J}[1]) = \text{Ext}^1(g^*\mathbb{L}_{\mathbf{X}}^{\bullet}, \mathcal{J}).$$

我们有以下事实，它们通过 \(X\) 的余切复形对 \(X\) 的阻碍理论进行了处理：

- \(g\) 扩展到 \(\bar{g}: \overline{T} \to X\) 当且仅当 \(\omega(g) = 0\)。
- 如果 \(\omega(g) = 0\)，扩展集合在 \(\text{Hom}(g^*\mathbb{L}_{\mathbf{X}}^{\bullet}, \mathcal{J})\) 下构成一个 torsor。

上述事实可以通过例 2.2 在局部情况下理解。

## 3.3. 内在法向锥。

方案（或一般的 DM 堆栈）的内在法向锥由 Behrend 和 Fantechi 在 [BF] 中引入。设 \(X\) 为域 \(k\) 上的有限类型方案。内在法向锥 \(\mathfrak{C}_{\mathbf{X}}\) 的局部表示如下：设 \(U\) 为带有到 \(X\) 的 étale 态射的 \(k\) 上的有限类型仿射方案，设 \(M\) 为 \(k\) 上的光滑有限类型仿射方案，并设 \(f: U \to M\) 为局部浸入。设 \(\mathcal{I}\) 为 \(U\) 在 \(M\) 中的理想层。考虑形态

$$\mathbb{L}_{\mathbf{X}}^{\bullet}|_U \to \mathbb{L}_{U/M}^{-1} = [\mathcal{I}/\mathcal{I}^2 \to f^*\Omega_M],$$

其对偶为

$$[f^*T_M \to (\mathcal{I}/\mathcal{I}^2)^*] = N_{U|M} \to \mathbb{L}_{\mathbf{X}}^{\bullet}|_U.$$

内在法向锥 \(\mathfrak{C}_{\mathbf{X}|U}\) 是商堆栈 \([C_{U|M}/f^*T_M]\)。注意锥 \(C_{U|M}\) 是向量丛 \(N_{U|M}\) 的子锥，且 \(f^*T_M\) 通过保持锥 \(C_{U|M}\) 的加法作用于 \(N_{U|M}\)。

### 定义 3.3.

形态 \(\phi: \mathbf{E}^{\bullet} \to \mathbb{L}_{\mathbf{X}}^{\bullet}\)，其中 \(\mathbf{E}^{\bullet} \in D(\mathcal{O}_{X_a})\)，被称为完备阻碍理论，如果 \(h^0(\phi)\) 是同构且 \(h^{-1}(\phi)\) 是满射，并且 \(\mathbf{E}^{\bullet}\) 满足以下条件：对于所有 \(i > 0\) 和 \(i \le -2\)，\(h^i(\mathbf{E}^{\bullet}) = 0\)，\(h^i(\mathbf{E}^{\bullet})\) 是连贯的，并且 \(\mathbf{E}^{\bullet}\) 在 étale 局部上准同构于局部自由层。

已证明（[BF] 中的定理 4.5）定义 3.3 等价于定义 2.4。

假设存在 \(\mathbf{F}^{\bullet} = [F^{-1} \to F^0]\)，在 \(D(\mathcal{O}_a)\) 中与 \(\mathbf{E}^{\bullet}\) 同构，其中 \(F^{-1}\) 和 \(F^0\) 是 \(X\) 上的局部自由层。这样的 \(\mathbf{F}^{\bullet}\) 被称为 \(\mathbf{E}^{\bullet}\) 的一个全局分辨率。并非每个 \(\mathbf{E}^{\bullet}\) 都承认全局分辨率。因此，虚类的全局分辨率的存在。

\(\phi\) 诱导一个形态

$$[f^*T_M \to N_{U|M}] \to \mathbb{L}_{\mathbf{X}}^{\bullet} \to \mathbf{E}^{\bullet},$$

该形态诱导一个形态

$$\mathfrak{C}_{\mathbf{X}} \to h^1/h^0(\mathbf{E}^{\bullet\vee}) = [F^{-1\vee}/F^{0\vee}].$$

