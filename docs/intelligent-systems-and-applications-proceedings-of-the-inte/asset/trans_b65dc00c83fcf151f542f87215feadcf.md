

## 3 提议的方案

在进行背包加密之前对消息进行编码 [12] 可以抵抗低重量攻击和低密度攻击，因为它可以实现高于 1 的高密度和高于 1 的高伪密度。提议的方案基于带有明文编码的多重背包。它使用两个非超递增序列和一个超递增序列来增强背包的安全性。在我们的方案中，有三个阶段：密钥生成阶段、加密阶段和解密阶段。

### 3.1 密钥生成阶段

| 私钥 | 公钥 |
|---|---|
| A, B, E, p, v, σ, w, G⁻¹ | G, F, K, H, u, n |

Bob 生成 n×n 矩阵 G，G 用于对明文进行编码。

- (1). 确定维度 $n$ 和 $u$，使得 $n > u$。
- (2). 生成编码矩阵 $G$。

$$G = [\vec{s_1} | \vec{s_2} | \vec{s_3} | \cdots | \vec{s_n}] = \begin{bmatrix} g_0 & g_1 & g_2 & \cdots & g_{n-1} \\ g_{n-1} & g_0 & g_1 & \cdots & g_{n-2} \\ g_{n-2} & g_{n-1} & g_0 & \cdots & g_{n-3} \\ \vdots & \vdots & \vdots & & \vdots \\ g_{u+1} & g_{u+2} & g_{u+3} & \cdots & g_u \\ g_{u+1} & g_{u+2} & g_{u+3} & \cdots & g_u \end{bmatrix}$$ (1)

令 $\vec{\xi_1}, \vec{\xi_2}, \vec{\xi_3}, \cdots, \vec{\xi_n} \in \{0, 1\}^n$ 为列向量，使得在伽罗瓦场 $GF(2)$ 上 $\det(\hat{G}) \neq 0$，其中 $\hat{G} = [\vec{\xi}_{\sigma(u+1)} | \vec{\xi}_{\sigma(u+2)} | \cdots | \vec{\xi}_{\sigma(n)}]$，

$\sigma$ 是整数 $(1, 2, 3, \dots, n)$ 的一个排列。例如，如果我们选择 $\sigma = \{4, 2, 3, 1\}$，则 $[\vec{\xi}_{\sigma(1)} \vec{\xi}_{\sigma(2)} \vec{\xi}_{\sigma(3)} \vec{\xi}_{\sigma(4)}] = [\vec{\xi_4} \vec{\xi_2} \vec{\xi_3} \vec{\xi_1}]$。

- (3). 生成三个背包序列 $A, B, E$

选择三个背包序列 $A = (a_1, a_2, \cdots, a_n)$、$B = (b_1, b_2, \cdots, b_n)$、$E = (e_1, e_2, \cdots, e_n)$ 以满足下面的条件 1、2 和 3。序列 $A = (a_1, a_2, \cdots, a_n)$ 和 $B = (b_1, b_2, \cdots, b_n)$ 是非超递增的，即：

