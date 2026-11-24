

int ai[4];        // 1-dimensional array
double ad[3][4];  // 2-dimensional array
char ac[3][4][5]; // 3-dimensional array
ai[1] = 7;
ad[2][3] = 7.2;
ac[2][3][4] = 'c';

这种方法继承了一维数组的优点和缺点：

- 优点
  - 直接映射到硬件
  - 适合底层操作，效率高
  - 直接语言支持
- 问题
  - C风格的多维数组是数组的数组（见下文）。
  - 尺寸固定（即在编译时固定）。如果你想在运行时确定尺寸，就不得不使用自由存储区。
  - 无法干净地传递。数组稍有风吹草动就会退化为指向其首元素的指针。
  - 没有范围检查。和往常一样，数组不知道自己的大小。
  - 没有数组操作，甚至没有赋值（拷贝）。

内置数组广泛用于数值计算。它们也是错误和复杂性的主要来源。对大多数人来说，编写和调试它们是一件非常麻烦的事。如果你被迫使用它们，请查阅相关资料（例如，《C++程序设计语言》，附录C，第836–40页）。不幸的是，C++与C共享其多维数组，因此外面有大量代码在使用它们。

最根本的问题是，你无法干净地传递多维数组，因此不得不退而求其次，使用指针并显式计算多维数组中的位置。例如：

```
void f1(int a[3][5]);        // useful for [3][5] matrices only
void f2(int* [][], int dim1); // 1st dimension can be a variable
void f3(int[5][], int dim2); // error: 2nd dimension cannot be a variable
void f4(int[][], int dim1, int dim2); // error (and wouldn’t work anyway)
```

```
void f5(int* m, int dim1, int dim2) // odd, but works
{
 for (int i= 0; i<dim1; ++i)
 for (int j = 0; j<dim2; ++j) m[i*dim2+j] = 0;
}
```

在这里，我们将m作为int*传递，尽管它是一个二维数组。只要第二个维度需要是变量（参数），就真的没有办法告诉编译器m是一个(dim1,dim2)数组，因此我们只需传递一个指向存储它的内存起始位置的指针。表达式m[i*dim2+j]实际上意味着m[i,j]，但由于编译器不知道m是一个二维数组，我们必须计算m[i,j]在内存中的位置。

这对我们来说太复杂、太原始、太容易出错。它也可能很慢，因为显式计算元素位置会使优化变得复杂。与其试图教你所有关于它的知识，我们将专注于一个消除内置数组问题的C++库。

## 24.5 Matrix库

我们希望从面向数值计算的数组/矩阵中得到哪些基本“东西”？

- 我的代码应该非常类似于我在数学/工程教材中关于数组的内容。
  - 或者关于向量、矩阵、张量

- 编译时和运行时检查。
  - 任意维度的数组
  - 维度中包含任意数量元素的数组

- 数组是合适的变量/对象。
  - 你可以传递它们

- 常见的数组操作：
  - 下标：()
  - 切片：[]
  - 赋值：=
  - 缩放操作（+=、-=、*=、%=等）
  - 融合向量操作（例如，res[j] = a[i]*c+b[2]）
  - 点积（res = a[i]*b[i]的总和；也称为inner_product）

- 基本上，将常规数组/向量表示法转换为你本不得不辛苦编写的代码（并且运行效率至少与之一样高）。

- 你可以根据需要自行扩展（其实现中未使用任何“魔法”）。

Matrix库只做这些，仅此而已。如果你想要更多，例如高级数组函数、稀疏数组、对内存布局的控制等，你必须自己编写，或者（最好）使用更能满足你需求的库。然而，许多此类需求可以通过在Matrix之上构建算法和数据结构来满足。Matrix库不是ISO C++标准库的一部分。你可以在课程网站上找到它，文件名为Matrix.h。它在命名空间Numeric_lib中定义其功能。我们选择“matrix”这个名称，因为“vector”和“array”在C++库中被过度使用。matrix的复数形式是matrices（matrices是较少见的形式）。当“Matrix”指代C++语言实体时，我们将使用Matrices作为复数以避免混淆。Matrix库的实现使用了高级技术，这里不予描述。

### 24.5.1 维度与访问

考虑一个简单的示例：

