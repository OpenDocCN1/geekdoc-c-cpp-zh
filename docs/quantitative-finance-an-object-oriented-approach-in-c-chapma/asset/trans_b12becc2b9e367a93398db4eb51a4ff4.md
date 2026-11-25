

```
#include <iostream>
#include <blitz/array.h>

int main(int argc, char *argv[])
{
    using std::cout;
    using std::endl;
    using blitz::Array;

    Array<double,2> A(3,3);
    Array<double,2> B(3,3);
    Array<double,2> C(3,3);
    Array<double,2> D(3,3);

    A = 1.0;
    B = 1.0, 0.0, 1.0,
        0.0, 1.0, 0.0,
        1.0, 0.0, 1.0;
    blitz::firstIndex i;
    blitz::secondIndex j;
    C = 1.0 + j + i*3.0;
    D = A + B + C;
    D(0,0) = 0.0;
    cout << A << endl << B << endl << C << endl << D << endl;
    return EXIT_SUCCESS;
}
```

## 清单 2.11: Blitz++ 简单用法

维度在构造函数中指定；因此在当前示例中，A、B、C 和 D 都是 3×3 矩阵。矩阵可以通过多种方式填充值：A 被赋予一个标量，这意味着 A 的所有元素都设置为该值。B 用一组元素初始化——逗号运算符已被 Blitz++ 适当重载。请注意，将此语句的源代码格式化为三行仅为了可读性。矩阵 C 的初始化是使用 Blitz++ 中称为索引占位符的功能实现的。以下语句

```
blitz::firstIndex i;
blitz::secondIndex j;
C = 1.0 + j + i * 3.0;
```

这将 i 和 j 声明为索引占位符，第三条语句分别对 C 的第一和第二维上的所有 i 和 j 求值，将右侧产生的值分配给相应的矩阵元素 C(i,j)。矩阵 D 被赋予语句 (2.34) 按元素求值的结果。最后，矩阵元素可以通过重载的 operator() 直接访问，即

```
D(0,0) = 0.0
```

将 D 左上角的元素设置为零。

请注意，从另一个 `Array` 构造 `Array` 会导致两个 `Array` 引用相同的数据，对其中一个的任何更改都会改变另一个。18 因此

```
Array<double,2> A(3,3);
A = 1.0;
Array<double,2> B = A;
B(1,2) = 2.0;
cout << A(1,2);
```

将打印 2，而不是 1。要让 B 拥有数据的副本，请使用成员函数 copy()：

```
Array<double,2> A(3,3);
A = 1.0;
Array<double,2> B = A.copy();
B(1,2) = 2.0;
cout << A(1,2);
```

将打印 1。

要访问数组的子数组和切片，Blitz++ 提供了 Range 类。假设 A 是一个 4×4 矩阵，我们想要访问右下角的 2×2 子矩阵。可以通过以下方式实现

```
Array<double,2> B = A(Range(2,3),Range(2,3));
```

同样，B 将引用 A 的部分数据，因此

```
A = 1.0;
B(0,0) = 2.0;
cout << A(2,2);
```

将打印 2，而不是 1。特殊的 Range 对象 Range::all() 表示特定维度上索引的完整范围。因此

```
Array<double,2> B = A(Range::all(),Range(3,3));
```

这将导致 B 引用 A 的最后一列。但是，B 仍然是一个矩阵，尺寸为 4×1。要创建表示 A 的最后一列作为向量的切片，请使用整数（而不是 Range）作为列索引：

```
Array<double,1> B = A(Range::all(),3);
```

Blitz++ 重载了 ANSI C++ 数学函数，使其在数组上按元素工作。因此 C = sqrt(A) 将数组 C 的元素设置为矩阵 A 中相应元素的平方根。同样，C = pow(A,B) 计算 A 中每个元素 a 与 B 中相应元素 b 的 a^b（A 和 B 的维度必须一致）。用户定义的函数可以使用 Blitz++ 提供的 BZ_DECLARE_FUNCTION 宏轻松声明以表现出相同的行为。因此，清单 2.12 中的代码将允许我们在数组上按元素使用函数 add_one()：

