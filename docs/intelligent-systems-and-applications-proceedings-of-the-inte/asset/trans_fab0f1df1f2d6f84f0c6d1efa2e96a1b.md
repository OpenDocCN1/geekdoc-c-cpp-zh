

![](img/207b1156b3e1975e9436d1783250becc_791_0.png)

图 1. 提议方案中使用的主要流程的流程图

## 2.1 符号和参数

假设数据集 $R$ 是没有定义实际主键的关系数据库，定义为 $R(A_0, A_1, \dots, A_{n+1})$，数据库中有 $\alpha$ 个文本属性，且任何属性 $A_0, A_1, \dots, A_{\alpha-1}$ 都是生成虚拟主键 VPK 和嵌入水印的候选项。对于每个元组 $r_i$，每个属性 $r_i A_j$ 被分为两部分，即 $W(r_i A_j)$ 和 $V(r_i A_j)$。由于 $r_i A_j$ 是文本属性，例如非数值和多词属性，第一部分 $W(r_i A_j)$ 将是 $r_i A_j$ 的第一个单词，而第二部分 $V(r_i A_j)$ 将是 $r_i A_j$ 的其余单词。在提议方案中，$r_i A_j$ 的第二部分 $V(r_i A_j)$ 用于为当前处理的元组 $r_i$ 生成虚拟主键 VPK。在关系数据库 $R$ 只包含单个属性的情况下，$V(r_i A_j)$ 部分用作元组 $r_i$ 的虚拟主键 VPK，而 $W(r_i A_j)$ 用于水印嵌入。对于包含多个属性的关系数据库，虚拟主键是通过结合两个属性的 $V(r_i A_j)$ 部分生成的，这两个属性具有哈希函数 $\min_{j=0,1,\dots,\alpha-1} H(KV(r_i A_j))$ 的最小结果，其中 $K$ 是基于关系数据库信息（即数据库名称、数据库版本和其他信息）计算的密钥。出于安全考虑，水印元组和属性的选择是基于消息认证码（MAC）进行的，MAC 是知名加密哈希函数的结果，例如 MD5 [15] 或 SHA [15]。加密哈希函数与虚拟主键 VPK 和生成的密钥 $K$ 组合使用。方程 (1) 用于计算 MAC 值，该值用于确定用于水印嵌入的选定元组和选定属性。

$MAC(r_i) = H(K \| VPK)$, (1)

其中 $VPK_i$ 是关系数据库 $R$ 中元组 $r_i$ 的虚拟主键，$H(\cdot)$ 是加密哈希函数。很明显，在提议方案中，密钥 $K$ 非常重要，因为它在水印插入和检测阶段都会被使用。为了避免恶意攻击者猜测，密钥使用方程 (2) 计算。此外，水印 $W$ 使用方程 (3) 计算。在提议方案中，水印长度 $L$ 应该足够长，以使攻击者难以猜测嵌入的水印 $W$。

$K = H(Name \| Version \| ID \| DB\_inf.[ ... ])$ (2)

$W = H(K \| H(DB\_inf \| Name \| Version \| ID [...]))$ (3)

其中 $\|$ 表示连接操作，$K$ 是密钥，$Name$ 是数据库名称；$Version$ 是数据库版本；$ID$ 是数据库所有者的身份；$DB\_inf$ 是其他数据库信息（例如属性数量、关系数据库 $R$ 的元组数量）；表 1 显示了我们方案中所有相关的符号和参数。

**表 1. 符号和参数**

| 符号 | 描述 |
| :--- | :--- |
| $R$ | 原始关系数据库 |
| $R_W$ | 加水印的关系数据库 |
| $r_i A_j$ | 关系数据库 $R$ 中元组 $i$ 的属性 $j$ |
| $VPK$ | 关系数据库中的虚拟主键 |
| $K$ | 一个密钥 |
| $F$ | 在 $F$ 个元组中，只有一个元组会被选中用于嵌入水印比特 |
| $\alpha$ | 关系数据库中可用于嵌入水印的属性数量 |
| $L$ | 水印 $W$ 的长度 |

## 2.2 水印插入

本节介绍水印插入阶段的详细信息。水印比特嵌入算法描述了将一个水印比特嵌入文本属性的过程。当一个元组 $r_i$ 被选中用于水印嵌入时，通过计算其索引 $j = MAC(r_i) \mod \alpha$ 来确定选定的属性。然后使用水印比特嵌入算法将水印比特嵌入选定文本属性 $r_i A_j$ 的 $W(r_i A_j)$ 部分。水印比特嵌入算法如下所示：

