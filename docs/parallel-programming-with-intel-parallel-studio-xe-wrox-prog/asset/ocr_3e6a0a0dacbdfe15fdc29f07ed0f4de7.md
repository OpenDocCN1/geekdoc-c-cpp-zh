```
#define MATRIX_SIZE 100
#define BUFFER_SIZE MATRIX_SIZE * MATRIX_SIZE
int main(void)
{
	float A[BUFFER_SIZE];
	float B[BUFFER_SIZE];
	float C[BUFFER_SIZE];

	// seed the random number generator
	stand( (unsigned)time( NULL ) );

	// initialize the matrices with random values
	for (int i = 0; i < BUFFER_SIZE; i++)
	{
		A[i] = rand();
		B[i] = rand();
		C[i] = 0;
	}

	// matrix multiply using MKL
	cblas_sgemm(
		CblasRowMajor,
		CblasNoTrans,
		CblasNoTrans,
		MATRIX_SIZE, MATRIX_SIZE, MATRIX_SIZE, 1.0,
		A, MATRIX_SIZE,
		B, MATRIX_SIZE, 0.0,
		C, MATRIX_SIZE
	);
}
```

code snippet Chapter2\2-7.cpp

Because the MKL is designed to work with a number of different combinations of compilers and operating systems, several variants of the libraries ship with Parallel Studio XE. You can use the online wizard at http://software.intel.com/en-us/articles/intel-mkl-link-line-advisor/ to help decide which MKL library to use.

# VTUNE AMPLIFIER XE

VTune Amplifier XE is a profiling tool to find bottlenecks in your application. You can conduct the analysis at the algorithm level, where the focus is on the code, or at a more advanced level, where the performance of code on the processor microarchitecture is considered:

+   - Algorithm analysis
+     - Hotspots
+     - Concurrency
+     - Locks and Waits