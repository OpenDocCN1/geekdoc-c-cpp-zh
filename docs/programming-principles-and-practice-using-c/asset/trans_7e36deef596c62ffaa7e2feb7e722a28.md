

请注意，Matrix 库不提供矩阵运算，例如将两个 4D 矩阵相加或将 2D 矩阵与 1D 矩阵相乘。优雅且高效地实现这些功能目前超出了该库的范围。各种设计的矩阵库可以构建在 Matrix 库之上（参见练习 12）。

## 24.5.2 1D 矩阵

我们可以对最简单的矩阵，即 1D（一维）矩阵做什么？

在声明中可以省略维度数，因为 1D 是默认值：

```cpp
Matrix<int,1> a1(10); // a1 is a 1D Matrix of ints
Matrix<int> a1(10); // means Matrix<int,1> a1(10);
```

因此，a 和 a1 具有相同的类型（Matrix<int,1>）。我们可以查询大小（元素个数）和维度（某个维度中的元素个数）。对于 1D 矩阵，这两者是相同的。

```cpp
a.size(); // number of elements in Matrix
a.dim1(); // number of elements in 1st dimension
```

我们可以获取内存中元素的布局，即指向第一个元素的指针：

```cpp
int* p = a.data(); // extract data as a pointer to an array
```

这对于将 Matrix 数据传递给接受指针参数的 C 风格函数很有用。我们可以下标访问：

```cpp
a(i); // ith element (fortran style), but range checked
a[i]; // ith element (C style), range checked
a(1,2); // error: a is a 1D Matrix
```

算法通常会引用矩阵的一部分。这种“部分”称为 slice()（子矩阵或元素范围），我们提供了两个版本：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_894_0.png)

```cpp
a.slice(i); // the elements from the a[i] to the last
a.slice(i,n); // the n elements from the a[i] to a[i+n-1]
```

下标和切片既可以用于赋值表达式的左侧，也可以用于右侧。它们引用其矩阵的元素而不创建副本。例如：

```cpp
a.slice(4,4) = a.slice(0,4); // assign first half of a to second half
```

例如，如果 a 初始为

```
{1 2 3 4 5 6 7 8}
```

则得到

```
{1 2 3 4 1 2 3 4}
```

请注意，最常见的切片是矩阵的“初始元素”和“末尾元素”；也就是说，a.slice(0,j) 是范围 [0:j)，而 a.slice(i) 是范围 [i:size())。特别是，上面的示例最容易写成

```cpp
a.slice(4) = a.slice(0,4); // assign first half of a to second half
```

也就是说，这种表示法偏向常见情况。你可以指定 i 和 n，使得 a.slice(i,n) 超出 a 的范围。然而，生成的切片将仅引用实际存在于 a 中的元素。例如，a.slice(i,a.size(i)) 引用范围 [i:a.size(i))，而 a.slice(a.size(i),2) 是空矩阵。这恰好是许多算法的有用约定。我们从数学中借用了该约定。显然，a.slice(i,0) 是一个空矩阵。我们不会故意这样写，但如果 a.slice(i,n) 中 n 恰好为 0 时是一个空矩阵（而不是我们必须避免的错误），则有些算法会更简单。

```cpp
Matrix<int> a2 = a; // copy initialization
a = a2; // copy assignment
```

我们可以将内置运算应用于矩阵的每个元素：

```cpp
a *= 7; // scaling: a[i]*=7 for each i (also +=, -=, /=, etc.)
a = 7; // a[i]=7 for each i
```

这适用于每个赋值和每个复合赋值运算符（==, +=, -=, /=, *=, %=, ^=, &=, |=, >>=, <<=），前提是元素类型支持该运算符。我们还可以将函数应用于矩阵的每个元素：

```cpp
a.apply(f); // a[i]=f(a[i]) for each element a[i]
a.apply(f,7); // a[i]=f(a[i],7) for each element a[i]
```

复合赋值运算符和 apply() 会修改其矩阵参数的元素。如果我们想创建一个新矩阵作为结果，可以使用

```cpp
b = apply(abs,a); // make a new Matrix with b[i]==abs(a[i])
```

这里的 abs 是标准库的绝对值函数（§24.8）。基本上，apply(f,x) 与 x.apply(f) 的关系，就像 + 与 += 的关系。例如：

```cpp
b = a*7;      // b[i] = a[i]*7 for each i
a *= 7;      // a[i] = a[i]*7 for each i
y = apply(f,x); // y[i] = f(x[i]) for each i
x.apply(f);   // x[i] = f(x[i]) for each i
```

这里我们得到 a==b 和 x==y。

在 Fortran 中，这个第二个 apply 被称为“广播”函数，通常写作 f(x) 而不是 apply(f,x)。为了使此功能可用于每个函数 f（而不仅仅是像 Fortran 中那样为少数选定的函数），我们需要为“广播”操作命名，因此我们（重新）使用 apply。

