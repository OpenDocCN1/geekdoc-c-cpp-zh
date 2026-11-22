+   (i) Parallelize this loop using OpenMP. Are there any data dependencies or shared variables?
+   (ii) Elaborate on the load balancing of the individual threads.
+   (iii) Discuss different scheduling modes and the corresponding runtimes.

4. Have a look at the following code snippet. The functions `relax.A` and `relax.B` implement two algorithms for the elastic assignment of distance values between a pair of vectors \(Q \in \mathbb{R}^M\) and \(S \in \mathbb{R}^N\).

```
#define INFTY (std::numeric_limits<double>::infinity())

#define AT(i,j) (((i)*(N+1)+(j)))

void int_matrix(double * matrix, size_t M, size_t N) {
    matrix(AT(0, 0)) = 0.0;
    for (size_t j = 1; j < N+1; j++)
        matrix(AT(0, j)) = INFTY;
    for (size_t i = 1; i < M+1; i++)
        matrix(AT(i, 0)) = INFTY;
}

double relaxA(double * 0, double * S, size_t M, size_t N) {
    std::vector<double> matrix((M+1)*(N+1));
    int_int_matrix(data(), M, N);

    for (size_t i = 1; i < M+1; i++)
        for (size_t j = 1; j < N+1; j++) {
            double bsf = matrix(AT(i-1, j-1));
            if (i > 1)
                bsf = std::min(bsf, matrix(AT(i-2, j-1)));
            if (j > 1)
                bsf = std::min(bsf, matrix(AT(i-1, j-2)));
            matrix(AT(i,j)) = bsf + Q[i-1]*S[j-1]*
                Q[i-1]*S[j-1];
        }
    return matrix(AT(M, N));
}

double relaxB(double * 0, double * S, size_t M, size_t N) {
    std::vector<double> matrix((M+1)*(N+1));
    int_int_matrix(data(), M, N);

    for (size_t i = 1; i < M+1; i++)
        for (size_t j = 1; j < N+1; j++) {
            matrix(AT(i,j)) = Q[i-1]*S[j-1]*
                (Q[i-1]*S[j-1] +
                std::min(matrix(AT(i-1, j-1)),
                std::min(matrix(AT(i-1, j+0)),
                std::min(matrix(AT(i+0, j-1)),
                matrix(AT(i+0, j+1)))));
        }
    return matrix(AT(M, N));
}
```