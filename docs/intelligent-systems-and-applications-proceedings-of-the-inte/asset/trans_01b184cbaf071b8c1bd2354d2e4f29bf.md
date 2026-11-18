

## 3.3 复杂事件序列编码

在复杂事件序列编码阶段，我们将每个频繁同时事件集与一个唯一 ID 关联，并构建由这些 ID 组成的编码事件序列 EES。

示例 2. 考虑图 1(a) 中的序列，minsup = 5。处理 TEM-SES 的阶段 1 后，得到的频繁同时事件集及其最小出现集如图 2 所示。对于同时事件集，其出现集等于其最小出现集。然后，我们将每个频繁同时事件集与一个唯一 ID 关联，例如，同时事件集 (A, C, F) 编码为 ID #3。如图 3 所示，编码事件序列记录了每个时间点发生的频繁同时事件集的集合。例如，#1、#4 和 #10 在时间点 7 发生，这意味着同时事件集 (A)、(A, F) 和 (F) 在时间点 7 发生。

## 3.4 挖掘频繁目标剧集

TEM-SES 的完整算法如图 4 所示。第 1 行和第 2 行分别代表 TEM-SES 的阶段 1 和阶段 2。第 4 行代表 TEM-SES 的阶段 3。TEM-SES 在挖掘过程中仅生长目标剧集。TEM-SES 通过将 ID 与频繁目标剧集进行串联来生成新的目标剧集。

| ID | 频繁 SES | 最小出现集 |
|---|---|---|
| #1 | (A) | {[1,1], [4,4], [7,7], [8,8], [11,11], [14,14]} |
| #2 | (A, C) | {[1,1], [4,4], [8,8], [11,11], [14,14]} |
| #3 | (A, C, F) | {[1,1], [4,4], [8,8], [11,11], [14,14]} |
| #4 | (A, F) | {[1,1], [4,4], [7,7], [8,8], [11,11], [14,14]} |
| #5 | (B) | {[3,3], [6,6], [9,9], [12,12], [16,16]} |
| #6 | (B, D) | {[3,3], [6,6], [9,9], [12,12], [16,16]} |
| #7 | (C) | {[1,1], [4,4], [8,8], [11,11], [14,14], [15,15]} |
| #8 | (F) | {[1,1], [4,4], [8,8], [11,11], [14,14], [15,15]} |
| #9 | (D) | {[3,3], [6,6], [9,9], [12,12], [14,14]} |
| #10 | (F) | {[3,3], [5,5], [6,6], [8,8], [12,12], [13,13], [16,16]} |

图 2. 频繁同时事件集示例

```
#10 #10 #10 #10 #10
#8 #8 #8 #8 #8
#7 #7 #7 #7 #7
#4 #4 #4 #4 #4 #10
#3 #3 #3 #3 #3 #3 #3 #9
#2 #2 #2 #2 #2 #2 #2 #2 #9
#1 #1 #1 #1 #1 #1 #1 #1 #7 #7 #7 #7 #5
 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16
```

图 3. 编码事件序列示例

