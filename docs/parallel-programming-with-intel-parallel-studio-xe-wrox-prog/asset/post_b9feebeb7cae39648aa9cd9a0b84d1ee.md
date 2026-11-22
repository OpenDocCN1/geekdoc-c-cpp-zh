
## Back-End-Bound Execution

Back-end-bound code is not able to accept micro-operations from the front-end. The front-end supplies more micro-operations than the back-end can handle, leading to the back-end's internal queues being full. This usually is caused by the back-end's data structures being taken up by micro-operations that are waiting for data in the caches.

The hollow arrows in Figure 12-16 are intended to show that the front-end is capable of providing many instructions but cannot because of a busy back-end.

![](img/6cf231bd95f5ddb5207149d4a602ff55_390_1.png)

## Cancellation-Dominated Execution

In cancellation-dominated execution, many micro-operations are cancelled or “thrown away” (see Figure 12-17). The most common reason for this type of behavior is the front-end mispredicting branch instructions. You often see this kind of behavior in database applications or in code that is doing a lot of pointer chasing, such as in linked lists.

![](img/6cf231bd95f5ddb5207149d4a602ff55_390_2.png)

## FIXING HARDWARE ISSUES

An experienced doctor will consider the facts he knows, filter out the unimportant data, and make a diagnosis based on his knowledge and experience. Ideally, after making the right diagnosis, the doctor will procure the correct remedy.

You've seen that Amplifier XE does a great job of collecting the facts and filtering out the unimportant data, eventually coming up with a list of four problems. You probably didn't notice it, but the General Exploration analysis you carried out captured more than 33 different types of events and checked every hotspot against at least 26 different rules.

The next step in the process is to fix the problems identified. It sounds so simple, doesn't it? The question is, which problem should be fixed first? Here are some guidelines that will help you:

- Always fix one problem at a time. Even if you know how to fix more than one problem at once, always focus on just one. Quite often fixing one problem will have a radical effect on other problems; therefore, it's best to go one step at a time, doing a fresh analysis between each fix.

- You can choose in which order to fix the problems either by fixing the problem with the highest ratio or by using Table 12-3, which lists the most common issues in their rough order of likelihood.

TABLE 12-3: Suggested Order of Fixing Problems

| PRIORITY | PROBLEM | CHARACTERISTIC |
| :--- | :--- | :--- |
| 1 | Cache misses | Back-end-bound |
| 2 | Contested access | Back-end-bound |
| 3 | Other data-access issues | Back-end-bound |
| 4 | Allocation stalls | Back-end-bound |
| 5 | Micro assists | Retirement-dominated |
| 6 | Branch mispredictions and machine clears | Cancellation-dominated |
| 7 | Front-end stalls | Front-end-bound |

As shown previously in Figure 12-12, the four problems identified by Amplifier XE are as follows:

- CPI Rate — The high CPI rate is a result of the other hardware issues. Once the issues are fixed, the CPI will drop.

- Back-end-Bound Pipeline Slots — On the machine these tests were run on (a Sandy Bridge), the front-end could provide up to 4 micro-operations per cycle to the back-end. Back-end-bound means the back-end was not able to accept enough operations to match the rate at which the front-end was supplying them.

- LLC Miss — An LLC miss is one of the most common causes of poor performance.

DTLB overhead — The Data Translation Look-aside Buffer is used to support memory access. Partial copies of this table are normally held in cache. If a program accesses a memory address that is not referenced by the DTLB in cache, the new DTLB entries have to be loaded from external memory, causing a high overhead.

Using Table 12-3 as a guide, the LLC miss is tackled first.

## Reducing Cache Misses

The code used for the matrix multiplication, matrix.cpp, is accessing memory in a cache-inefficient way. Figure 12-18 shows two 4x4 matrices, a and b being multiplied together, with the results in matrix c. In Figure 12-18(a) the nested loop uses the variables i, j, and k, with the outermost loop using i, and the innermost loop using k. The diagram shows each of the matrices sitting in the L1 cache and taking up two cache lines.

![](img/6cf231bd95f5ddb5207149d4a602ff55_392_0.png)

```
for (i = 0; i < 4; i++) {
  for (j=0; j < 4; j++) {
    for (k=0; k < 4; k++) {
      c[4*i+j] += a[4*i+k] * b[4*k+j];
    }
  }
}
```

```
for (i = 0; i < 4; i++) {
  for (k=0; k < 4; k++) {
    for (j=0; j < 4; j++) {
      c[4*i+j] += a[4*i+k] * b[4*k+j];
    }
  }
}
```

