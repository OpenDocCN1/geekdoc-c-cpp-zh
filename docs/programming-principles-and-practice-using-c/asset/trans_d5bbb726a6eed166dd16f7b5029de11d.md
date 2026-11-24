

“主元”是我们当前处理的行在对角线上的元素。它必须非零，因为我们需要除以它；如果它是零，我们就抛出异常来放弃：

```cpp
Vector back_substitution(const Matrix& A, const Vector& b)
{
    const Index n = A.dim1();
    Vector x(n);

    for (Index i = n - 1; i >= 0; --i) {
        double s = b(i) - dot_product(A[i].slice(i+1), x.slice(i+1));
        if (double m = A(i, i))
            x(i) = s / m;
        else
            throw Back_subst_failure(i);
    }

    return x;
}
```

## 24.6.2 主元消去

我们可以通过对行进行排序，将零和小值移离对角线，从而避免除以零的问题，并获得更鲁棒的解。所谓“更鲁棒”，是指对舍入误差不那么敏感。然而，随着我们在对角线下方放置零，数值会发生变化，因此在进行过程中还必须重新排序，以将小值移离对角线（也就是说，我们不能只是重新排序矩阵，然后就使用经典算法）：

```cpp
void elim_with_partial_pivot(Matrix& A, Vector& b)
{
    const Index n = A.dim1();

    for (Index j = 0; j < n; ++j) {
        Index pivot_row = j;

        // look for a suitable pivot:
        for (Index k = j + 1; k < n; ++k)
            if (abs(A(k, j)) > abs(A(pivot_row, j))) pivot_row = k;

        // swap the rows if we found a better pivot:
        if (pivot_row != j) {
            A.swap_rows(j, pivot_row);
            std::swap(b(j), b(pivot_row));
        }

        // elimination:
        for (Index i = j + 1; i < n; ++i) {
            const double pivot = A(j, j);
            if (pivot==0) error("can't solve: pivot=0");
            const double mult = A(i, j)/pivot;
            A[i].slice(j) = scale_and_add(A[j].slice(j), -mult, A[i].slice(j));
            b(i) -= mult * b(j);
        }
    }
}
```

我们使用 swap_rows() 和 scale_and_multiply() 来使代码更符合惯例，并免去编写显式循环的麻烦。

## 24.6.3 测试

显然，我们必须测试自己的代码。幸运的是，有一种简单的方法可以做到这一点：

```cpp
void solve_random_system(Index n)
{
    Matrix A = random_matrix(n);    // see §24.7
    Vector b = random_vector(n);

    cout << "A = " << A << endl;
    cout << "b = " << b << endl;

    try {
        Vector x = classical_gaussian_elimination(A, b);
        cout << "classical elim solution is x = " << x << endl;
        Vector v = A * x;
        cout << "A * x = " << v << endl;
    }
    catch(const exception& e) {
        cerr << e.what() << std::endl;
    }
}
```

有三种方式会进入 catch 子句：

- 代码中的错误（但作为乐观主义者，我们认为不存在任何错误）
- 导致 classical_elimination 出错的输入（我们本应使用 elim_with_partial_pivot）
- 舍入误差

然而，我们的测试不如我们期望的那样真实，因为真正随机的矩阵不太可能给 classical_elimination 带来问题。

为验证解的正确性，我们打印出 A*x，它理应等于 b（考虑到舍入误差，足够接近即可）。舍入误差的可能性正是我们没有直接执行以下操作的原因：

```cpp
if (A*x!=b) error("substitution failed");
```

由于浮点数只是实数的近似值，我们不得不接受近似正确的答案。一般来说，最好避免对浮点计算结果使用 == 和 !=：浮点数本质上就是一种近似。

Matrix 库未定义矩阵与向量的乘法，因此我们为该程序实现了该操作：

```cpp
Vector operator*(const Matrix& m, const Vector& u)
{
    const Index n = m.dim1();
    Vector v(n);
    for (Index i = 0; i < n; ++i) v(i) = dot_product(m[i], u);
    return v;
}
```

同样，一个简单的 Matrix 操作完成了大部分工作。Matrix 的输出操作来自 MatrixIO.h，如 §24.5.3 所述。random_matrix() 和 random_vector() 函数是随机数的简单用法（§24.7），留作练习。Index 是 Matrix 库使用的索引类型的 typedef（§A.15）。我们通过 using 声明将其引入作用域：