给定编码事件序列 $S' = (s', T_n, T_s)$、频繁目标剧集 $\alpha$ 和 $m\alpha(\alpha) = \{[t_{a1}, t_{e1}], [t_{a2}, t_{e2}], ..., [t_{ak}, t_{ek}]\}$。在过程 $Tegrowth` 中，当我们发现以 $\alpha$ 结尾的目标剧集时，我们扫描起始时间为 $(T_s)$ 和 $(t_{e_i} - maxdur)` 中的最大值，结束时间为所有 $i$ ($1 \le i \le k$) 的 $(t_{a_i} - 1)` 的子序列（第 12-15 行）。然后，如果出现是最小的，则将其追加到新目标剧集的最小出现集中（第 16-18 行）。如果新目标剧集的支持度不小于 $minsup`，则它是频繁目标剧集。算法随后通过递归运行 $Tegrowth` 来生长剧集，直到无法再进行模式生长（第 19-23 行）。

```
Algorithm: TEM-SES
Input: (1) CS: complex event sequence; (2) minsup: minimum support;
(3) maxdur: maximum time duration; (4) ter: target event type;
Output: Set of frequent target episodes FTEP and set of prefix episodes of frequent target episodes PFTE
01. Mining frequent simultaneous events set FSE and cache their occurrences;
02. Associate each fse in FSE with a 1D fdi and construct the encoded sequence EES by the FID composed of all the fdi;
03. Add fdi of ter to set of encoded frequent target episodes EFTE;
04. For each fdi of fse, mo(fdi, fdi of ter);
05. For each fdi of fse, EFTE = EFTE U mo(fdi);
06. FindPFTE(EFTE);
07. Set FTEP = decode(EFTE) and PFTE = decode(PFTE);
08. Output FTEP and PFTE;
Procedure: Tegrowth($\alpha$, mo($\alpha$))
09. For each fdi in FID do
10. Initialize fdi.count = 0;
11. For each mo = [t_a, t_e] in mo($\alpha$) do
12. For each time t between [max(T_s, t_e - maxdur), (t_a - 1)] do
13. Set front-id set = {id | id occurs at time t in EES};
14. For each id in front-id set do
15. Set new occurrence = [t, t];
16. If (fdi.count >= 1 && mo(serial-concat(id, $\alpha$))) then
17. fdi.count = fdi.count + 1;
18. Add new occurrence to mo(serial-concat(id, $\alpha$));
19. For each fdi in FID do
20. If (fdi.count >= minsup) then
21. Set new episode $\beta$ = serial-concat($\alpha$, fdi);
22. Add $\beta$ to EFTE;
23. Tegrowth($\beta$, mo($\beta$));
Procedure: FindPFTE($\alpha$ = <id1, id2, ..., idk>)
24. Set $\beta$ = <id1, id2, ..., idk-1>, prefix episode $\gamma$ = <id>, and mo($\gamma$) = mo(id);
25. For i = 2 to k do
26. temporal join($\beta$, id in $\beta$);
27. Update $\gamma$ = serial-concat($\gamma$, id in $\beta$);
28. Update mo($\gamma$) = mo(serial-concat($\gamma$, id in $\beta$));
29. Add $\gamma$ to the set of prefix episodes of encoded frequent target episode PFTE;
```

图 4. TEM-SES 算法伪代码

示例 3. 考虑图 2 中的 minsup = 5 和 maxdur = 5。处理 TEM-SES 的阶段 1 和阶段 2 后，图 2 和图 3 分别显示了频繁同时事件集的出现集和编码事件序列。如果目标事件类型是 C，则目标事件类型的 ID 为 #7。因此，我们只发现以 #7 结尾的剧集。在 Tegrowth 中，通过扫描 EES 的那些子序列 S1 = (s1, 1, 3)、S2 = (s5, 3, 7)、S3 = (s5, 6, 10)、S4 = (s5, 9, 13) 和 S5 = (s5, 10, 14)，我们得到频繁目标剧集 <#1, #7>、<#2, #7>、<#3, #7>、<#4, #7>、<#7, #7>、<#8, #7> 和 <#10, #7>，并缓存它们关联的最小出现集。使用 Tegrowth 查找以 <#1, #7> 结尾的目标剧集，然后可以通过递归应用上述过程直到无法再生长模式来挖掘完整的频繁目标剧集集合。

## 3.5 挖掘频繁目标剧集的前缀剧集

在 TEM-SES 的阶段 3 之后，我们得到完整的频繁目标剧集（FTE）集合。对于目标剧集规则生成，我们需要在第 5-6 行中为每个 SE-size(a) = l 的频繁目标剧集 a 找到 SE-size = 1 的前缀剧集。图 4 还概述了 TEM-SES 的 FindPFTE 伪代码。在 FindPFTE 中，我们通过时间连接从子剧集的最小出现集计算每个前缀剧集的最小出现。给定剧集 a = (SE1, SE2, ..., SEk) 和剧集 β = {SE'} 及其最小出现集 mo(a) = {[t1a, t1a], ..., [tka, tka]} 和 mo(β) = {[t1β, t1β], ..., [tmβ, tβ]}。剧集 α 和 β 的时间连接操作旨在计算新剧集 serial-concat(α, β) 的所有最小出现。它定义为间隔 [t1α, tβ] 的集合，使得 t' > tα，且 [t1α, tβ] 是所有 i (1 ≤ i ≤ m) 的 serial-concat(α, β) 的最小出现（图 4 中的第 24-29 行）。

示例 4. 给定频繁目标剧集 <#2, #5, #7>，其中 #7 是目标事件类型的 ID。<#2, #5, #7> 的前缀剧集是 <#2, #5>，我们通过调用 #2 和 #5 的时间连接操作来计算 mo(<#2, #5>)。如图 2 和图 3 所示，mo(#2) = {[1, 1], [4, 4], [8, 8], [11, 11], [14,14]} 和 mo(#5) = {[3, 3], [6, 6], [9, 9], [12, 12], [16, 16]}，因此 mo(<#2, #5>) = {[1, 3], [4, 6], [8, 9], [11, 12], [14, 16]}。

## 4 实验评估

在本节中，我们在合成数据集上报告所提算法的性能。实验在一台配备 2.80 GHz Intel Pentium D 处理器、4 GB 内存且操作系统为 Microsoft Windows 7 64 位的 PC 上进行。所有算法均使用 Java 实现。

为评估我们方法的性能，我们遵循参考文献 [12]，使用 IBM 数据生成器 [1] 设计一个复杂事件序列模拟器，以生成具有不同参数的合成数据集。正如我们在问题定义中定义的那样，输入是一个复杂事件序列，其中有许多事件同时发生。执行我们的所提算法后，我们可以从复杂事件序列中找到频繁剧集。我们的模拟器基于此假设设计，所有参数的描述列于表 1 中。在实验中，我们比较

