

// and the no_init_t template that disables implicit type
// initialization
#include "./Include/hpc.helpers.hpp"

template <typename value_t,
typename Index_t>
void init(std::vector<value_t>& A,
std::vector<value_t>& x,
index_t m,
index_t n) {
for (index_t row = 0; row < m; row++)
for (index_t col = 0; col < n; col++)
A[row * n + col] = row == col ? 1 : 0;

A[row * n + col] += row ? 1 : 0;
for (index_t col = 0; col < n; col++)
x[col] = col;
}

template <typename value_t,
typename Index_t>
void mult(std::vector<value_t>& A,
std::vector<value_t>& x,
std::vector<value_t>& b,
index_t m,
index_t n,
bool parallel) {

#pragma omp parallel for if(parallel)
for (index_t row = 0; row < m; row++) {
value_t accum = value_t(0);
for (index_t col = 0; col < n; col++)
accum += A[row * n + col] * x[col];
}
b[row] = accum;
}
}

int main() {
const uint64_t n = 10UL << 15;
const uint64_t m = 10UL << 15;

TIMERSTART(overall)
// memory allocation for the three vectors x, y, and z
// with the no_init_t template as a wrapper for the actual type
TIMERSTART(alloc)
std::vector<no_init_t<uint64_t>> A(m*n);
std::vector<no_init_t<uint64_t>> x(n);
std::vector<no_init_t<uint64_t>> b(m);
TIMERSTOP(alloc)

// manually initialize the input matrix A and vector x
TIMERSTART(init)
init(A, x, m, n);
TIMERSTART(init)

/* compute A = x + b sequentially three times */
for (uint64_t k = 0; k < 3; k++) {
    TIMERSTART(mult_seq)
    mult(A, x, b, m, n, false);
    TIMERSTOP(mult_seq)
}

/* compute A = x + b in parallel three times */
for (uint64_t k = 0; k < 3; k++) {
    TIMERSTART(mult_par)
    mult(A, x, b, m, n, true);
    TIMERSTOP(mult_par)
}

TIMERSTOP(overall)

// check if last result is correct
for (uint64_t index = 0; index < m; index++)
    if (b[index] != index * (index + 1) / 2)
        std::cout << ">> error at position " << index
                  << ": " << b[index] << " != " << index * (index + 1) / 2 << std::endl;
}
```

### 清单 6.4：OpenMP 矩阵乘法。

让我们讨论一下源代码。首先，我们包含标准库中必要的头文件以及随本书发布的自定义 hpc_helpers.hpp 头文件，用于方便的时间测量。第 12 行的函数模板 init 在对角线以下用 1 填充矩阵 A，其余位置用 0 填充，模拟前缀求和。向量 x = (0, 1, 2, ...) 用递增整数初始化。因此，我们期望 b = A · x 中的条目 b_i 为从零到 i 的部分和。其次，第 27 行的函数模板 sequential_mult 通过连续计算 A 的第 i 行与向量 x 的标量积来处理实际的矩阵向量乘法。第三，我们在 main 函数中为矩阵 A 和向量 x、b 分配存储空间（参见第 51–53 行）。随后，我们使用 init 在第 58 行对它们进行初始化，最后按顺序（第 64 行）和并行（第 70 行）执行矩阵向量乘法。我们运行所有计算变体（顺序和并行）三次，以获得可靠的运行时间。

你可能已经注意到，上述清单中唯一的“并行”代码是第 32 行的编译器指令 #pragma omp parallel for if(parallel)。此外，可以使用接受布尔参数的 if 子句来屏蔽该 pragma。因此，我们可以通过更改第 32 行函数 mult 的最后一个参数 parallel，方便地在顺序执行模式和并行执行模式之间切换。该代码可以由符合 C++14 标准的编译器编译（此处为 GCC 5.2）：

```
g++ -O2 -std=c++14 -fopenmp \
matrix_vector.cpp -o matrix_vector
```

当我们在使用八个线程的双插槽 32 核 Intel Xeon CPU E5-2683 v4 @ 2.10GHz 机器上执行该程序时，获得以下运行时间：

```
OMP_NUM_THREADS=8 ./matrix_vector
```

```
# elapsed time (alloc): 2.3118e-05s
# elapsed time (init): 2.89897s
# elapsed time (mult_seq): 1.2596s
# elapsed time (mult_par): 1.25956s
# elapsed time (mult_seq): 1.24758s
# elapsed time (mult_par): 1.273558s
# elapsed time (mult_par): 0.250817s
# elapsed time (mult_par): 0.249425s
# elapsed time (overall): 7.43739s
```

所得的加速比约为 5，相应的并行化效率为 63%，与第 4.3 节中使用 C++11 线程为 DMV 编写的手工并行代码相当。考虑到我们仅添加了一行代码来实现并行化，这非常值得注意。请注意，类似于向量加法，该算法也是受内存限制的，因此我们不能期望在大量 CPU 核心上获得良好的可扩展性：这是我们将在下一节中解决的问题。

## 6.3 基础并归约（最近邻分类器）

本节展示了如何处理在并行上下文中正确更新共享累加器变量的情况，例如对数组中所有条目进行并发求和。本章后面，我们将概括这种技术，使其适用于任何结合二元归约映射。此外，我们研究了并行化粒度对程序总运行时间的影响。这是通过研究在流行的 MNIST 数据集（由数以万计的手写数字组成）上训练的一最近邻（1NN）分类器的并行性能来实现的。

### 一最近邻分类

一最近邻分类器 [4] 是机器学习领域中最通用的分类器之一。其唯一前提是一个成对距离度量 \(dist(X_{test}^{(i)}, X_{train}^{(j)})\)，用于在两个对象 \(X_{test}^{(i)}\) 和 \(X_{train}^{(j)}\) 之间分配相似性概念。1NN 分类器通常能提供合理的分类准确性且易于实现。分类的目标是通过分配来自标记训练集的最近实例 \(X_{train}^{(j*)}\) 的相应标签 \(Y_{train}^{(j*)}\)，正确预测来自未标记对象测试集的所有对象 \(X_{test}^{(i)}\) 的类标签 \(Y_{train}^{(j)}\)。测试集中固定索引 \(i\) 的标签分配步骤如下：

\(Y_{test}^{(i)} \leftarrow Y_{train}^{(j*)} \text{ where } j^* = \underset{j}{\text{argmin}} dist(X_{test}^{(i)}, X_{train}^{(j)}) \quad . \quad (6.3)\)

通俗地说，你维护一个标记对象的集合，比如说狗和猫，以及一个适当的度量来将它们与其他未标记对象进行比较。如果有人把一只新动物交给你，并问你它是狗还是猫，你只需将其与集合中的每只动物进行比较，并确定最相似的一只：假设它是一只猫。最后，将最近实例的标签分配给未见对象——在我们的例子中，它将被分类为猫。值得注意的是，这种方法允许对猫进行隐式定义，而无需明确说明什么才是猫。相反，我们通过向分类器展示两个类别的代表来学习区分狗和猫的概念。

所述程序具有多项优势。1NN 分类器不需要耗时的训练阶段或对预测步骤进行复杂的数学建模。训练等同于维护一个标记对象的集合并确定一个适当的相似性概念（基本上是免费的）。此外，如果相似性度量没有外部依赖（这是欧氏距离、互相关、互信息等基本度量的情况），我们就不必对参数进行昂贵的网格搜索。

不幸的是，该程序也存在缺点。确定捕捉适当相似性概念的度量并不总是简单直接。然而，我们将看到欧氏距离是近似对齐手写数字的良好选择。另一个缺点是预测/推断步骤的高计算成本。它涉及将待分类对象与训练集中的所有实例进行暴力比较。尽管存在允许加速线性搜索步骤的空间数据结构（例如 Kd-树或过度使用下界），但由于维度灾难 [7]，我们通常无法在运行时间上获得显著改进。请注意，图像的维度相当于像素数量：对于 \(d \gg 10\)，查询空间数据结构通常会退化为线性搜索。因此，在我们的示例中，我们将自己限制为基本线性搜索来评估 Eq. (6.3)。

### 手写数字 MNIST 数据集

接下来，我们在 MNIST 数据集 [6] 的 \(n = 55,000\) 个手写数字训练集上构建一个 1NN 分类器。MNIST 总共包含 65,000 个图像，存储为形状为 \(28 \times 28\) 的灰度数组，标签范围从零到九。其余的 \(m = 10,000\) 个图像用作测试集，用于后续预测和分类性能评估。图 6.1 描绘了二十个典型样本。出于我们的目的，我们将每个图像解释为由 \(d = 784\) 个强度值组成的展平向量。假设我们将训练集中的 \(n\) 个图像存储为形状为 \(n \times d\) 的数据矩阵 \(D_{jk}^{train} = X_{train}^{(j)}[k]\)，其中 \(j\) 表示 \(n\) 个图像索引，索引 \(k\) 枚举每个图像的 \(d\) 个像素。测试集的数据矩阵 \(D_{jk}^{test} = X_{test}^{(i)}[k]\) 形状为 \(m \times d\)，存储 \(m\) 个相同维度的图像。

### 所有对距离计算的理论方面

接下来，我们感兴趣的是使用平方欧氏距离作为相似性度量的形状为 \(m \times n\) 的所有对距离矩阵 \(\Delta\)：

\(\Delta_{ij} = dist(X_{test}^{(i)}, X_{train}^{(j)}) = \sum_{k=0}^{d-1} (X_{test}^{(i)}[k] - X_{train}^{(j)}[k])^2 , \quad (6.4)\)

其中 \(i \in \{0, \dots, m-1\}\) 且 \(j \in \{0, \dots, n-1\}\)。我们观察到，该算法的时间复杂度 \(\mathcal{O}(m \cdot d \cdot n)\) 几乎比其内存复杂度 \(\mathcal{O}(m \cdot n)\) 高出近三个数量级，因为每个图像的像素数 \(d = 784\) 相当高。因此，我们预计该程序的可扩展性将显著优于先前讨论的向量加法和矩阵向量乘法。
