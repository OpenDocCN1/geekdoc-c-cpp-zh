![](bbox=[0.22, 0.1, 0.78, 0.36])

```
// Sorts a subarray by quicksort
// Input: An subarray of A
// Output: Array A[l..r] in ascending order
Algorithm Quicksort(A[l..r])
if l < r then
    p <- Partition(A[l..r]) // p is index of pivot
    Quicksort(A[l..p - 1])
    Quicksort(A[p + 1..r])
```

```
// Partitions a subarray using A[..] as pivot
// Input: Subarray of A
// Output: Final position of pivot
Algorithm Partition(A[], left, right)
pivot = A[left]
lower = left
upper= right
while lower < upper
    while A[lower] <= pivot
        lower = lower + 1
    while A[upper] > pivot
        upper = upper - 1
    if lower < upper then
```