

Matrix<double,2> ad2(n1,n2); // 2-dimensional
Matrix<double,3> ad3(n1,n2,n3); // 3-dimensional
ad2(3,4) = 7.5; // true multidimensional subscripting
ad3(3,4,5) = 9.2;
}

所以，当你定义一个 Matrix（Matrix 类的一个对象）时，你需要指定元素类型和维度数量。显然，Matrix 是一个模板，元素类型和维度数量是模板参数。向 Matrix 提供一对参数（例如，Matrix<double,2>）的结果是一个类型（一个类），你可以通过提供参数（例如，Matrix<double,2> ad2(n1,n2)）来定义该类型的对象；这些参数指定维度。因此，ad2 是一个带有维度 n1 和 n2 的二维数组，也称为 n1 乘以 n2 矩阵。要从一维 Matrix 中获取声明元素类型的元素，你使用一个下标；要从二维 Matrix 中获取声明元素类型的元素，你使用两个下标；以此类推。

与内置数组和向量一样，我们的 Matrix 索引是从零开始的（而不是像 Fortran 数组那样从 1 开始）；也就是说，Matrix 的元素编号为 [0,max)，其中 max 是元素的数量。

这很简单，直接“照搬自教科书”。如果你对此有问题，你需要查阅合适的数学教科书，而不是程序员手册。这里唯一的“巧妙”之处在于，你可以省略 Matrix 的维度数量：“一维”是默认值。还要注意，我们可以使用 [] 进行下标访问（C 和 C++ 风格）或使用 () 进行下标访问（Fortran 风格）。同时拥有两者使我们能更好地处理多维情况。[x] 下标表示法始终采用单个下标，返回 Matrix 的相应行；如果是 N 维 Matrix，a[x] 是一个 N-1 维 Matrix。(x,y,z) 下标表示法采用一个或多个下标，返回 Matrix 的相应元素；下标的数量必须等于维度的数量。

让我们看看出错时会发生什么：

```
void f(int n1, int n2, int n3)
{
    Matrix<int,0> a0; // error: no 0D matrices

    Matrix<double,1> ad1(5);
    Matrix<int,1> ai1(5);
    Matrix<double,1> ad11(7);

    ad1(7) = 0; // Matrix_error exception (7 is out of range)
    ad1 = ai1; // error: different element types
    ad1 = ad11; // Matrix_error exception (different dimensions)

    Matrix<double,2> ad2(n1); // error: length of 2nd dimension missing
    ad2(3) = 7.5; // error: wrong number of subscripts
    ad2(1,2,3) = 7.5; // error: wrong number of subscripts

    Matrix<double,3> ad3(n1,n2,n3);
    Matrix<double,3> ad33(n1,n2,n3);
    ad3 = ad33; // Ok: same element type, same dimensions
}
```

我们在编译时捕获声明的维度数量与其使用之间的不匹配。范围错误在运行时捕获，并抛出 Matrix_error 异常。

第一个维度是行，第二个维度是列，因此我们使用 (row,column) 来索引二维矩阵（二维数组）。我们也可以使用 [row] [column] 表示法，因为用单个下标对二维矩阵进行下标访问会得到代表该行的一维矩阵。我们可以这样可视化：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_933_0.png)

该 Matrix 将按“行优先”顺序在内存中布局：

| 00 | 01 | 02 | 03 | 10 | 11 | 12 | 13 | 20 | 21 | 22 | 23 |

Matrix“知道”自己的维度，因此我们可以非常简单地访问作为参数传递的 Matrix 的元素：

```
void init(Matrix<int,2>& a) // initialize each element to a characteristic value
{
    for (int i=0; i<a.dim1(); ++i)
        for (int j = 0; j<a.dim2(); ++j)
            a(i,j) = 10*i+j;
}
```

```
void print(const Matrix<int,2>& a) // print the elements row by row
{
    for (int i=0; i<a.dim1(); ++i) {
        for (int j = 0; j<a.dim2(); ++j)
            cout << a(i,j) << ' ';
        cout << '\n';
    }
}
```

因此，dim1() 是第一个维度中的元素数量。dim2() 是第二个维度中的元素数量，以此类推。元素类型和维度数量是 Matrix 类型的一部分，因此我们无法编写一个接受任意 Matrix 作为参数的函数（但我们可以编写一个模板来实现）：

```
void init(Matrix& a); // error: element type and number of dimensions missing
```

请注意，Matrix 库不提供矩阵运算，例如相加两个 4D Matrix 或将 2D Matrix 与 1D Matrix 相乘。优雅且高效地实现这些功能目前超出了该库的范围。各种设计的 Matrix 库可以构建在 Matrix 库之上（参见练习 12）。

## 24.5.2 一维 Matrix

我们可以对最简单的 Matrix，即 1D（一维）Matrix 做什么？我们可以在声明中省略维度数量，因为 1D 是默认值：

```
Matrix<int,1> a1(8);        // a1 is a 1D Matrix of ints
Matrix<int> a(8);           // means Matrix<int,1> a(8);
```

