

```cpp
void classical_elimination(Mat2d& A, Vec& b)
{
    const size_t n = A.dim1();

    // traverse from 1st column to the next-to-last, filling zeros into all elements under the diagonal
    for (size_t j = 0; j<n-1; ++j) {
        const double pivot = A(j, j);
        if (pivot==0) throw Elim_failure(j);
        // fill zeros into each element under the diagonal of the ith row:
        for (size_t i = j+1; i<n; ++i) {
            const double mult = A(i,j) / pivot;
            A[i](slice(j)) = scale_and_add(A[j](slice(j)), -mult,A[i](slice(j)));
            b(i) -= mult*b(j); // make the corresponding change to b
        }
    }
}
```

*主元*（pivot）就是当前正在处理的这一行对角线上的元素。它必须非零，因为我们需要用它作除数；如果它为零，我们就抛出异常，放弃计算：

```cpp
Vec back_substitution(const Mat2d& A, const Vec& b)
{
    const size_t n = A.dim1();
    Vec x(n);

    for (size_t i = n-1; i>=0; --i) {
        double s = b(i)-dot_product(A[i](slice(i+1)),x(slice(i+1)));
        if (double m = A(i,i))
            x(i) = s/m;
        else
            throw Back_subst_failure(i);
    }
    return x;
}
```

### 29.5.2 选主元（Pivoting）

通过重新排列各行，把零和很小的值移离对角线，我们既能避免除零问题，又能得到更稳健的解。所谓“更稳健”，是指对舍入误差不那么敏感。然而，随着我们在对角线下方逐步填入零，各元素的值也在变化，因此我们还必须重新排序，把很小的值移离对角线（也就是说，我们不能只是先重排矩阵，然后套用经典算法）：

```cpp
void elim_with_partial_pivot(Mat2d& A, Vec& b)
{
    const size_t n = A.dim1();

    for (size_t j = 0; j<n; ++j) {
        size_t pivot_row = j;

        // look for a suitable pivot:
        for (size_t k = j+1; k<n; ++k)
            if (abs(A[k][j]) > abs(A[pivot_row][j]))
                pivot_row = k;

        // swap the rows if we found a better pivot:
        if (pivot_row!=j) {
            A.swap_rows(j,pivot_row);
            std::swap(b[j],b[pivot_row]);
        }

        // elimination:
        for (size_t i = j+1; i<n; ++i) {
            const double pivot = A[j][j];
            if (pivot==0) error("can't solve: pivot==0");
            const double mult = A[i][j]/pivot;
            A[i].slice(j) = scale_and_add(A[i].slice(j), -mult, A[j].slice(j));
            b[i] -= mult*b[j];
        }
    }
}
```

我们使用 `swap_rows()` 和 `scale_and_add()`，让代码更常规一些，也省得我们写一个显式的循环。

### 29.5.3 测试

显然，我们必须测试代码。幸运的是，有一种简单的做法：

```cpp
void solve_random_system(size_t n)
{
    Mat2d A = random_matrix(n);    // generate random Mat2d
    Vec b = random_vector(n);      // generate random Vec

    cout << "A = " << A << endl;
    cout << "b = " << b << endl;

    try {
        Vec x = classical_gaussian_elimination(A, b);
        cout << "classical elim solution is x = " << x << endl;
        Vec v = A * x;
        cout << " A * x = " << v << endl;
    }
    catch(const exception& e) {
        cerr << e.what() << endl;
    }
}
```

我们可以通过三种方式进入 `catch` 子句：

-   代码中的 bug（不过作为乐观主义者，我们认为并不存在这类问题）
-   让 `classical_elimination()` 出错的输入（改用 `elim_with_partial_pivot` 可以把这种可能性降到最低）
-   舍入误差

然而，我们的测试并不像我们希望的那样真实，因为真正随机的矩阵不太可能给 `classical_elimination()` 带来麻烦。

为了验证我们的解，我们打印出 `A*x`，它最好等于 b（或者考虑到舍入误差，对我们的目的来说足够接近）。正因为存在舍入误差的可能，我们才没有简单地写成：

```
if (A*x!=b) error("substitution failed");
```

因为浮点数只是实数的近似，所以我们必须接受近似正确的答案。一般来说，最好避免对浮点运算的结果使用 `==` 和 `!=`：浮点数本身就是一种近似。如果我确实需要机器自动检查，我会定义一个 `equal()` 函数，其中包含对哪些误差范围算作可接受的判断，然后写成：

```
if (equal(A*x,b)) error("substitution failed");
```

`random_matrix()` 和 `random_vector()` 只是随机数的简单用法，留给读者作为简单的练习。

### 29.5.4 融合运算

除了提供高效的基本运算之外，一个通用的矩阵类还必须处理三个相关的问题，才能满足注重性能的用户：

-   [1] 必须尽量减少临时对象的数量。
-   [2] 必须尽量减少矩阵的复制。
-   [3] 在复合运算中，必须尽量减少对同一数据的多次循环遍历。

