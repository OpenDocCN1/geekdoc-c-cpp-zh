

我们还提供传统数值库中几个最有用的函数：

```
Matrix<int> a3 = scale_and_add(a,8,a2);    // fused multiply and add
int r = dot_product(a3,a);                 // dot product
```

scale_and_add() 操作通常被称为 fused multiply-add 或简称为 fma；其定义是对 Matrix 中的每个 i，result(i)=arg1(i)*arg2+arg3(i)。点积也称为内积，在 §21.5.3 中有描述；其定义是对 Matrix 中的每个 i，result+=arg1(i)*arg2(i)，其中 result 初始值为 0。

一维数组非常常见；你可以将其表示为内置数组、vector 或 Matrix。如果你需要所提供的矩阵运算（如 *=），或者 Matrix 需要与更高维的 Matrix 交互，则使用 Matrix。

你可以这样解释此类库的实用性：“它更贴合数学表达，”或者“它省去了你为每个元素编写所有那些循环的麻烦。”无论哪种方式，生成的代码都要短得多，编写时出错的机会也更少。Matrix 操作——例如复制、对所有元素赋值以及对所有元素进行操作——使我们免于读写循环（也免于怀疑循环是否完全正确）。

Matrix 支持两个构造函数，用于将数据从内置数组复制到 Matrix。例如：

```
void some_function(double* p, int n)
{
    double val[] = { 1, 2, 2.3, 3.4, 4.5 };
    Matrix<double> data(p,n);
    Matrix<double> constants(val);
    // ...
}
```

当我们的数据以数组或 vector 形式从不使用 Matrix 的程序部分传递过来时，这些构造函数通常很有用。

请注意，编译器能够推断已初始化数组的元素数量，因此在定义 constants 时无需提供元素数量——它是 4。另一方面，编译器仅凭指针无法知道元素数量，因此对于 data，我们必须同时指定指针 (p) 和元素数量 (n)。

## 24.5.3 2D Matrix

Matrix 库的总体思想是，不同维度的 Matrix 实际上非常相似，除非你需要明确指定维度，因此我们关于 1D Matrix 的大部分内容也适用于 2D Matrix：

```
Matrix<int,2> a(3,4);

int s = a.size();     // number of elements
int d1 = a.dim1();    // number of elements in a row
int d2 = a.dim2();    // number of elements in a column
int* p = a.data();    // extract data as a pointer to a C-style array
```

我们可以查询元素总数和每个维度的元素数量。我们可以获取指向元素的指针，这些元素在内存中按矩阵布局。

我们可以下标访问：

```
a(i,j);     // (i,j)th element (Fortran style), but range checked
a[i];       // ith row (C style), range checked
a[i][j];    // (i,j)th element (C style)
```

对于 2D Matrix，使用 [i] 下标访问会得到表示第 i 行的 1D Matrix。这意味着我们可以提取行，并将其传递给需要 1D Matrix 甚至内置数组（a[i].data()）的操作和函数。请注意，a[i,j] 可能比 a[i][j] 更快，但这很大程度上取决于编译器和优化器。

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_938_0.png)

我们可以取切片：

```
a.slice(i);     // the rows from the a[i] to the last
a.slice(i,n);   // the rows from the a[i] to the a[i+n-1]
```

```
a.slice(0,2)
```

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_938_1.png)

```
a[2].slice(2)
```

请注意，2D Matrix 的切片本身也是一个 2D Matrix（可能行数更少）。

分布式操作与 1D Matrix 相同。这些操作不关心我们如何组织元素；它们只是按元素在内存中排列的顺序应用于所有元素：

```
Matrix<int,2> a2 = a; // copy initialization
a = a2; // copy assignment
a *= 7; // scaling (and +=, -=, /=, etc.)
a.apply(f); // a[i]=f(a[i,j]) for each element a[i,j]
a.apply(f,7); // a[i,j]=f(a[i,j],7) for each element a[i,j]
b=apply(f,a); // make a new Matrix with b[i,j]==f(a[i,j])
b=apply(f,a,7); // make a new Matrix with b[i,j]=f(a[i,j],7)
```

事实证明，交换行通常很有用，因此我们提供了此功能：

```
a.swap_rows(1,2); // swap rows a[1] <-> a[2]
```

没有 swap_columns()。如果你需要它，请自己编写（练习 11）。由于采用行优先布局，行和列并非完全对称的概念。这种不对称也体现在 [i] 产生一行（我们未提供列选择运算符）。在 (i,j) 中，第一个索引 i 选择行。这种不对称也反映了深刻的数学特性。

