

- (i) 借助有向图可视化两种方法的数据依赖关系。为 \( M = N = 6 \) 绘制一个示例矩阵，并用箭头勾勒单元格之间的依赖关系。

- (ii) 你能为所提供的两种方法找到合适的并行化方案吗？哪些单元格可以同时进行松弛（更新）？

- (iii) 使用适当的 pragmas 实现 relaxA 的高效并行化版本。同时并行化初始化方法 init.matrix。

- (iv) 使用 OpenMP 实现 relaxB 的并行版本。你需要修改索引方案。

- 5. 以下哪些操作可用于 OpenMP 中的并行归约？

- (i) 两个或多个整数的最大公约数 \( gcd(a_0, a_1, \dots) \)。

- (ii) 两个或多个形状为 \( 2 \times 2 \) 的一般矩阵的矩阵乘积。

- (iii) 两个或多个复数的复数乘积。

- (iv) 两个或多个四元数的四元数乘积。

- (v) 两个实数的成对均值的增量求值

\(\circ : \mathbb{R} \times \mathbb{R} \rightarrow \mathbb{R}, (a, b) \mapsto \frac{a+b}{2} \)。

- 6. 假设我们使用生成模型 \( y^{(i)} = W \cdot x^{(i)} + \epsilon^{(i)} \) 从给定向量 \( x^{(i)} \in \mathbb{R}^d \) 生成了大量 \( m \) 个含噪向量 \( y^{(i)} \in \mathbb{R}^c \)：
\( y_j^{(i)} = \sum_{k=0}^{d-1} W_{jk} \cdot x_k^{(i)} + \epsilon_j^{(i)} \quad \text{for all } i \in \{0, \dots, m-1\} \) (6.22)

其中 \( \epsilon_j^{(i)} \) 是从均值为零且方差较小的高斯分布中采样的含噪向量的元素。

- (i) 分析上述方程中固定索引 \( i \) 的前向评估过程的并行化潜力。

- (ii) 假设我们无法访问权重矩阵 \( W \in \mathbb{R}^{c \times d} \)，并希望仅根据向量 \( x^{(i)} \) 和 \( y^{(i)} \) 的知识来恢复其元素。因此，我们定义损失函数

\( L(W) = \frac{1}{m} \sum_{i=0}^{m-1} \| y^{(i)} - W \cdot x^{(i)} \|_2^2 \)
\( = \frac{1}{m} \sum_{i=0}^{m-1} \sum_{j=0}^{c-1} (y_j^{(i)} - \sum_{k=0}^{d-1} W_{jk} \cdot x_k^{(i)})^2 \). (6.23)

计算 \( L(W) \) 相对于元素 \( W_{jk} \) 的梯度。开发一种迭代方案来计算最小化损失函数的最优权重矩阵 \( W \)。

- (iii) 详细讨论你的更新过程的并行化和向量化潜力。

- (iv) 最后，实现你的方法。报告加速比和并行化效率。

![](img/060e94bd0995d0022741c9074160fafb_224_0.png)

**图 6.4** 基于约束的布料模拟。左侧面板描绘了由均匀 \( N \times N \) 网格表示的方形布料（rag），与一个实心球体（被布料覆盖）相互作用。右侧面板可视化了布料节点之间的依赖关系。相邻顶点之间的垂直/水平边确保了布料的结构完整性（实线）。对角线边使布料能够抵抗剪切（虚线），而次近邻之间的材料（曲线）提供了对材料剪切的抵抗（曲线）。有关动画，请参见 https://www.youtube.com/watch?v=3m9GW_2p9gE。

- 7. 与物理学中常见的具有 \( O(n^2) \) 个相互作用项的 \( n \) 体模拟不同，我们希望研究一种仅与质点数量呈线性依赖的基于约束的布料模拟。为简单起见，假设布料为方形，由均匀网格上的 \( n = N^2 \) 个质点采样。布料（rag）的拓扑由三个不同的约束所控制，这些约束强制执行结构完整性以及对材料剪切和弯曲的鲁棒性（参见图 6.4）。将要并行化的布料模拟的主要思想由以下工作流程给出：

- a. 使用常步长 eps 的常微分方程显式积分算法，独立计算每个质点的未来位置。这种方法假设节点类似于气体粒子，不受任何相互作用。

