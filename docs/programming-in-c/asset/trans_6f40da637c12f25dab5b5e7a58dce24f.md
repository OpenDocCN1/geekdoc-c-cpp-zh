

printf("z[%d][%d]=%d\n", i, j, z[i][j]);
}
}
}

我们已按如下方式声明了两个数组 x[2][2] 和 y[2][2]：

```
x = { 1 2 }       y = { 5 6 }
{ 3 4 }           { 7 8 }
x [0][0] = 1      x [1][1] = 4
y [0][0] = 5      y [1][1] = 8
```

因此，对相应元素相乘后，我们得到

```
z = { 5 12 }
{ 21 32 }
```

该程序打印存储在数组 z 中的乘积值。

程序的输出如下：

```
z[0][0]=5
z[0][1]=12
z[1][0]=21
z[1][1]=32
```

请注意，元素是按行连续存储的。

在上述示例中，我们使用二维数组声明了元素，并按如下方式初始化其一维数组：

```
x [2] [2] = { 1, 2, 3, 4 } ;
```

系统正确解释了上述内容，我们得到了正确的结果。我们还可以用另一种方式呈现上述内容，如下所示：

```
int x [2] [2] = {
    {1, 2},
    {3, 4}
};
```

在这种方法中，我们以更接近矩阵形式的方式指示元素。上述两种定义是等价的。在后一种定义中，我们可以轻松可视化二维数组。第一行代表二维数组的第一行。第二行中的值代表二维数组的第二行。

为了练习上述表示法，让我们举另一个二维数组的例子。

```
x [3] [2] = {10, 20, 30, 40, 50, 60} ;
```

同样的内容可以用第二种形式表示，如下所示：

```
x [3] [2] = {
    {10, 20},
    {30, 40},
    {50, 60 }
};
```

请注意，最后一行末尾没有逗号。

## 求矩阵转置

数组可用于表示矩阵。交换矩阵中的行和列即可得到矩阵的转置。

例如，

```
[1 2]
[3 4]
```

若 A =

A 的转置 A' =

```
[1 3]
[2 4]
```

求转置的算法非常简单。读取 A[i][j] 的元素后，只需按如下方式为每个元素赋值，即可得到转置矩阵 B[i][j]：

```
B[i][j] = A[j][i]
```

它非常简单。

算法如下：

## 求矩阵转置的算法

- 步骤 1：声明 int i, j, row, column；
- 步骤 2：声明 int A[10][10], B[10][10]；
- 步骤 3：读取给定矩阵 A 的行数和列数
- 步骤 4：/*按行读取给定矩阵*/
  - for (i=0; i<row; i++)
  - {
  - print("Enter row number of given matrix\n");
  - for (j=0; j<column; j++)
  - read A[i][j]
  - }
- 步骤 5：/*给定矩阵的转置 */
  - for (i=0; i<column; i++)
  - for (j=0; j<row; j++)
  - {
  - B[i][j] = A[j][i];
  - }
- 步骤 6：/*打印乘积矩阵的值 */
  - print ("Elements of transpose matrix are:");
  - for (i=0; i<column; i++)
  - {
  - for (j=0; j<row; j++)
  - print (B[i][j]);
  - }
- 步骤 7：结束

实现上述算法的程序如下：

```
/*Example 8.4
finding transpose of a matrix*/
#include<stdio.h>
int main()
{
int i,j;
int row, column;
int A[10][10], B[10][10];
printf("Enter number of rows of given matrix\n");
scanf("%d", &row);
printf("Enter number of columns of given matrix\n");
scanf("%d", &column);
/*getting given matrix row by row*/
for(i=0; i<row; i++)
{
printf("Enter row number %d of given matrix\n", i+1);
for(j=0; j<column; j++)
scanf("%d", &A[i][j]);
}
/*transpose of given Matrix */
for(i=0; i<column; i++)
for(j=0; j<row; j++)
{
B[i][j]=A[j][i];
}
/*Printing values of Product matrix*/
printf("Elements of transpose matrix are:\n");
for(i=0; i<column; i++)
{
printf("\n");
for(j=0; j<row; j++)
printf("%d\t", B[i][j]);
}
}
```

程序的结果如下：

```
Enter number of rows of given matrix
3
Enter number of columns of given matrix
4
Enter row number 1 of given matrix
1 2 3 4
Enter row number 2 of given matrix
5 6 7 8
Enter row number 3 of given matrix
9 10 11 12
Elements of transpose matrix are:
1 5 9
2 6 10
3 7 11
4 8 12
```

请注意，我们输入了一个 3x4 矩阵。转置后，它变成了一个 4x3 矩阵。本质上，矩阵 A 的每一行都变成了矩阵 B 的一列。在许多应用中都需要求矩阵的转置。

