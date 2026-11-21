
### Listing 8.30: An example of using cancellation constructs to stop a parallel for loop.

```cpp
bool found=false;
#pragma omp parallel firstprivate( found )
{
#pragma omp for
for (int i = 0; i < N; i++)
{
    found = doSmt( i ); // return true if something is accomplished
    #pragma omp cancel for if(found)
    #pragma omp cancellation point for
}
}
```

Line 9 initiates the cancellation procedure when a thread gets a true value returned by the line 7 call. Other threads can detect the cancellation via line 11.

It should be noted that the cancellation constructs' availability is implementation-specific. They are enabled if the cancel-var ICV is set to true. One can call the omp_get_cancellation function to inspect the value of cancel-var (at the moment of this writing the GNU compiler implementation returns false). Currently the standard does not have a provision for manipulating this ICV.

## 8.8 SIMD extensions

In the latest incarnations of the OpenMP standard, there has been a push to take better advantage of the hardware features that have been introduced over the years, including architectural CPU changes (e.g., augmented instruction sets) and coprocessors such as GPUs.

One of the significant changes in the CPU domain was the introduction of extended single instruction, multiple data (SIMD) capabilities, such as the Advanced Vector Extensions (AVX) instruction sets in the x86-64 world or the 128-bit vector instructions in ARM. The AVX-512 implementation in the Intel Phi CPU is capable of processing a 512-bit wide vector of data. So for example, we could process 16 type-float data in parallel! Mainstream x86-64 CPUs sport the AVX-256 instructions which could process half of these data in a SIMD fashion, which can still provide a significant performance boost. However, taking advantage of these capabilities requires special compiler optimizations and/or programmer intervention (e.g., by employing special libraries).

OpenMP exposes these capabilities through the simd directive, which comes in three flavors:

- simd loop directive: This is used to convert a canonical-form loop into a sequence of SIMD instructions.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_766_0.png)

FIGURE 8.9 Five possible ways for processing the array of N elements shown in (a). In (b) a sequential loop processes one element per iteration. In (c) we use a parallel for directive to have multiple threads process one element of each of their iterations. In (d) a taskloop splits the array into tasks and then assigns the tasks to threads. In (e) we use a simd directive to have one thread process multiple vector elements per iteration as a SIMD vector. (f) effectively combines (c) and (e) with a for simd directive to have multiple threads process multiple elements for each of their iterations.

- **for simd** loop directive: This is used to parallelize a loop, where each thread is also employing SIMD instructions for executing its share of the iterations in batches. The loop must be – as always – in a canonical form.

- **declare simd** directive: This is used to declare that a function can be “inlined” and multiple calls to it with different parameters can be executed in a SIMD fashion.

Multiple nested loops can be combined into one by using a collapse clause, and results can be combined using a reduction clause, in the same fashion as with the parallel for construct.

Along with the simd directive, OpenMP supports four different ways of parallel execution for loops (plus one for devices that will be examined in Section 8.9). Fig. 8.9 shows how these alternatives translate into different workload partitionings and different execution patterns.

Getting simd to work properly might require a bit more work though than just inserting the directive. For example, the execution pattern should translate to processing successive elements in an array (so that they can be treated as a vector). Or the elements to be processed should follow a regular spatial pattern, so that they can be grouped in vectors.

In order to assist the compiler in completing the transformation of a loop into a sequence of SIMD instructions, OpenMP provides the following clauses:

- simdlen(positive_integer): Specifies the preferred number of iterations to be executed in SIMD fashion. The actual number that OpenMP will use depends on both the hardware platform and the loop to be transformed.

- safelen(positive_integer): Specifies the maximum number of successive iterations that can be grouped “safely” together for SIMD execution.

Also the aforementioned declare simd directive can be used to decorate functions that can be “inserted” into a SIMD loop. What this means is that a special version of the function is created that can process multiple arguments (as if called multiple times) from a single invocation in a SIMD loop.

In the following listing, which performs the “sum of a times x plus y” operation on two vectors, i.e., a * x + y (a.k.a. saxpy), the implementation function is declared to be SIMD-friendly by the directive on line 2. The uniform clause is used to specify that the “a” parameter will be the same for all calls to the saxpy function.

### Listing 8.31: Performing the saxpy operation on two vectors using SIMD instructions.

```cpp
// File : vectorAdd_simd.cpp
#pragma omp declare simd uniform(a)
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

The above program reads the size of the vectors from the command-line, plus a flag indicating whether the SIMD extensions should be activated or not (line 11). This parameter is fed to the if clauses of lines 16 and 21 to control whether the SIMD transformations will take place or not.

A programmer can use two additional clauses to assist the work of the compiler:

- **inbranch**: Declares that the function will always be called from within a conditional statement in the body of a SIMD loop. This is obviously a setback.
- **notinbranch**: Declares that the function will never be called from within a conditional statement.

Data memory alignment can also be significant depending on the underlying hardware architecture and the instructions that are used. For example, as stated in Section 14.9 of Intel's software development manual for x86-64 [6], some SIMD instructions have explicit memory alignment requirements (either at 16- or 32-byte boundaries), while others have no such restriction.

Data alignment can be specified when data are declared by using the alignas specifier. Also we can declare OpenMP the data alignment to assist the compiler, by using simd's aligned clause. The syntax is:

```
aligned ( list_of_variables [ : alignment ] )
```

where alignment is in bytes. If alignment is missing, it is assumed to be equal to an implementation-specific default for the SIMD instructions used. For example:

```
alignas(16) float data[N];
#pragma omp parallel for simd aligned( data : alignof(data) )
for ( . . . )
```

The C++ alignof operator returns the memory alignment of its argument.

When for simd is used, it is a good strategy to partition the loop between the threads in multiples of the SIMD vector length. This way we can use the SIMD instructions in processing the entirety of a thread's assigned load. Otherwise, parts that do not fill up a vector or are misaligned are processed as scalars. The partitioning can be done via the schedule clause:

```
const int SIMD_VEC_LEN=64;
#pragma omp parallel for simd schedule(static : SIMD_VEC_LEN)
for ( . . . )
```

An alternative is to use the simd modifier in the schedule clause as shown below:

```
#pragma omp parallel for simd schedule(simd : dynamic)
for ( . . . )
```

In that case, all the chunks except possibly the first (due to misalignment) and the last (because the total number of iterations may not be a multiple of the SIMD vector size) have their chunk size fixed to ceil(simd_width / simd_width, where chunk_size is the chunk size specified by the programmer (or the default if the parameter is omitted) and simd_width is an implementation-specific constant. The target of this modification is to make sure that the chunk_size is a multiple of simd_width.

It should be stressed that the linear clause behaves differently for the simd directive than it does for the work-sharing for directive. In the case of the simd variants (including the for simd), the variables listed in the linear clause do not get implicitly modified based on the supplied (or implied) step. This is contrary to how it works for the for directive, as we saw in Section 8.4.1.1.
