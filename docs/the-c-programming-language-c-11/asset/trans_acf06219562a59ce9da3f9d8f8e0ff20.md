

```cpp
template<typename T>
class Matrix<T,0> {
public:
    static constexpr size_t order = 0;
    using value_type = T;

    Matrix(const T& x) : elem(x) { }
    Matrix& operator=(const T& v) { elem = v; return *this; }

    T& operator()() { return elem; }
    const T& operator()() const { return elem; }

    operator T&() { return elem; }
    operator const T&() { return elem; }

private:
    T elem;
};
```

Matrix<T,0> 并不是真正的矩阵。它存储一个类型 T 的单个元素，并且只能转换为该类型的引用。

## 29.5 求解线性方程组

数值计算的代码只有在你理解所求解的问题以及用于表达解的数学时才有意义；如果不理解，它往往看起来完全是胡言乱语。如果你学过基本的线性代数，这里使用的示例应该相当简单；否则，就把它看作是将教科书解法转录为代码、且改动最小的一个示例。

此处选择的示例旨在展示 Matrices 的一个相当现实且重要的用途。

我们将求解一组（任意一组）如下形式的线性方程：
\(a_{1,1}x_1 + \dots + a_{1,n}x_n = b_1\)
\(\dots\)
\(a_{n,1}x_1 + \dots + a_{n,n}x_n = b_n\)

这里，x 表示 n 个未知数；a 和 b 是给定的常数。为简单起见，我们假设未知数和常数都是浮点数值。目标是找到同时满足 n 个方程的未知数的值。这些方程可以用一个矩阵和两个向量紧凑地表示：\(\mathbf{Ax = b}\)

这里，A 是由系数定义的 n 乘 n 方阵：

\(\mathbf{A} = \begin{bmatrix} a_{1,1} & \dots & a_{1,n} \\ \dots & \dots & \dots \\ a_{n,1} & \dots & a_{n,n} \end{bmatrix}\)

向量 x 和 b 分别是未知数向量和常数向量：

```
x = [ x1 ... xn ] , and b = [ b1 ... bn ]
```

该系统可能有零个、一个或无穷多个解，这取决于矩阵 A 和向量 b 的系数。求解线性系统有多种方法。我们使用一种经典方案，称为高斯消元法 [Freeman,1992]、[Stewart,1998]、[Wood,1999]。首先，我们转换 A 和 b，使 A 成为一个上三角矩阵。所谓“上三角”，是指 A 对角线下方的所有系数都为零。换句话说，系统如下所示：

```
[ a1,1 ... a1,n | x1 | b1 ]
[ 0 ... ... ... | ... | ... ]
[ 0 0 a(n,n) | x[n] | b[n] ]
```

这很容易实现。位置 a(i,j) 的零是通过将第 i 行的方程乘以一个常数得到的，使得 a(i,l) 等于第 j 列中的另一个元素，例如 a(k,l)。完成此操作后，我们只需相减两个方程，即可得到 a(i,j)=0，并且第 i 行中的其他值会相应变化。

如果我们可以使所有对角线系数都不为零，那么该系统就有唯一解，可以通过“回代法”求得。最后一个方程很容易求解：

```
a(n,n) * x[n] = b[n]
```

显然，x[n] 等于 b[n]/a(n,n)。完成此操作后，从系统中消去第 n 行，继续求解 x[n-1] 的值，依此类推，直到计算出 x[1] 的值。对于每个 n，我们除以 a(n,n)，因此对角线值必须不为零。如果不满足此条件，回代法就会失败，这意味着系统没有解或有无穷多个解。

### 29.5.1 经典高斯消元法

现在让我们看看用 C++ 代码来表达这一点。首先，我们将要使用的两个 Matrix 类型按惯例命名，以简化记法：

```
using Mat2d = Matrix<double,2>;
using Vec = Matrix<double,1>;
```

接下来，我们将表达所需的计算：

```
Vec classical_gaussian_elimination(Mat2d A, Vec b)
{
    classical_elimination(A, b);
    return back_substitution(A, b);
}
```

也就是说，我们使用按值传递对输入 A 和 b 进行副本，调用一个函数来求解系统，然后通过回代计算并返回结果。关键在于，我们对问题的分解和解的记法直接来自教科书。为了完成我们的解法，我们必须实现 classical_elimination() 和 back_substitution()。同样，解法在教科书中：

```
void classical_elimination(Mat2d& A, Vec& b)
{
    const size_t n = A.dim1();
    // traverse from 1st column to the next-to-last, filling zeros into all elements under the diagonal:
    for (size_t j = 0; j!=n-1; ++j) {
        const double pivot = A(j,j);
        if (pivot==0) throw Elim_failure(j);
        // fill zeros into each element under the diagonal of the ith row:
        for (size_t i = j+1; i!=n; ++i) {
            const double mult = A(i,j) / pivot;
            A[i][slice(j)] = scale_and_add(A[i][slice(j)], -mult,A[j][slice(j)]);
            b(i) -= mult*b(j); // make the corresponding change to b
        }
    }
}
```

主元是我们当前处理的行对角线上的元素。它必须不为零，因为我们需要除以它；如果它为零，我们就通过抛出异常来放弃：

