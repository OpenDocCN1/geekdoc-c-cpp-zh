```
count++;
}
}
if (count == 6)
printf("\n\nThe Matrix is symmetric\n");
else
printf("\n\nThe Matrix is not symmetric\n");
return 0;
}
```

(f) Write a program to add two 6 x 6 matrices.

Program:

```
/* Program to add two 6 x 6 matrices */
#include <stdio.h>
int main()
{
int mat1[6][6], mat2[6][6], mat3[6][6], i, j;
printf("\nEnter values for first 6 x 6 matrix.\n");
for (i = 0; i <= 5; ++)
{
for (j = 0; j <= 5; ++)
scanf ("%d", &mat1[i][j]); /* Enter 1st Matrix */
}
printf("\nEnter values for second 6 x 6 matrix.\n");
for (i = 0; i <= 5; ++)
{
for (j = 0; j <= 5; ++)
```