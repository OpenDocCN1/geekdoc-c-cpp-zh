

## 系统

```
$J_F(x_k)x_{k+1} = J_F(x_k)x_k - F(x_k)$
$= J_F(x_k)x_k - (x_k - f(x_k))$
```

可以写成

```
\(\begin{bmatrix} 1 & 0 & 0 & 0 \\ -1 & 1 & 0 & -1 \\ 0 & -k_2 & 1 & 0 \\ 0 & 0 & -k_3 & 1 \end{bmatrix} \begin{bmatrix} x_{0,k+1} \\ x_{1,k+1} \\ x_{2,k+1} \\ x_{3,k+1} \end{bmatrix} = \begin{bmatrix} 1 & 0 & 0 & 0 \\ -1 & 1 & 0 & -1 \\ 0 & -k_2 & 1 & 0 \\ 0 & 0 & -k_3 & 1 \end{bmatrix} \begin{bmatrix} x_{0,k} \\ x_{1,k} \\ x_{2,k} \\ x_{3,k} \end{bmatrix} - \begin{bmatrix} x_{0,k} \\ x_{1,k} \\ x_{2,k} \\ x_{3,k} \end{bmatrix} + \begin{bmatrix} f_0(t) \\ x_{0,k} + x_{1,k} \\ k_2 x_{1,k} \\ k_3 x_{2,k} \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \\ 0 \end{bmatrix}\)
```

这与 (22.2) 相同，因此，无论 \(x_k\) 如何选择，(22.14) 的解 \(x_{k+1}\) 都可通过一次牛顿迭代得到。请注意，此处记号 \(x_{j,k}\) 表示向量 \(x\) 在第 \(k\) 次迭代时的第 \(j\) 个分量，其中 \(j \in [0, s-1]\)。

因此，对于同时涉及线性和非线性函数的模型，其计算的最一般方法是将其结构化为如下形式

```
$F(x(t)) = x(t) - f(x(t)) = 0$
```

并使用诸如牛顿法或类似的全局收敛方法等非线性迭代方案进行计算。

## 22.4 模型假设

由 (22.17) 表示的方程组涉及 \(s\) 个产生输出信号的函数 \(f(x(t))\) 和 \(s\) 个未知数 \(x(t)\)（其中 \(i \in [0, s-1]\)），通常以向量形式表示。这表明未知数向量 \(x(t)\) 由分量标量或向量组成，相应的函数 \(f(x(t))\) 分别由分量标量或向量函数组成。如果块操作是产生标量或向量输出信号的标量或向量函数，则可以使用计算基于向量的方程 (22.17) 的过程。但是，如果情况并非如此，则应采用替代方法。

### 22.4.1 状态空间方程

考虑控制系统建模的状态空间方法，得到线性形式的状态方程和输出方程：

```
$\dot{x}(t) = A(t)x(t) + B(t)u(t)$
```

```
$y(t) = C(t)x(t) + D(t)u(t)$
```

其中，\(x(t)\)、\(u(t)\) 和 \(y(t)\) 分别是状态向量（\(n \times 1\)）、控制/输入向量（\(r \times 1\)）和输出向量（\(m \times 1\)），\(A(t)\)、\(B(t)\)、\(C(t)\) 和 \(D(t)\) 分别是植物/状态矩阵（\(n \times n\)）、控制/输入矩阵（\(n \times r\)）和直通矩阵（\(m \times r\)）[1,4]。如果 \(x(t)\) 和 \(y(t)\) 不显式涉及时间，则方程 22.18 涉及不是时间函数的矩阵 \(A\)、\(B\)、\(C\) 和 \(D\)，此时为时不变系统 [1]。状态和输出方程 (22.18) 的相应框图表示如图 22.2 所示。

![](img/6111abe16905abce988c6281cdf49178_651_0.png)

图 22.2 状态和输出方程 (22.18) 的框图表示，其中所有块操作均为向量函数，输出信号为（列）向量。（引自 Ogata, K., Modern Control Engineering, 4th edn., Prentice Hall, Upper Saddle River, NJ, 2002）。

读者会注意到，进入或源自方框图中各模块的所有输入和输出信号均为列向量：u(t) (m x 1)、x(t) (n x 1)、x(t) (n x 1) 和 y(t) (m x 1)。增益操作通过矩阵 \(A(t)\)、\(B(t)\)、\(C(t)\) 和 \(D(t)\) 应用于其输入向量，如 (22.18) 所示，因此产生向量输出。以这种形式，由 (22.17) 表示的系统可构建如下：