- [条件 1]。
- 对于 $k = 1, 2, \dots, n-u-1, n-u$，使得
- $a_k = random(2'), b_k = random(2'), e_i = random(2')$。 (2)

- [条件 2]。
- 对于 $k = n-u+1, n-u+2, \dots, n$，
- \( a_k \le \sum_{i=1}^{k-1} a_i \& b_k \le \sum_{i=1}^{k-1} b_i \) (3)

$e_i$ 的生成以满足条件 3。

- [条件 3]。
- 对于 $k = n-u+1, \cdots, n$，

$$ e_k > -a_l b_l + \left( \sum_{i=l}^{k-1} a_i \right) \left( \sum_{i=l}^{k-1} b_i \right) + \sum_{i=l}^{k-1} e_i - a_{n-w+1} (2^{n-1} - 2^{l-1}) \left( a_l - \sum_{i=l}^{k-1} a_i \right) - b_{n-w+1} (2^{n-1} - 2^{l-1}) \left( b_l - \sum_{i=l}^{k-1} b_i \right) $$ (4)

- (4). 选择正整数 p、w 和 v，以满足

$$ p > \left( \sum_{i=l}^{n} a_i \right) \left( \sum_{i=l}^{k-1} b_i \right) + \sum_{i=l}^{n} e_i $$ (5)

$$ \text{gcd}(w, p) = \text{gcd}(v, p) = 1 $$ (6)

- (5). 生成 F、K、H 序列

我们可以根据私钥 {A, B, E, p, w, v} 得到公钥，并计算三个序列 F、K、H，使得

- 对于 i = 1, 2, ..., n

$$ f'_i \equiv w a_i \, (\text{mod } p), \, k'_i \equiv v b_i \, (\text{mod } p), \, h'_i \equiv w v e_i \, (\text{mod } p) $$ (7)

然后使用 $\sigma$ 进行置换

$$ f_{\sigma(i)} = f'_i, \, k_{\sigma(i)} = k'_i, \, h_{\sigma(i)} = h'_i $$ (8)

然后

$$ F = (f_1, f_2, \cdots, f_n), \, K = (k_1, k_2, \cdots, k_n), \, H = (h_1, h_2, \cdots, h_n) $$ (9)

### 3.2 加密阶段

图 1 显示了加密阶段的工作原理。Alice 将明文消息 \( M \in \{0, 1\}^n \) 加密为密文 C，如下所示。

- (1) Alice 获取 Bob 的公钥 {G, F, K, H}
- (2) 将明文 \( M \in \{0, 1\}^n \) 编码为 \( m = (m_1, m_2, m_3, \cdots, m_n) \in \{0, 1\}^n \)

$$ m = MG (\text{mod } 2) $$ (10)

明文编码后，消息长度从 u 扩展到 n。

![](img/207b1156b3e1975e9436d1783250becc_807_0.png)

- (3) 对编码后的明文 \(m = (m_1, m_2, m_3, \cdots, m_n) \in \{0, 1\}^n\)，密文由 \(C = C_1 + C_2 + C_3\) 计算得出，其中

```
\(C_1 = f_1 m_1 + f_2 m_2 + f_3 m_3 + \cdots + f_n m_n,\)
\(C_2 = k_1 m_1 + k_2 m_2 + k_3 m_3 + \cdots + k_n m_n,\)
\(C_3 = h_1 m_1 + h_2 m_2 + h_3 m_3 + \cdots + h_n m_n\)
(11)
```

### 3.3 解密阶段

当 Bob 接收到加密消息 \(C\) 时，他可以使用他的私钥 \(\{A, B, E, p, w, v, \sigma\}\) 进行解密并获取原始消息 \(M\)，解密过程如下所示。

- (1). Bob 计算 \(D(C) = w^{-1} \cdot v^{-1} C (\text{mod } p)\)。其中 \(w^{-1}\) 和 \(v^{-1}\) 分别是 \(w (\text{mod } p)\) 和 \(v (\text{mod } p)\) 的模逆。然后

```
\(D(C) = \left( \sum_{i=1}^n a_i m_i \right) \left( \sum_{i=1}^n b_i m_i \right) + \sum_{i=1}^n e_i m_i\)
(12)
```

- (2). 解密明文 \(M = (m_1, m_2, m_3, \cdots, m_n) \in \{0, 1\}^n\) 的步骤在表 1 中总结。

### 表 1. 提议方案的解密

输入：C

输出：M = (m_1, m_2, ..., m_n) \in {0, 1}^n

- (1). 对 k 从 n 到 n-u+1 执行
  - (a) 设置

    d = \left( \sum_{i=1}^n a_i m_i + a_k \right) \left( \sum_{i=1}^n b_i m_i + b_k \right) + \sum_{i=1}^n e_i m_i + e_k

  - (b) 如果 D(C) \ge d 则 \hat{m}_k = 1，否则 \hat{m}_k = 0

- (2). 获取 u 维向量 \hat{m} = (\hat{m}_1, \hat{m}_2, \hat{m}_3, \cdots, \hat{m}_u)
- (3). 计算模逆矩阵 \hat{G}^{-1} = det(\hat{G}) \times inv(\hat{G}) (mod 2)
- (4). 获取消息 M = \hat{m}\hat{G}^{-1} (mod 2)

因为 \hat{G}^{-1} 的逆矩阵存在且 \hat{m} = M\hat{G}

## 4 安全性与性能分析

### 4.1 抗低密度攻击

通常，背包的密度定义为 d = n/(log_2 max a_i)，当密文 C 由 C = \sum_{i=1}^n a_i \alpha_i 给出时。Lagarias 和 Odlyzko 提出的低密度攻击 (LDA) 可以在密度小于 0.6465 时求解一般背包问题 [7]。低密度攻击将子集和问题转换为在格中寻找特定短向量 v 的问题，然后使用格基约简算法。A. K. Lenstra、H. W. Lenstra Jr. 和 L. Lovasz 提出的 LLL 算法是一种用于寻找短向量 v 的格基约简算法 [15]。Coster 等人提出的改进 LDA 可以在背包密度小于 0.9408 时求解几乎所有子集和问题 [8]。

在提议的方案中，低密度攻击完全不起作用，因为密文 C 由以下组成：

C = C_1 + C_2 + C_3 = \sum_{i=1}^n f_i m_i + \sum_{i=1}^n k_i m_i + \sum_{i=1}^n h_i m_i .

首先，攻击者必须从 C 中得到 C_1。这可以被视为一个困难的因式分解问题，因为攻击者只知道密文 C 和三个序列 F、K 和 H。如果攻击者在解决因式分解问题后知道 C_i，则背包的密度由 d = n/log_2 p 给出，当

