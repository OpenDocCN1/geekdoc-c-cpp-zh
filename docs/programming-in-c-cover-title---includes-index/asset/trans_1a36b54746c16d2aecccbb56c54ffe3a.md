

## Program 6 | 冒泡排序：给定 n 个元素的列表。将它们按升序排列（续...）

![](img/3d14756609e8eafda95ec23c7624d706_260_0.png)

可以分为两部分，如下所示：

![](img/3d14756609e8eafda95ec23c7624d706_260_1.png)

冒泡排序从左到右扫描未排序列表，当发现一对相邻元素顺序错误时，交换它们。经过一次完整迭代（也称为一趟）后，最重的元素（即最大元素）位于未排序列表的右端，但较早的元素可能仍然无序。未排序列表的大小减一，已排序列表的大小加一。重复此过程，直到未排序列表消失且整个列表变为有序。冒泡排序对给定列表的排序过程如下所示：

![](img/3d14756609e8eafda95ec23c7624d706_260_2.png)

| PE 4-6.c | 输出窗口 |
|---|---|
| // Bubble Sort | 输入元素个数(最多 20 个) 6 |
| #include<stdio.h> | 输入元素： |
| main() | 12 |
| { | 1 |
| int list[20], num, temp, i, j; | 8 |
| printf("Enter the number of elements (max. 20)\n"); | 10 |
| scanf("%d",&num); | 5 |
| printf("\nEnter the elements in the list | -3 |
| //<- Read number of elements in the list | 2 |
| printf("Enter the elements\n"); | 排序后，元素为： |
| for(i=0;i<num;i++) | -3 |
| scanf("%d",&list[i]); //<- Read the elements | 2 |
| for(i=0;i<num-1;i++) //<-Passes | |
| for(j=0;j<=num-i-1;j++)<br>if(list[j]>list[j+1]) //If elements are out of order, swap them<br>{<br>temp=list[j];<br>list[j]=list[j+1];<br>list[j+1]=temp;<br>}<br>}<br>printf("After sorting, elements are\n");<br>for(i=0;i<num;i++) //If elements are out of order, swap them<br>printf("%d ",list[i]);<br>} | 5<br>10<br>12<br>14 |

## Program 7 | 给定两个大小分别为 m 和 n 的已排序一维数组 A 和 B。将它们合并为一个已排序的数组 C，该数组按升序包含数组 A 和 B 中的每个元素

| PE 4-7.c | 输出窗口 |
|---|---|
| #include<stdio.h><br>#include<conio.h><br>main()<br>{<br>int A[20], B[20], C[40];<br>int i, j, k, m, n;<br>printf("Enter the number of elements in A (max. 20)\n");<br>scanf("%d",&m); //Read number of elements in A<br>printf("Enter the elements in sorted order:\n");<br>for(i=0;i<m;i++)<br>scanf("%d",&A[i]); //Read the elements<br>printf("Enter the number of elements in B (max. 20)\n");<br>scanf("%d",&n); //Read number of elements in B<br>printf("Enter the elements in sorted order:\n");<br>for(i=0;i<n;i++)<br>scanf("%d",&B[i]); //Read the elements<br>i=j=k=0;<br>while((i<m)&&(j<n))<br>{<br>if(A[i]<B[j])<br>{<br>C[k]=A[i];<br>i++;<br>}<br>else<br>{<br>C[k]=B[j];<br>j++;<br>}<br>k++;<br>}<br>if(i==m)<br>for(;j<n;j++)<br>C[k++]=B[j];<br>else if(j==n)<br>for(;i<n;i++)<br>C[k++]=A[i];<br>printf("After merging, elements are\n");<br>for(i=0;i<m+n;i++) //<--Print merged array C<br>printf("%d ",C[i]);<br>} | 输入 A 中的元素个数(最多 20 个) 5<br>按排序顺序输入元素：<br>1 3 5 7 9<br>输入 B 中的元素个数(最多 20 个) 4<br>按排序顺序输入元素：<br>2 4 6 8<br>合并后，元素为：<br>1 2 3 4 5 6 7 8 9 |

## Program 8 | 矩阵加法：相加两个阶数为 m x n 的矩阵

| PE 4-8.c | 输出窗口 |
|---|---|
| 1 //Matrix Addition | 输入矩阵阶数(最多 10 x 10) 3 3 |
| 2 #include<stdio.h> | 输入矩阵-1 的元素： |
| 3 main() | 1 2 3 |
| 4 { | 4 5 6 |
| 5 int mat1[10][10], mat2[10][10], resultant[10][10]; | 7 8 9 |
| 6 int m, n, row, col; | 输入矩阵-2 的元素： |
| 7 printf("Enter the order of matrices (max. 10 by 10)\n"); | 2 3 4 |
| 8 scanf("%d %d",&m, &n); | 1 2 3 |
| 9 printf("Enter the elements of matrix-1\n"); | 1 1 0 |
| 10 for(row=0;row<m;row++) | 矩阵加法的结果为： |
| 11 { | 3 5 7 |
| 12 for(col=0;col<n;col++) | 5 7 9 |
| 13 scanf("%d",&mat1[row][col]); | 8 9 9 |
| 14 } | |
| 15 printf("Enter the elements of matrix-2\n"); | |
| 16 { | |
| 17 for(row=0;row<m;row++) | |
| 18 { | |
| 19 for(col=0;col<n;col++) | |
| 20 scanf("%d",&mat2[row][col]); | |
| 21 } | |
| 22 for(row=0;row<m;row++) | |
| 23 { | |
| 24 for(col=0;col<n;col++) | |
| 25 resultant[row][col]=mat1[row][col]+mat2[row][col]; | |
| 26 } | |
| 27 printf("The result of matrix addition is:\n"); | |
| 28 for(row=0;row<m;row++) | |
| 29 { | |
| 30 for(col=0;col<n;col++) | |
| 31 printf("%d ",resultant[row][col]); | |
| 32 } | |
| 33 } | |

## Program 9 | 矩阵乘法：相乘两个矩阵

给定两个矩阵 A 和 B

![](img/3d14756609e8eafda95ec23c7624d706_262_0.png)

```
The result of the matrix multiplication is given:
C2x3 = A2x2 B2x3 = [ A11 B11 + A12 B21   A11 B12 + A12 B22   A11 B13 + A12 B23 ]
                   [ A21 B11 + A22 B21   A21 B12 + A22 B22   A21 B13 + A22 B23 ]
```

| PE 4-9.c | 输出窗口 |
|---|---|
| 1 /* Matrix Multiplication | 输入矩阵-1 的阶数(最多 10 x 10) 2 3 |
| 2 #include<stdio.h> | 输入矩阵-1 的元素： |
| 3 #include<stdlib.h> | 1 2 3 |
| 4 main() | 4 5 6 |
| 5 { | 输入矩阵-2 的阶数(最多 10 x 10) 3 3 |
| 6 int mat1[10][10], mat2[10][10], resultant[10][10]={0}; | |
| 7 int m,n,p,q,i,j,k; | 输入矩阵-2 的元素： |
| 8 printf("Enter the order of matrix-1 (max. 10 by 10)\n"); | 2 2 3 |
| 9 scanf("%d %d",&m,&n); | 1 2 3 |
| 10 printf("Enter the elements of matrix-1\n"); | 1 1 0 |
| 11 for(i=0;i<m;++i) | 矩阵乘法的结果为： |
| 12 { | 7 10 10 |
| 13 for(j=0;j<n;++j) | 19 28 31 |
| 14 scanf("%d",&mat1[i][j]); | |
| 15 } | |
| 16 printf("Enter the order of matrix-2 (max. 10 by 10)\n"); | |
| 17 scanf("%d %d",&p,&q); | |
| 18 printf("Enter the elements of matrix-2\n"); | |
| 19 for(i=0;i<p;++i) | |
| 20 { | |
| 21 for(j=0;j<q;++j) | |
| 22 scanf("%d",&mat2[i][j]); | |
| 23 } | |
| 24 if(n!=p) | |
| 25 { | |
| 26 printf("Matrices are not compatible for multiplication\n"); | |
| 27 exit(0); | |
| 28 } | |
| 29 else | |
| 30 { | |
| 31 for(i=0;i<m;++i) | |
| 32 for(j=0;j<q;++j) | |
| 33 for(k=0;k<n;++k) | |
| 34 resultant[i][j]+=mat1[i][k]*mat2[k][j]; | |
| 35 } | |
| 36 printf("The result of matrix multiplication is\n"); | |
| 37 for(i=0;i<m;++i) | |
| 38 { | |
| 39 for(j=0;j<q;++j) | |
| 40 printf("%d ",resultant[i][j]); | |
| 41 printf("\n"); | |
| 42 } | |
| 43 } | |

## Program 10 | 求方阵主对角线元素之和

方阵中从左上角延伸到右下角的一组元素称为主对角线元素。方阵中的元素 Aij 是主对角线元素，当且仅当 i=j。

| PE 4-10.c | 输出窗口 |
|---|---|
| 1 /* Sum of principal diagonal elements | 输入方阵阶数(最多 10) 3 |
| 2 #include<stdio.h> | 输入矩阵元素： |
| 3 main() | 1 2 3 |
| 4 { | 4 5 6 |
| 5 int matrix[10][10]; | 7 8 9 |
| 6 int order, sum=0, i, j; | 主对角线元素之和为 15 |
| 7 printf("Enter the order of the square matrix(max. 10)\n"); | |
| 8 scanf("%d",&order); | |
| 9 printf("Enter the elements of matrix.\n"); | |
| 10 for(i=0;i<order;i++) | |
| 11 { | |
| 12 for(j=0;j<order;j++) | |
| 13 scanf("%d",&matrix[i][j]); | |
| 14 } | |
| 15 for(i=0;i<order;i++) | |
| 16 sum=sum+matrix[i][i]; | |
| 17 printf("Sum of elements of principal diagonal is %d",sum); | |
| 18 } | |

## Program 11 | 矩阵转置：求给定矩阵的转置

矩阵 A 的转置是另一个矩阵 AT，可以通过以下任一操作得到：
- 将 A 的行写为 AT 的列
- 将 A 的列写为 AT 的行
- 以主对角线为轴反射 A 以得到 AT（仅适用于方阵）。

一个带有元素 Aij 的 m x n 矩阵 A 的转置是一个 n x m 矩阵 AT=Aji (1<=i<=m 且 1<=j<=n)。

| PE 4-11.c | 输出窗口 |
|---|---|
| 1 /* Matrix Transpose | 输入矩阵阶数(最多 10 x 10) 2 4 |
| 2 #include<stdio.h> | 输入矩阵元素： |
| 3 main() | 1 2 3 4 |
| 4 { | 5 6 7 8 |
| 5 int matrix[10][10], matrix_transpose[10][10]; | 矩阵的转置为： |
| 6 int m, n, i, j; | 1 5 |
| 7 printf("Enter the order of the matrix(max. 10 by 10)\n"); | 2 6 |
| 8 scanf("%d %d",&m, &n); | 3 7 |
| 9 printf("Enter the elements of the matrix.\n"); | 4 8 |
| 10 for(i=0;i<m;i++) | |
| 11 { | |
| 12 for(j=0;j<n;j++) | |
| 13 scanf("%d",&matrix[i][j]); | |
| 14 } | |
| 15 for(i=0;i<n;i++) | |