18 此功能在按值将数组传递给函数时尤其棘手。因为这会调用从数组构造数组，函数内修改数组的操作也会影响原始数组。

```
using namespace blitz;
double add_one(double x)
{
    return x*1.0;
}
BZ_DECLARE_FUNCTION(add_one)
```

## 清单 2.12: 定义标量函数以在数组上按元素操作

C = add_one(A)。有关返回类型与参数类型不同，或标量函数接受两个参数的更多示例，请参阅网站上的示例程序 BlitzScalarFunction.cpp。

此外，提供了一组函数用于对数组执行规约操作。对数组表达式的完全规约会产生一个标量；例如 sum(A) 计算数组 A 中所有元素的和。部分规约将 N 维数组转换为 N-1 维数组。例如，以下语句计算矩阵 A 中每行元素的和：

```
blitz::secondIndex j;
Array<double,1> rowsum(A.extent(blitz::firstDim)); (2.43)
rowsum = sum(A,j);
```

因此，部分规约由重载函数 sum() 执行，其第二个参数是要执行规约的维度的索引占位符。就当前实现而言，部分规约只能沿最后一个维度进行。

如果希望通过对每列求和来规约 A，则必须首先重新排序维度，即 (2.43) 变为

```
blitz::firstIndex i;
blitz::secondIndex j;
Array<double,1> colsum(D.extent(blitz::secondDim)); (2.44)
colsum = sum(D(i,j),j);
```

还要注意，用于接收规约数组的变量必须正确设置维度，例如在 (2.43) 中，rowsum 是一个一维数组，大小等于 A 中的行数。可以使用成员函数 extent() 来确定，它返回数组在所选维度上的大小，其中 blitz::firstDim 表示第一维，blitz::secondDim 表示第二维，以此类推。

## 2.3.2 线性代数

前一节讨论的 Blitz++ 功能，特别是索引占位符对象、按元素操作和规约操作，使得以帮助编译器生成高效代码的方式编写基本线性代数操作变得非常容易。例如，两个向量 x 和 y 的点积可以轻松计算如下：

```
dot_product = sum(x*y);
```

矩阵 A 和 B 的矩阵乘法可以编码为

```
Array<double,2>
C(B.extent(blitz::firstDim),
A.extent(blitz::secondDim));
C = sum(B(i,k)*A(k,j),k);
```

其中 C 保存 B 乘以 A 的矩阵乘积。

定量金融中的许多数值算法需要更高级别的线性代数操作，例如矩阵求逆或线性方程求解器。然而，可自由获得的此类 C++ 代码相对较少，而 LAPACK 为这些目的提供了高效的 FORTRAN 例程。LAPACK 的 FORTRAN 例程已使用 f2c 自动翻译为 C，并以 CLAPACK 的名称在 Internet 上提供。因此，访问后续章节讨论的算法所需的高级别线性代数操作的高效实现的最简单方法，是为所需的 CLAPACK 例程创建基于 Blitz++ 数组的用户友好型 C++ 接口。

头文件 InterfaceCLAPACK.hpp 声明了接口例程。

例如，考虑线性方程组

```
AX = R
```

其中 A 是一个 N×N 矩阵，X 和 R 是 N×M 矩阵。要在给定 A 和 R 的情况下确定 X，请使用函数

```
void SolveLinear(const Array<double,2>& A,
Array<double,2>& X,
const Array<double,2>& R)
```

请注意，目标矩阵 X 作为非 const 引用传递给函数，并且需要被正确设置为 N×M 矩阵以保存解。有关用法示例，请参阅网站上的 BlitzLinearAlgebra.cpp。

同样，函数

```
void SolveTridiagonal(const Array<double,2>& A,
Array<double,2>& X,
const Array<double,2>& R);
void SolveTridiagonalSparse(const Array<double,2>& A,
Array<double,2>& X,
const Array<double,2>& R);
```

确定 X 以求解线性系统 AX = R，但假设 A 是三对角矩阵。SolveTridiagonalSparse() 与……不同

