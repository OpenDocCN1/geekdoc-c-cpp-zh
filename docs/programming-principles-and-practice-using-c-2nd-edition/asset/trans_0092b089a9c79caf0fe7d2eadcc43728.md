

$a_{1,1}x_1 + \cdots + a_{1,n}x_n = b_1$
\(\vdots\)
$a_{n,1}x_1 + \cdots + a_{n,n}x_n = b_n$

这里，x表示n个未知数；a和b是给定常数。为简单起见，我们假设未知数和常数均为浮点数值。目标是找到同时满足n个方程的未知数值。这些方程可以用一个矩阵和两个向量简洁地表示：

Ax = b

这里，A是由系数定义的n×n方阵：

$\mathbf{A} = \begin{bmatrix} a_{1,1} & \cdots & a_{1,n} \\ \vdots & \ddots & \vdots \\ a_{n,1} & \cdots & a_{n,n} \end{bmatrix}$

向量x和b分别是未知数向量和常数向量：

$\mathbf{x} = \begin{bmatrix} x_1 \\ \vdots \\ x_n \end{bmatrix} \text{ and } \mathbf{b} = \begin{bmatrix} b_1 \\ \vdots \\ b_n \end{bmatrix}$

该系统可能有零个、一个或无穷多个解，具体取决于矩阵A和向量b的系数。求解线性系统有多种方法。我们采用一种经典方案，称为高斯消元法（参见 Freeman and Phillips, Parallel Numerical Algorithms; Stewart, Matrix Algorithms, Volume I 和 Wood, Introduction to Numerical Analysis）。首先，我们对A和b进行变换，使A成为上三角矩阵。所谓上三角，是指A对角线以下的所有系数均为零。换句话说，系统如下所示：

$\begin{bmatrix} a_{1,1} & \cdots & a_{1,n} \\ 0 & \ddots & \vdots \\ 0 & 0 & a_{n,n} \end{bmatrix} \begin{bmatrix} x_1 \\ \vdots \\ x_n \end{bmatrix} = \begin{bmatrix} b_1 \\ \vdots \\ b_n \end{bmatrix}$

这很容易实现。位置a(i,j)处的零是通过将第i行的方程乘以一个常数得到的，使得a(i,j)等于第j列中的另一个元素，例如$a(k, j)$。完成此操作后，我们只需相减这两个方程，即可得到$a(i, j) = 0$，且第i行中的其他值会相应变化。

如果我们能使所有对角线系数都不为零，则该系统有唯一解，可通过“回代法”求得。最后一个方程很容易求解：

$x_n = b_n$

显然，$x[n]$等于$b[n]/a(n,n)$。完成此操作后，从系统中消去第n行，继续求解$x[n-1]$的值，依此类推，直到计算出$x[1]$的值。对于每个$n$，我们除以$a(n,n)$，因此对角线值必须不为零。如果不满足此条件，回代法将失败，意味着该系统有零个或无穷多个解。

## 24.6.1 经典高斯消元法

现在让我们看看用C++代码来表达这一点。首先，我们将惯例性地命名即将使用的两个Matrix类型，以简化记法：

```
using Matrix = Numeric_lib::Matrix<double, 2>;
using Vector = Numeric_lib::Matrix<double, 1>;
```

接下来，我们将表达所需的计算：

```
Vector classical_gaussian_elimination(Matrix A, Vector b)
{
    classical_elimination(A, b);
    return back_substitution(A, b);
}
```

也就是说，我们对输入A和b进行副本（按值传递），调用一个函数来求解系统，然后通过回代法计算并返回结果。关键在于，我们对问题的分解和解的记法直接取自教科书。为了完善我们的解，我们需要实现classical_elimination()和back_substitution()。同样，解在教科书中：

```
void classical_elimination(Matrix& A, Vector& b)
{
    const Index n = A.dim1();

    // traverse from 1st column to the next-to-last

    // filling zeros into all elements under the diagonal:
    for (Index j = 0; j < n-1; ++j) {
        const double pivot = A(j,j);
        if (pivot == 0) throw Elim_failure(j);

        // fill zeros into each element under the diagonal of the ith row:
        for (Index i = j+1; i < n; ++i) {
            const double mult = A(i,j) / pivot;
            A[i].slice(j) = scale_and_add(A[j].slice(j), -mult, A[i].slice(j));
            b(i) -= mult*b(j);        // make the corresponding change to b
        }
    }
}
```

“主元”是我们当前处理的行中位于对角线上的元素。它必须非零，因为我们需要除以它；如果它为零，我们通过抛出异常来放弃：

```
Vector back_substitution(const Matrix& A, const Vector& b)
{
    const Index n = A.dim1();
    Vector x(n);

    for (Index i = n-1; i >= 0; --i) {
        double s = b(i) - dot_product(A[i].slice(i+1), x.slice(i+1));

        if (double m = A(i,i))
            x(i) = s/m;
        else
            throw Back_subst_failure(i);
    }

    return x;
}
```

## 24.6.2 主元

