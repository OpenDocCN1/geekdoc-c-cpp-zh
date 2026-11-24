

- 2. 当数组的各个元素逐个传递给函数时，完整的数组永远不会一次性提供给被调用的函数进行处理。被调用的函数始终只能得到零散的数组元素。

Program 5-14 中列出的代码段演示了逐个传递数组元素的方法。

| 行号 | Prog 5-14a.c | Prog 5-14b.c | 输出窗口 |
| :--- | :--- | :--- | :--- |
| 1 | //Individual elements of array passed | //Individual elements of array passed | 输入元素个数 5 |
| 2 | // by value | // by reference | 输入数组元素 |
| 3 | #include<stdio.h> | #include<stdio.h> | 2 |
| 4 | int sum_array(int,int); | int sum_array(int*, int); | 4 |
| 5 | void main() | void main() | 5 |
| 6 | { | { | 7 |
| 7 | int arr[10], nle, i, sum=0; | int arr[10], nle, i, sum=0; | 1 |
| 8 | printf("Enter the no. of elements\n"); | printf("Enter the no. of elements\n"); | 和为 19 |
| 9 | scanf("%d",&nle); | scanf("%d",&nle); | 备注： |
| 10 | printf("Enter elements of array\n"); | printf("Enter elements of array\n"); | • 使用迭代逐个传递 |
| 11 | for(i=0;i<nle;i++) | for(i=0;i<nle;i++) | 数组的元素 |
| 12 | scanf("%d",&arr[i]); | scanf("%d",&arr[i]); | 逐个 |
| 13 | for(i=0;i<nle;i++) | for(i=0;i<nle;i++) | • 传递 n 个元素所需的迭代次数 |
| 14 | { | { | 将数组传递给函数为 n |
| 15 | sum=sum_array(arr[i],sum); | sum=sum_array(&arr[i],sum); | |
| 16 | } | } | |
| 17 | printf("Sum is %d", sum); | printf("Sum is %d", sum); | |
| 18 | } | } | |
| 19 | int sum_array(int element, int sum) | int sum_array(int* element, int sum) | |
| 20 | { | { | |
| 21 | return sum+element; | return sum*element; | |
| 22 | } | } | |

Program 5-14 | 演示逐个传递数组元素的程序

一次性传递整个数组是向函数传递数组的首选方式。整个数组始终通过引用传递。

以下各节将介绍将一维数组和多维数组传递给函数的方法。

## 5.3.1.1.4.1 将一维数组传递给函数

将一维数组传递给函数的语法规则如下：

- 1. 函数调用中的实参应仅为数组名，不带任何下标。
- 2. 函数定义中对应的形参必须是数组类型或指针类型（即指向数组第一个元素的指针）。如果形参是数组类型，它将被隐式转换为指针类型。
- 3. 函数声明中对应的参数类型应为数组类型或指针类型。

Program 5-15 中提到的代码片段演示了将一维数组传递给函数的不同方式。

| 行号 | Prog 5-15a.c（第 2 列） | Prog 5-15b.c（第 3 列） | 输出窗口 |
| :--- | :--- | :--- | :--- |
| 1 | //Passing 1-D array | //Passing 1-D array | 输入元素个数 5 |
| 2 | #include<stdio.h> | #include<stdio.h> | 输入数组元素 |
| 3 | void find_max_min(int[], int); | void find_max_min(int[], int); | 2 |
| 4 | void main() | void main() | 4 |
| 5 | { | { | 5 |
| 6 | int arr[10], nele, sum=0; | int arr[10], nele, sum=0; | 7 |
| 7 | printf("Enter the no. of elements\n"); | printf("Enter the no. of elements\n"); | 1 |
| 8 | scanf("%d",&nele); | scanf("%d",&nele); | 最大值为 7 |
| 9 | printf("Enter elements of array\n"); | printf("Enter elements of array\n"); | 最小值为 1 |
| 10 | for(lc=0;lc<nele;lc++) | for(lc=0;lc<nele;lc++) | |
| 11 | scanf("%d",&arr[lc]); | scanf("%d",&arr[lc]); | |
| 12 | find_max_min(arr, nele); | find_max_min(arr, nele); | |
| 13 | printf("Max is %d\n",arr[0]); | printf("Max is %d\n",arr[0]); | |
| 14 | printf("Min is %d\n",arr[1]); | printf("Min is %d\n",arr[1]); | |
| 15 | } | } | |
| 16 | void find_max_min(int arr[], int nele) | void find_max_min(int* arr, int nele) | |
| 17 | { | { | |
| 18 | int lc, max=arr[0], min=arr[0]; | int lc, max=arr[0], min=arr[0]; | |
| 19 | for(lc=1;lc<nele;lc++) | for(lc=1;lc<nele;lc++) | |
| 20 | if(arr[lc]>max) | if(arr[lc]>max) | |
| 21 | max=arr[lc]; | max=arr[lc]; | |
| 22 | else if(arr[lc]<min) | else if(arr[lc]<min) | |
| 23 | min=arr[lc]; | min=arr[lc]; | |
| 24 | arr[0]=max; arr[1]=min; | arr[0]=max; arr[1]=min; | |
| 25 | } | } | |
| | | | 备注： |
| | | | • 一次性传递整个数组是向函数传递多个值的高效方式 |
| | | | • 在第 2 列中，第 16 行声明的形参 arr 是数组类型 |
| | | | • 它将被隐式转换为指针类型 |
| | | | • 因此，第 2 列第 16 行对 arr 的声明将转换为第 3 列第 16 行对 arr 的声明 |
| | | | • arr 的两个声明是等价的 |

