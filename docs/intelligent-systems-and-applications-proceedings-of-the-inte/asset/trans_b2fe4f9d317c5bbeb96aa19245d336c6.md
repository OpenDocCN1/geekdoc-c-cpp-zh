

![](img/207b1156b3e1975e9436d1783250becc_824_0.png)

图 1. 系统概览

步骤 2，这些八个属性的解密密钥 \(D_{i,gr}\) 由 ABE 系统生成。每个属性密钥，作为加密用户消息的部分解密密钥，通过 HVE 方案使用相同的值 \(x = 1032\) 进行加密。图 1 显示将数字 1、0、3、2 加密为八个 HVE 密文。在步骤 3 中，HVE 方案中的 HVE 令牌 (\(y = 1355\)) 按位生成：上半部分使用比较编码，而下半部分采用相等编码。HVE 令牌与 HVE 密文之间的成功测试在步骤 4 中揭示部分 ABE 解密密钥（由三个黑色箭头指向的三个块）并获得完整的数据解密密钥。最后，通过完整的解密密钥在步骤 5 中解密数据消息。请注意，比较器（大于谓词）指示 HVE 令牌 (TKs) (1355) 中的数字大于 HVE 密文 (CTs) (1032) 中的数字，并且该用户的 ABE 解密密钥已获得。我们的提议方案包含四个算法：

Setup(\(1^\lambda, n\)) 接收安全参数作为输入，并输出 (\(PK, SK\))，分别表示系统公钥和系统密钥。

Encrypt(\(PK, I = (a_{n-1} \dots a_0)_b, M\)) 接收明文对 (\(I, M\)) 和 \(PK\) 作为输入。关键字 \(I\) 是一个基 \(b\) 的数。它输出一个密文 \(CT\)。

TokenGen(\(SK, P\)) 接收密钥 \(SK\) 和谓词 \(P\) 的描述作为输入，\(P\) 是一个 \(n\) 位的基 \(b\) 数。它输出用于 \(P\) 的令牌 \(TK\)。

Query(\(TK, CT\)) 接收用于某个谓词 \(P \in [0, b^h)\) 的令牌 \(TK\) 和一个密文 \(CT\) 作为输入。它输出数据消息 \(M \in \mathcal{M}\) 或 \(\bot\)。如果 \(CT\) 是 (\(I, M\)) 的加密，当 \(P > I\) 时算法输出 \(M\)，否则输出 \(\bot\)。

![](img/207b1156b3e1975e9436d1783250becc_825_0.png)

图 2. 作为 CPABE 密文策略的 4 位比较器

### 3.1 访问控制的密文策略：n 位比较器

n 位整数的比较器是 CPABE 方案中的一种访问结构，用于测试输入整数（n 位）是否大于嵌入在访问结构中的整数。让 \(\rho_{gr} = \{\rho_{(n-1),gr}, ..., \rho_{0,gr}\}\) 和 \(\rho_{eq} = \{\rho_{(n-1),eq}, ..., \rho_{0,eq}\}\) 分别表示暗示数字不等式和等式关系的两个属性集。让 \(D_{gr} = \{D_{(n-1),gr}, ..., D_{0,gr}\}\) 和 \(D_{eq} = \{D_{(n-1),eq}, ..., D_{0,eq}\}\) 是这些关系属性（大于或等于）的相应解密密钥。此外，这些数字的大小关系导致两个整数的大小关系（有关 3 位比较器，请参见图 2）。

## 4 构造

我们的设计集成了 HVE 和 CPABE 方案，用于隐私保护编码，以实现高效的比较查询和访问控制。

### 4.1 HVE 方案中的隐私保护比较谓词

