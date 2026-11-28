```
```c
int a[4],i;
float b[3];
char c[3];
double d[4];

b[2]=6.7;
for (a[0]=2; a[0]>0; a[0]--)
    b[a[0]-1]=b[a[0]]+2.3;
c[1]='N';
d[0]=12.6;
for (i=1; i<3; i++)
    d[i]=d[0]+(double)b[1];
}```
```

3. Consider the following variable declarations. Assume each variable stores the values in a matrix. Write code that multiplies the matrix a by the matrix b and stores the result in the matrix c.

```
```c
float a[2][3],b[3][2],c[2][2];```
```

4. Write a memory map for the following code. Show all values at the end of execution of the program.

```
```c
#include <stdio.h>
main()
{
    int x[2][3][2];
    int i,j,k;

    for (i=0; i<3; i++)
        for (j=0; j<2; j++)
            x[0][1][j]=i+j+k;
    for (k=0; k<2; k++)
        for (j=0; j<2; j++)
            x[1][k][j]=x[0][j][k]-1;
}```
```

5. Consider the following code:

```
```c
int i,j,t;
char name[50];
printf("What is your name? ");
scanf("%s",name);
t=0;```
```