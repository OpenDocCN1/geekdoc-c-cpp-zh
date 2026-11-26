When defining **transform** we necessarily need to declare that the second index of `data` is equal to 7 in the parameter list. In this way, the compiler knows that the function `transform` receives a pointer to an array of n arrays of 7 elements. In general, it is convenient to specify the value of all dimensions of a multidimensional array both in the function definition as in the function call.

We apply this rule and change the code of Listing 5.5 to resolve a system of linear equations (Section 5.4). More precisely, we delegate the operations performed on the matrices of coefficients to two separate functions: one triangulating the matrix, and another resolving the system. These functions are of the `void` type. They directly operate on the one-dimensional and multidimensional arrays by means of the pointers to these arrays. This version of the program is given in Listing 7.9.

```
```c
#include <stdio.h>
#include <math.h>

#define N 100

void solve(int, double [][], double *);
void solve(int, double [][], double *, double *);

main()
{
/* solving a system of equations with
Gauss elimination */
double A[N][N], b[N], x[N];
int n, i, j;

/* input initial data */
printf("Give the number of equations (<100): ");
scanf("%d", &n);
printf("\nNow insert the coefficients
and the known terms\n");
for (i = 0; i < n; i++)
for (j = 0; j < n; j++) {
printf("A[%d, %d] = ", i, j);
scanf("%lf", &A[i][j]);
}
printf("b[%d] = ", i);
scanf("%lf", &b[i]);
}
/* triangulate the matrix */
triangle(n, A, b);
/* solve the system */
backsubst(n, A, b, x);
/* print the result */
for (i = 0; i < n; i++)
printf("x[%d] = %lf\n", i, x[i]);
}
```
```