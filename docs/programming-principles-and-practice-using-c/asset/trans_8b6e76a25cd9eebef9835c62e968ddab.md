

事实证明，交换行通常很有用，因此我们提供了该功能：

```
a.swap_rows(7,9); // swap rows a[7] <> a[9]
```

没有 swap_columns()。如果你需要它，请自己编写（练习 11）。由于采用行优先布局，行和列并非完全对称的概念。这种不对称也体现在 [i] 会产生一行（我们未提供列选择运算符）。对于 (i,j,k)，第一个索引 i 选择行。这种不对称也反映了深层的数学特性。

似乎有无数个“事物”是二维的，因此是 2D 矩阵应用的明显候选对象：

```
enum Piece { none, pawn, knight, queen, king, bishop, rook };
Matrix<Piece,2> board(8,8); // a chessboard
```

```
const int white_start_row = 0;
const int black_start_row = 7;
```

```
Piece init_pos[] = { rook, knight, bishop, queen, king, bishop, knight, rook};
Matrix<Piece> start_row(init_pos); // initialize elements from init_pos
Matrix<Piece> clear_row(8); // 8 elements of the default value
```

clear_row 的初始化利用了 none==0 以及元素默认初始化为 0 的特性。我们本希望这样写：

```
Matrix<Piece> start_row
= (rook, knight, bishop, queen, king, bishop, knight, rook);
```

然而，这要等到下一个版本的 C++（C++0x）才可行，因此我们必须使用初始化数组（这里是 init_pos）的技巧，并用它来初始化 Matrix。我们可以这样使用 start_row 和 clear_row：

```
board[white_start_row] = start_row; // reset white pieces
for (int i = 1; i<7; ++i) board[i] = clear_row; // clear middle of the board
board[black_start_row] = start_row; // reset black pieces
```

注意，当我们使用 [i] 提取一行时，会得到一个左值（§4.3）；也就是说，我们可以对 board[i] 的结果进行赋值。

## 24.5.4 矩阵 I/O

Matrix 库为 1D 和 2D 矩阵提供了非常简单的 I/O：

```
Matrix<double> a(4);
cin >> a;
cout << a;
```

这将读取四个由空格分隔的双精度浮点数，用花括号分隔；例如：

```
{ 1 2 3 4 5 6 7 8 }
```

输出非常相似，因此你可以读取刚刚写出的内容。

2D 矩阵的 I/O 只是读写由花括号分隔的 1D 矩阵序列。例如：

```
Matrix<int,2> m(2,2);
cin >> m;
cout << m;
```

这将读取

```
{
{ 1 2 }
{ 3 4 }
}
```

输出将非常相似。

Matrix 的 << 和 >> 运算符主要是为了让编写简单的程序变得简单。对于更高级的用途，你很可能需要用自己的运算符替换它们。因此，Matrix 的 << 和 >> 被放置在 MatrixIO.h 头文件中（而不是 Matrix.h），以便你在使用矩阵时不必包含它。

## 24.5.5 3D 矩阵

基本上，3D（及更高维度）矩阵与 2D 矩阵类似，只是维度更多。请看：

```
Matrix<int,3> a(10,20,30);
a.size();        // number of elements
a.dim(0);        // number of elements in dimension 1
a.dim(2);        // number of elements in dimension 2
a.dim(3);        // number of elements in dimension 3
int* p = a.data(); // extract data as a pointer to a C-style array
a(i,j,k);        // (i,j,k)th element (Fortran style), but range checked
a[i];            // ith row (C style), range checked
a[i][j][k]; // (i,j,k)th element (C style)
a.slice(i); // the elements from the ith to the last
a.slice(i,j); // the elements from the ith to the jth
Matrix<int,3> a2 = a; // copy initialization
a = a2; // copy assignment
a ^= 7; // Scaling (and +=, -=, /=, etc.)
apply(f); // a[i][j][k]=f(a[i][j][k]) for each element a[i][j][k]
a.apply(f,7); // a[i][j][k]=f(a[i][j][k],7) for each element a[i][j][k]
b.apply(f,a); // make a new Matrix with b[i][j][k]=f(a[i][j][k])
b.apply(f,a,7); // make a new Matrix with b[i][j][k]=f(a[i][j][k],7)
a.swap_rows(7,9); // swap rows a[7] <--> a[9]
```

如果你理解 2D 矩阵，就能理解 3D 矩阵。例如，这里 a 是 3D 的，因此 a[i] 是 2D 的（前提是 i 在范围内），a[i][j] 是 1D 的（前提是 j 在范围内），a[i][j][k] 是 int 元素（前提是 k 在范围内）。

我们倾向于将世界视为三维的。这导致 3D 矩阵在建模中有明显的用途（例如，使用笛卡尔网格的物理模拟）：

```
int grid_nx; // grid resolution; set at startup
int grid_ny;
int grid_nz;
Matrix<double,3> cube(grid_nx, grid_ny, grid_nz);
```

然后，如果我们把时间作为第四维度，就得到一个需要 4D 矩阵的 4D 空间。以此类推。

## 24.6 示例：求解线性方程组

