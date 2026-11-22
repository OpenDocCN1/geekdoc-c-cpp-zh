

```cpp
for(j = 0; j < n; j++)
    cin >> a[i][j];
display(a, m, n);
return 0;
}
```

```cpp
void display(int a[][10], int m, int n)
{
    int i, j;
    for(i = 0; i < m; i++)
    {
        for(j = 0; j < n; j++)
            cout << setw(4) << a[i][j];
        cout << "\n";
    }
}
```

## 输入-输出：

请输入矩阵的大小
3 3
请输入矩阵 a 的元素
2 3 4 6 7 8 9 7
2 3 4
6 7 8
8 9 7

注意：函数可以接收数组作为参数，但不能将自动存储类的数组返回给调用函数。不过，它可以返回在其内部声明的静态存储类数组，以及通过返回数组第一个元素的地址，将在其内部动态创建的数组返回给调用函数。在深入了解数组与指针之间的关系后，你可以稍后探索将静态数组或动态创建的数组返回给调用函数的可能性。

## 程序 8.19 从另一个矩阵中减去一个矩阵

```cpp
#include <iostream.h>
#include <iomanip.h>
void accept(int a[][10], int m, int n);
void display(int a[][10], int m, int n);
void subtract(int a[][10], int b[][10], int c[][10], int m, int n);
int main(void)
{
    int a[10][10], b[10][10], c[10][10], m ,n;
    cout << "Enter the number of rows and columns of the matrices \n";
    cin >> m >> n;
    cout << "Enter the elements of matrix a \n";
    accept(a, m, n);
    cout << "Matrix a \n";
    display(a, m, n);
    cout << "Enter the elements of matrix b \n";
    accept(b, m, n);
    cout << "Matrix b \n";
    display(b, m, n);
    subtract(a, b, c, m, n);
    cout << "Resultant matrix c\n";
    display(c, m, n);

    return 0;
}
void accept(int a[][10], int m, int n)
{
    int i, j;

    for(i = 0; i < m; i++)
    for(j = 0; j < n; j++)
    cin >> a[i][j];
}
void display(int a[][10], int m, int n)
{
    int i, j;

    for(i = 0; i < m; i++)
    {
        for(j = 0; j < n; j++)
        cout << setw(4) << a[i][j];
        cout << "\n";
    }
}
void subtract(int a[][10], int b[][10], int c[][10], int m, int n)
{
    int i, j;

    for(i = 0; i < m; i++)
    for(j = 0; j < n; j++)
    c[i][j] = a[i][j] - b[i][j];
}
```

## 输入-输出：

请输入矩阵的行数和列数
2 2

请输入矩阵 a 的元素
2 3 4 5

矩阵 a
2 3
4 5

请输入矩阵 b 的元素
1 2 3 4
矩阵 b
1 2
3 4
结果矩阵 c
1 1
1 1

## 解释

在程序 8.19 中，函数 accept( ) 定义了三个形式参数 a（二维数组名）、m（int）和 n（int）。参数 m 和 n 分别表示二维数组的行数和列数。该函数的目的是接收二维数组的元素。

函数 display( ) 也使用相同类型的参数定义，用于显示二维数组的元素。

函数 subtract( ) 是程序的重要部分，因为它实现了程序的目的。在函数中，由形式参数 b 表示的矩阵从矩阵 a 中减去，结果矩阵由 c 收集，借助以下代码段：

```cpp
for(i = 0; i < m; i++)
for(j = 0; j < n; j++)
c[i][j] = a[i][j] - b[i][j];
```

需要注意的是，所有表示二维数组的形式参数都提供了第二个下标的值。

## 8.5.3 将三维数组作为参数传递给函数

要使函数能够接受三维数组作为其参数，需要指定四个形式参数：(a) 三维数组名，后跟三对方括号，其中第二对和第三对方括号内包含常量，并由数组的数据类型前置 (b) 表的数量 (int) (c) 数组中的行数 (int) (d) 数组中的列数 (int)。当函数需要处理与实际参数大小相同的数组时，最后三个参数不是必需的。

函数定义的语法如下：

```cpp
data-type function-name(data-type array_name[][size2][size3], int tabsize,
int rowsize, int colsize)
{
local variables
statements
}
```

需要注意的是，数组中第二对和第三对方括号内的大小说明是强制性的，因为编译器需要知道每个表的大小以及每个表中每一行的大小。这是为了帮助编译器生成适当的代码，以便函数在移动到不同的表和每个表中的不同行时选择适当的元素。但是，第一对方括号内的大小说明是可选的。

### 示例

要显示三维数组 a 的元素，函数如下所示：

```cpp
void display(int a [] [10] [10], int t, int r, int c)
{
    local variables
    statements
}
```

第二对和第三对方括号内指定的大小应与要传递的实际数组的大小相同。在调用函数时，调用程序只需传递数组名（不带方括号）、表的数量、行数和列数，如下所示：

```cpp
display(b, t, r, c)
```

其中 b 是调用程序中声明的二维数组，t、r 和 c 分别提供数组的表数、行数和列数。

### 程序 8.20 说明将三维数组作为参数传递给函数

```cpp
#include <iostream.h>
#include <iomanip.h>
void display(int a [] [2] [2], int t, int r, int c);
int main(void)
{
    int a[2][2][2] = { 1, 2, 3, 4, 5, 6, 7, 8};
    display(a, 2, 2, 2);
    return 0;
}
void display(int a [] [2] [2], int t, int r, int c)
{
    int i, j, k;
    for(i = 0;i < t; i++)
    {
        cout << "Table - " << i+1 << "\n";
        for(j = 0; j < r; j++)
        {
            for(k = 0; k < c; k++)
            {
                cout << setw(4) << a[i][j][k];
            }
            cout << "\n";
        }
        cout << "\n";
    }
}
```

### 输入-输出：

表 1
1 2
3 4
表 2
5 6
7 8

## 总结

- 数组是一组相同类型的数据项，存储在相邻位置，共享一个通用名称，但由下标值区分。
- 数组以更简单、更灵活的方式促进集体操作。
- 一维数组表示一组值，而二维数组表示一个值表，也称为矩阵。
- 与普通变量一样，数组也可以在声明时初始化。
- 使用单个循环来访问一维数组的所有元素。
- 使用两个循环（一个嵌套在另一个中）来访问二维数组的所有元素。
- 我们甚至可以将数组作为参数传递给函数。在定义接受二维数组的函数时，必须在第二对方括号内指定列大小。
- 在定义接受三维数组的函数时，必须在第二对和第三对方括号内同时指定行大小和列大小。

## 复习题

8.1 解释数组的必要性。
8.2 定义数组。
8.3 你所说的数组的维度是什么意思？
8.4 举例说明声明一维数组的语法。
8.5 说明在声明时初始化一维数组的语法。
8.6 编写一个程序片段，通过键盘将值接受到大小为 10 的整型数组 a 中。
8.7 找出以下内容中的错误（如果有）：
- (a) int a 9;
- (b) float B [ ];
- (c) int c[x];
- (d) double ld[10];
- (e) int b c[4];
- (f) int b[10]
8.8 举例说明声明二维数组的语法。
8.9 举例说明在声明时初始化二维数组的语法。
8.10 编写一个程序片段，通过键盘将值接受到大小为 5*4 的二维整型数组 a 中。

