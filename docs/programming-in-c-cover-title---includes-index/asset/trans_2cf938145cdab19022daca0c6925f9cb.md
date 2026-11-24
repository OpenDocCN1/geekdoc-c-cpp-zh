

for(j=0;j<n;j++)
        matrix_transpose[j][i]=matrix[i][j];
    printf("Transpose of the matrix is\n");
    for(i=0;i<n;i++)
    {
        for(j=0;j<n;j++)
            printf("%d",matrix_transpose[i][j]);
        printf("\n");
    }
}

## 程序 12 | 检查给定的方阵是否对称

如果 A = A'（即矩阵等于其转置矩阵），则方阵 A 是对称的。

| PE 4-12.c | 输出窗口 |
| :--- | :--- |
| 1 /*Symmetric matrix<br>2 #include<stdio.h><br>3 main()<br>4 {<br>5 int matrix[10][10], matrix_transpose[10][10], unequal=0;<br>6 int i,j,order;<br>7 printf("Enter the order of the square matrix(max. 10 by 10)\n");<br>8 scanf("%d",&order);<br>9 printf("Enter the elements of the matrix\n");<br>10 for(i=0;i<order;i++)<br>11 {<br>12 for(j=0;j<order;j++)<br>13 scanf("%d",&matrix[i][j]);<br>14 }<br>15 for(i=0;i<order;i++)<br>16 for(j=0;j<order;j++)<br>17 matrix_transpose[j][i]=matrix[i][j];<br>18 for(i=0;i<order;i++)<br>19 {<br>20 for(j=0;j<order;j++)<br>21 if(matrix[i][j]!=matrix_transpose[i][j])<br>22 {<br>23 unequal=1;<br>24 break;<br>25 }<br>26 if(unequal==1)<br>27 break;<br>28 }<br>29 if(unequal==0)<br>30 printf("The matrix is symmetric\n");<br>31 else<br>32 printf("The matrix is not symmetric\n");<br>33 } | 输入方阵的阶数（最大 10 乘 10）3<br>输入矩阵的元素：<br>1 2 3<br>2 1 4<br>3 4 1<br>该矩阵是对称的 |

## 程序 13 | 上三角矩阵：从方阵中提取上三角矩阵

主对角线（即主对角线）下方所有元素均为零的方阵称为上三角矩阵，主对角线上方所有元素均为零的方阵称为下三角矩阵。可以通过提取主对角线元素及其上方元素，从方阵中提取出上三角矩阵。

| PE 4-13.c | 输出窗口 |
| :--- | :--- |
| 1 /*Extraction of Upper triangular matrix | 输入方阵的阶数（最大 10 乘 10）3 |
| 2 #include<stdio.h> | 输入矩阵的元素： |
| 3 main() | 1 2 3 |
| 4 { | 2 1 4 |
| 5 int ut_matrix[10][10], matrix[10][10], unequal=0; | 3 4 1 |
| 6 int i,j; | 上三角矩阵是： |
| 7 printf("\nEnter the order of the square matrix(max. 10 by 10)\n"); | 1 2 3 |
| 8 scanf("%d",&order); | 0 1 4 |
| 9 printf("\nEnter the elements of the matrix\n"); | 0 0 1 |
| 10 for(i=0;i<order;i++) | |
| 11 { | |
| 12 for(j=0;j<order;j++) | |
| 13 scanf("%d",&matrix[i][j]); | |
| 14 } | |
| 15 for(i=0;i<order;i++) | |
| 16 { | |
| 17 for(j=0;j<order;j++) | |
| 18 if(i>j) | |
| 19 ut_matrix[i][j]=matrix[i][j]; | |
| 20 else | |
| 21 ut_matrix[i][j]=0; | |
| 22 printf("\nUpper Triangular matrix is\n"); | |
| 23 for(i=0;i<order;i++) | |
| 24 { | |
| 25 for(j=0;j<order;j++) | |
| 26 printf("%d ",ut_matrix[i][j]); | |
| 27 printf("\n"); | |
| 28 } | |

## 程序 14 | 严格上三角矩阵：检查给定矩阵是否为严格上三角矩阵

如果主对角线的元素均为零，则上三角矩阵是严格上三角矩阵。

| PE 4-14.c | 输出窗口 |
| :--- | :--- |
| 1 /*Strictly Upper Triangular matrix | 输入方阵的阶数（最大 10 乘 10）3 |
| 2 #include<stdio.h> | 输入矩阵的元素： |
| 3 main() | 0 2 3 |
| 4 { | |
| 5 int matrix[10][10], nonzero=0; | |
| 6 int i,j,order; | |
| 7 printf("\n Enter the order of the square matrix (max. 10 by 10)\n"); | |
| 8 scanf("%d",&order); | |
| 9 printf("\n Enter the elements of the matrix\n"); | |
| 10 for(i=0;i<order;++i) | |
| 11 { | |
| 12 for(j=0;j<order;++j) | |
| 13 scanf("%d",&matrix[i][j]); | |
| 14 } | |
| 15 for(i=0;i<order;++i) | |
| 16 { | |
| 17 for(j=0;j<order;++j) | |
| 18 if(i>j) | |
| 19 if(matrix[i][j]==0) | |
| 20 { | |
| 21 nonzero=0; | |
| 22 break; | |
| 23 } | |
| 24 } | |
| 25 } | |
| 26 if(nonzero==0) | |
| 27 break; | |
| 28 } | |
| 29 if(nonzero==0) | |
| 30 printf("\n The given matrix is not strictly upper triangular\n"); | |
| 31 else | |
| 32 printf("\n The given matrix is strictly upper triangular\n"); | |
| 33 } | 0 0 4<br>0 0 0<br>0 0 0<br>给定矩阵是严格上三角矩阵<br><br>输出窗口<br>（第二次执行）<br>输入方阵的阶数（最大 10 乘 10）3<br>输入矩阵的元素：<br>6 2 3<br>0 0 4<br>2 0 0<br>给定矩阵不是严格上三角矩阵 |

## 程序 15 | 矩阵逆：求 3 x 3 矩阵的逆

方阵 A 的逆是一个矩阵 A*，使得 AA* = I，其中 I 是单位矩阵。当且仅当 A 的行列式（记作 |A|）不等于零时，矩阵 A 才有逆。存在逆的矩阵称为可逆矩阵。

使用高斯-约当消元法求矩阵的逆：

- 步骤 1：开始
- 步骤 2：检查要求求逆的矩阵 A 的元素
- 步骤 3：检查其行列式是否为零。如果为零，输出逆不存在并停止，否则继续步骤 4
- 步骤 4：形成增广矩阵 B。它是通过将矩阵 A 与相同维度的单位矩阵拼接而成。如果矩阵 A 的阶数为 m x n，则增广矩阵 B = [A|I] 的阶数为 m x 2n。它由两部分组成：第一部分对应 A，第二部分对应 I
- 步骤 5：对增广矩阵 B 应用初等行变换，使其第一部分化为单位矩阵。通过执行这些行变换，矩阵 A 的逆出现在第二部分
- 步骤 6：可以撤销矩阵增广以获取矩阵的逆
- 步骤 7：输出矩阵的逆
- 步骤 8：停止

### 示例：

```
A = [ 2  3  1 ]
    [ 1  1  2 ]
    [ 2  3  4 ]

I = [ 1  0  0 ]
    [ 0  1  0 ]
    [ 0  0  1 ]

B = [ 2  3  1  1  0  0 ]
    [ 1  1  2  0  1  0 ]
    [ 2  3  4  0  0  1 ]
```

- 步骤 1: R1->R1/B[0][0]

  B = [ 1  3/2  1/2  1/2  0  0 ]
      [ 1  1    2    0    1  0 ]
      [ 2  3    4    0    0  1 ]

- 步骤 2: R2->R2-B[1][0]*R1,

  B = [ 1  3/2  1/2  1/2  0  0 ]
      [ 0 -1/2  3/2  -1/2  1  0 ]
      [ 2  3    4    0    0  1 ]

- 步骤 3: R3->R3-B[2][0]*R1,

  B = [ 1  3/2  1/2  1/2  0  0 ]
      [ 0 -1/2  3/2  -1/2  1  0 ]
      [ 0  0    3    -1    0  1 ]

- 步骤 4: R2->R2/B[1][1]

  B = [ 1  3/2  1/2  1/2  0  0 ]
      [ 0  1   -3   1   -2  0 ]
      [ 0  0    3   -1    0  1 ]

- 步骤 5: R1->R1-B[0][1]*R2,

  B = [ 1  0  5  -1  3  0 ]
      [ 0  1  -3   1  -2  0 ]
      [ 0  0   3  -1   0  1 ]

- 步骤 6: R3->R3-B[2][0]*R2,

  B = [ 1  0  5  -1  3  0 ]
      [ 0  1  -3   1  -2  0 ]
      [ 0  0   3  -1   0  1 ]

- 步骤 7: R3->R3/B[2][2]

  B = [ 1  0  5  -1  3  0 ]
      [ 0  1  -3   1  -2  0 ]
      [ 0  0   1  -1/3 0  1/3 ]

- 步骤 8: R1->R1-B[0][2]*R3,

  B = [ 1  0  0  2/3  3  -5/3 ]
      [ 0  1  -3   1  -2   0  ]
      [ 0  0   1  -1/3 0  1/3 ]

- 步骤 9: R2->R2-B[1][2]*R3,

  B = [
    [1, 0, 0, 2/3, 3, -5/3],
    [0, 1, 0, 0, -2, 1],
    [0, 0, 1, -1/3, 0, 1/3]
  ]

- 步骤 10: 撤销矩阵增广并输出逆

  A⁻¹ = [
    [2/3, 3, -5/3],
    [0, -2, 1],
    [-1/3, 0, 1/3]
  ]

| PE 4-15.c | 输出窗口 |
| :--- | :--- |
| 1 //Inverse of a matrix | 输入 3 乘 3 矩阵的元素： |
| 2 #include<stdio.h> | 2 3 1 |
| 3 | 1 1 2 |
| 4 | 2 3 4 |
| 5 float matrix[3][3], aug_matrix[3][6]; | 矩阵的逆是： |
| 6 float identity[3][3]={1.0,0.0,0.0,1.0,0.0,0.0}; // 3*3 identity matrix | 0.67 3.00 -1.67 |
| 7 float c, sum, det; | 0.00 -2.00 1.00 |
| 8 int i,j,order,k,row,col; | -0.33 0.00 0.33 |
| 9 printf("Enter the elements of 3 by 3 matrix:\n"); | |
| 10 for(i=0;i<order;i++) | |
| 11 { | |
| 12 for(j=0;j<order;j++) | |
| 13 scanf("%f",&matrix[i][j]); // Read the elements of the matrix | |
| 14 } | |
| 15 // Calculate the determinant of the matrix | |
| 16 det=matrix[0][0]*(matrix[1][1]*matrix[2][2]-matrix[2][1]*matrix[1][2]) - | |
| 17 matrix[0][1]*(matrix[1][0]*matrix[2][2]-matrix[2][0]*matrix[1][2]) + | |
| 18 matrix[0][2]*(matrix[1][0]*matrix[2][1]-matrix[2][0]*matrix[1][1]); | |
| 19 if(det==0) // If determinant is zero then inverse can be found | |
| 20 { | |
| 21 for(i=0;i<order;i++) // Augmenting the matrix with identity matrix | |
| 22 for(j=0;j<order;j++) | |
| 23 { | |
| 24 aug_matrix[i][j]=matrix[i][j]; | |
| 25 aug_matrix[i][j+3]=identity[i][j]; | |
| 26 } | |
| 27 // Elementary row operations | |
| 28 for(i=0;i<order;i++) | |
| 29 for(j=0;j<order;j++) | |
| 30 { | |
| 31 if(i==j) | |
| 32 // Implementing Steps 1,6 & 7 described in the example above | |
| 33 c=aug_matrix[i][i]; | |
| 34 for(k=0;k<6;k++) | |
| 35 aug_matrix[i][k]=aug_matrix[i][k]/c; | |
| 36 // Implementing Steps 2,5,6,8 and 9 described in the example above | |
| 37 for(row=0;row<order;row++) | |

