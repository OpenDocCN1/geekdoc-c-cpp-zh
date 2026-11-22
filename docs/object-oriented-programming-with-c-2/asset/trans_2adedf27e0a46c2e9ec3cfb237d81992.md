

列等等。现在让我们继续了解二维数组在处理值表时提供的灵活性。

## 程序 8.10 求矩阵每行和每列的和

```cpp
#include <iostream.h>
#include <iomanip.h>
int main(void)
{
int a[10][10], i, j, s[10], m, n;
cout << "Enter no. of rows 1-10 \n";
cin >> m;
cout << "Enter no. of columns 1-10 \n";
cin >> n;
cout << "Enter the elements of matrix a \n";
for (i = 0; i < m; i++)
for (j = 0; j < n; j++)
cin >> a[i][j];
cout << " Matrix a \n";
for (i = 0; i < m; i++)
{
for (j = 0; j < n; j++)
cout << setw(4) << a[i][j];
cout << "\n";
}
// Finding sum of each row begins
for (i = 0; i < m; i++)
{
s[i] = 0;
for (j = 0; j < n; j++)
s[i] += a[i][j];
cout << " sum of values in row number " << i << " = " << s[i]
<< "\n";
}
// finding sum of each row ends
// Finding sum of each column begins
for (i = 0; i < n; i++)
{
s[i] = 0;
for (j = 0; j < m; j++)
s[i] += a[j][i];
cout << " sum of values in column number " << i << " = " << s[i]
<< "\n";
}
// finding sum of each column ends
return 0;
}
```

### 输入-输出

输入行数 1-10
3
输入列数 1-10
3
输入矩阵 a 的元素
1 2 3 4 5 6 7 8 9
矩阵 a
1 2 3
4 5 6
7 8 9
第 0 行的值之和 = 6
第 1 行的值之和 = 15
第 2 行的值之和 = 24
第 0 列的值之和 = 12
第 1 列的值之和 = 15
第 2 列的值之和 = 18

### 说明

在程序 8.10 中，a 是大小为 10 和 10 的数组。m 和 n 分别用于收集行数和列数，它们的值在 1 到 10 之间。首先，将矩阵的 m * n 个元素接收到数组 a 中。数组元素以矩阵形式显示。为了求每行和每列的和，我们使用一个名为 s 的一维数组，大小为 10，s[0] 用于收集第一行或第一列的和，s[1] 用于收集第二行或第二列的和，依此类推。

以下段落负责求每行的和：

```cpp
for ( i = 0; i < m; i++)
{
s[i] = 0;
for ( j = 0; j < n; j++)
s[i] += a[i][j];
cout << " sum of values in row number" << i << "=" << s[i]
<< "\n";
}
```

注意，外层循环用于选择矩阵 a 的每一行。当 i = 0 时，选择第一行。执行循环体中的语句后，s[0] 收集第一行的和并显示。当 i 变为 1 时，s[1] 收集第二行元素的和并显示，依此类推。

同样，程序段中也会求出并显示每列元素的和：

```cpp
for ( i = 0; i < n; i++)
{
s[i] = 0;
for( j = 0; j < m; j++)
    s[i] += a[j][i];
cout << " sum of values in column number" << i << "=" << s[i]
    << "\n";
}
```

注意，这次外层循环选择矩阵中的每一列。

### 求两个矩阵的和：

如果 a 和 b 分别表示阶数为 m1*n1 和 m2*n2 的两个矩阵，当它们阶数相同时，则认为它们可相加。即，a 的行数与 b 的行数相同（m1 = m2），a 的列数与 b 的列数相同（n1 = n2）。对 a 和 b 进行加法运算会产生另一个矩阵 c，其阶数也与 a 和 b 相同。c 中第 i 行第 j 列的元素是通过将 a 和 b 中第 i 行第 j 列的元素相加得到的。

### 示例

| 2 | 3 | 4 |
|---|---|---|
| 1 | 2 | 6 |
| 5 | 7 | 8 |

| 1 | 4 | 7 |
|---|---|---|
| 2 | 5 | 9 |
| 2 | 4 | 7 |

| 2+1 | 3+4 | 4+7 |
|---|---|---|
| 1+2 | 2+5 | 6+9 |
| 5+2 | 7+4 | 8+7 |

a + b =

| 3 | 7 | 11 |
|---|---|---|
| 3 | 7 | 15 |
| 7 | 11 | 15 |

## 程序 8.11 相加两个矩阵

