| PE 4-7.c | Output window |
| :--- | :--- |
| 38 printf("After merging, elements are\n"); | |
| 39 for(i=0;i<m+n;i++) //<--Print merged array C | |
| 40 printf("%d ",C[i]); | |
| 41 } | |

# Program 8 | Matrix addition: Add two matrices of order m x n

| PE 4-8.c | Output window |
| :--- | :--- |
| 1 //Matrix Addition | Enter the order of matrices (max. 10 by 10) 3 3 |
| 2 #include<stdio.h> | Enter the elements of matrix-1: |
| 3 main() | 1 2 3 |
| 4 { | 4 5 6 |
| 5 int mat1[10][10], mat2[10][10], resultant[10][10]; | 7 8 9 |
| 6 int m, n, row, col; | Enter the elements of matrix-2: |
| 7 printf("Enter the order of matrices (max. 10 by 10)\n"); | 2 3 4 |
| 8 scanf("%d %d",&m, &n); | 1 2 3 |
| 9 printf("Enter the elements of matrix-1\n"); | 1 1 0 |
| 10 for(row=0;row<m;row++) | The result of matrix addition is : |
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

# Program 9 | Matrix multiplication: Multiply two matrices

Given two matrices A and B

![](bbox=[0.3, 0.793, 0.7, 0.86])