

Modulation m 是用户可以接收的最高速率调制。共有 G 个多播组，在每个组 g 中，有 N^g 个用户，其中 N_m^g 个用户是 m 调制用户。每个用户都有其首选的应用速率要求，但组 g 中的 m 调制用户必须接收相同的视频层。因此，组 g 的用户具有相同的应用速率要求 R_m^g。每个组 g 的视频数据被分割为 L 层，每层 l 具有一个应用速率 \lambda^{g,l}。令 \gamma_m 为使用调制 m 的单个瓦片所携带的应用速率。那么，如果层 l 使用调制 m 传输，在物理层需要 \theta_m^{g,l} = \lceil \frac{\lambda^{g,l}}{\gamma_m} \rceil 个瓦片。决策变量定义为 x_m^{g,l}，如果组 g 的层 l 被选定使用调制 m 传输，则其值为 1；否则，值为 0。换句话说，决策变量表示组 g 的视频数据的层 l 是否被选定使用特定调制 m 传输，否则为 0。注意，如果 m' \le m，m 调制用户也可以接收调制 m'。因此，对于组 g 中的 m 调制用户，应用速率可以表示为 v_m^g = \sum_{l \in L} \theta_m^{g,l}，其中如果 m' \le m，则 v_{m'}^g \le v_m^g。

我们现在定义基于层编码视频多播的最小能耗问题。一个 OFDMA 帧包含 T x K 个瓦片。设存在 |M| 种可能的调制和 |G| 个多播组。每个组 g 有 N_m^g 个 m 调制用户，需要应用速率 R_m^g。组 g 的视频数据被分割为 L 层，每层 l 的应用速率为 \lambda^{g,l}。单个瓦片使用调制 m 携带应用速率 \gamma_m。问题的目标是找到一个可行的分配方案，使所有用户接收请求视频数据的总能耗最小。我们正式陈述问题如下：

Minimize $AS = \sum_{\forall g \in G} \sum_{\forall l \in L^g} \sum_{\forall t \in T} \mu_t^{g,l}$ (1)

为了优化能耗，问题被分为两个子问题。第一个子问题是确定所选层的调制并将可用瓦片分配给所选层。提出了基于 SVC 的层确定方案（LDS）来解决第一个子问题。层确定方案的目标是最小化请求瓦片的总数。第二个子问题是调度符号以最小化能耗。提出了互补匹配算法（CMA）来解决第二个子问题。互补匹配算法的目标是最小化活跃符号的总数。

## 3 基于 SVC 的层确定方案（LDS）

本节提出了一种层确定方案，用于确定 SVC 所选层的传输调制。层确定方案的目标是最小化请求瓦片的总数。基于 OFDMA 框架，帧的可用瓦片总数表示为 A。请求瓦片数表示为 \tau_m^g，即组 g 在调制 m 下的请求瓦片数。首先，可用瓦片的值为 A，即 T x K，其中 T 是符号数，K 是 DL 子帧中的子信道数。在计算接收应用速率 \tau_m^g 的值之前，必须在 LDS 算法第 3-10 行确定每个组每个调制的已用层集合 L_m^g。由于 SVC 方案限制了已用层的顺序，确定策略是从最小索引到最大索引选择层以满足瓦片需求。层按递增顺序采用，直到瓦片要求 $R_m^g$ 得到满足。接收应用速率 $\tau_m^g$ 在 LDS 算法第 11 行，通过输入集 $T$ 的元素 $t$ 对子集 $M_g$ 中的所有调制 $m$ 和集合 $G$ 中的所有组 $g$ 进行计算。

LDS 方案的步骤 1 在 LDS 算法第 12 行提供了瓦片分配的候选调制集。组 g 具有最大效用的候选调制 $\hat{M}_g$ 由公式 (2) 确定。

$$
\bar{m}_g = \arg \max_{m \in M_g} \frac{\sum_{l \in L_g^m} \lambda^{g,l}}{\sum_{l \in L_g^m} \theta_m^{g,l}}, \forall g \in G \tag{2}
$$