因此，a 和 a1 是同一种类型（Matrix<int, 1>）。我们可以查询大小（元素数量）和维度（一个维度中的元素数量）。对于 1D Matrix，这两者是相同的。

```
a.size();                   // number of elements in Matrix
a.dim1();                   // number of elements in 1st dimension
```

我们可以获取内存中按布局排列的元素，即指向第一个元素的指针：

```
int* p = a.data(); // extract data as a pointer to an array
```

这对于将 Matrix 数据传递给接受指针参数的 C 风格函数很有用。我们可以进行下标访问：

```
a(i);                       // ith element (Fortran style), but range checked
a[i];                       // ith element (C style), range checked
a(1,2);                     // error: a is a 1D Matrix
```

算法通常需要引用 Matrix 的一部分。这样的“部分”称为 slice()（子 Matrix 或一组元素），我们提供两个版本：

```
a.slice(i);     // the elements from a[i] to the last
a.slice(i,n);   // the n elements from a[i] to a[i+n-1]
```

下标和切片既可以用于赋值语句的左侧，也可以用于右侧。它们引用其 Matrix 的元素，而不制作副本。例如：

```
a.slice(4,4) = a.slice(0,4);   // assign first half of a to second half
```

例如，如果 a 初始为

```
{ 1 2 3 4 5 6 7 8 }
```

我们得到

```
{ 1 2 3 4 1 2 3 4 }
```

请注意，最常见的切片是 Matrix 的“初始元素”和“最后元素”：也就是说，a.slice(0,i) 是范围 [0:i]，a.slice(i) 是范围 [i:a.size())。特别是，上面的示例最容易写成

```
a.slice(4) = a.slice(0,4);   // assign first half of a to second half
```

也就是说，这种表示法偏向常见情况。你可以指定 i 和 n，使得 a.slice(i,n) 超出 a 的范围。但是，生成的切片将仅引用实际存在于 a 中的元素。例如，a.slice(i,a.size()) 引用范围 [i:a.size())，而 a.slice(a.size(),i) 和 a.slice(a.size(),i) 是空 Matrix。这恰好是许多算法中有用的约定。我们从数学中借用了该约定。显然，a.slice(i,0) 是一个空 Matrix。我们不会故意这样写，但如果 a.slice(i,n) 中的 n 恰好为 0 是一个空 Matrix（而不是我们必须避免的错误），那么有些算法会更简单。

我们有常见的（针对 C++ 对象的）复制操作，用于复制所有元素：

```
Matrix<int> a2 = a;   // copy initialization
a = a2;               // copy assignment
```

我们可以将内置操作应用于 Matrix 的每个元素：

```
a *= 7;               // scaling: a[i]*=7 for each i (also +=, -=, /=, etc.)
a = 7;                // a[i]=7 for each i
```

这适用于每个赋值和每个复合赋值运算符（=, +=, -=, /=, *=, %=, ^=, &=, |=, >>=, <<=），前提是元素类型支持该运算符。我们也可以将函数应用于 Matrix 的每个元素：

```
a.apply(f);       // a[i][j]=f(a[i][j]) for each element a[i][j]
a.apply(f,7);     // a[i][j]=f(a[i][j],7) for each element a[i][j]
```

复合赋值运算符和 apply() 会修改其 Matrix 参数的元素。如果我们想创建一个新 Matrix 作为结果，可以使用

```
b = apply(abs,a); // make a new Matrix with b(i)==abs(a(i))
```

这里的 abs 是标准库的绝对值函数（§24.8）。基本上，apply(f,x) 与 x.apply(f) 的关系，就像 + 与 += 的关系。例如：

```
b = a = 7;      // b[i][j] = a[i][j] = 7 for each i
a = 7;          // a[i][j] = 7 for each i
y = apply(f,x);   // y[i][j] = f(x[i][j]) for each i
x.apply(f);       // x[i][j] = f(x[i][j]) for each i
```

在这里，我们得到 a==b 和 x==y。

在 Fortran 中，这个第二个 apply 被称为“广播”函数，通常写作 f(x) 而不是 apply(f,x)。为了使此功能可用于每个函数 f（而不仅仅是像 Fortran 中那样的少数选定函数），我们需要为“广播”操作命名，因此我们（重新）使用 apply。

此外，为了与成员 apply 的两参数版本 a.apply(f,x) 匹配，我们提供

```
b = apply(f,a,x); // b[i][j]==f(a[i][j],x) for each i
```

例如：

```
double scale(double d, double s) { return d*s; }
b = apply(scale,a,7); // b[i][j] = a[i][j]*7 for each i
```

请注意，“独立”的 apply() 接受一个从其参数生成结果的函数；apply() 然后使用该结果来初始化生成的 Matrix。通常它不会修改应用其的 Matrix。成员 apply() 的区别在于，它接受一个修改其参数的函数；也就是说，它修改应用其的 Matrix 的元素。例如：

```
void scale_in_place(double& d, double s) { d *= s; }
b.apply(scale_in_place,7); // b[i][j] *= 7 for each i
```

