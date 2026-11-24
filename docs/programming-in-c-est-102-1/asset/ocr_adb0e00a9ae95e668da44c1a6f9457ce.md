```
OUTPUT
enter the number of rows:
2
enter the number of Columns:
2
enter the elements row by row for A matrix:
1
2
3
4
Display A matrix:
1 2
3 4
```

Example 2: Defining two matrices A and B and perform matrix addition and displaying the output as C matrix.

```
#include <stdio.h>
#include <stdlib.h>
int main()
{
int a[10][10],b[10][10],c[10][10],i,j,row,col;
printf( "enter the number of rows: \n");
scanf("%d",&row);
printf( "enter the number of Columns: \n");
scanf("%d",&col);
// entering the elements of A matrix
printf("enter the elements row by row for A matrix: \n");
for(i=0;i<row;i++)
{
for(j=0;j<col;j++)
{
scanf("%d",&a[i][j]);
}
}
}
```