我们可以通过对行进行排序，使零和小值远离对角线，从而避免除以零的问题，并获得更鲁棒的解。所谓“更鲁棒”，是指对舍入误差不那么敏感。然而，随着我们在对角线下方放置零，值会发生变化，因此我们还必须重新排序，使小值远离对角线（也就是说，我们不能仅重新排序矩阵然后就使用经典算法）：

```
void elim_with_partial_pivot(Matrix& A, Vector& b)
{
    const Index n = A.dim1();

    for (Index j = 0; j < n; ++j) {
        Index pivot_row = j;
        // look for a suitable pivot:
        for (Index k = j+1; k < n; ++k)
            if (abs(A(k,j)) > abs(A(pivot_row,j))) pivot_row = k;

        // swap the rows if we found a better pivot:
        if (pivot_row != j) {
            A.swap_rows(j, pivot_row);
            std::swap(b[j], b[pivot_row]);
        }

        // elimination:
        for (Index i = j+1; i < n; ++i) {
            const double pivot = A(j,j);
            if (pivot == 0) error("can't solve: pivot=0");
            const double mult = A(i,j) / pivot;
            A[i].slice(j) = scale_and_add(A[j].slice(j), -mult, A[i].slice(j));
            b(i) -= mult * b(j);
        }
    }
}
```

我们使用swap_rows()和scale_and_add()来使代码更符合惯例，并免去编写显式循环的麻烦。

## 24.6.3 测试

显然，我们必须测试代码。幸运的是，有一种简单的方法可以做到这一点：

```
void solve_random_system(Index n)
{
    Matrix A = random_matrix(n);    // see §24.7
    Vector b = random_vector(n);
    cout << "A = " << A << '\n';
    cout << "b = " << b << '\n';

    try {
        Vector x = classical_gaussian_elimination(A, b);
        cout << "classical elim solution is x = " << x << '\n';
        Vector v = A * x;
        cout << "A*x = " << v << '\n';
    }
    catch (const exception& e) {
        cerr << e.what() << '\n';
    }
}
```

有三种方式可以进入catch子句：

- 代码中的错误（但是，作为乐观主义者，我们认为不存在任何错误）
- 导致classical_elimination出错的输入（例如，使用部分主元在许多情况下可能表现更好）
- 舍入误差

然而，我们的测试不如我们期望的那样真实，因为真正随机的矩阵不太可能导致classical_elimination出现问题。

为了验证我们的解，我们打印出A*x，它最好等于b（或者考虑到舍入误差，足够接近以达到我们的目的）。舍入误差的可能性就是我们没有直接执行以下操作的原因：

```
if (A * x != b) error("substitution failed");
```

由于浮点数只是实数的近似值，我们必须接受近似正确的答案。一般来说，最好避免对浮点计算结果使用==和!=：浮点数本质上是一种近似。

Matrix库未定义矩阵与向量的乘法，因此我们为本程序实现了该功能：

```
Vector operator*(const Matrix& m, const Vector& u)
{
    const Index n = m.dim1();
    Vector v(n);
    for (Index i = 0; i < n; ++i) v(i) = dot_product(m[i], u);
    return v;
}
```

同样，一个简单的Matrix操作为我们完成了大部分工作。Matrix输出操作来自MatrixIO.h，如§24.5.4所述。random_matrix()和random_vector()函数是随机数的简单用法（§24.7），并作为练习留给读者。Index是Matrix库所使用的索引类型的类型别名（§A.16）。我们通过using声明将其引入作用域：

```
using Numeric_lib::Index;
```

## 24.7 随机数

如果你向人们索要一个随机数，大多数人会说7或17，因此有人认为这些是“最随机”的数字。人们基本上从不回答0。零被视为一个如此整齐的圆数，以至于不被视为“随机”，因此可能被认为是“最不随机”的数字。从数学角度来看，这完全是胡说：随机的不是某个单独的数字。我们通常需要的，以及通常称为随机数的，是一组符合某些分布的数字序列，且在给定前一个数字的情况下，你无法轻易预测序列中的下一个数字。此类数字在测试（这是生成大量测试用例的一种方法）、游戏（这是确保下一次游戏运行与上一次不同的一种方法）以及模拟（我们可以在参数范围内让模拟实体以“随机”的方式行为）中最为有用。

作为一种实用工具和数学问题，随机数已经发展到高度复杂的程度，以匹配其现实世界的重要性。在这里，我们将仅根据简单测试和模拟的需要，触及基础知识。在<random>中，标准库提供了一套复杂的设施，用于生成匹配各种数学分布的随机数。标准库随机数设施基于两个基本概念：

- 引擎（随机数引擎）：引擎是一个函数对象，用于生成均匀分布的整数值序列。
- 分布：分布是一个函数对象，它根据给定引擎输入值序列的数学公式生成一组值序列。

例如，考虑在§24.6.3中使用的函数random_vector()。调用random_vector(n)会生成一个Matrix<double,1>，包含n个double类型的元素，其随机值在范围[0:n]内：

```
Vector random_vector(Index n)
{
    Vector v(n);
    default_random_engine ran{};          // generates integers
    uniform_real_distribution<> ureal(0, max); // maps ints into doubles
    // in [0:max]
```