水印比特嵌入算法：
输入：水印比特 $b$，$W[r_x A_x]$ 部分
输出：$W'[r_x A_x]$ 部分的加水印值
- 步骤 1：如果 $b = 1$，将 $W[r_x A_x]$ 部分的首字母大写。
- 步骤 2：否则（$b = 0$），将 $W[r_x A_x]$ 部分的首字母改为小写。

在由方程 (3) 生成的水印 $W$ 可用于嵌入到关系数据库 $R$ 之后，使用水印插入算法来确定哪些元组和属性将用于包含水印比特。水印插入算法如下所示：

水印插入算法：
输入：关系数据库 $R$，参数 $F$，$\alpha$
输出：加水印的关系数据库 $R_w$，密钥 $K$
- 步骤 1：使用方程 (2) 生成嵌入密钥 $K$。
- 步骤 2：使用方程 (3) 生成水印 $W$，设置 $L = |W|$。
- 步骤 3：从数据库 $R$ 读取元组 $r$，为元组 $r_x$ 生成虚拟主键 $VPK_{r_x}$。
- 步骤 4：如果 $MAC(r_i) \mod F = 0$，则该元组可用于水印嵌入。然后，计算属性索引 $j = MAC(r_i) \mod \alpha$。确定 $r_x A_x$ 的 $W[r_x A_x]$ 部分，以及相应的水印比特 $b = W[mark\_index]$，其中 $mark\_index = MAC(r_i) \mod L$。然后，实现比特嵌入算法将 $b$ 嵌入到 $W[r_x A_x]$ 部分。
- 步骤 5：重复步骤 3 和 4，直到处理完关系数据库 $R$ 中的所有元组。

在水印插入算法中，$MAC(r_i)$ 值和秘密参数（即 $F$ 和 $\alpha$）用于决定当前元组和属性是否携带水印比特。由于使用了 $MAC(r_i)$ 值，只有数据库所有者知道如何计算密钥 $K$ 和秘密参数的值（即 $F$ 和 $\alpha$）。因此，数据库所有者可以轻松确定哪个元组和哪个属性用于水印嵌入。相反，当攻击者试图削弱嵌入的水印时，必须猜测选定的元组以及选定元组中的选定属性。请注意，关系数据库有时允许属性具有空值。如果在水印插入过程中出现空属性，则该属性被视为不可嵌入情况，并保持不变。

## 2.3 水印检测

假设加水印的关系数据库 $R_w$ 的所有者怀疑已发布的数据库 $Q$ 是从 $R_w$ 非法复制的。$Q$ 中的元组集可以是 $R_w$ 的子集。数据库所有者可以使用水印检测算法来提取和验证嵌入的水印，以证明他对关系数据库 $Q$ 的所有权。水印检测算法包含一个称为水印比特提取算法的子算法，用于从选定属性的 $W'(rA)$ 部分后续提取每个嵌入的比特。水印比特提取算法描述如下：

```
Watermark_bit_extracting algorithm:
Input: Watermarked value of the W'(rA) part
Output: Watermark bit b
Step 1: If the first letter of W'(rA) part is uppercase, then, return b = 1.
Step 2: Otherwise (i.e., the first letter of W'(rA) part is lowercase), then, return b = 0.
```

本节中，水印检测算法用于从加水印的关系数据库 $R_w$ 中提取和验证嵌入的水印 $W$。这里，需要使用与水印嵌入阶段相同的参数（即 $F$、$\alpha$ 和 $L$），以保证选定相同的元组和属性用于水印提取。水印检测可以分为两部分。在第一部分中，处理每个元组以提取嵌入的水印比特。在第二部分中，最终水印由多数投票机制（MVM）确定，如水印检测算法的步骤 7 所示，因为在水印嵌入算法中，水印 $W$ 被多次嵌入到关系数据库 $R$ 中。

```
Watermark detection algorithm:
Input: Relational database Rw, parameters F, α, L
Output: Watermark status ∈ {true, false}
//The first part
Step 1: Generate embedding key K and watermark W by using Equations (2) and (3), respectively.
Step 2: Set count[j][0] to 0, and count[i][1] to 0 for all i from 0 to L-1.
Step 3: Read tuple ri from database R, generate the virtual primary key VPKi for tuple ri.
Step 4: If MAC(ri) mod F = 0, this tuple has been watermarked. Then, calculate attribute_index_j = MAC(ri) mod α; determine the W'(rA) part of riA, and the index of the embedded watermark as mark_index = MAC(ri) mod L. Then, extract b' from the selected word by using the bit_extracting algorithm.
Step 5: Set count[mark_index][b'] to count[mark_index][b'] + 1.
Step 6: Repeat Steps 3 to 5 until all tuples in Rw are completely processed.
//The second part: Majority voting mechanism
```

