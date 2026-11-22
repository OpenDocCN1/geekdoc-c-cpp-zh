

![](img/060e94bd0995d0022741c9074160fafb_357_0.png)

**图 9.20**
在区间 [-1, 1] × [-1, 1] 中均匀绘制 n = 50 个随机样本，对内接面积 A(D) 和 A(S) 进行近似。

单向通信调用 [8] 是 PGAS 语言（如 UPC++）中可用的远程副本的改编，将在下一章中详细说明。

## 9.10 附加练习

- 1. 设 S 为边长 l = 2 的实心正方形，D 为半径 r = 1 的实心圆盘，两者均以原点 (0, 0) 为中心。它们内接面积的商与 \(\pi\) 成正比，因为
  \[
  Q = \frac{A(D)}{A(S)} = \frac{\pi \cdot r^2}{l^2} = \frac{\pi}{4}.
  \]

  因此，可以通过在 S 中均匀绘制 n 个随机样本时落入 D 的点数比例来确定 \(\pi\) 的合理近似值。在极限 \(n \rightarrow \infty\) 下，我们重构内接面积 A(D) 和 A(S)（参见图 9.20）。使用 MPI 实现所述的蒙特卡洛算法，其中每个进程绘制 \(\frac{n}{\text{n\_processes}}\) 个样本。

- 2. Allreduce 是一个 MPI 集体通信操作，它执行归约并将结果额外广播到所有进程。实现一个函数，仅使用进程环中的 send 和 recv 例程来达到相同效果，如图 9.4 所示。具体来说，针对操作 MPI_SUM 和数据类型 MPI_INT 设计归约，作用于长度为 n 的数组，符合调用：MPI::COMM_WORLD.Allreduce(myA, n, MPI::INT, MPI::SUM)。

- 3. 复数 c = x + i \cdot y \in C（其中 x, y \in R）属于曼德尔布罗特集，当且仅当递归定义的复数序列 z_{n+1} = z_n^2 + c（初始条件 z_0 = 0）收敛，即 lim_{n->\infty} z_n 存在（一个有限值）。无需证明，可以表明每个平方半径 |c|^2 = x^2 + y^2 > 4 的复数 c 都会生成一个发散序列。因此我们

![](img/060e94bd0995d0022741c9074160fafb_358_0.png)

图 9.21 曼德尔布罗特集（黑色区域），每轴采样 1920 个点。

通过固定迭代次数后半径 |c| 小于 2 的所有复数 c 的集合来近似曼德尔布罗特集。它可以表示为一幅 2D 图像，其中 x 和 y 坐标分别表示复数的实部和虚部（参见图 9.21）。实现一个 MPI 程序，计算定义域 [-2, 1] × [-1.5, 1.5] 上曼德尔布罗特集的近似值，输入为每轴的样本数。

  - a. 使用静态分布分发像素（每个进程分配相同数量的像素）。
  - b. 测量程序的可扩展性。静态分布有哪些缺点？
  - c. 使用主从方式提高可扩展性。提示：在主进程中使用 Recv() MPI::ANY_SOURCE。

- 4. 标准集体通信例程是阻塞的。然而，其中一些也有非阻塞对应物，例如非阻塞广播：

  ```
  MPI::Request Ibcast(void *buffer, int count,
  MPI::Datatype & type, int root);
  ```

  类似于 Isend() 和 Irecv()，它们可以与 Wait() 和 Test() 结合使用。通过重叠计算和通信来提高第 9.8 节中介绍的 SUMMA 算法的性能。在进程执行第 k 次迭代的部分矩阵乘积之前，启动下一次迭代 k + 1 所需块的广播。提示：使用 MPI 的 C 接口中的 MPI_Ibcast()。

- 5. 如第 9.1 节所述，许多现代计算集群由多个节点组成，每个节点提供多个 CPU 核心。使用 MPI 进行节点间通信和 OpenMP 进行共享内存计算的混合实现通常比纯 MPI 方法获得更好的性能。

![](img/060e94bd0995d0022741c9074160fafb_359_0.png)

图 9.22 泊松方程求解示例。第一个面板说明了两个带正电的氢原子和一个带负电的氧原子在每个两个水分子（灰色剪影）中的分布 $f$。第二个面板描绘了相应的电势 $\phi$。最后一个面板提供了嵌入 3D 空间中的 $\phi$ 图，以便更好地可视化。

开发一个混合 OpenMP/MPI SUMMA 实现，其中每个进程使用 $n$ 个线程来并行化部分矩阵乘积。

- 6. 由于 GPU 越来越流行，HPC 中出现了一种趋势，即将支持 CUDA 的加速器连接到现代集群的计算节点。这些集群也称为异构平台。开发一个混合 CUDA/MPI SUMMA 实现，其中部分矩阵乘积使用 cuBLAS 库或手写 CUDA 内核并行执行。提示：许多 MPI 实现可以配置为 CUDA 感知。或者，您可以交错 CUDA 特定的内存拷贝和 MPI 提供的集体通信。