![](img/6cf231bd95f5ddb5207149d4a602ff55_392_1.png)

## FIGURE 12-18: Cache-inefficient and cache-friendly access

The numbers inside the cells are to show which cell is accessed in each iteration of the nested loop. The underlined numbers represent a sequence of four accesses on the same cell.

In Figure 12-18(a) you can see the following:

- Matrix a is accessed sequentially on each iteration.
- The first cell of matrix c is accessed on loops 0 to 3, and the second cell is accessed on loops 4 to 7.
- The access to the cells of matrix b is not sequential, with the cache line boundary being traversed between alternate loops.

Although this diagram shows only a 4 x 4 matrix, you can imagine that in very large matrices the code in Figure 12-18(a) would result in huge gaps in the address accessed between each read of matrix b, along with cache misses as far back as the Last Level Cache.

You can solve the cache misses by changing the loop sequence so that i and j are swapped. This results in the access to each cell becoming sequential, as shown in Figure 12-18(b).

Rerunning the code with this modification results in the application running much quicker.

Table 12-4 shows the results of a General Exploration analysis on the modified application. You can see the following:

- The application runs more than five times faster.
- The CPI rate is much improved.
- The cache misses (LLC) have reduced by a factor of 10.
- The DTLB Overhead likewise is substantially reduced.
- The back-end-bound pipeline slot is reduced by a factor of 5.
- The front-end-bound pipeline slots have increased.

TABLE 12-4: Comparison of the Original and Loop-swapped Code

| ISSUE | ORIGINAL | SWAPPED |
|---|---|---|
| Elapsed Time | 7.801 | 1.535 |
| CPI Rate | 2.303 | 0.410 |
| Back-end-Bound Pipeline Slots | 0.84 | 0.159 |
| LLC Miss | 0.687 | 0.073 |
| DTLB Overhead | 0.625 | 0.010 |
| Front-end-Bound Pipeline Slots | 0.040 | 0.163 |

Having fixed the first problem, it's time to move onto the next issue. Although the back-end-bound pipeline slots are much reduced, they are still present and need to be addressed further.

## Using More Efficient Instructions

In the assembler view of the application, you may have already noticed that the multiplication is carried out using the mulsd instruction. This instruction is a scalar SSE instruction — that is, it operates only on one value at a time. One way of improving the performance would be to use a packed SSE instruction instead. You can tell whether an instruction is scalar or packed by the presence of the letter s and p in the instruction name. The following code snippet shows packed SSE instructions being used in the inner loop:

```
for (j=0; j <N; j++) {
 res = _mm_mul_pd(*pA,pB[j]);
 res = _mm_hadd_pd (res, res);
 _mm_store_sd(&c[N*i+j], res);
}
```

By using the packed instruction, there should be a speedup of about two, because packed SSE instructions can calculate two double-precision floating-point values in one instruction.

Listing 12-4 (at the end of the chapter) has a new version of the `main()` function in which packed SSE instructions have been inserted into the code. Three major changes are made to the code:

- The dynamic allocated memory is aligned to a 16-byte boundary using the `__mm_malloc` function; it is then freed using the `__mm_free` function.
- Two pointers, `pA` and `pB` (of type `__m128d`), are used to point to the matrices `a` and `b`, respectively.
- The calculations are carried out using SSE instructions. The `__mm_hadd` function performs a horizontal add to add together the results of the vectorized multiplication.

Table 12-5 gives the new results, comparing them to the version that already has its loops swapped. The elapsed time is reduced, but note again that the CPI has increased. The two items in bold are highlighted in pink in Amplifier XE, suggesting that they need further investigation.

| ISSUE | LOOP-SWAPPED | SSE |
|---|---|---|
| Elapsed Time | 1.535 | 0.960 |
| CPI Rate | 0.410 | 0.591 |
| Back-end-Bound Pipeline Slots | 0.159 | **0.233** |
| LLC Miss | 0.073 | 0.178 |
| DTLB Overhead | 0.010 | 0.016 |
| Front-end-Bound Pipeline Slots | 0.163 | 0.144 |
| Machine Clears | 0 | **0.027** |

Obviously, you still have more opportunities to optimize the code, but rather than using SSE intrinsic functions in your code, it’s time to try a different strategy by using the Intel compiler to automatically do the optimizations.

## Using the Intel Compiler

Up until now in this chapter, the code has been built with GNU GCC. If you use the Intel compiler, you will find that it automatically does both loop swapping and uses SSE instructions. Figure 12-19 shows the results of building Listing 12-3 with the Intel compiler. The first thing to notice is that the speed has improved yet again, even though the CPI got worse.