```
auto update_positions = [&](T& x, T& y, T& z,
                           T& u, T& v, T& w){
    w = (x*x+y*y+z*z > 1 & z & z > -1) ? w-eps : 0;
    x += eps*u;
    y += eps*v;
    z += eps*w;
};
```

- b. 随后，对于每组节点（根据所提议的拓扑）确定约束的违反情况。如果违反了约束，则通过略微移动粒子来相应地重新调整位置。请注意，bias 是一个小数（例如 0.05）。重复此过程 8 到 32 次：

```
1 auto relax_constraint = [&](size_t t, size_t m,
2     T constraint){
3     T delta_x = X[t]-X[m];
4     T delta_y = Y[t]-Y[m];
5     T delta_z = Z[t]-Z[m];
6     T length = sqrt(delta_x*delta_x +
7         delta_y*delta_y +
8         delta_z*delta_z);
9     T displacement = (length-constraint)*bias;
10    delta_x /= length;
11    delta_y /= length;
12    delta_z /= length;
13    tmp.X[t] += delta_x*displacement;
14    tmp.Y[t] += delta_y*displacement;
15    tmp.Z[t] += delta_z*displacement;
16 };
```

- c. 最后，检查布料（rag）是否与几何体（球体和地面表面）相交。如果是，则相应地重新调整位置。

```
1 auto adjust_positions = [&](T &x, T &y, T &z) {
2     T rho = x*x+y*y+z*z;
3     if (rho < 1) {
4         rho = sqrt(rho);
5         x /= rho;
6         y /= rho;
7         z /= rho;
8     }
9     z = std::max<T>(z, -1);
10 };
```

你的任务是调查所提议算法的并行化潜力。

- (i) 阅读关于使用基于位置的动力学进行布料模拟的论文 [8]。详细解释上述三种方法 update_positions、relax_constraint 和 adjust_positions。那里详细发生了什么？

- (ii) 考虑 OpenMP 和 AVX 技术，讨论并行化和向量化的潜力。为在支持 Intel 高级向量扩展（AVX）的多核 CPU 集群上进行大规模布料（rag）模拟设计一种计算策略。

- (iii) 考虑你所提议实现的小规模变体，其中 N ≈ 100。使用上述一种或多种技术来并行化给定的顺序代码。讨论加速比和效率。

## 参考文献

- [1] Tim Blechmann, Boost C++ 库：无锁数据结构，http://www.boost.org/doc/libs/1_64_0/doc/html/lockfree.html (访问日期：01/05/2017)。

- [2] OpenMP 架构评审委员会，OpenMP 4.5 完整规范，http://www.openmp.org/wp-content/uploads/openmp-4.5.pdf (访问日期：05/10/2017)。

- [3] OpenMP 架构评审委员会，OpenMP 4.5 摘要卡 – C/C++，http://www.openmp.org/wp-content/uploads/OpenMP-4.5-1115-CPP-web.pdf (访问日期：05/10/2017)。

- [4] Peter P. Hart, 最近邻模式分类，IEEE 信息论交易 (ISSN 0018-9448) 13 (1) (1968) 27–37. https://doi.org/10.1109/TIT.1967.1053964.

- [5] Michel Kottmann, 使用 OpenMP 的 SIMD-OpenMP，http://dx.it.rwth-aachen.de/download/attachments/28344675/SIMD+Vectorization+with+OpenMP.pdf (访问日期：04/20/2017)。

- [6] Yann LeCun, Corinna Cortes, Christopher J. Burges, 手写数字 MNIST 数据库，http://yann.lecun.com/exdb/mnist/ (访问日期：01/12/2016)。

- [7] R.B. Marimont, M.B. Shapiro, 最近邻搜索与维度灾难，IMA 应用数学杂志 24 (1) (1979) 59, http://dx.doi.org/10.1093/imamat/24.1.59.

- [8] Stan Melax, 基于 AVX 的布料模拟，https://software.intel.com/sites/default/files/m/1/5/2/5/63189-AVXCloth.pdf (访问日期：01/05/2017)。

- [9] Ruud van der Pas, OpenMP 任务详解，http://openmp.org/wp-content/uploads/sc13.tasking.ruud.pdf (访问日期：05/20/2017)。

- [10] Xinmin Tian, Bronis R. de Supinski, 基于 OpenMP 4.0 SIMD 扩展的显式向量编程，载于：HPC Today, 2014, http://www.hpctoday.com/hpc-labs/explicit-vector-programming-with-openmp-4-0-simd-extensions/.

