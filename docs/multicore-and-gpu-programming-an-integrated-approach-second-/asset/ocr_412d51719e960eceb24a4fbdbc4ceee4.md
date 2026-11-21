In order to assist the compiler in completing the transformation of a loop into a sequence of SIMD instructions, OpenMP provides the following clauses:

+   - simdlen(positive_integer): Specifies the preferred number of iterations to be executed in SIMD fashion. The actual number that OpenMP will use depends on both the hardware platform and the loop to be transformed.

+   - safelen(positive_integer): Specifies the maximum number of successive iterations that can be grouped “safely” together for SIMD execution.

Also the aforementioned declare simd directive can be used to decorate functions that can be “inserted” into a SIMD loop. What this means is that a special version of the function is created that can process multiple arguments (as if called multiple times) from a single invocation in a SIMD loop.

In the following listing, which performs the “sum of a times x plus y” operation on two vectors, i.e., a * x + y (a.k.a. saxpy), the implementation function is declared to be SIMD-friendly by the directive on line 2. The uniform clause is used to specify that the “a” parameter will be the same for all calls to the saxpy function.

# Listing 8.31: Performing the saxpy operation on two vectors using SIMD instructions.

```
```cpp
// File : vectorAdd_simd.cpp
#pragma omp declare simd simduniform(a)
float saxpy (float a, float x, float y)
{
    return a * x + y;
}

int main (int argc, char **argv)
{
    int N = atoi (argv[1]);

    int useSIMD = atoi (argv[2]);

    unique_ptr <float []> x = make_unique <float []> (N);
    unique_ptr <float []> y = make_unique <float []> (N);
    unique_ptr <float []> z = make_unique <float []> (N);
    unique_ptr <float []> w = make_unique <float []> (N);

#pragma omp parallel for simd if(useSIMD>0)
    for (int i = 0; i < N; i++)
        x[i] = y[i] = i;

float a = 1.0;

#pragma omp parallel for simd if(useSIMD>0)
    for (int i = 0; i < N; i++)
        z[i] = saxpy (a, x[i], y[i]);

    .
    .
```
```

The above program reads the size of the vectors from the command-line, plus a flag indicating whether the SIMD extensions should be activated or not (line 11). This parameter is fed to the if clauses of lines 16 and 21 to control whether the SIMD transformations will take place or not.

A programmer can use two additional clauses to assist the work of the compiler: