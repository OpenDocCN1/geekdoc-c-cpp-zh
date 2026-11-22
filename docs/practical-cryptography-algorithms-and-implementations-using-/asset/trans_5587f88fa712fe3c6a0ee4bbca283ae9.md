
Galbraith 等人 [15] 定义了三种可分为两类的配对函数：

- 1. 对称配对：它验证 \(\mathbb{G}_1 = \mathbb{G}_2\)。
- 2. 非对称配对：它验证 \(\mathbb{G}_1 \neq \mathbb{G}_2\)。该配对函数可根据是否存在高效同态 \(\psi: \mathbb{G}_2 \rightarrow \mathbb{G}_1\) 进一步分类。

Menezes、Okamoto 和 Vanstone [26] 使用对称配对函数求解了 ECDLP。他们考虑了 \(\hat{e}: \mathbb{G}_1 \times \mathbb{G}_1 \rightarrow \mathbb{G}_T\) 和点 \(Q = x.P\)。他们的想法是将 ECDLP 转移到 \(\mathbb{G}_T\) 中的 DLP。他们假设拥有求解 \(\mathbb{G}_T\) 中 DLP 的高效算法，并使用：

\[
Q = x.P \Leftrightarrow \hat{e}(P, Q) = \hat{e}(P, P)^x
\]
\[
\Leftrightarrow b = g^x, \text{ where } b = \hat{e}(P, Q) \text{ and } g = \hat{e}(P, P)
\]

因此，\(\hat{e}\) 的安全级别与在群 \(\mathbb{G}_1\)、\(\mathbb{G}_2\) 和 \(\mathbb{G}_T\) 中求解 DLP 的难度相关。它与所选群密切相关，因为某些群会使 DLP 变得更容易。要了解如何在实践中定义此安全级别，有必要研究 \(\mathbb{G}_1\)、\(\mathbb{G}_2\) 和 \(\mathbb{G}_T\) 的结构。

在指定 \(\mathbb{G}_1\)、\(\mathbb{G}_2\) 和 \(\mathbb{G}_T\) 的结构之前，有必要回顾一些与椭圆曲线相关的定义。我们首先将 \(q\)-扭点子群定义为阶为 \(q\) 的点子群。定义在椭圆曲线 \(E(\mathbb{F}_p)\) 上的 \(q\)-扭子群表示为

\[
E(\mathbb{F}_p[q]) = \left\{ P \in E(\mathbb{F}_p) / q.P = P_\infty \right\}.
\]

如果 \(\rho\) 不整除 \(q\)，则存在一个定理，指出存在一个整数 \(k\)，使得 \(E(\mathbb{F}_p[\rho q])\) 与 \(\mathbb{Z}_q \times \mathbb{Z}_q\) 同构（[27]，第 3 章，定理 3.2）。验证上述定理的最小整数 \(k\) 称为曲线 \(E(\mathbb{F}_p)\) 相对于 \(q\) 的嵌入度。

令 \(E(\mathbb{F}_p)\) 表示定义在有限素数域 \(\mathbb{F}_p\) 上的椭圆曲线。\(\mathbb{G}_1\) 和 \(\mathbb{G}_2\) 大多对应于 \(E(\mathbb{F}_p)\) 和 \(E(\mathbb{F}_{p^k})\) 的 \(q\)-扭子群，其中 \(k\) 是曲线 \(E(\mathbb{F}_p)\) 相对于 \(q\) 的嵌入度。同时，\(\mathbb{G}_T\) 是 \(\mathbb{F}_{p^k}\) 的一个乘法子群，阶为 \(q\) [28]。

例如，假设 \(\mathbb{F}_p\) 的素阶 \(p\) 长度为 512 位，阶 \(q\) 长度为 160 位，而曲线 \(E(\mathbb{F}_p)\) 相对于 \(q\) 的嵌入度为 2。配对函数 \(\hat{e}\) 则定义在阶为 \(q\) 的子群 \(\mathbb{G}_1\)、\(\mathbb{G}_2\) 和 \(\mathbb{G}_T\) 上。\(\hat{e}\) 的安全级别定义为相对于在 \(\mathbb{G}_T\) 中求解 DLP 的难度。由于 \(\mathbb{G}_T\) 是 \(\mathbb{F}_{p^2}\) 的一个子群，其阶为 1024 位，因此 \(\mathbb{G}_T\) 中的 DLP 难度定义为相对于此 1024 位阶。也就是说，配对 \(\hat{e}\) 的安全级别相当于长度为 1024 位的 RSA 密钥，因此根据表 12.1，其安全级别为 80 位。