考虑 `U=M*V+W`，其中 `U`、`V` 和 `W` 是向量（`Matrix<T,1>`），`M` 是 `Matrix<T,2>`。一种朴素的实现会为 `M*V` 和 `M*V+W` 引入临时向量，并复制 `M*V` 和 `M*V+W` 的结果。一种聪明的实现会调用函数 `mul_and_add(assign(U,&M,V,&W))`，它不引入任何临时对象，不复制任何向量，并且对矩阵中每个元素的访问次数都达到最少。

移动构造函数会有所帮助：用于 `M*V` 的临时对象会被用于 `(M*V)+W`。如果我们写成

```
Matrix<double,1> U=M*V+W;
```

就能消除所有的元素复制：`M*V` 中局部变量里分配的那些元素，最终就是进入 `U` 的那些元素。

剩下的就是合并循环的问题：*循环融合*（loop fusion）。这种程度的优化很少对超过少数几种表达式有必要，因此解决效率问题的一个简单办法是提供诸如 `mul_add_and_assign()` 这样的函数，让用户在要紧的地方调用它们。不过，也可以把 `Matrix` 设计成能对这种形式的表达式自动应用此类优化。也就是说，我们可以把 `U=M*V+W` 看作是对一个带四个操作数的单一运算符的使用。基本技术在 `ostream` 操纵符那里已经演示过（§38.4.5.2）。一般来说，它可以用来让 *n* 个二元运算符的组合表现得像一个 (*n*+1) 元运算符。处理 `U=M*V+W` 需要引入两个辅助类。不过，通过启用更强大的优化技术，这项技术在某些系统上可以带来惊人的加速（比如 30 倍）。首先，为了简单起见，我们把范围限制在双精度浮点数的二维矩阵上：

```cpp
using Mat2d = Matrix<double,2>;
using Vec = Matrix<double,1>;
```

我们定义 Mat2d 乘以 Vec 的结果：

```cpp
struct MVmul {
    const Mat2d& m;
    const Vec& v;

    MVmul(const Mat2d& mm, const Vec& vv) :m(mm), v(vv) { }

    operator Vec();// evaluate and return result
};

inline MVmul operator*(const Mat2d& mm, const Vec& vv)
{
    return MVmul(mm,vv);
}
```

这个“乘法”应当取代 §29.3 中的那个乘法，它除了保存对其操作数的引用之外什么也不做；`M*V` 的求值被推迟了。`*` 产生的对象与许多技术社区所称的*闭包*（closure）密切相关。类似地，我们可以处理加上一个 Vec 时会发生什么：

```cpp
struct MVmulVadd {
    const Mat2d& m;
    const Vec& v;
    const Vec& v2;

    MVmulVadd(const MVmul& mv, const Vec& vv) :m(mv.m), v(mv.v), v2(vv) { }

    operator Vec();// evaluate and return result
};

inline MVmulVadd operator+(const MVmul& mv, const Vec& vv)
{
    return MVmulVadd(mv,vv);
}
```

这就推迟了 `M*V+W` 的求值。现在我们必须确保，当它被赋值给一个 Vec 时，所有内容都用好的算法求值：

```cpp
template<>
class Matrix<double,1>{    // specialization (just for this example)
    // ...
public:
    Matrix(const MVmulVadd& m)             // initialize by result of m
    {
        // allocate elements, etc.
        mul_add_and_assign(this, &m.m, &m.v, &m.v2);
    }

    Matrix& operator=(const MVmulVadd& m)   // assign the result of m to *this
    {
        mul_add_and_assign(this, &m.m, &m.v, &m.v2);
        return *this;
    }
    // ...
};
```

现在 `U=m·V+W` 会自动展开为 `U.operator=(MVmulVadd(MVmul(M, V), W))`，由于内联，它最终解析为我们想要的那个简单调用 `mul_add_and_assign(&U, &M, &V, &W)`

显然，这消除了复制和临时对象。此外，我们还可以以优化的方式编写 `mul_add_assign()`。不过，即使我们只是用相当简单、未经优化的方式写它，它仍然会呈现为一种能给优化器提供大量机会的形式。

这项技术的重要性在于，大多数真正对时间敏感的向量和矩阵计算，都是用少数几种相对简单的语法形式完成的。通常，优化包含半打运算符的表达式并不会带来真正的收益。对于那种情况，我们通常无论如何都想写一个函数。

这项技术基于这样一个想法：利用编译期分析和闭包对象，把子表达式的求值转移到一个表示复合运算的对象中。它可以应用于各种问题，这些问题的共同特征是：必须先收集若干关键信息到一个函数中，然后才能进行求值。我把为推迟求值而生成的对象称为组合闭包对象，或简称组合器（compositor）。

如果这种组合技术被用来推迟所有操作的执行，它就称为表达式模板（expression templates）[Vandevoorde, 2002] [Velthuijzen, 1995]。表达式模板系统地使用函数对象，把表达式表示为抽象语法树（AST）。

## 29.6 建议

-   1. 列出基本用例；§29.1.1。
-   2. 始终提供输入和输出操作，以简化简单测试（例如单元测试）；§29.1.1。
-   3. 仔细列出程序、类或库理想情况下应当具备的特性；§29.1.2。
-   4. 列出被认为超出项目范围之外的程序、类或库的特性；§29.1.2。

