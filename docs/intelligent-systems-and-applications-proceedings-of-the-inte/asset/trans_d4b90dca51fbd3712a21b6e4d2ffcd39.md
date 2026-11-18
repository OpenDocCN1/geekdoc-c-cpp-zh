

![](img/207b1156b3e1975e9436d1783250becc_1191_0.png)

图 1. 两个视频以时间差 \(\bar{t}\) 创建。A 的部分内容与 B 的内容同质。

\[
\bar{t} = \arg \min_{-\bar{N}_B \le d \le \bar{N}_A} c(\mathbf{F}_A, \mathbf{F}_B, t),\\
\text{where } c(\mathbf{F}_A, \mathbf{F}_B, t) = \begin{cases} \frac{1}{N} \sum_{i=1}^N \Gamma(F_{A,i+d}, F_{B,i}) & \text{if } t \ge 0 \\ \frac{1}{N} \sum_{i=1}^N \Gamma(F_{A,i}, F_{B,i-d}) & \text{otherwise} \end{cases},\\
\text{and } \Gamma(F_{A,k}, F_{B,k}) = \sum_{k=1}^{\bar{N}} (f_{A,k}(k) - f_{B,k}(k))^2.
\]

在 (1) 中，\(c(\mathbf{F}_A, \mathbf{F}_B, t)\) 是给定时间 \(t\) 下 \(\mathbf{F}_A\) 与 \(\mathbf{F}_B\) 之间的平均差异。函数 \(\Gamma(F_{A,k}, F_{B,k})\) 和符号 \(N\) 分别表示 \(F_{A,k}\) 与 \(F_{B,k}\) 之间的平方差之和和重叠特征集的长度。符号 \(d\) 是一个可控因子，用于防止 \(N\) 小于 \(d\)。分析 BFM 的计算复杂度，比较的特征向量总数为 \(N_A \times N_B - (1+d) \times d\)，如图 2(a) 所示。

## 3 快速视频排序方案

### 3.1 特征提取

所提出的快速视频排序算法 (ViSA) 包含三个重要阶段：特征提取、快速特征匹配和按时间顺序排列。对于视觉特征提取，视频预先以帧率 \(T_f\) 每秒帧数 (fps) 转换。ViSA 采用颜色直方图作为视觉特征。设 \(R_{x,y}\)、\(G_{x,y}\)、\(B_{x,y}\) 分别为 (x,y)-th 像素的红、绿、蓝值。计算量化颜色的索引（简写为 \(c_{x,y}\)）以生成颜色直方图，定义如下：

\[
c_{x,y} = \lfloor R_{x,y}/Q_{255} \rfloor \times Q_x + \lfloor G_{x,y}/Q_{255} \rfloor \times Q_y + \lfloor B_{x,y}/Q_{255} \rfloor,
\] (2)

其中 \(Q_i\) 表示第 \(i\) 种原色的量化步长，且 \(i \in \{r, g, b\}\)。符号 \(\lfloor \dots \rfloor\) 表示向下取整函数。

![](img/207b1156b3e1975e9436d1783250becc_1192_0.png)

图 2. 使用 (a) 暴力匹配和 (b) 快速特征匹配表示比较的特征向量。非黑色像素表示由视频 A 的第 x 个特征向量和视频 B 的第 y 个特征向量计算得到的特征差异。

对于音频特征提取，声学信号预先以采样率 44.1 kHz 和 128 kbps 转换。从转换后的声学信号中提取时长为 \(T_w\) 秒的短时声学信号，并通过偏移 \(T_s\) 秒提取下一个短时信号。随后，对每个短时信号应用快速傅里叶变换 (FFT) 生成频谱。频谱功率使用三角重叠窗映射到梅尔刻度，梅尔刻度系数进一步通过对数运算重新缩放。最后，对梅尔-对数缩放功率应用离散余弦变换 (DCT) 得到梅尔频率谱，其幅度称为梅尔频率倒谱系数 (MFCCs)。MFCCs 的详细内容已在 [8] 中阐述。