如果你理解数值计算所表达的数学，其代码就有意义；否则，它往往看起来完全是胡说八道。如果你学过基本的线性代数，这里使用的示例应该相当简单；否则，请将其视为将教科书解法转录为代码并尽量少改措辞的示例。

此处选择的示例旨在展示矩阵一个相当现实且重要的用途。我们将求解一组（任意一组）如下形式的线性方程：

```
a_{1,1}x_1 + ... + a_{1,n}x_n = b_1
...
a_{n,1}x_1 + ... + a_{n,n}x_n = b_n
```

这里，x 的 n 个未知数；a 和 b 是给定常数。为简单起见，我们假设未知数和常数均为浮点数值。

目标是找到同时满足 n 个方程的未知数值。这些方程可以用一个矩阵和两个向量简洁地表示：

$\mathbf{Ax = b}$

这里，$\mathbf{A}$ 是由系数定义的 $n$ 阶方阵：

$$
\mathbf{A} = \left[ \begin{array}{cccc} a_{1,1} & \cdots & a_{1,n} \\ \vdots & \ddots & \vdots \\ a_{n,1} & \cdots & a_{n,n} \end{array} \right]
$$

向量 $\mathbf{x}$ 和 $\mathbf{b}$ 分别是未知数向量和常数向量：

$$
\mathbf{x} = \left[ \begin{array}{c} x_1 \\ \vdots \\ x_n \end{array} \right], \quad \text{and} \quad \mathbf{b} = \left[ \begin{array}{c} b_1 \\ \vdots \\ b_n \end{array} \right]
$$

该方程组可能有零个、一个或无穷多个解，这取决于矩阵 $\mathbf{A}$ 和向量 $\mathbf{b}$ 的系数。求解线性方程组有多种方法。我们使用一种经典方案，称为高斯消元法（参见 Freeman 和 Phillips 的 *平行数值算法*；Stewart 的 *矩阵算法，第 1 卷*；以及 Wood 的 *数值分析导论*）。首先，我们将 $\mathbf{A}$ 和 $\mathbf{b}$ 转换，使 $\mathbf{A}$ 成为上三角矩阵。所谓上三角，是指 $\mathbf{A}$ 对角线以下的所有系数均为零。换句话说，方程组如下所示：

$$
\left[ \begin{array}{cccc} a_{1,1} & \cdots & a_{1,n} \\ 0 & \ddots & \vdots \\ 0 & 0 & a_{n,n} \end{array} \right] \left[ \begin{array}{c} x_1 \\ \vdots \\ x_n \end{array} \right] = \left[ \begin{array}{c} b_1 \\ \vdots \\ b_n \end{array} \right]
$$

这很容易做到。要使位置 $a(i,j)$ 为零，只需将第 $i$ 行的方程乘以一个常数，使 $a(i,j)$ 等于第 $j$ 列中的另一个元素，例如 $a(k,j)$。做完这一点后，我们只需相减这两个方程，即可使 $a(i,j) == 0$，并且第 $i$ 行中的其他值会相应变化。

如果我们能使所有对角线系数都不为零，则该方程组有唯一解，可以通过“回代法”求得。最后一个方程很容易求解：

$a_n x_n = b_n$

显然，$x[n]$ 为 $b[n]/a[n,n]$。做完这一点后，从方程组中消去第 $n$ 行，继续求 $x[n-1]$ 的值，以此类推，直到计算出 $x[1]$ 的值。

对于每个 n，我们除以 a(n,n)，因此对角线值必须非零。如果不满足此条件，回代法将失败，意味着该方程组无解或有无穷多个解。

### 24.6.1 经典高斯消元法

现在让我们看看用 C++ 代码来表达这一点。首先，我们将要使用的两个 Matrix 类型按惯例命名，以简化记法：

```cpp
typedef Numeric_lib::Matrix<double, 2> Matrix;
typedef Numeric_lib::Matrix<double, 1> Vector;
```

接下来，我们将表达所需的计算：

```cpp
Vector classical_gaussian_elimination(Matrix A, Vector b)
{
    classical_elimination(A, b);
    return back_substitution(A, b);
}
```

也就是说，我们使用按值传递对输入 A 和 b 进行副本，调用一个函数来求解方程组，然后通过回代计算并返回结果。关键在于，我们对问题的分解和解的记法直接来自教科书。为了完善解法，我们需要实现 classical_elimination() 和 back_substitution()。同样，解法在教科书中：

```cpp
void classical_elimination(Matrix& A, Vector& b)
{
    const Index n = A.dim1();
    // traverse from 1st column to the next-to-last
    // filling zeros into all elements under the diagonal:
    for (Index j = 0; j<n-1; ++j) {
        const double pivot = A(j, j);
        if (pivot == 0) throw Elim_failure(j);
        // fill zeros into each element under the diagonal of the ith row:
        for (Index i = j+1; i<n; ++i) {
            const double mult = A(i, j) / pivot;
            A[j].slice(j) = scale_and_add(A[j].slice(j), -mult, A[i].slice(j));
            b(i) -= mult * b(j); // make the corresponding change to b
        }
    }
}
