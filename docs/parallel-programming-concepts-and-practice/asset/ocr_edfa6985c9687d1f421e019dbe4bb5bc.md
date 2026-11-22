ranging from desktop PCs with a few CPU cores to compute nodes in supercomputers utilizing up to hundreds of cores.

# A BRIEF HISTORY OF OPENMP

The OpenMP API specifications are produced and published by the OpenMP Architecture Review Board (ARB), which consists of a group of major computer hardware and software vendors, as well as major parallel computing user facilities. Historically, the first specification released was OpenMP for Fortran 1.0 in October 1997, followed by OpenMP for C and C++ 1.0 in October 1998. Significant milestones for the C and C++ version are version 2.0 in March 2002, version 2.5 in May 2005, version 3.0 in May 2008, version 3.1 in July 2011, version 4.0 in July 2013, and version 4.5 from November 2015 [2,3]. Specifications of corresponding releases are publicly available on the respective website of the OpenMP ARB: http://www.openmp.org/specifications. Throughout the rest of this chapter we use OpenMP version 2.0 as baseline since it is supported by the majority of compilers: whenever features from newer versions are introduced, we explicitly mention it in the text.

# BASICS

The basic philosophy of OpenMP is to augment sequential code by using special comment-like compiler directives – so-called pragmas – to give hints to the compiler on how the code can be parallelized. Pragmas can be used to exploit compiler-specific functionality. If the compiler does not support the corresponding feature it will simply ignore the pragma. Note that GCC supports the compiler flag -unknown-pragmas which reports unknown pragmas in your code.

By just adding appropriate pragmas, OpenMP can be easily used to parallelize existing sequential code. Written software can be compiled and executed with a single or multiple threads. Whether the compiler should include support for the OpenMP API is specified by the compiler flag -fopenmp. If we compile the code without this flag, we end up with specified code. This behavior allows for the convenient deployment of sequential code that can be augmented with optional support for parallel execution.

The default number of threads used is usually determined at runtime to be equal to the number of logical CPU cores seen by the operating system. It can also be modified by setting the environment variable OMP_NUM_THREADS. Moreover, the explicit number of utilized threads can be further specified in the source code using the command set_num_threads() or dedicated clauses. The group of threads that is currently executing the program is called a team.

In this chapter, we investigate the parallelization potential of programs that have already been discussed in the previous chapter on multithreading using the C++11 threading API. The workflow is as follows: we start with a sequential program, analyze data dependencies and race conditions, and finally augment the code with OpenMP pragmas.

Now we get right into coding. Let us start with a basic hello world example (see Listing 6.1). It is now almost identical to the sequential hello world program written in C++; the only difference is an additional #pragma omp parallel in Line 5 which tells the compiler that the following scope (only covering the print statement in Line 6) is executed in parallel.

```
#include <iostream>
int main() {
```