在实践中，双线性映射源自 Weil 配对或 Tate 配对（[29]，第 9 章）。我们使用 El-Mrabet [28] 给出的定义来描述这两种配对。首先，我们在椭圆曲线的点上定义一个有理函数 \(f\)。\(f\) 接收两个变量 \(x\) 和 \(y\) 作为输入，它们表示点的坐标。然后，我们将该函数的 *divisor* \(Div(f)\) 指定为一个形式和，用于返回 \(f\) 的零点和极点的信息。为了描述 Weil 和 Tate 配对，我们使用函数 \(f_{q,P}\)，它满足：\(Div(f_{q,P}) = q.[P] - (q - 1).[P_\infty]\)。这两种配对将定义如下：

- Weil 配对: \(\hat{e}: \mathbb{G}_1 \times \mathbb{G}_2 \rightarrow \mathbb{G}_T\)
  \((P, Q) \rightarrow \frac{f_{q,P}(Q)}{f_{q,Q}(P)}\)

- Tate 配对: \(\hat{e}: \mathbb{G}_1 \times \mathbb{G}_2 \rightarrow \mathbb{G}_T\)
  \((P, Q) \rightarrow f_{q,P}(Q)^{\frac{p^k-1}{q}}\)

本章不会使用这两个公式。不过，感兴趣的读者可以参考书籍 [14]、[27] 和 [29]，以获取关于除子和配对的详细数学描述。

## 12.2.3 基于身份的加密方案示例

在本节中，我们首先介绍一些知名的基于身份的加密算法。第一种方案使用经典密钥构造。也就是说，公钥是通过哈希到点函数从车站身份派生的点，而私钥计算为 \(Priv_{ID} = s.Pub_{ID}\)，其中 \(s\) 是 PKG 的秘密。第二种加密方案是 Boneh 和 Boyen 加密算法，它使用 Boneh 和 Boyen 密钥派生方法（第 12.2.3.2 节）。

### 12.2.3.1 Boneh 和 Franklin 加密方案

Boneh 和 Franklin [18] 于 2001 年提出了一种使用对称配对函数的 IBE 方案。他们定义了两个哈希函数 \(H_1\) 和 \(H_2\)，使得：\(H_1: \{0, 1\}^* \rightarrow \mathbb{G}_1^*\) 和 \(H_2: \mathbb{G}_T \rightarrow \{0, 1\}^n\)。因此，Boneh 和 Franklin IBC-PEs 为 \(\{\mathbb{G}_1, \mathbb{G}_T, q, \hat{e}, g, P, P_{pub}, H_1, H_2\}\)。PKG 将用户的公钥计算为 \(Pub_{ID} = H_1(ID)\)。然后，PKG 使用本地秘密值 \(s \in \mathbb{Z}_q^*\) 生成相应的私钥。

要使用公钥 \(Pub_{ID}\) 加密一个 \(M \in \{0, 1\}^n\) 消息，用户生成一个秘密随机数 \(k \in \mathbb{Z}_q^*\) 并计算密文 \(C\) 为

\[
C = (U, V) = (k.P, M \oplus H_2(\hat{e}(Pub_{ID}, P_{pub}^k)))
\]

解密实体按以下方式解密接收到的消息：

\[
M = V' \oplus H_2(\hat{e}(Pri_{ID}, U))
\]

### 12.2.3.2 Boneh 和 Boyen 加密方案

Boneh 和 Boyen [30] 提出了一种使用对称配对函数的 IBE 方案。他们定义了两个哈希函数 \(H_1\) 和 \(H_2\)，使得：\(H_1: \{0, 1\}^* \rightarrow \mathbb{Z}_q^*\) 和 \(H_2: \mathbb{G}_T \rightarrow \{0, 1\}^n\)。此外，他们定义了三个点 \(P_1\)、\(P_2\)、\(P_3\)，并计算为 \(P_1 = \alpha.P\)、\(P_2 = \beta.P\) 和 \(P_3 = \gamma.P\)，其中 \(\alpha\)、\(\beta\) 和 \(\gamma\) 是 PKG 在 \(\mathbb{Z}_q^*\) 中选择的秘密。从 \(P_1\) 和 \(P_2\)，他们计算 \(v = \hat{e}(P_1, P_2)\)，它是 IBC-PEs 的一部分。因此，Boneh 和 Boyen 的公开元素为 \(\{\mathbb{G}_1, \mathbb{G}_T, q, \hat{e}, v, P, P_1, P_2, P_3, H_1, H_2\}\)。PKG 将用户的公钥计算为 \(Pub_{ID} = H_1(ID)\)。然而，私钥计算为点对 \(Priv_{ID} = (Pri_{v1}, Pri_{v2}) = (Pub_{ID}.rP_1 + \alpha.P_2 + r.P_3, r.P)\)，其中 \(r\) 是由 PKG 选择的随机数。