```cpp
using Numeric_lib::Index;
```

## 24.7 随机数

如果你向别人要一个随机数，大多数人会说 7 或 17，因此有人认为这些是“最随机”的数字。人们基本上从不回答 0。零被认为是个如此整齐的数字，以至于不被视为“随机”，因此可能被认为是“最不随机”的数字。从数学角度看，这完全是胡说：随机的不是某个单独的数字。我们通常需要的，也通常称为随机数的，是一组符合某种分布的数字序列，且在已知前面数字的情况下，你不容易预测序列中的下一个数字。

这类数字在测试（这是生成大量测试用例的一种方式）、游戏（这是确保下一次游戏运行与上一次不同的一种方式）以及模拟（我们可以在参数范围内让模拟实体以“随机”的方式行为）中最为有用。

作为实用工具和数学问题，随机数已经发展到高度复杂的程度，以匹配其在现实世界中的重要性。在这里，我们仅根据简单测试和模拟的需要，触及基础内容。在 <cstdlib> 中，标准库提供了

```cpp
int rand();        // returns values in the range [0:RAND_MAX]
RAND_MAX           // the largest value that rand() can produce
void srand(unsigned int); // seed the random number generator
```

反复调用 rand() 会生成一组均匀分布在 [0:RAND_MAX] 范围内的 int 伪随机序列。我们称这组值为伪随机，因为它是由数学公式生成的，因此会在一段时间后重复（即，它是可预测的，并非完全随机）。特别是，如果在程序中反复调用 rand()，每次运行程序时都会得到相同的序列。这对于调试非常有用。当我们需要不同的序列时，会使用不同的值调用 srand()。对于传递给 srand() 的每个不同参数，rand() 都会生成一个不同的序列。

例如，考虑在 §24.6.3 中使用的 random_vector() 函数。调用 random_vector(n) 会生成一个带有 n 个元素的 Matrix<cdouble,1>，其值在 [0:n] 范围内随机：

```cpp
Vector random_vector(Index n)
{
    Vector v(n);

    for (Index i = 0; i < n; ++i)
        v(i) = 1.0 * n * rand() / RAND_MAX;

    return v;
}
```

请注意使用 1.0 以确保使用浮点运算。如果我们使用了与 RAND_MAX 的整数除法并始终得到值 0，那将很尴尬。

在特定范围内（例如 [0:max]）获取整数更难。大多数人的第一次尝试如下所示：

```cpp
int val = rand()%max;
```

过去这是一个非常糟糕的主意，因为这只是截取随机数的低位，而许多传统随机数生成器并未对这些位进行适当的随机化。今天，在许多系统上看起来似乎更好，但为了可移植代码，请将随机数计算“隐藏”在函数中：

```cpp
int rand_int(int max) { return rand()%max; }
```

```cpp
int rand_int(int min, int max) { return rand_int(max-min)+min; }
```

这样，如果你发现 rand() 的实现较差，可以替换 rand_int() 的定义。对于工业级软件或如果你需要非均匀分布，请使用广泛可用的高质量随机数库，例如 Boost::random。要了解系统随机数生成器的质量，请完成练习 10。

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_908_0.png)

## 24.8 标准数学函数

标准数学函数（cos、sin、log 等）由标准库提供。它们的声明位于 <cmath> 中。

| 函数 | 描述 |
|---|---|
| abs(x) | 绝对值 |
| ceil(x) | 不小于 x 的最小整数 |
| floor(x) | 不大于 x 的最大整数 |
| sqrt(x) | 平方根；x 必须非负 |
| cos(x) | 余弦 |
| sin(x) | 正弦 |
| tan(x) | 正切 |
| acos(x) | 反余弦；结果非负 |
| asin(x) | 反正弦；返回最接近 0 的结果 |
| atan(x) | 反正切 |
| sinh(x) | 双曲正弦 |
| cosh(x) | 双曲余弦 |
| tanh(x) | 双曲正切 |
| exp(x) | 底数为 e 的指数 |
| log(x) | 自然对数，底数为 e；x 必须为正 |
| log10(x) | 底数为 10 的对数 |