似乎有无数种“事物”是二维的，因此是 2D Matrix 应用的明显候选者：

```
enum Piece { none, pawn, knight, queen, king, bishop, rook };
Matrix<Piece,2> board(8,8); // a chessboard
```

```
const int white_start_row = 0;
const int black_start_row = 7;
```

```
Matrix<Piece> start_row = (rook, knight, bishop, queen, king, bishop, knight, rook);
```

```
Matrix<Piece> clear_row(8); // 8 elements of the default value
```

clear_row 的初始化利用了 none==0 以及元素默认初始化为 0 这一事实。

我们可以这样使用 start_row 和 clear_row：

```
board(white_start_row) = start_row; // reset white pieces
for (int i = 1; i<7; ++i) board[i] = clear_row; // clear middle of the board
board(black_start_row) = start_row; // reset black pieces
```

请注意，当我们使用 [i] 提取一行时，会得到一个左值（§4.3）；也就是说，我们可以对 board[i] 的结果进行赋值。

## 24.5.4 Matrix I/O

Matrix 库为 1D 和 2D Matrix 提供了_非常_简单的 I/O：

```
Matrix<double> a(4);
cin >> a;
cout << a;
```

这将读取由花括号分隔的四个空格分隔的 double 值：例如：

```
{ 1.2 3.4 5.6 7.8 }
```

输出非常相似，因此你可以读取刚才写出的内容。

2D Matrix 的 I/O 只是读写由花括号分隔的 1D Matrix 序列。例如：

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

Matrix 的 << 和 >> 运算符主要提供用于使简单程序的编写变得简单。对于更高级的用途，你可能需要用自己的运算符替换它们。因此，Matrix 的 << 和 >> 被放置在 Matrix_IO 头文件中，而不是在 Matrix.h 中，这样你就不需要包含它来使用 Matrix。

## 24.5.5 3D Matrix

基本上，3D（及更高维度）Matrix 就像 2D Matrix 一样，只是有更多维度。考虑：

```
Matrix<int,3> a(10,20,30);
```

```
a.size(); // number of elements
a.dim1(); // number of elements in dimension 1
a.dim2(); // number of elements in dimension 2
a.dim3(); // number of elements in dimension 3
int* p = a.data();  // extract data as a pointer to a C-style array
a(i,j,k);           // (i,j,k)th element (Fortran style), but range checked
a[i];               // i'th row (C style), range checked
a[i][j][k];         // (i,j,k)th element (C style)
a.slice(i);         // the rows from the ith to the last
a.slice(j,j);       // the rows from the jth to the jth
Matrix<int,3> a2 = a; // copy initialization
a = a2;             // copy assignment
a *= 7;             // scaling (and +=, -=, /=, etc.)
a.apply(f);         // a[i,j,k]=f(a[i,j,k]) for each element a[i,j,k]
a.apply(f,7);       // a[i,j,k]=f(a[i,j,k],7) for each element a[i,j,k]
b=apply(f,a);       // make a new Matrix with b[i,j,k]=f(a[i,j,k])
b=apply(f,a,7);     // make a new Matrix with b[i,j,k]=f(a[i,j,k],7)
a.swap_rows(7,9);   // swap rows a[7] <-> a[9]
```

如果你理解 2D Matrix，就理解了 3D Matrix。例如，这里 a 是 3D，因此 a[i] 是 2D（前提是 i 在范围内），a[i][j] 是 1D（前提是 j 在范围内），a[i][j][k] 是 int 元素（前提是 k 在范围内）。

我们倾向于将世界视为三维的。这导致 3D Matrix 在建模中有明显的用途（例如，使用笛卡尔网格的物理模拟）：

```
int grid_nx;        // grid resolution; set at startup
int grid_ny;
int grid_nz;
Matrix<double,3> cube(grid_nx, grid_ny, grid_nz);
```

然后如果我们将时间作为第四维度，就得到一个需要 4D Matrix 的 4D 空间。以此类推。

有关支持通用 N 维矩阵的更高级版本的 Matrix，请参阅《C++ 程序设计语言》第 29 章。

## 24.6 示例：求解线性方程

数值计算的代码只有在你理解其表达的数学时才有意义，如果不理解，往往看起来完全是天书。如果你学过基本线性代数，这里使用的示例应该相当简单；否则，就将其视为将教科书解答转录为代码（改动最小）的示例。

此处选择的示例旨在展示 Matrix 的一个相当现实且重要的用途。我们将求解一组（任意一组）这种形式的线性方程：

