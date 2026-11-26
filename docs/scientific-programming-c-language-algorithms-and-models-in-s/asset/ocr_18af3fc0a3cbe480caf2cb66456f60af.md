```
```c
#include <stdio.h>
#include <math.h>

#define N 100

main() {
    /* solving a system of equations with
       Gauss elimination */
    double A[N][N], b[N], x[N];
    double C, S;
    int n, i, j, k;
    /* input of initial data */
    printf("Give the number of equations (<100): ");
    scanf("%d", &n);
    printf("Insert the coefficients and the known terms \n"
           "of the system:\n");
    for (i = 0; i < n; i++) {
        for (j = 0; j < n; j++) {
            printf("A[%d][%d] = ", i, j);
            scanf("%lf", &A[i][j]);
        }
        printf("b[%d] = ", i);
        scanf("%lf", &b[i]);
    }
    /* triangulate the matrix */
    for (i = 0; i < n; i++) {
        /* divide the i-th equation by the diagonal element C */
        C = A[i][i];
        for (j = i; j < n; j++) {
            A[i][j] /= C;
        }
        b[i] /= C;
        /* subtract the normalized equation from the others */
        for (k = i + 1; k < n; k++) {
            C = A[k][i];
            for (j = i; j < n; j++) {
                A[k][j] -= A[i][j] * C;
            }
            b[k] -= C * b[i];
        }
    }
    /* resolve */
    for (k = n - 1; k >= 0; k--) {
        for (i = k + 1; i < n; i++) {
            S += A[k][i] * x[i];
        }
        x[k] = b[k] - S;
    }
    /* print the result */
    for (i = 0; i < n; i++) {
        printf("x[%d] = %f\n", i, x[i]);
    }
}
```
```

# Listing 5.5 Solving systems of linear equations.

The program of Listing 5.5 is easy and short compared to the previous explanation of the algorithm, showing the power of iterative constructs in programming languages. We do not comment the entire program in de-