Program 5-15 | 演示将一维数组传递给函数方法的程序

## 5.3.1.1.4.2 将二维数组传递给函数

将二维数组传递给函数的语法规则如下：

- 1. 函数调用中的实参应为数组名。
- 2. 函数定义中对应的形参必须是数组类型或指针类型（即指向数组第一个元素的指针）。
  - a. 如果形参是数组类型，必须指定列说明符。一般来说，对于 n 维数组，如果形参是数组类型，必须指定 (n-1) 个变化最快的说明符。
  - b. 如果形参是指针类型，它必须是指向二维数组元素的指针（即列数与二维数组指定列数相同的一维数组。一般来说，对于 n 维数组，如果形参是指针类型，它必须是指向 (n-1) 维数组的指针，其大小规格与 n 维数组的 (n-1) 个变化最快的大小规格相同）。
- 3. 函数声明中对应的参数类型应为匹配的数组类型或指针类型。

Program 5-16 中的代码片段演示了将二维数组传递给函数的方法。

| 行号 | Prog 5-16.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | // Passing 2-D array | 输入数组的行数 3 |
| 2 | #include<stdio.h> | 输入数组的列数 3 |
| 3 | void largest_ele(int arr[][10], int *rows, int *cols); | 输入数组元素： |
| 4 | void main() | 8 4 6 |
| 5 | { | 7 9 3 |
| 6 | int arr[10][10]; | 2 1 5 |
| 7 | int rows, cols, cc; | 最大元素是 9 |
| 8 | printf("Enter no. of rows in array\n"); | 位于第 1 行 |
| 9 | scanf("%d",&rows); | 位于第 1 列 |
| 10 | printf("Enter no. of cols in array\n"); | 备注： |
| 11 | scanf("%d",&cols); | • 在第 21 行，声明的形参是数组类型 |
| 12 | printf("Enter elements of array:\n"); | • 它将被隐式转换为指针类型 |
| 13 | for(r=0;r<rows;r++) | • 等效声明为 int(*)[10]，即指向包含 10 个整数的一维数组的指针 |
| 14 | for(cc=0;cc<cols;cc++) | • 假设行号和列号从 0 开始 |
| 15 | scanf("%d",&arr[r][cc]); | |
| 16 | largest_ele(arr,rows,cols); | |
| 17 | printf("Largest element is %d\n",arr[rows][cols]); | |
| 18 | printf("Located in row no. %d\n",rows); | |
| 19 | printf("Located in column no. %d\n",cols); | |
| 20 | } | |
| 21 | void largest_ele(int arr[][10], int *rows, int *cols) | |
| 22 | { | |
| 23 | int r=0,c=0, rc=0, cc=0, max=arr[0][0]; | |
| 24 | for(r=0; r<rows;r++) | |
| 25 | for(cc=0;cc<cols;cc++) | |
| 26 | if(arr[r][cc]>max) | |
| 27 | { | |
| 28 | max=arr[r][cc]; | |
| 29 | row=r; col=cc; | |
| 30 | } | |
| 31 | *rows=row; *cols=col; | |
| 32 | } | |

Program 5-16 | 演示将二维数组传递给函数方法的程序

## 5.3.1.1.5 默认参数

在 5.3.1.1.3.2 节中，我们了解了如何通过向函数添加输入来使其更加灵活。每个输入都为函数增加了一些灵活性，使函数更加通用。然而，在大多数情况下，某些输入是相同的，并且仅在罕见情况下才有特殊值。例如，在 Program 5-7 中，函数 printf() 的常见基数输入是 ‘0’，即十进制数系统。在罕见情况下，用户希望输出为八进制数系统或十六进制数系统。这些通用函数有时很笨拙，因为每个参数都需要提供值。

