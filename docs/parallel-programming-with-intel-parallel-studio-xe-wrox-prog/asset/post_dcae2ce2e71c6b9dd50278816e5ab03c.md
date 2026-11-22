
## Memory Errors analysis options

- Detect memory leaks — Detect problems where a block of memory is allocated but never released. Extremely low cost, especially if used only with "Remove duplicates" selected.
- Detect resource leaks — Detect problems where a kernel object handle is created but never closed, or where a GDI object is created but never deleted. Useful when analyzing Windows GUI applications. Low cost.
- Detect invalid/uninitialized accesses — Detect problems where a read or a write instruction references memory that is logically or physically invalid, or a read instruction accesses an uninitialized memory location. Medium cost.
- Analyze stack access — Analyze invalid and uninitialized accesses to thread stacks. High cost.
- Enable enhanced dangling pointer check — Detect if an application is trying to access memory after it was logically freed. Medium to high cost.
- Byte limit before reallocation — Set the amount of memory Inspector XE defers returning to the pool of available memory.
- Enable guard zones — Show offset information if Inspector XE detects memory use beyond the end of an allocated block. Useful when an application exhibits unexpected behavior or when you need more context about heap allocations to interpret invalid memory access problems. Low cost.
- Stack frame depth — A high setting is useful when analyzing highly object-oriented applications. A higher number does not significantly cost.
- Remove duplicates — When deselected, reports all instances of detected errors on the timeline. Low cost.

## Threading Errors analysis options

- Detect lock hierarchy violations and deadlocks — Useful when an application has complicated synchronization and it is hard to verify correctness, or when you suspect deadlock problems that are not yet evident. Low cost unless an application has a significant number of locks.
- Terminate on deadlock — Stop analysis and application execution if Inspector XE detects a deadlock. Low cost.
- Cross-thread stack access detection — Set alert mechanism for when a thread accesses stack memory of another thread. Low cost.
- Stack frame depth — A high setting is useful when analyzing highly object-oriented applications. The higher the number, the higher the cost.
- Detect data races — Detect problems where multiple threads access the same memory location without proper synchronization and at least one access is a write. High cost.
- Memory access byte granularity — Set the byte size of the smallest memory block on which Inspector XE should detect data races.
- Detect data races on stack accesses — Detect data races for variables on the stack.
- Remove duplicates — When deselected, reports all instances of detected errors on the timeline. Low cost.
- Defer memory check — Do not allocate shadow memory for given block until second thread access.
- Save stack on first access — Report as much information as possible on all threads involved in a data race. High cost.
- Save stack on allocation — Identify the allocation site of dynamically allocated memory objects involved in a data race. Medium cost.

## THE SOURCE CODE

Listing 8-4 contains a program with threading errors and is used in Activities 8-1, 8-2, and 8-3. Listing 8-5 contains a program with memory errors and is used in Activity 8-4.

```
LISTING 8-4: A program with threading errors
1: #include <stdio.h>
2: #include <omp.h>
3: static long num_steps = 10000 * 4;
4: double step;
5: double gsum1;
6: double gsum2;
7: double gsum3;
8: void SafeAdd(double sum1, double sum2, omp_lock_t &lock1,omp_lock_t &lock2 )
9: {
10:// lock gsum1 and update
11: omp_set_lock( &lock1 );
12: gsum1 += sum1;
13:// lock gsum2 and update
14: omp_set_lock( &lock2 );
15: gsum2 += sum2;
16: omp_unset_lock( &lock2 );
17: omp_unset_lock( &lock1 );
18: }
19:
20:int main()
21:{
22: int i;
23: double x1,x2;
24: omp_lock_t lock1, lock2;
25: gsum1=0.0;
26: gsum2=0.0;
27:
28: omp_init_lock(&lock1);
29: omp_init_lock(&lock2);
30: printf("Calculating PI ...\n");
31: step = 1.0/(double) num_steps;
32: for (i=0;i< num_steps; i+=4)
33: {
34: double sum1,sum2;
35: #pragma omp parallel sections
36: {
37: #pragma omp section
38: {
39:// calculate first bar
40: x1 = (i + 0.5)*step;
41: x1*=x1;
42: sum1 = 4.0/(1.0+x1);
43: }
44:// calculate second bar
45: x2 = (i + 1.5)*step;
46: x2*=x2;
47: sum2 = 4.0/(1.0+x2);
48: SafeAdd(sum1,sum2,lock1,lock2);
49: }
50: #pragma omp section
51: {
52:// calculate third bar
53: x1 = (i + 2.5)*step;
54: x1*=x1;
55: sum1 = 4.0/(1.0+x1);
56: }
57:// calculate fourth bar
58: x2 = (i + 3.5)*step;
59: x2*=x2;
60: sum2 = 4.0/(1.0+x2);
61: SafeAdd(sum1,sum2,lock2,lock1);
62: }
63: }
64: }
65:// calc value of pi
66: double pi = step * (gsum1+gsum2);
67: printf("pi: %2.11f\n",pi);
68: omp_destroy_lock( &lock1 );
69: omp_destroy_lock( &lock2 );
70: }
71: }
```

