

## N×N 矩阵乘法

![](img/81c9dc4f446215f3827ad5c523130d89_125_0.png)

图 B-1. CPython 和 Jython 矩阵乘法（不含 NumPy）

## N×N 矩阵乘法

![](img/81c9dc4f446215f3827ad5c523130d89_125_1.png)

图 B-2. PyPy 和 Java 矩阵乘法（不含 NumPy）

矩阵乘法测试侧重于计算。第二个测试是报告正文中描述的红黑树测试的重复，但使用 Python 实现。这是一个非计算测试，用于内存分配和内存中结构构建。再次，对 Java、Jython、CPython 和 PyPy 实现进行了比较，以查看它们完成固定数量的插入和从红黑树中进行固定数量的获取操作的速度。

结果如图 B-3 和图 B-4 所示。Jython 和 CPython 性能相当。一个在插入上稍快，另一个在检索上稍快。PyPy 比 CPython 快约 14 倍。Java 最快。在检索方面，它比 PyPy 快约 3 倍；在插入简单整数内容方面，快约 6 倍。

## 红黑树测试中 Jython 与 CPython 的对比

![](img/81c9dc4f446215f3827ad5c523130d89_126_0.png)

图 B-3. CPython 和 Jython 红黑树测试

## 红黑树测试中 PyPy 与 Java 的对比

![](img/81c9dc4f446215f3827ad5c523130d89_127_0.png)

图 B-4. PyPy 和 Java 红黑树测试

## 从 Jython 和 CPython 调用本机库的时间

![](img/81c9dc4f446215f3827ad5c523130d89_127_1.png)

图 B-5. CPython 和 Jython 调用本机库方法的时间

测试结果如图 B-6 所示。对于少量参数，可以说时间在同一“量级”内。但是，随着参数数量增加，差异会变得越来越不成比例。原因可能是，在 CPython 扩展 API 中，所有参数都是对象，必须由本机粘合层以某种解释回调的方式访问。另一方面，使用 JNI 时，每个整数（或地址参数）直接传递，无需进一步回调。

对于许多应用程序，如果每秒只进行几千次调用，时间差异微不足道。对于某些应用程序，差异可能更为重要。

将这些调用时间与 CPython 调用 CPython 和 Jython 调用 Jython 的时间进行比较，可能有助于将其放在合适的视角下。在这里，Jython 快约两倍。

## 比较 CPython 对 CPython 和 Jython 对 Jython 的调用时间

![](img/81c9dc4f446215f3827ad5c523130d89_128_0.png)

图 B-6. CPython 和 Jython 调用时间

本页故意留空。

## 附录 C Java 中的数值计算库

这是在本研究过程中发现的用于数值计算的 Java 库和基准测试列表。这里列出它们，作为感兴趣人士的起点。其中一些库的性能在 http://ojalgo.org/performance_ejml.html 和 http://java.dzone.com/announcements/introduction-efficient-java 上进行了比较。还请注意，有一个用于评估 Java 线性代数库的工具，即 Java Matrix Benchmark (JMatBench)，位于 http://code.google.com/p/java-matrix-benchmark/。

### 表 C-1. Java 数值计算库（1/2）

| 名称 | 摘要 & URL |
| :--- | :--- |
| Apache Commons Math | • 数学和统计实用工具，包括线性回归、最小二乘拟合、根查找、求解线性方程、求解常微分方程等。<br>• http://commons.apache.org/math/apidocs/index.html |
| COLT | • 在 CRN 开发的高性能科学和技术计算库。线性代数、多维数组、统计、直方图、蒙特卡洛模拟等。<br>• http://acs.lbl.gov/software/colt/ |
| 高效 Java 矩阵库 (EJML) | • 用于操作稠密矩阵的线性代数库<br>• http://code.google.com/p/efficient-java-matrix-library/ |
| JAMA | • 线性代数<br>• http://math.nist.gov/javanumerics/jama/ |
| JAMPACK | • 线性代数<br>• ftp://math.nist.gov/pub/Jampack/Jampack/AboutJampack.html |
| jblas | • Java 的线性代数库；基于 BLAS 和 LAPACK；使用本机库<br>• http://jblas.org/ |

### 表 C-2. Java 数值计算库（2/2）

| 名称 | 摘要 & URL |
| :--- | :--- |
| JLAPACK | • 从 Fortran 源代码机器翻译的 BLAS 和 LAPACK<br>• http://icl.cs.utk.edu/f2j/ - 也是 f2j 翻译器的所在地，该翻译器将 Fortran 翻译为 Java |
| JScience | • 量度单位、坐标表示/变换、数学域、集合、环、向量空间、线性代数、符号操作和方程求解、物理常数和模型、货币转换等的操作与表示<br>• http://jscience.org/ |
| Java 的线性代数库 (la4j) | • 稀疏和稠密矩阵库<br>• http://code.google.com/p/la4j/ |
| Matrix-Toolkits-Java (MTJ) | • 矩阵数据结构、线性求解器、最小二乘法、特征值和奇异值分解<br>• 基于 BLAS 和 LAPACK 进行稠密和结构化稀疏计算，并基于 Templates 项目进行稀疏操作<br>• http://code.google.com/p/matrix-toolkits-java/ |
| ojAlgo | • 线性代数、线性规划、二次规划、混合整数规划、现代投资组合理论、随机数分布等<br>• http://ojalgo.org/ |
| 通用 Java 矩阵包 (UJMP) | • 稀疏和稠密矩阵，以及矩阵分解、逆、乘法、均值、相关性、标准差等线性代数计算<br>• http://sourceforge.net/projects/ujmp/ |

## 附录 D 测试框架的 CPU 加载

为第 6.4 节中介绍的同步和异步框架测试收集了中央处理器 (CPU) 加载数据。表 D-1 和 D-2 显示了这些数据。显示的百分比是两个节点之间的 CPU 加载总百分比。括号中的两个数字分别是每个节点的百分比。收集这些数据的目的是希望能提供一些关于运行框架的 CPU 时间“成本”的见解。

从研究结果中很难得出普遍结论。MPI 在同步和异步测试中对不同数据大小的加载情况非常相似。同步测试和异步测试之间的相似性可以这样解释：唯一的区别在于，异步版本的测试具有一个循环缓冲区系统，允许最多 4 个未完成的缓冲区在传输中。测试的大部分时间都花在传输或接收下一个（尽管延迟）缓冲区上。另一方面，Parallel Java 测试使用了相同的循环缓冲方案，但并未表现出一致的行为。

与 MPI 相比，Storm 在同步数据交换方面的 CPU 加载非常低。其负载在异步测试中大幅增加。

除了 JPPF，Java 框架在同步测试中使用的 CPU 比 MPI 少得多，但在异步测试中比 MPI 高。

研究结果在此呈现，以供将来参考。

### 表 D-1. 同步测试的处理器负载百分比

| 框架 | 88 | 8072 | 648072 |
| :--- | :--- | :--- | :--- |
| MPI | 51% (26/25) | 55% (31/24) | 51% (26/25) |
| PJ | 24% (12/12) | 29% (13/16) | 17% (7/10) |
| JPPF | 39% (26/13) | 77% (56/21) | 35% (12/23) |
| GridGain | 33% (21/12) | 24% (16/8) | 21% (11/10) |
| Storm | 18% (13/4) | 19% (13/6) | 22% (10/12) |
| Akka | 29% (13/16) | 27% (13/14) | 15% (10/12) |

* 100% = 1 个核心