在原始 HVE 方案中，谓词令牌隐藏底层谓词向量的内容，但会揭示带有非“不关心”值的位置。由于比较谓词只有一个位置（参见第 2.1 节），如果位置的关键字值按递增顺序排列，可以比较两个令牌的大小。因此，我们使用带有输入密钥 k 的伪随机置换（PRP）函数打乱向量的位置，以避免谓词令牌之间的大小比较。同样，对于相等谓词，位置也通过 PRP 函数打乱，以隐藏两个令牌和密文之间的大小关系。让 \(\tilde{\sigma} : \Sigma^* \rightarrow \Sigma_{01}\)，\(\tilde{\phi} : \Phi \rightarrow \Sigma_{01+}\) 和表示为 \(\text{PRP}_k(\cdot)\) 的伪随机置换函数。对于关键字 \(I \in [0, n)\)，构建关键字向量 \(\tilde{\sigma}_{gr}(I) = (\tilde{\sigma}_j)_{j=1}^n \in \Sigma_{01}^n\) 如下：

\(\tilde{\sigma}_j = \begin{cases} 1, & \text{PRP}_k(j) \ge I \\ 0, & \text{otherwise.} \end{cases}\)

对于谓词 \(P_{gr,a}(x)\)，如果 \(x > a\)，则 \(P_{gr,a}(x) = 1\)；否则，\(P_{gr,a}(x) = 0\)。构建向量 \(\tilde{\sigma}_a(P_{gr,a}) = (\tilde{\sigma}_j)_{j=1}^n \in \Sigma_{01}^n\)，如下：

\(\tilde{\sigma}_a(P_{gr,a}) = \tilde{\sigma}_j = \begin{cases} 0, & \text{PRP}_k(j) = a \\ *, & \text{otherwise.} \end{cases}\)

同样，\(\tilde{\sigma}_{eq}(I) = (\tilde{\sigma}_j) \in \Sigma_{01}^{ign}\) 和 \(\tilde{\sigma}_x(P_{eq,a}) = (\tilde{\sigma}_j) \in \Sigma_{01*}^{ign}\) 通过伪随机置换函数打乱键空间来构建。

### 4.2 详细构造

### Setup(\(1^\lambda, b, n\))

- 1. 设置 \((pk^{HVE}, sk^{HVE}) \leftarrow \text{HVE.Setup}(1^\lambda)\)。
- 2. 设置 \((pk^{CPA}, mk^{CPA}) \leftarrow \text{CPABE.Setup}(1^\lambda)\)。
- 3. 发布 \((pk^{HVE}, pk^{CPA}, b, n)\) 并隐藏 \((sk^{HVE}, mk^{CPA})\)。

### Encrypt(\(PK, (x_{(n-1)}...x_0, b), M\)).

- 1. 设置 \(C \leftarrow \text{CPABE.Encrypt}(pk^{CPA}, M, n\text{-digit comparator})\)。
- 2. 设置属性集 \(\mathbb{S} = \{\rho_{(n-1),gr}, ..., \rho_{0,gr}, \rho_{(n-1),eq}, ..., \rho_{0,eq}\}\)，\(\{D_{(n-1),gr}, ..., D_{0,gr}, D_{(n-1),eq}, ..., D_{0,eq}\} \leftarrow \text{CPABE.KeyGen}(mk^{CPA}, \mathbb{S})\)。
- 3. 设置 \(C_{i,gr} \leftarrow \text{HVE.Encrypt}(pk^{CPA}, \tilde{\sigma}_{gr}(x_i), D_{i,gr})\)，\(\forall i \in [0, n)\)。设置 \(C_{i,eq} \leftarrow \text{HVE.Encrypt}(pk^{CPA}, \tilde{\sigma}_{eq}(x_i), D_{i,eq})\)，\(\forall i \in [0, n)\)。
- 4. 输出 \(CT^{CPA} = (pk^{CPA}, C_i(C_{i,gr}, C_{i,eq}))\)，\(\forall i \in [0, n)\)。

### TokenGen(\(sk^{HVE}, P\)).

让 \(P^{op}_{j,y}(x)\) 成为第 \(j\) 位置的谓词函数，使得