此外，为了与成员 apply 的两参数版本 a.apply(f,x) 匹配，我们提供

```cpp
b = apply(f,a,x); // b[i]=f(a[i],x) for each i
```

例如：

```cpp
double scale(double d, double s) { return d*s; }
b = apply(scale,a,7); // b[i] = a[i]*7 for each i
```

请注意，“独立”的 apply() 接受一个从其参数生成结果的函数；apply() 然后使用这些结果来初始化生成的矩阵。通常它不会修改应用其的矩阵。成员 apply() 的不同之处在于它接受一个修改其参数的函数；也就是说，它修改应用其的矩阵的元素。例如：

```cpp
void scale_in_place(double& d, double s) { d *= s; }
b.apply(scale_in_place,7); // b[i] *= 7 for each i
```

我们还提供了传统数值库中的几个最有用的函数：

```cpp
Matrix<int> a3 = scale_and_add(a,8,a2); // fused multiply and add
int r = dot_product(a3,a); // dot product
```

scale_and_add() 操作通常被称为 fused multiply-add 或简称为 fma；其定义是矩阵中每个 i 的 result(i)+=arg1(i)*arg2(i)+arg3(i)。点积也称为 inner_product，并在 §21.5.3 中描述；其定义是矩阵中每个 i 的 result+=arg1(i)*arg2(i)，其中 result 初始为 0。

一维数组非常常见；你可以将其表示为内置数组、vector 或 Matrix。如果你需要所提供的矩阵运算（例如 *=），或者矩阵需要与更高维度的矩阵交互，则使用 Matrix。

你可以将这样的库的实用性解释为“它更符合数学”或“它让你免于编写所有那些用于对每个元素执行操作的循环”。无论哪种方式，生成的代码都要短得多，并且编写时出错的机会也更少。矩阵操作——例如复制、对所有元素赋值以及对所有元素进行操作——每一种都让我们免于阅读或编写循环（以及免于怀疑循环是否完全正确）。

Matrix 支持两个构造函数，用于将数据从内置数组复制到矩阵。例如：

```cpp
void some_function(double* p, int n)
{
    double val[] = { 1.2, 2.3, 3.4, 4.5 };
    Matrix<double> data(p,n);
    Matrix<double> constants(val);
    // ...
}
```

当程序中不使用矩阵的部分以数组或 vector 的形式提供数据时，这些构造函数通常很有用。

请注意，编译器能够推断已初始化数组的元素个数，因此在定义 constants 时不需要给出元素个数——它是 4。另一方面，编译器仅给定指针时不知道元素个数，因此对于 data 我们必须同时指定指针 (p) 和元素个数 (n)。

## 24.5.3 2D 矩阵

Matrix 库的一般思想是，不同维度的矩阵实际上非常相似，除非你需要明确指定维度，因此我们关于 1D 矩阵的大部分内容也适用于 2D 矩阵：

```cpp
Matrix<int,2> a(3,4);

int s = a.size();        // number of elements
int d1 = a.dim1();       // number of elements in a row
int d2 = a.dim2();       // number of elements in a column
int* p = a.data();       // extract data as a pointer to a C-style array
```

我们可以查询元素总数和每个维度的元素个数。我们可以获取指向内存中按矩阵布局的元素的指针。

我们可以下标访问：

```cpp
a(i,j);     // (i,j)th element (Fortran style), but range checked
a[i];       // ith row (C style), range checked
a[i][j];    // (i,j)th element (C style)
```

对于 2D 矩阵，使用 [i] 下标会产生第一行的 1D 矩阵。这意味着我们可以提取行并将其传递给需要 1D 矩阵甚至内置数组（a[i].data()）的操作和函数。请注意，a(i,j) 可能比 a[i][j] 更快，但这很大程度上取决于编译器和优化器。

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_898_0.png)

我们可以获取切片：

```cpp
a.slice(i);     // the rows from the a[i] to the last
a.slice(i,n);   // the rows from the a[i] to the a[i+n-1]
```

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_898_1.png)

请注意，2D 矩阵的切片本身也是一个 2D 矩阵（可能行数更少）。

分布式操作与 1D 矩阵相同。这些操作不关心我们如何组织元素；它们只是按元素在内存中排列的顺序应用于所有元素：

```cpp
Matrix<int,2> a2 = a; // copy initialization
a = a2;               // copy assignment
a *= 7;               // scaling (and +=, -=, /=, etc.)
a.apply(f);           // a[i][j]=f(a[i][j]) for each element a[i][j]
a.apply(f,7);         // a[i][j]=f(a[i][j],7) for each element a[i][j]
b=apply(f,a);         // make a new Matrix with b[i][j]=f(a[i][j])
b=apply(f,a,7);       // make a new Matrix with b[i][j]=f(a[i][j],7)
```