F(q(t)) = q(t) - f(q(t)) = \(\begin{bmatrix} q_0(t) \\ q_1(t) \\ q_2(t) \\ q_3(t) \\ q_4(t) \\ q_5(t) \\ q_6(t) \\ q_7(t) \end{bmatrix} - \begin{bmatrix} u(t) \\ B(t)u(t) \\ A(t)x(t) \\ \dot{x}(t) \\ x(t) \\ D(t)u(t) \\ C(t)x(t) \\ y(t) \end{bmatrix} = \mathbf{0}\) (22.19)

其中，(22.17) 中的 \(x(t)\) 被广义输出信号向量 \(q(t)\) 取代，以避免与 (22.18) 中使用的状态向量 \(x(t)\) 混淆，并由分量 \(q_i(t)\) 组成，其中索引 \(i\) 为产生输出信号的模块的索引（此处 \(i \in [0, 7]\)，因为第八个模块不产生输出信号，因此不是方程组的一部分）。这种方法允许将系统 (22.18) 作为 \(4n + 3m + r\) 个联立方程 (22.19) 来构建，并可使用牛顿法求解输出信号向量 \(q(t)\)。

但是，就状态方程而言，存在替代计算方法。时不变（\(A, B \neq f(t)\)）非齐次状态方程为

\(\dot{x}(t) = Ax(t) + Bu(t)\) (22.20)

Ogata [1] 表明，其解可写为

\(x(t) = e^{A(t-t_0)}x(t_0) + \int_{t_0}^{t} e^{A(t-\tau)}Bu(\tau)d\tau\) (22.21)

对于初始时间 \(t_0\)。有兴趣的读者将欣赏 Ogata 介绍材料的清晰度，特别是在推导上述结果 (22.21) 之前先考虑标量情况。所考虑的标量齐次方程为

\(\dot{x} = ax + bu\) (22.22)

对于初始时间 \(t_0 = 0\)，其解为

\(x(t) = e^{at}x(0) + e^{at} \int_0^t e^{-a\tau} bu(\tau) d\tau\) (22.23)

一旦确定了 \(x(t)\)，则可继续计算输出方程 (22.18b)，因为此时状态向量 \(x(t)\) 和输入向量 \(u(t)\) 均已知。在这种情况下，将系统形式化为 (22.19) 并使用牛顿法计算将是不必要的。

在此引入基于牛顿法的迭代计算方法的原因是，方程组（由框图表示）通常可能不符合线性非齐次状态方程和输出方程中所具有的特定结构。因此，需要一种通用方法来计算输出信号 \(y(t)\)，作为可能不一定是时不变甚至非线性的块操作 \(f(q(t))\) 的结果：最通用的方法是适用于无记忆、非线性和时变动态系统的方法。

### 22.4.2 块列表重排序

块列表 "m_lstBlock" 是指向 CBlock 的指针列表（list<CBlock*> > m_lstBlock），是 CSystemModel 类的私有成员变量。该列表中块的顺序是用户在绘制框图时将其放置在调色板上的顺序。但是，为了构建系统 (22.17)，读者会注意到输出块被从方程组中省略，因为它不产生需要计算的输出信号。因此，为了便于块管理，可以对块列表进行重新排序，将常量、线性函数和信号发生器（源）块放在列表前面，将输出（汇）块（如果有多个）放在列表后面。这也将有助于以后采用以块操作为中心的信号传播方法，该方法应从源块开始以获取初步信号数据值，即用于迭代牛顿方法 (22.13) 的初始猜测 \(x_{k|k=0}\)。

因此，要重新排序块列表：
- 向 CSysModel 类添加一个公共成员函数，原型为 void CSysModel::OrderBlockList(void)，并按以下所示编辑此函数
- 向 CSysModel 类添加两个私有整数成员变量，用于保存源块和输出块的数量，分别为 "m_iNSourceBlocks" 和 "m_iNOutputBlocks"。

```
void CSysModel::OrderBlockList()
{
    int k;
    int chk_list = 0; // flag to check blocks in block list
    CString blk_name; // block name
    CString sMsg; // string to be displayed
    CString sMsgTemp; // temp string
    UINT nType = MB_OK; // style of msg. box
    UINT nDhelp = 0; // help context ID for the msg
    list <CBlock *> ::iterator it_blk; // block list iterator
    list <CBlock *> ::reverse_iterator it_blk_r; // reverse iterator
    list <CBlock *> ::iterator it_tmp; // temporary iterator
```