上述程序中的输入是一个矩形矩阵。如果在上述程序中输入一个方阵，会发生什么？让我们执行程序并查看。

```
Enter number of rows of given matrix
3
Enter number of columns of given matrix
3
Enter row number 1 of given matrix
1 2 3
Enter row number 2 of given matrix
4 5 6
Enter row number 3 of given matrix
7 8 9
Elements of transpose matrix are:
1 4 7
2 5 8
3 6 9
```

第二次，我们想要转置一个方阵。因此，输入了一个 3x3 矩阵。输出是给定矩阵的完美转置。列和行已互换。因此，该程序对方阵和矩形矩阵都能正确工作。

## 三角矩阵

### 上三角矩阵

我们可以回顾，方阵 A 的主对角线或主斜角包含行索引和列索引相同的元素，即，它包括 A[1][1]、A[2][2]、A[3][3] 等元素。主对角线下方所有元素均为零的方阵称为上三角矩阵。例如，以下是一个上三角矩阵。

```
{10, 20, 30}
{ 0, 50, 60}
{ 0, 0, 40}
```

请注意，主对角线下方的所有元素均为零。这可以用数学表达式表示为：当 i>j 时，A[i][j] = 0。

现在让我们编写一个算法来打印上三角矩阵的元素。本质上，我们无需打印那些已知在上三角矩阵中为零的元素。

```
Algorithm for printing elements of upper triangular matrix
Matrix_Upper_Triangular (int A[i][j])
Step 1: int i,j, row;
Step 2: int A[10][10];
Step 3: read row
Step 4: /*getting given matrix row by row*/
        for(i=0; i<row; i++)
        {
        for(j=0; j<row; j++)
        scanf("%d", &A[i][j]);
        }
Step 5: /*Printing values of matrix*/
        for(i=0; i<row; i++)
        {
        for(j=0; j<row; j++)
        {if(i>j) continue;
        else
        print(A[i][j]);
        }
        }
Step 6: End
```

实现上述算法的程序如下：

```
/*Example 8.5
printing elements of upper triangular matrix*/
#include<stdio.h>
int main()
{
int i,j;
int row;
int A[10][10];
printf("Enter number of rows of given matrix\n");
scanf("%d",&row);
/*getting given matrix row by row*/
for(i=0; i<row; i++)
{
printf("Enter row number %d of given matrix\n", i+1);
for(j=0; j<row; j++)
scanf("%d",&A[i][j]);
}
/*Printing values of matrix*/
printf("Elements of upper triangular matrix are:\n");
for(i=0; i<row; i++)
{
printf("\n");
for(j=0; j<row; j++)
{
if(i>j) continue;
else
printf("%d][%d]=%d\t", i,j, A[i][j]);
}
}
}
```

让我们考虑一个 4x4 的方阵。不过，我们将输入矩阵的所有值。该程序将仅连同索引一起打印非零值。程序的结果如下：

```
Enter number of rows of given matrix
4
Enter row number 1 of given matrix
1 2 3 4
Enter row number 2 of given matrix
0 5 6 7
Enter row number 3 of given matrix
0 0 8 9
Enter row number 4 of given matrix
0 0 0 10
```

上三角矩阵的元素为：

| A[0][0]=1 | A[0][1]=2 | A[0][2]=3 | A[0][3]=4 |
| A[1][1]=5 | A[1][2]=6 | A[1][3]=7 | |
| A[2][2]=8 | A[2][3]=9 | | |
| A[3][3]=10 | | | |

### 下三角矩阵

主对角线上方所有元素均为零的方阵称为下三角矩阵。例如，以下是一个下三角矩阵。

```
{10, 0, 0},
{60, 50, 0}
{40, 30, 70}
```

请注意，主对角线上方的所有元素均为零。这可以用数学表达式表示为：当 i<j 时，A[i][j] = 0。

## 矩阵乘法

请回顾，当第一个矩阵的列数等于第二个矩阵的行数时，矩阵乘法是可行的。让我们通过一个示例来理解这个问题。

设矩阵

```
A [2] [3] = [10 20 30
             40 50 60]
B [3] [2] = [1 2]
            [3 4]
            [5 6]
```

矩阵 A 的列数 = 3
矩阵 B 的行数 = 3
因此，乘法 A x B 是可行的。

设 P 为乘积矩阵。让我们使用 C 语言的下标表示法，即，第一个元素的下标为零。

```
P [0] [0] = [10x1 + 20x3 + 30x5]
          = 220
P [0] [1] = [10x2 + 20x4 + 30x6]
          = 280
P [1] [0] = [40x1 + 50x3 + 60x5]
          = 490
P [1] [1] = [40x2 + 50x4 + 60x6]
          = 640
```