要使用公钥 \(Pub_{ID}\) 加密消息 \(M \in \{0, 1\}^n\)，用户生成一个秘密随机数 \(k \in \mathbb{Z}_q^*\) 并计算密文为元组 \(C = (c, C_0, C_1)\)，其中 \(c = M \oplus H_2(v^k)\)，\(C_0 = k.P\)，且 \(C_1 = Pub_{ID}.k.P_1 + k.P_3\)。

解密实体首先计算 \(k = \frac{\hat{e}(C_0, Pri_{v1})}{\hat{e}(C_1, Pri_{v2})}\)。然后，它恢复 \(M\) 为 \(M = c \oplus H_2(v^k)\)。

### 12.2.3.3 Chen 等人加密方案

Chen 等人 [31] 提出了一种使用对称配对函数的 IBE 方案。他们定义了两个哈希函数 \(H_1\) 和 \(H_2\)，使得 \(H_1: \{0, 1\}^* \rightarrow \mathbb{Z}_q^*\) 和 \(H_2: \mathbb{G}_T \rightarrow \{0, 1\}^l\)，其中 \(l\) 是即将被加密的消息 \(M\) 的位大小。用户公钥计算为 \(Pub_{ID} = H_1(ID)\)，其相应的私钥由 PKG 使用 Sakai-Kasahara 密钥生成方案生成，即 \(Priv_{ID} = (1/(Pub_{ID} + s)).P\)。为了加密 \(M\)，加密站在 \(\mathbb{Z}_q^*\) 中选择一个随机数 \(k\) 并执行以下步骤：

- 1. \(U = k . (P_{pub} + Pub_{ID}) . P\)
- 2. \(n = H_2(g^e)\)
- 3. \(V = M \oplus n\)

加密消息是 \(\mathbb{G}_1 \times \{0, 1\}^l\) 中的对 \((U, V)\)。\((U, V)\) 的接收者首先计算 \(= H_2(e(U, Priv_{ID}))\)。然后，它恢复消息 \(M\) 为：\(M = V \oplus n\)。

## 12.2.4 基于身份的签名算法示例

在本节中，我们介绍三种依赖于配对计算的不同签名方案。

### 12.2.4.1 Paterson 签名方案

Paterson [23] 于 2002 年提出了一种使用 ECC 和对称配对函数的 IBS 方案。他定义了三个哈希函数 \(H_1\)、\(H_2\) 和 \(H_3\)，使得：\(H_1: \{0, 1\}^* \rightarrow \mathbb{G}_1\)，\(H_2: \{0, 1\}^* \rightarrow \mathbb{Z}_q\)，和 \(H_3: \mathbb{G}_1 \rightarrow \mathbb{Z}_q\)。因此，Paterson IBC-PEs 为 \(\{\mathbb{G}_1, \mathbb{G}_2, q, e, g, gP, P, P_{pub}, H_1, H_2, H_3\}\)。PKG 将用户的公钥计算为 \(Pub_{ID} = H_1(ID)\)。然后，PKG 使用 \(\mathbb{Z}_q\) 中的本地秘密值 \(s\) 生成相应的私钥。

要计算消息 \(M\) 的签名，用户在 \(\mathbb{Z}_q^*\) 中生成一个秘密随机数 \(k\) 并将其签名计算为 \(\mathbb{G}_1 \times \mathbb{G}_1\) 中的对 \((R, S)\)，其中

\[
R = k.P
\]

\[
S = k^{-1}(H_3(M).P + H_2(R).Priv_{ID})
\]

签名验证者只需比较 \(e(R, S)\) 与 \(e(P, P)^{H_3(M)} \cdot e(P_{pub} + Pub_{ID})^{H_2(R)}\)。两个值必须相等才能将签名视为有效。
