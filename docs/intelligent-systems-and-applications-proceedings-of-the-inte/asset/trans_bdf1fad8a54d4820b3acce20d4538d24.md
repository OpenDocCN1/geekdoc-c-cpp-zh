

U(R(m, n), s, t, h) 根据网格大小以及 s、t、h 的颜色：

```
U(R(m, n), s, t, h) = {
mn - 2   even-sized, s, t diff. colors
mn - 3   even-sized, s, t, h the same color
mn - 1   even-sized, s, t the same color, h not
mn - 1   odd-sized, s, t diff. colors, h white
mn - 3   odd-sized, s, t diff. colors, h black
mn - 2   odd-sized, s, t white
mn - 2   odd-sized, s, t black, h white
mn - 4   odd-sized, s, t, h black
}
```

方程 2 中提到的每种情况都可以轻松证明，只需考虑给定图中黑色（resp. 白色）顶点的数量，以及在任何路径中黑色和白色顶点交替出现这一事实。方程 2 将最长路径上界扩展到了带有单个空洞的矩形网格图。

### 3.2 带空洞网格中的最长路径

为解决此问题，我们将采用常见的分治策略。类比算法 1，这将通过用 2 条水平切割和 2 条垂直切割将图剥离为 5 个子图来实现。图 3 展示了这种剥离的示例。

![](img/207b1156b3e1975e9436d1783250becc_94_0.png)

图 3. 带有一个空洞的 R(13, 8) 的剥离示例。

目标是在两侧剥离 4 个偶数大小的图，其中可以轻松创建哈密顿回路，同时尽可能减小 R_3 的大小，且不影响最长路径的长度。

### 剥离操作。

对于剥离操作，R5 的坐标至关重要。我们将分别用 c_l、c_r 表示最左列和最右列，用 r_t、r_b 表示最上行和最下行。这些坐标通过以下方法确定：

```
c_l = \begin{cases} \min(h_x, s_x) - 1 & \min(h_x, s_x) \text{ is even} \\ \min(h_x, s_x) & \min(h_x, s_x) \text{ is odd} \end{cases} \quad (3)
c_r = \begin{cases} \max(h_x, t_x) & \max(h_x, t_x) \mod 2 = m \mod 2 \\ \max(h_x, t_x) + 1 & \text{otherwise} \end{cases} \quad (4)
r_t = \begin{cases} \min(h_y, t_y) - h_y & \min(h_y, t_y) \text{ is even} \\ \min(h_y, t_y) - h_y & \text{otherwise} \end{cases} \quad (5)
r_b = \begin{cases} \max(h_y, t_y) & \max(h_y, t_y) \mod 2 = n \mod 2 \\ \max(h_y, t_y) + 1 & \text{otherwise} \end{cases} \quad (6)
```

通过此方法获得的值可能需要进行调整，以符合原始网格的尺寸。请注意，剥离操作后，某些子图可能仍为空。

如果 h 不是 R(m, n) 中的邻近角空洞，但在 R5 中是邻近角空洞，则需要进一步调整。如果 R5 是一个 1-矩形，我们需要通过从 R1 或 R4 移动 2 列来调整边界。这样我们就得到了四个偶数大小的子图 R1 到 R4，以及一个包含 s、t 和 h 的子图 R5。

### R5 中的最长路径。

剥离操作和调整后，R5(n5, ns) 可能出现以下情况之一：

- A m5, ns ≤ 3。
- B m5 = 2，ns ≥ 4 或 m5 ≥ 4，ns = 2。
- C m5 = 3，ns ≥ 4 或 m5 ≥ 4，ns = 3。
- D m5 = 4，ns ≥ 4 或 m5 ≥ 4，ns = 4。
- E 其他情况。

我们将分别求解每种情况。

对于情况 A，可以通过枚举所有可能的情况轻松找到最长路径（注意其中一些是同构的）。

对于情况 B，R5(m5, ns) 是一个 2-矩形。如果 sx 和 tx 都小于 hx（或者类似地 sy 和 ty 都大于 hy），我们只考虑由空洞界定的 2-矩形，并使用标准网格算法。

如果空洞位于 s 和 t 之间（即 sx ≤ hx ≤ tx），我们将 s'、t' 表示为分别位于 s、t 侧的空洞的对角邻接顶点。然后，使用标准网格算法创建从 s 到 s'（以及从 t 到 t'）的最长路径。在这种情况下，R5 的最长路径是通过使用从 s' 到 t' 的窄路径连接这两条路径得到的，如图 4 所示。在这种情况下，如果 s（或 t）位于从 s' 到 t' 的窄路径上，我们只需省略相应部分。

为处理情况 C 和 D，我们首先需要检查顶点 s、t 是否可以分离为 R5 的两个子图，即情况 C 中的一个 1-矩形和一个 2-矩形，或情况 D 中的两个 2-矩形。如果此操作可行，
![](img/207b1156b3e1975e9436d1783250becc_96_0.png)

图 4. 情况 B 的最长路径示例。

我们将找到合适的连接顶点以连接部分路径，并通过连接这些子图中的最长路径来获得 R5 的最长路径。此方法在情况 C 中的应用如图 5 所示。如果此尝试失败，我们将使用情况 E 的通用方法。

![](img/207b1156b3e1975e9436d1783250becc_96_1.png)

图 5. 情况 C 的最长路径示例。