```
LISTING 8-5: A program with memory errors
1: #include <stdio.h>
2: #include <stdlib.h>
3: #ifdef __WINDOWS__
4: #include <windows.h>
5: #endif
6: #include <omp.h>
7:
8: #define STORESIZE 1000
9: int main( void )
10: {
11:   int i, j;
12:   int * ptr_begin_space;
13:   int * ptr_another_space;
14:   int * ptr = NULL;
15:   #ifdef _WINDOWS_
16:   _HGDIOBJ hDefPen;
17:   #endif
18:
19:   printf( "Detecting Memory Errors >\n" );
20:   for ( i=0; i<1; i++ )
21:   {
22:     #ifdef _WINDOWS__
23:     hDefPen = CreatePen( PS_SOLID, 1, RGB( 255, 255, 255 ) );
24:     #endif
25:
26:     ptr_begin_space = (int *)calloc( STORESIZE, sizeof(int) );
27:     if( ptr_begin_space == NULL )
28:     printf( "Unable to allocate space on iteration %d\n", i );
29:     else
30:     {
31:       for ( j=0; j<STORESIZE; j++ )
32:       *(ptr_begin_space+j) = j;
33:     }
34:
35:     ptr_another_space = (int *)calloc( STORESIZE, sizeof(int) );
36:     if( ptr_begin_space == NULL )
37:     printf( "Unable to allocate space on iteration %d\n", i );
38:     else
39:     {
40:       for ( j=0; j<STORESIZE+1; j++ )
41:       {
42:       ptr_another_space[j] = j;
43:       }
44:     }
45:     free( ptr_another_space );
46:     *ptr_another_space = 7;
47:     free( ptr_another_space );
48:     *ptr = 5;
49:     }
50:   return 0;
51: }
```

## SUMMARY

Eliminating parallel-type errors such as deadlocks and data races from programs has always been a major problem. As programs become increasingly complex, the ability to find and eliminate such problems becomes more difficult. In addition, you have to overcome all the extra problems that can be created when running parallel concurrent code. The greatest obstacle to solving these problems is finding them in the first place. Many problems can be subtle in their operation, showing up only under ideal circumstances. Software tools that can find all these types of errors become invaluable.

Intel Parallel Inspector XE is a sophisticated and versatile tool capable of finding a wide range of potential problems within both parallel and serial programs. Its flexibility and the presentation of its results make it a powerful tool for developers. This chapter has demonstrated just some of Inspector XE's capabilities. The case studies in Part III will amplify these capabilities even further.

The next chapter shows how to use Amplifier XE to tune the parallelism in your programs.

## Tuning Parallel Applications

### WHAT'S IN THIS CHAPTER?

- Using Amplifier XE to profile a parallel program
- The five tuning steps
- Using the Intel Software Autotuning Tool

Chapters 6–8 described the first three steps to make your code parallel — analyze, implement, and debug. This chapter discusses the final challenge — tuning your parallel application so that it is load-balanced and runs efficiently.

The chapter begins by describing how to use Amplifier XE to check the concurrency of your parallel program, and then shows how to detect and tune any synchronization problems. The chapter concludes by describing the experimental Intel Software Autotuning Tool (ISAT).

Note that all the screenshots and instructions in this chapter are based on Windows XE; however, you can run the hands-on activities on Linux, as well.

### INTRODUCTION

Amplifier XE provides two predefined analysis types to help tune your parallel application:

- Concurrency analysis — Use this to find out which logical CPUs are being used, to discover where parallelism is incurring synchronization overhead, and to identify potential candidates for further parallelization.
- Locks and Waits analysis — Use this to identify where your application is waiting on synchronization objects or I/O operations, and to discover how these waits affect your program performance.
