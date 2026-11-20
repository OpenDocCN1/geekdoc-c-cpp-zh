```
{
for (j = 0; j <= 5; j++)
printf("%d\t", mat3[i][j]);
printf("\n");
}
return 0;
}
```

(g) Write a program to multiply any two 3 x 3 matrices.

Program:

```
/* Program to multiply two 3 x 3 matrices */
#include <stdio.h>
int main()
{
int mat1[3][3], mat2[3][3], mat3[3][3], i, j, k, sum;
/* get values for first matrix */
printf("\nEnter values for first 3 x 3 matrix:\n");
for (i = 0; i <= 2; i++)
{
for (j = 0; j <= 2; j++)
scanf("%d", &mat1[i][j]);
}
/* get values for second matrix */
printf("\nEnter values for second 3 x 3 matrix:\n");
for (i = 0; i <= 2; i++)
{
for (j = 0; j <= 2; j++)
```