假设存在一个采样率为 44.1 kHz 的 M 长声学信号，短时声学信号的总数为 \(\lceil M/44100 - T_w / T_s \rceil + 1\)。第 \(i\) 个音频特征集 \(\mathbf{F}_i\) 由 \(N_t\) 个特征向量组成，第 \(j\) 个特征向量 \(F_{i,j}\) 由 \(K\) 个梅尔频率谱系数组成。我们将 \(\mathbf{F}_A\) 和 \(\mathbf{F}_B\) 组合为 \(\mathbf{F} = [\mathbf{F}_A, \mathbf{F}_B]\)，然后通过主成分分析 (PCA) 转换 \(\mathbf{F}\)。利用第一个 \(m\) 个主成分（维度为 \(1 \times K\)，简写为 \(\mathbf{u}_1, \mathbf{u}_2, ..., \mathbf{u}_m\)）生成新的特征向量（\(F'_{i,j}\)，维度为 \(1 \times m\)），定义如下，

\[
F'_{i,j} = [\mathbf{u}_1, \mathbf{u}_2, ..., \mathbf{u}_m]^T F_{i,j}.
\] (3)

在实验中，参数设置为 m=3。

### 3.2 快速特征匹配

图 2(a) 描绘了 BFM 的差异计算工作量。(x,y)-th 非黑色像素表示 A 的第 x 个特征向量与 B 的第 y 个特征向量之间的计算差异。为了减少特征匹配的时间，我们提出了快速特征匹配 (FFM)。图 2(b) 展示了四个图表，描绘了 FFM 的四个级别。显然，FFM 比较的特征向量数量少于 BFM。FFM 的步骤描述如下：

- 步骤 1：设 \(N_A\) 和 \(N_B\) 分别为特征集 \(\mathbf{F}_A\) 和 \(\mathbf{F}_B\) 的长度。两个变量 \(d\) 和 \(r\) 是可控因子。\(\mathbf{F}_A\) 和 \(\mathbf{F}_B\) 之间重叠特征集的长度必须大于 \(d\)，且平均差异最小的 r-percent 数量的组合将保留到下一级特征匹配。组合定义为图 2(a) 中显示的计算差异序列。

- 步骤 2：特征匹配第 \(i\) 级的组合数量公式如下，

\[
L_i = \begin{cases} N_A + N_B - 2d - 1, & \text{if } i = 1, \\ \max\{\lceil r \times L_{i-1} \rceil, r_1\}, & \text{otherwise,} \end{cases}
\] (4)

其中 \(r_1\) 是一个阈值，用于防止 \(L_i\) 过小。设 \(\bar{N}\) 表示重叠特征集的最大长度。快速特征匹配的最大级别为 \(l_{max} = \lceil \min\{N_A, N_B\}/\bar{N} \rceil\)。例如，在图 2(b) 的情况下，\(l_{max}\) 为 4。

- 步骤 3：\(L_i\) 个组合的索引集定义为 \(\Gamma_i = \{a_{i,1}, a_{i,2}, \dots, a_{i,L_i}\}\)，其中 \(a_{i,j}\) 表示第 \(i\) 级第 \(j\) 个组合的索引。第 \(i\) 级第 \(j\) 个组合的平均差异（简写为 \(e_{ij}\)）根据以下公式计算，

\[
e_{i,j} = \frac{1}{\bar{N}_{i,j}} \left( \bar{N}_{i-1,j} e_{i-1,j} + \sum_{t=1}^{j} \Gamma(F_{A, \tau_{A,t}}, F_{B, \tau_{B,t}}) \right)
\]

\[
\bar{N}_{i,j} = \bar{N}_{i-1,j} + \bar{N},
\]

\[
\tau_{A,j} = j \,(N_B - d) + \bar{N}_{i-1,j},
\]

\[
\tau_{B,j} = j \,(N_B - d) - k + \bar{N}_{i-1,j}, \text{and } j \in I.
\] (5)

其中 \(\bar{N}_{i-1,j}\) 表示第 \(i\) 级第 \(j\) 个组合的重叠特征集总长度。符号 \(\tau_{A,j}\) 和 \(\tau_{B,j}\) 表示第 \(i\) 级第 \(j\) 个组合中 \(\mathbf{F}_A\) 和 \(\mathbf{F}_B\) 的偏移量。函数 \(\Gamma(F_{A,u}, F_{B,v})\) 计算 \(F_{A,u}\) 和 \(F_{B,v}\) 之间的差异，并重新公式化为，

\[
\Gamma(F_{A,u}, F_{B,v}) = \begin{cases} \frac{1}{u_{max} - u_{min}} \frac{\min\{f_{u,n}(k), f_{v,n}(k)\}}{\max\{f_{u,n}(k), f_{v,n}(k)\}} & \text{for visual feature,} \\ \left\| F_{A,u} - F_{B,v} \right\|^2 & \text{for audio feature.} \end{cases}
\] (6)

在 (6) 中，\(f_{u,n}(k)\) 表示 \(F_{u,n}\) 的第 \(k\) 个直方图箱的值，其中 \(u \in \{A, B\}\)。

- 步骤 4：在第 \(i\) 级选择 \(L_{i+1}\) 个可能的组合，这些组合具有 \(L_{i+1}\) 个最小的平均差异。这些组合将保留到第 \( (i+1) \) 级，且 \( L_{i+1} \) 由 (4) 给出。

- 步骤 5：重复步骤 2 和步骤 3，直到无法再进行下一级。对应于最小平均差异的组合的第一个索引根据以下公式找到，

\[
a'_i = \underset{\substack{i_1=i_{max}, i_2=i_{max}-1, \dots, i_{L_{i+1}}=i_{max}-L_{i+1}+1 \\ \{i_1, i_2, \dots, i_{L_{i+1}}\} \subset \{1, 2, \dots, i_{max}\}}}{\arg \min} \left| \mathcal{E}_{i_{max}} \right|^*,
\] (7)

组合的第二个索引根据以下公式找到，

\[
a'_j = \underset{\substack{j_1=j_{max}, j_2=j_{max}-1, \dots, j_{L_{i+1}}=j_{max}-L_{i+1}+1 \\ \{j_1, j_2, \dots, j_{L_{i+1}}\} \subset \{1, 2, \dots, j_{max}\}}}{\arg \min} \left| \mathcal{E}_{j_{max}} \right|^*,
\] (8)

其中 \( \tau_2 \) 是一个阈值。

- 步骤 6：两个平均差异的比率通过 \( R = \xi_{max} a'_1 / \xi_{max} a'_2 \) 计算。如果 \( R \) 小于阈值 \( \tau_3 \)（即 \( R < \tau_3 \)），则估计的时间差显著。否则，两个视频 A 和 B 不重叠。A 和 B 之间的时间差估计如下，

\[
\Delta(A, B) = \begin{cases} (a'_i - (N_A - d)) \times T_s, & \text{if } R < \tau_3 \text{ and audio feature is used,} \\ (a'_i - (N_A - d)) \times T_f, & \text{if } R < \tau_3, \\ \{\}, & \text{if } R \ge \tau_3, \end{cases}
\] (9)

其中 {} 为空，意味着估计的时间差不显著。此外，\( \Delta(A, B) = -\Delta(B, A) \)。

### 3.3 按时间顺序排列

按时间顺序排列的目标是建立视频之间的关系。两个视频之间的关系定义如下，

\[
\Phi(A, B) = \begin{cases} 1 + \frac{\Delta(A, B)}{\max(N_A, N_B)}, & \text{if } \Delta(A, B) \ge 0 \text{ and } \Delta(A, B) + t_b > t_A, \\ -1, & \text{if } \Delta(A, B) < 0 \text{ and } \Delta(A, B) + t_b < t_A, \\ \frac{\Delta(A, B) + \varsigma}{\max(N_A, N_B)}, & \text{if } \Delta(A, B) \ge 0 \text{ and } \Delta(A, B) + t_b \le t_A, \\ -0.5, & \text{if } \Delta(A, B) < 0 \text{ and } \Delta(A, B) + t_b \ge t_A, \\ 0, & \text{if } A = B \text{ or } \Delta(A, B) = \{\}. \end{cases}
\] (10)