- 7. 设 $\Delta\phi(p) = f(p)$ 为带有非齐次项 $f(p) \neq 0$ 的泊松方程，类似于关于雅各比迭代的章节（参见图 9.22）。

  - a. 推导图像矩阵数据的相应更新规则：

    ```
    data[i, j] $\longleftarrow$ \frac{data[i + 1, j] + data[i - 1, j]}{4} + \frac{data[i, j + 1] + data[i, j - 1] - rho[i, j]}{4}
    ```

    其中 rho 是与 data 形状相同的 $f$ 的离散版本。

  - b. 设计一个 MPI 算法，将矩阵数据分布在二维瓦片网格上。利用派生数据类型在相邻块之间高效通信列。

  - c. 比较采用一维瓦片分布的算法与您新颖的二维分区在合理进程数下的运行时间。您能否用理论思想支持您的实验测量？

- 8. Smith-Waterman 算法用于生物信息学中对长度为 $m$ 和 $n$ 的一对蛋白质或核苷酸序列 [16] 进行比对（成对序列比对）。该算法包含两个主要步骤：

  - 松弛步骤：松弛二维评分矩阵表。给出了一个顺序参考代码如下：

    ```
    1 int n, m; // specified by the user
    2
    3 // char arrays of length n and n
    4 char *seq0 = readSeq0(m);
    5 char * seq1 = readSeq1(n);
    6
    7 // the relaxation table
    8 int * table = new int[(n+1)*(n+1)];
    9
    10 // initialization of borders with zeros
    11 for (int i = 0; i < n+1; ++) {
    12 table[i*(n+1)] = 0;
    13 for (int j = 1; j < n+1; j++)
    14 table[j] = 0;
    15
    16 // start the relaxation
    17 for (int i = 1; i < n+1; ++) {
    18
    19 // get i-1 th symbol in sequence 0
    20 char symB0 = seq0[i-1];
    21
    22 for (int j = 1; j < n+1; j++) {
    23 // get j-1 th symbol in sequence 1
    24 char symB1 = seq1[j-1];
    25
    26 // get diagonal upper and left entry
    27 int diag = table[(i-1)*(n+1)+j-1];
    28 int above = table[(i-1)*(n+1)+j];
    29 int left = table[i*(n+1)+j-1];
    30
    31 // here we use a simplified scoring scheme
    32 int score = (symB0 == symB1) ? 1 : -1;
    33
    34 // determine the best predecessor
    35 int contribution = score + max(diag,
    36 max(above, left));
    37
    38 // update the cell: values cannot be negative
    39 table[i*(n+1)+j] = max(contribution, 0);
    40 }
    41 }
    42
    43 // proceed with finding the greatest score value in table
    44 // ...
    45
    46 // free resource
    47 // ...
    ```

    列表 9.25：Smith–Waterman 参考代码。

  - 回溯：确定最优（可能非唯一）的比对路径

    松弛步骤在计算上比回溯步骤（O(max(n, m))）更具挑战性（O(m · n)）。因此我们专注于松弛的并行化。编写一个 MPI 程序，对两个给定序列的评分表进行松弛。该程序将分布表的列，使每个进程负责计算一列块的值。为简单起见，假设序列长度是进程数的倍数。

    优化 MPI 代码的一些提示：

    - 请注意，进程 p 需要进程 p − 1 的最后一列的值。如果进程 p 等待进程 p − 1 完成其整列的计算，计算将被串行化。应不惜一切代价避免这种情况。因此，在列片段完成松弛后立即以片段形式发送列。
    - 建议使用派生数据类型。
    - 使用非阻塞例程发送列，以重叠计算和通信。

- 9. Cannon's 算法 [11] 是 SUMMA 的替代方案，用于在进程间不复制数据的情况下进行矩阵乘法。它基于移动部分块。使用 MPI 实现该算法。在实现中使用行和列的通信子。

  - a. 查找并理解顺序算法。
  - b. 使用 MPI 设计 Cannon's 算法的高效实现。提示：使用与 SUMMA 中相同的通信子和派生数据类型。

- 10. k-Means 是一种流行的数据挖掘算法，用于将 d 维中的 n 个实值数据点 x 分组为 k 个簇。假设点存储在形状为 n x d 的数据矩阵 D 中。通常应用 Lloyd 算法来确定目标函数的近似解：

  ```
  min_{[C_i]} \sum_{l=0}^{k-1} \sum_{x \in C_i} (x - m_l)^2 \quad \text{with} \quad m_l = \frac{1}{|C_i|} \sum_{x \in C_i} x
  ```

  其中 l 枚举簇 C_l，m_l 表示通过对每个簇内数据点进行普通平均得到的中心。该算法可以分为两个步骤，直到收敛（即簇不再变化）之前反复交错进行。

  - 分配步骤：对于每个数据点 x，我们计算相应的簇索引 l = argmin_i(x - m_l)^2，即，在欧氏距离下通过暴力枚举所有簇索引 0 <= l < k 来确定离 x 最近的簇中心。这可以在 O(n) 时间内完成。
  - 更新步骤：在为每个数据点 x 计算相应的簇索引 l（即 x \in C_l）后，我们通过普通平均在线性时间内更新簇中心 m_l。

  总之，如果 \tau 是 Lloyd 算法的迭代次数，则其总体时间复杂度为 O(\tau \cdot n)。不幸的是，k-Means 只能用于分离球形簇，因为使用的