最后，为确定情况 E 中的最长路径，我们使用收敛方法使 s、t 更接近 h。R5 将被分割为 R5^small 和 R5^large。选择距离 h 最远的 s 或 t。然后，如果另一端顶点不会被涉及，将其分割为一个表示为 R5^small 的 2-矩形；否则，分割为一个 1-矩形。R5 的其余部分表示为 R5^large。在 R5^small 中找到 s' 或 t'，它可以是到另一端顶点最远的顶点，并可用于优先构建哈密顿路径。然后，为 R5^small 构建最长路径或哈密顿路径，并将 R5^large 作为从第二步开始的新 R5 来求解。递归地，可以在 R5 中构建最长路径。

此方法的伪代码可在算法 2 中找到，而图 6 显示了在示例图上的操作。

### 连接路径。

在为 R5 创建最长路径后，我们为 Ri（i ∈ {1,2,3,4}）创建哈密顿回路，这很平凡，因为它们都是偶数大小。使用类似于 [8] 的邻接边将所有回路与 R5 中的最长路径连接起来，得到完整路径 P。

如果路径 PR5 未达到 R5 中的上界，即 PR5 ≠ U(R5(m5, n5), s, t, h)，可能还需要最后一次调整。其目的是通过添加两个相邻顶点来改进路径，前提是它们不在路径中且与路径中的一条边平行。考虑到本节描述的方法，我们有以下定理。

定理 1. 带有一个空洞的网格上的端到端最长路径问题可以在 O(mn) 时间内求解。

![](img/207b1156b3e1975e9436d1783250becc_97_0.png)

图 6. 情况 E 的收敛方法。

```
Algorithm 2: Constructing a longest path in R_5
Data: A longest path instance (R_5(m_s, n_s), s, t, h)
Result: A longest path P(R_5(m_s, n_s), s, t, h)
BEGIN
if both m_s, n_s <= 3 then
    return longest path from dictionary for P(R_5(m_s, n_s), s, t, h);
else if m_s = 2 and n_s >= 4, or m_s >= 4 and n_s = 2 then
    if hole is between s, t then
        create s', t' diagonally from the hole;
        find longest paths P_s, P_t in these two solid 2-rectangles;
        return path obtained by joining P_s, P_t in the narrow spot;
        create R_5(m_s, n_s) - a solid 2-rectangle containing s, t delimited by the hole;
        return longest path P(R_5(m_s, n_s), s, t);
else if m_s = 3 and n_s >= 4, or m_s >= 4 and n_s = 3 then
    if R_5 can be split into 1-rectangle and 2-rectangle, separating s and t then
        split R_5 as mentioned to R_s, R_t (s \in R_s, t \in R_t);
        find junction vertices s' \in R_s, t' \in R_t;
        return the longest path P(R_s, s, s') + P(R_t, t', t);
else if m_s = 4 and n_s >= 4, or m_s >= 4 and n_s = 4 then
    if R_5 can be split into two 2-rectangles, separating s and t then
        split R_5 as mentioned to R_s, R_t (s \in R_s, t \in R_t);
        find junction vertices s' \in R_s, t' \in R_t;
        return the longest path P(R_s, s, s') + P(R_t, t', t);
Split R_5 into R_{smallest}^2 and R_{largest}^2, where R_{smallest}^2 is rectangle with the farthest
vertex and R_{large}^2 is the rest of R_5, which has the closer vertex and h;
return P(R_{large}^2, s', s') + Constructing a longest path in R_5(R_{large}^2, s', t, h);
END
```

## 4 结论

本文针对带有缺失顶点的网格上的端到端最长路径问题，提出了一种线性时间算法。未来研究预计将集中于处理包含更多顶点的空洞或多个空洞的情况。然而，根据 [6] 的结果，带有任意数量空洞的网格的一般情况是 NP-完全的。因此，带有 k 个空洞（其中 k 为常数）的网格问题仍然是一个未解决的问题。

## 致谢

该工作部分得到台湾科学技术部的支持，合同编号为 MOST 103-2221-E-259-030。

## 参考文献

- 1. Bulterman, R., van der Sommen, F., Zwaan, G., Verhoeff, T., van Gasteren, A., Feijen, W.: On computing a longest path in a tree. Inf. Process. Lett., 81(2), pp. 93-96 (2002)
- 2. Garey, M.R., Johnson, D.S.: A guide to the theory of NP-completeness computers and intractability, pp. 338 (1979)
- 3. Garey, M.R., Johnson, D.S., Tarjan, R.E.: The planar hamiltonian circuit problem is NP-complete. SIAM J. Comput., 5(4), pp. 704-714 (1976)
- 4. Hamilton, W.R.: Memorandum respecting a new system of roots of unity. Philosophical Magazine, 12(4), pp. 446 (1856)
- 5. Ioannidou, K., Nikolopoulos, S.D., Mertzios, G.B.: The longest path problem has a polynomial solution on interval graphs. Algorithmica, 61(2), pp. 320-341 (2011)
- 6. Itai, A., Papadimitriou, C., Szwarcfiter, J.: Hamiltonian paths in grid graphs. SIAM J. Comput., 11(4), pp. 676-686 (1982)
- 7. Keshavarz-Kohjerdi, F., Bagheri, A.: An efficient parallel algorithm for the longest path problem in meshes. The Journal of Supercomputing, 65(2), Springer US (2013)
- 8. Keshavarz-Kohjerdi, F., Bagheri, A., Asgharian-Sardroud, A.: A linear-time algorithm for the longest path problem in rectangular grid graphs. Discrete Applied Math., 160(3), pp. 210-217 (2012)

