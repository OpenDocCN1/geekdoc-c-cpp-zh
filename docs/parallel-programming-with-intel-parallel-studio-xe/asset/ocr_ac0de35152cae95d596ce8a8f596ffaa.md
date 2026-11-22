Although this diagram shows only a 4 × 4 matrix, you can imagine that in very large matrices the code in Figure 12-18(a) would result in huge gaps in the address accessed between each read of matrix b, along with cache misses as far back as the Last Level Cache.

You can solve the cache misses by changing the loop sequence so that i and j are swapped. This results in the access to each cell becoming sequential, as shown in Figure 12-18(b).

Rerunning the code with this modification results in the application running much quicker.

Table 12-4 shows the results of a General Exploration analysis on the modified application. You can see the following:

+   > The application runs more than five times faster.
+   > The CPI rate is much improved.
+   > The cache misses (LLC) have reduced by a factor of 10.
+   > The DTLB Overhead likewise is substantially reduced.
+   > The back-end-bound pipeline slot is reduced by a factor of 5.
+   > The front-end-bound pipeline slots have increased.

# TABLE 12-4: Comparison of the Original and Loop-swapped Code

| ISSUE | ORIGINAL | SWAPPED |
|---|---|---|
| Elapsed Time | 7.801 | 1.535 |
| CPI Rate | 2.303 | 0.410 |
| Back-end-Bound Pipeline Slots | 0.84 | 0.159 |
| LLC Miss | 0.687 | 0.073 |
| DTLB Overhead | 0.625 | 0.010 |
| Front-end-Bound Pipeline Slots | 0.040 | 0.163 |

Having fixed the first problem, it's time to move onto the next issue. Although the back-end-bound pipeline slots are much reduced, they are still present and need to be addressed further.

# Using More Efficient Instructions

In the assembler view of the application, you may have already noticed that the multiplication is carried out using the mulsd instruction. This instruction is a scalar SSE instruction — that is, it operates only on one value at a time. One way of improving the performance would be to use a packed SSE instruction instead. You can tell whether an instruction is scalar or packed by the presence of the letter s and p in the instruction name. The following code snippet shows packed SSE instructions being used in the inner loop:

```
for (j=0; j <N; j++) {
    res = _mm_mul_pd(*pA,pB[j]);
}
```