```
Vec back_substitution(const Mat2d& A, const Vec& b)
{
    const size_t n = A.dim1();
    Vec x(n);
    for (size_t i = n-1; i>=0; --i) {
        double s = b(i)-dot_product(A[i][slice(i+1)],x[slice(i+1)]);
        if (double m = A(i,i))
            x(i) = s/m;
        else
            throw Back_subst_failure(i);
    }
    return x;
}
```

### 29.5.2 主元消去

我们可以通过对行进行排序，将零和小值移离对角线，从而避免除以零的问题，并获得更鲁棒的解。所谓“更鲁棒”，是指对舍入误差不那么敏感。然而，随着我们在对角线下方放置零，数值会发生变化，因此我们还必须重新排序，以将小值移离对角线（也就是说，我们不能只重新排序矩阵然后就使用经典算法）：

```
void elim_with_partial_pivot(Mat2d& A, Vec& b)
{
    const size_t n = A.dim1();
    for (size_t j = 0; j!=n; ++j) {
        size_t pivot_row = j;

        // look for a suitable pivot:
        for (size_t k = j+1; k!=n; ++k)
            if (abs(A[k][j]) > abs(A[pivot_row][j]))
                pivot_row = k;

        // swap the rows if we found a better pivot:
        if (pivot_row!=j) {
            A.swap_rows(j,pivot_row);
            std::swap(b[j],b[pivot_row]);
        }

        // elimination:
        for (size_t i = j+1; i!=n; ++i) {
            const double pivot = A[j][j];
            if (pivot==0) error("can't solve: pivot=0");
            const double mult = A[i][j]/pivot;
            A[i][slice(j)] = scale_and_add(A[i][slice(j)], -mult, A[j][slice(j)]);
            b[i] -= mult*b[j];
        }
    }
}
```

我们使用 `swap_rows()` 和 `scale_and_add()` 来使代码更常规，并避免编写显式循环。

### 29.5.3 测试

显然，我们必须测试我们的代码。幸运的是，有一种简单的方法可以做到这一点：

```
void solve_random_system(size_t n)
{
    Mat2d A = random_matrix(n); // generate random Mat2d
    Vec b = random_vector(n); // generate random Vec

    cout << "A = " << A << endl;
    cout << "b = " << b << endl;

    try {
        Vec x = classical_gaussian_elimination(A, b);
        cout << "classical elim solution is x = " << x << endl;
        Vec v = A * x;
        cout << "A * x = " << v << endl;
    }
    catch(const exception& e) {
        cerr << e.what() << endl;
    }
}
```

我们有三种方式会进入 catch 子句：

- 代码中的错误（但作为乐观主义者，我们认为没有任何错误）
- 导致 `classical_elimination()` 出错的输入（使用 `elim_with_partial_pivot()` 可以将这种可能性降到最低）
- 舍入错误

然而，我们的测试不如我们期望的那样现实，因为真正随机的矩阵不太可能给 `classical_elimination()` 带来问题。

为了验证我们的解，我们打印出 A+x，它最好等于 b（或者考虑到舍入错误，足够接近以达到我们的目的）。舍入错误的可能性就是我们没有直接执行以下操作的原因：

```
if (A+x==b) error("substitution failed");
```

由于浮点数只是实数的近似，我们必须接受近似正确的答案。一般来说，最好避免对浮点计算结果使用 == 和 !=：浮点数本质上是近似值。如果我感到需要进行机器检查，我会定义一个 equal() 函数，其中包含可接受的误差范围概念，然后编写：

```
if (!equal(A+x,b)) error("substitution failed");
```

random_matrix() 和 random_vector() 是随机数的简单用法，留给读者作为简单的练习。

### 29.5.4 融合操作

除了提供高效的基本操作外，通用矩阵类还必须处理三个相关问题，以满足关注性能的用户：

- [1] 必须最小化临时对象的数量。
- [2] 必须最小化矩阵的复制。
- [3] 必须最小化复合操作中对同一数据的多次循环。

考虑 U=M+V*W，其中 U、V 和 W 是向量（Matrix<T,1>），M 是 Matrix<T,2>。naive 的实现会为 M+V 和 M+V+W 引入临时向量，并复制 M+V 和 M+V+W 的结果。智能的实现会调用函数 mul_add_and_assign(&U,M,&V,&W)，该函数不引入临时对象，不复制向量，并且以最少的次数访问矩阵的每个元素。

移动构造函数有所帮助：用于 M+V 的临时对象被用于 (M+V)+W。如果我们编写了

```
Matrix<double,1> U=M+V+W;
```

我们将消除所有元素复制：M+V 中局部变量分配的元素就是最终出现在 U 中的元素。

这留下了合并循环的问题：循环融合。这种程度的优化对于多种表达式很少必要，因此解决效率问题的一个简单方法是提供诸如 mul_add_and_assign() 之类的函数，并让用户在需要的地方调用它们。然而，可以设计一个 Matrix，使得此类优化自动应用于正确形式的表达式。也就是说，我们可以将 U=M+V+W 视为一个具有四个操作数的单个运算符的用法。基本技术已在 ostream 操作符（§38.4.5.2）中演示。一般来说，它可以用来使 n 个二元运算符的组合表现得像一个 (n+1) 元运算符。处理 U=M+V+W 需要引入两个辅助类。然而，该技术可能导致