LDS 算法的步骤 2，从候选调制集中选择一个具有最大效用的需求 $\tau_m^{g*}$，在 LDS 算法第 13 行。如果可用瓦片数 A 大于所需瓦片数，则在 LDS 算法第 15 行将瓦片数 $\tau_m^{g*}$ 分配给组 g。可用瓦片数 A 的值以及 $\mathbb{L}_{\hat{m}_g}^g$ 中所有层 $l$ 的变量 $\tau_m^{g*}$ 在 LDS 算法第 16-17 行更新。选定的 $\bar{m}_g$ 在 LDS 算法第 18 行从 $M_g$ 中移除并添加到 $\bar{M}_g$ 中。其中 $\bar{M}_g$ 表示已分配瓦片的调制集。然后，LDS 过程进入步骤 3 以更新瓦片需求。否则，LDS 算法的分配过程在第 20 行终止。如果所有组都已满足需求瓦片，则 LDS 算法的分配过程也在第 3 步的第 23 行终止。否则，瓦片需求在 LDS 算法第 24-35 行更新。首先，需要在 $M_g$ 中识别最大调制 $MaxM$ 和最小调制 $MinM$ 的边界。如果调制 $i \in M_g$ 的索引大于 $MaxM$，则调制 $i$ 的瓦片需求在 LDS 算法第 28-30 行更新。如果调制 $i \in M_g$ 的索引小于 $MinM$，则调制 $i$ 的瓦片需求在 LDS 算法第 31-32 行更新。否则，调制 $i \in M_g$ 的瓦片需求在 LDS 算法第 33-35 行更新。

## 4 互补匹配算法（CMA）

为了最小化每个 SS 的活跃符号数，所提出的互补匹配算法通过初始化和四个阶段处理瓦片分配。CMA 方案的输入 $X = \{x_1, x_2, \dots, x_{|X|}\}$ 由 LDS 方案生成。由于输入请求 $x_i \in X$ 的值为 $\alpha_i \times K + \beta_i$，请求集 X 可以在初始化阶段第 2 行按 $\beta$ 值分割为 K 个子集。然后，$X = \{X^{(0)}, X^{(1)}, \dots, X^{(K-1)}\}$，其中请求子集 $X^{(k)}$ 表示所有请求 $x_i \in X^{(k)}$ 的 $\beta$ 值为 k。所需符号总数 T 在第 3 行估计。最后一个符号的剩余瓦片数 $|X_{et}|$ 在第 4 行估计。

$\beta_l + \beta_j = K$ 的情况在 CMA 算法的阶段 1 中调度。$\beta_l + \beta_j = n \times K$ 的情况在 CMA 算法的阶段 2 中调度。阶段 1 和阶段 2 之后

### 算法 1：基于 SVC 的层确定方案（LDS）

```
Input: T, K, N = {N_m^g | \forall m \in M_g, \forall g \in G}, R = {R_m^g | \forall m \in M_g, \forall g \in G},
\Theta = {\theta_m^{g,l} | \forall m \in M_g, \forall l \in L^g, \forall g \in G}, \Lambda = {\lambda^{g,l} | \forall l \in L^g, \forall g \in G}
Output: Z = {z_m^{g,l} | \forall m \in M_g, \forall l \in L^g, \forall g \in G}
1 Initialization:
2 Total available tiles : A \leftarrow T \times K
3 determining the set of transmission layer
4 for \forall g \in G do
5 for \forall m \in M_g do
6 L_m^g \leftarrow { }
7 for l = 1 to L do
8 if R_m^g > 0 then
9 R_m^g \leftarrow R_m^g - \lambda^{g,l}
10 \hat{L}_m^g \leftarrow \hat{L}_m^g \cup { l }
11 z_m^g = \sum_{l \in L} \theta_m^{g,l} , \forall m \in M_g and \forall g \in G
12 Step 1: determine the candidate modulation \bar{m}_g of group g that has maximum utility by Eq.(2)
13 Step 2: select one requirement \tau_{\bar{m}_g}^g with maximum utility from candidate modulation set
14 if available tiles A \ge \tau_{\bar{m}_g}^g then
15 assign \tau_{\bar{m}_g}^g tiles to group g
16 A \leftarrow A - \tau_{\bar{m}_g}^g
17 z_{\bar{m}_g}^g \leftarrow 1, \forall l \in \hat{L}_{\bar{m}_g}^g
18 M_g \leftarrow M_g \setminus { \bar{m}_g } ; \hat{M}_g \leftarrow \hat{M}_g \cup { \bar{m}_g }
19 goto step 3
20 else terminate the assignment process
21 Step 3:
22 if all groups have been met the requirement tiles then
23 terminate the assignment process
24 else update the tile requirement
25 MaxM = max { m | m \in \hat{M}_g }
26 MinM = min { m | m \in \hat{M}_g }
27 for \forall i \in M_g
28 if i = MaxM then
29 L_i^g = L_i^g \cup L_{MinM}^g
30 z_i^g = \sum_{l \in L_i^g} \theta_i^{g,l}
31 else if i < MinM then
32 z_i^g = \sum_{l \in L_i^g} (\theta_i^{g,l} - \theta_{MinM}^{g,l})
33 else k = min { m | m \in \hat{M}_g and i < m }
34 j = max { m | m \in \hat{M}_g and m < i }
35 z_i^g = \sum_{l \in {L_i^g \cup L_j^g}} (\theta_i^{g,l} - \theta_k^{g,l})
36 goto Step 1
```

