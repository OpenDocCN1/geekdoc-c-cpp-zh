Our sequential implementation seems ripe for parallelization, with a parallel for construct, given the two nested loops in the mergesort() template function. However, only the inner loop can be parallelized in this fashion, as there is a loop-carried flow dependency affecting the outer loop: the array referenced by repo2 is written during iteration grpSize, before being used as an input in iteration grpSize*2. As we cannot eliminate this RAW dependency, we have to settle for the inner loop.

Amazingly, the only thing we need to do to turn Listing 8.48 into a multi-threaded implementation is to insert a pragma line between lines 41 and 42, as in:

Listing 8.49: The OpenMP-based multi-threaded version of Listing 8.48 requires only a single additional line.

```
// File : mergesort_omp_bottomup.cpp
// ...
for (int grpSize = 1; grpSize < N; grpSize <<= 1)
{
#pragma omp parallel for
for (int stdIdx = 0; stdIdx < N; stdIdx += 2 * grpSize)
. . .
```

For clarity, we omit in this pragma line the recommended default(none) and shared(...) clauses.

In Section 8.13.3 we compare the performance of our OpenMP-based implementation against the Qt-based one that is described in Section 9.4.5.

# 8.13.2 Top-down mergesort in OpenMP

Arguably, the most studied version of mergesort is the recursive, top-down one. It does have a number of features in its favor, such as a shorter and easier to describe structure and no need for treatment of special N cases. While relying on the same merging process as the bottom-up algorithm, it partitions the input in a different way. The bottom-up mergesort merges subarrays in a carefully orchestrated manner, so that the subarrays are already sorted when the merging commences. On the other hand, the top-down variant calls itself in order to sort the two halves of the input array, before the merging can be done.

A sequential implementation is shown in Listing 8.50.

# Listing 8.50: A sequential implementation of the top-down mergesort algorithm.

```
template < class T > void mergelist (T * srcl, T * src2, int lenl, <-
int len2, T * dest)
{
int idx1 = 0, idx2 = 0;
int loc = 0; // starting point in dest array
while ((idx1 < lenl && idx2 < len2)
{
if (srcl[idx1] <= src2[idx2])
```