\(P^{op}_{j,y}(x) = \begin{cases} 1, & (x_j \text{ op } y_j) \text{ is true} \\ 0, & \text{otherwise.} \end{cases}, j \in [0, n), \text{op} \in \{gr, eq\}.\)

- 1. 设置 \(T_{j,gr} = \text{HVE.TokenGen}(sk^{HVE}, \tilde{\sigma}_a(P_{gr,j}))\)。
- 2. 设置 \(T_{j,eq} = \text{HVE.TokenGen}(sk^{HVE}, \tilde{\sigma}_x(P_{eq,j}))\)。
- 3. 输出 \(TK^{HVE} = \{(T_{j,gr}, T_{j,eq}) \mid \forall j \in [0, n)\}\)。

### Query(\(TK^{HVE}, CT^{CPA}\)).

- 1. 解析 \(CT^{CPA} = (pk^{CPA}, C, (C_{i,gr}, C_{i,eq}), i \in [0, n))\)。

\(\text{HVE.Query}(T_{i,op}, C_{i,op}) = \begin{cases} \tilde{D}_{i,op}, & (x_i \text{ op } y_i) \text{ is true} \\ \perp, & \text{otherwise.} \end{cases}, i \in [0, n), \text{op} \in \{gr, eq\}.\)

- 2. 解析 \(\tilde{DK} = (\tilde{D}_{l,op}|_{x_l \in OP} || y_l)\)，
  CPABE.Decrypt(\(pk^{CPABE}, C, \tilde{DK}\)) = \(\left\{ \begin{array}{ll} M, & x > y \\ \perp, & \text{otherwise.} \end{array} \right.\)

## 5 安全与性能分析

在本节中，我们介绍了我们设计的安全性和性能分析。

### 5.1 安全性分析

我们的设计的安全性基于底层 HVE 方案和 CPABE 方案。我们引入了两项更改，而不影响底层算法。首先，我们在 HVE 方案中引入了向量的新编码，以高效地表示关键字和谓词。其次，我们通过伪随机置换（PRP）函数随机置换关键字空间来隐藏 HVE 密文和令牌的大小信息。（不变的）CPABE 方案通过设计特定大小关系的比较器（作为解密策略）来强制执行访问控制。总之，我们的提议方案与底层 HVE 和 CPABE 一样安全，并通过 PRP 函数为 HVE 令牌或密文之间的大小关系提供额外的安全性。

### 5.2 性能分析

HVE 方案 [16]（不带访问控制功能）作为比较基准。让 \(l \in [0, b^n)\) 来自大小为 \(b^n\) 的关键字空间，其中 \(b\) 是基数，\(n\) 是整数。表 1 显示，通过将 Encrypt 的计算与 TokenGen 和 Query 进行平衡，实现了 Encrypt 的巨大性能改进。Encrypt 和 TokenGen 的主导操作是椭圆曲线中的标量乘法，而 Query 的主导操作是椭圆曲线中嵌入的双线性配对函数。尽管 BW-HVE 方案在令牌生成和查询方面效率高，但如果键空间大小超过 60，加密的线性开销 \(b^n\) 远非实用。因此，我们的构造在加密、令牌生成和查询算法中提供了平衡且实用的开销。

表 1. 计算复杂度

| | BW-HVE [16] | 我们的方案 | 主导操作 |
|---|---|---|---|
| Encrypt | \(O(b^c)\) | \(O(b * n)\) | ECC 标量乘法 |
| TokenGen | \(O(1)\) | \(O(n)\) | ECC 标量乘法 |
| Query | \(O(1)\) | \(O(n)\) | 双线性配对函数 |

表 2 展示了两种设计中密文和令牌的大小，其中 \(b\) 是基数，\(n\) 是整数。关键字空间的大小为 \(b^n\)。在我们的构造中，密文大小和令牌大小之间存在权衡，即