```
#include "Matrix.h"
using namespace Numeric_lib;

void f(int n1, int n2, int n3)
{
    Matrix<double,1> a1(n1); // elements are doubles; one dimension
    Matrix<int,1> ai1(n1); // elements are ints; one dimension
    a1(7) = 0; // subscript using () — Fortran style
    a1[7] = 8; // [] also works — C style

    Matrix<double,2> a2(n1,n2); // 2-dimensional
    Matrix<double,3> ad3(n1,n2,n3); // 3-dimensional
    a2(3,4) = 7.5; // true multidimensional subscripting
    ad3(3,4,5) = 9.2;
}
```

因此，当你定义一个Matrix（Matrix类的一个对象）时，你需要指定元素类型和维度数。显然，Matrix是一个模板，元素类型和维度数是模板参数。向Matrix提供一对参数（例如，Matrix<double,2>）的结果是一个类型（一个类），你可以通过提供参数来定义该类型的对象（例如，Matrix<double,2> ad2(n1,n2)）。这些参数指定维度。因此，ad2是一个维度为n1和n2的二维数组，也称为n1乘以n2的矩阵。要从一维Matrix中获取声明元素类型的元素，你使用一个下标进行下标访问；要从二维Matrix中获取声明元素类型的元素，你使用两个下标进行下标访问；以此类推。

与内置数组和向量一样，我们的Matrix索引是从零开始的（而不是像Fortran数组那样从1开始）；也就是说，Matrix的元素编号为[0,max)，其中max是元素的数量。

这很简单，而且“直接出自教科书”。如果你对此有问题，你应该查阅合适的数学教科书，而不是程序员手册。这里唯一的“巧妙之处”是，你可以省略Matrix的维度数：“一维”是默认值。还要注意，我们可以使用[ ]进行下标访问（C和C++风格）或使用( )进行下标访问（Fortran风格）。同时拥有两者使我们能够更好地处理多维。[x]下标表示法始终采用单个下标，返回Matrix的适当行；如果它是一个n维Matrix，a[x]是一个n–1维Matrix。(x,y,z)下标表示法采用一个或多个下标，返回Matrix的适当元素；下标的数量必须等于维度数。

让我们看看出错时会发生什么：

```
void f(int n1, int n2, int n3)
{
    Matrix<int,0> a0;     // error: no 0D matrices

    Matrix<double,1> ad1(5);
    Matrix<int,1> ai1(5);
    Matrix<double,1> ad11(7);

    ad1(7) = 0;   // Matrix_error exception (7 is out of range)
    ad1 = ai1;     // error: different element types
    ad1 = ad11;   // Matrix_error exception (different dimensions)

    Matrix<double,2> ad2(n1); // error: length of 2nd dimension missing
    ad2(3) = 7.5; // error: wrong number of subscripts
    ad2(1,2,3) = 7.5; // error: wrong number of subscripts

    Matrix<double,3> ad3(n1,n2,n3);
    Matrix<double,3> ad33(n1,n2,n3);
    ad3 = ad33;   // OK: same element type, same dimensions
}
```

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_892_0.png)

我们在编译时捕获声明的维度数与其使用之间的不匹配。范围错误在运行时捕获，并抛出Matrix_error异常。

第一个维度是行，第二个维度是列，因此我们使用(row,column)对二维矩阵（二维数组）进行索引。我们也可以使用[row][column]表示法，因为用单个下标对二维矩阵进行下标访问会得到代表该行的一维矩阵。我们可以这样可视化：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_893_0.png)

该Matrix将按“行优先”顺序在内存中布局：

| 00 | 01 | 02 | 03 | 10 | 11 | 12 | 13 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|

一个Matrix“知道”自己的维度，因此我们可以非常简单地访问作为参数传递的Matrix的元素：

```
void init(Matrix<int,2>& a) // initialize each element to a characteristic value
{
    for (int i=0; i<a.dim1(); ++i)
        for (int j = 0; j<a.dim2(); ++j)
            a(i,j) = 10*i+j;
}
```

```
void print(const Matrix<int,2>& a) // print the elements of a row by row
{
    for (int i=0; i<a.dim1(); ++i) {
        for (int j = 0; j<a.dim2(); ++j)
            cout << a(i,j) << '\n';
        cout << '\n';
    }
}
```

因此，dim1()是第一个维度中的元素数量，dim2()是第二个维度中的元素数量，以此类推。元素类型和维度数是Matrix类型的一部分，因此我们无法编写一个接受任意Matrix作为参数的函数（但我们可以编写一个模板来实现）：

```
void init(Matrix& a); // error: element type and number of dimensions missing
```