```cpp
#include <iostream.h>
#include <process.h>
#include <iomanip.h>

int main(void)
{
   int a[10][10], b[10][10], s[10][10], m1, n1, m2, n2, i, j;

   cout << "Enter no. of rows and columns of matrix a \n";
   cin >> m1 >> n1;
   cout << "Enter no. of rows and no. of columns of matrix b \n";
   cin >> m2 >> n2;
   if ( ( m1 != m2 ) || ( n1 != n2 ) )
   {
       cout << "Matrices not compatible for addition \n";
       exit(1);
   }

   cout << "Enter the elements of a \n";
   for ( i = 0; i < m1; i++)
   for ( j = 0; j < n1; j++)
   cin >> a[i][j];

   cout << "Enter the elements of b \n";
   for ( i = 0; i < m2; i++)
   for ( j = 0; j < n2; j++)
   cin >> b[i][j];

   // Summation begins
   for ( i = 0; i < m1; i++)
   for ( j = 0; j < n1; j++)
   s[i][j] = a[i][j] + b[i][j];

   // Summation ends
   cout << "Matrix a \n";
   for ( i = 0; i < m1; i++)
   {
       for ( j = 0; j < n1; j++)
       cout << setw(4) << a[i][j];
       cout << "\n";
   }

   cout << "\n\n";
   cout << "Matrix b \n";
   for ( i = 0; i < m1; i++)
   {
       for ( j = 0; j < n1; j++)
       cout << setw(4) << b[i][j];
       cout << "\n";
   }

   cout << "\n\n";
   cout << "Sum Matrix \n";
   for ( i = 0; i < m1; i++)
   {
       for ( j = 0; j < n1; j++)
       cout << setw(4) << s[i][j];
       cout << "\n";
   }
   return 0;
}
```

### 输入-输出：

输入矩阵 a 的行数和列数
2 3
输入矩阵 b 的行数和列数
2 3
输入矩阵 a 的元素
1 2 3 4 5 6
输入矩阵 b 的元素
6 5 4 3 2 1
矩阵 a
1 2 3
4 5 6
矩阵 b
6 5 4
3 2 1
和矩阵
7 7 7
7 7 7

### 说明

在程序 8.11 中，a、b 和 s 被声明为 int 类型的二维数组，大小为 10 * 10。a 和 b 表示两个输入矩阵，它们将被相加。s 表示结果和矩阵。变量 m1 和 n1 用于收集 a 的行数和列数。变量 m2 和 n2 用于收集 b 的行数和列数。我们知道，为了相加，a 和 b 应该具有相同的阶数。即，m1 = m2 且 n1 = n2。首先检查这种加法兼容性。如果 a 和 b 不兼容，程序将退出并报告相应的错误。这是通过以下段落完成的：

```cpp
if ( ( m1 != m2 ) || ( n1 != n2 ) )
{
    cout << "Matrices not compatible for addition \n";
    exit(1);
}
```

在确定矩阵可相加后，求和开始。负责求和的段落是：

```cpp
/* Summation begins */
    for( i = 0; i < m1; i++)
    for( j = 0; j < n1; j++)
    s[i][j] = a[i][j] + b[i][j];
/* Summation ends */
```

求出和矩阵后，显示所有三个矩阵。

### 求两个矩阵的积：

假设 a 和 b 分别表示阶数为 m1*n1 和 m2*n2 的两个矩阵。如果 a 的列数与 b 的行数相同，则认为它们可相乘。即，n1 = m2。对 a 和 b 进行乘法运算会产生另一个矩阵 c，其阶数为 m1*n2。c 中第 i 行第 j 列的元素是通过将 a 的第 i 行和 b 的第 j 列中对应位置的元素对相乘后求和得到的。

### 示例

| 1 | 4 |
|---|---|
| 2 | 5 |

| 4 | 7 |
|---|---|
| 5 | 9 |

| 1*4+4*5 | 1*7+4*9 |
|---|---|
| 2*4+5*5 | 2*7+5*9 |

a * b =

| 24 | 43 |
|---|---|
| 33 | 59 |

## 程序 8.12 相乘两个矩阵

```cpp
#include <iostream.h>
#include <process.h>
#include <iomanip.h>
int main(void)
{
 int a[10][10], b[10][10], p[10][10], m1, n1, m2, n2, i, j, k;
 cout << "Enter no. of rows and columns of matrix a \n";
 cin >> m1 >> n1;
 cout << "Enter no. of rows and columns of b \n";
 cin >> m2 >> n2;
 if ( n1 != m2 )
 {
 cout << "Matrices are not compatible \n";
 exit(1);
 }
 cout << "Enter the elements of a \n";
 for ( i = 0; i < m1; i++)
 for ( j = 0; j < n1; j++)
 cin >> a[i][j];
 cout << "Enter the elements of b \n";
 for ( i = 0; i < m2; i++)
   for ( j = 0; j < n2; j++)
      cin >> b[i][j];

 /* Multiplication of matrices a & b begins */
 for ( i = 0; i < m1; i++)
   for ( j = 0; j < n2; j++)
   {
      p[i][j] = 0;
      for ( k = 0; k < n1; k++)
         p[i][j] += a[i][k] * b[k][j];
   }

 /* Multiplication of matrices of a & b ends */

 cout << "Matrix a \n";
 for ( i = 0; i < m1; i++)
 {
   for ( j = 0; j < n1; j++)
      cout << setw(4) << a[i][j];
   cout << "\n";
 }
 cout << "Matrix b \n";
 for ( i = 0; i < m2; i++)
 {
   for ( j = 0; j < n2; j++)
      cout << setw(4) << b[i][j];
   cout << "\n";
 }
 cout << "Matrix p \n";
 for ( i = 0; i < m1; i++)
 {
   for ( j = 0; j < n2; j++)
      cout << setw(4) << p[i][j];
   cout << "\n";
 }

 return 0;
}
```

### 输入-输出：

输入矩阵 a 的行数和列数
2 3
输入矩阵 b 的行数和列数
3 2
输入矩阵 a 的元素

