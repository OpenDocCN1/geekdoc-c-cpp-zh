```
init(A, x, m, n);
TIMERSTART(init)

/* compute A = x + b sequentially three times */
for (uint64_t k = 0; k < 3; k++) {
    TIMERSTART(mult_seq)
    mult(A, x, b, m, n, false);
    TIMERSTOP(mult_seq)
}

/* compute A = x + b in parallel three times */
for (uint64_t k = 0; k < 3; k++) {
    TIMERSTART(mult_par)
    mult(A, x, b, m, n, true);
    TIMERSTOP(mult_par)
}

TIMERSTOP(overall)

// check if last result is correct
for (uint64_t index = 0; index < m; index++)
    if (b[index] != index[index+1]/2)
        std::cout << ">> error at position " << index
                  << ": " << b[index] << " != " << index[index+1]/2 << std::endl;
}
```

# Listing 6.4: OpenMP Matrix Multiplication.

Let us discuss the source code. First, we include necessary headers from the standard library and a custom hpc_helpers.hpp header file for the convenient time measurement which is distributed with this book. The function template init in Line 12 fills the matrix A with ones below the diagonal and with zeros otherwise, simulating prefix summation. The vector x = (0, 1, 2, ...) is initialized with ascending integers. Consequently, we expect the entries b_i of b = A · x to be the partial sums from zero to i. Second, the function template sequential_mult in Line 27 processes the actual matrix vector product by consecutively computing scalar products of the i-th row of A with the vector x. Third, we allocate the storage for the matrix A and the vectors x and b within the main function (see Lines 51–53). Afterwards, we initialize them using init in Line 58 and finally execute the matrix vector product sequentially (Line 64) and in parallel (Line 70). We run all computational variants (sequential and parallel) three times in order to obtain robust runtimes.

You might have noticed that the only "parallel" code in the aforementioned Listing is the compiler directive #pragma omp parallel for if(parallel) in Line 32. Moreover, the pragma can be masked using an if clause which accepts a Boolean argument. Hence, we can conveniently switch between sequential and parallel execution mode by altering the last parameter parallel of the function mult in Line 32. The code can be compiled by a C++14 compliant compiler (here GCC 5.2):

```
g++ -O2 -std=c++14 -fopenmp \
matrix_vector.cpp -o matrix_vector
```

When we execute the program on a dual socket 32-core Intel Xeon CPU E5-2683 v4 @ 2.10GHz machine using eight threads, we obtain the following runtimes:

```
OMP_NUM_THREADS=8 ./matrix_vector
```