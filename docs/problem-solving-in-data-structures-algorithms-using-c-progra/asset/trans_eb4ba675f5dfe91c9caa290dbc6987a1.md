

## 主定理

主定理求解形式为：
T(n) = aT(n/b) + f(n)

的递推关系。

在这三种情况下，可以确定渐近紧确界：

情况 1：当 f(n) = O(n^(log_b a - ε)) 且常数 ε > 1 时，最终时间复杂度为：
T(n) = Θ(n^(log_b a))

情况 2：当 f(n) = Θ(n^(log_b a) log^k n) 且常数 k ≥ 0 时，最终时间复杂度为：
T(n) = Θ(n^(log_b a) log^(k+1) n)

情况 3：当 f(n) = Ω(n^(log_b a + ε)) 且常数 ε > 1 时，最终时间复杂度为：
T(n) = Θ(f(n))

![](img/d30fe075b79bcfb1f5ef7440f98517d8_577_0.png)

修正主定理：这是一种快速简便地求解相同问题的捷径。如果递推关系的形式为 T(n) = a T(n/b) + d n^k

![](img/d30fe075b79bcfb1f5ef7440f98517d8_578_0.png)

示例 1：以归并排序为例，T(n) = 2T(n/2) + n
解：
Log_b a = log_2 2 = 1
f(n) = n = Θ(n^log_2 2 log^0 n)
适用情况 2，且 T(n) = Θ(n^log_2 2 log^(0+1) n)
T(n) = Θ(n log n)

示例 2：二分查找 T(n) = T(n/2) + O(1)
Log_b a = log_2 1 = 0
f(n) = 1 = Θ(n^log_2 1 log^0 n)
适用情况 2，且 T(n) = Θ(n^log_2 1 log^(0+1) n)
T(n) = Θ(log n)

示例 3：二叉树遍历 T(n) = 2T(n/2) + O(1)
Log_b a = log_2 2 = 1
f(n) = 1 = Θ(n^log_2 2 - 1)
适用情况 1，且 T(n) = Θ(n^log_2 2)
T(n) = Θ(n)

## 分治算法问题

### 归并排序算法

![](img/d30fe075b79bcfb1f5ef7440f98517d8_579_0.png)

```
// Sorts a given array by mergesort
// Input: An array A of orderable elements
// Output: Array A[0..n - 1] in ascending order

Algorithm Mergesort(A[0..n - 1])
if n <= 1 then
    return;
copy A[0..⌊n/2⌋ - 1] to B[0..⌊n/2⌋ - 1]
copy A[⌊n/2⌋..n - 1] to C[0..⌈n/2⌉ - 1]
Mergesort(B)
Mergesort(C)
Merge(B, C, A)
```

```
// Merges two sorted arrays into one array
// Input: Sorted arrays B and C
// Output: Sorted array A

Algorithm Merge(B[0..p - 1], C[0..q - 1], A[0..p + q - 1])
```

```
i = 0
j = 0
for k = 0 to p + q - 1 do
    if i < p and (j = q or B[i] <= C[j]) then
        A[k] = B[i]
        i = i + 1
    else
        A[k] = C[j]
        j = j + 1
```

时间复杂度：**O(nlogn)**，空间复杂度：**O(n)**
归并排序在 3 种情况（最坏、平均和最佳）下的时间复杂度均为 **O(nlogn)**，因为归并排序始终将数组分为两半，并以线性时间合并两半。

它需要与未排序列表相等的额外空间。因此，它完全不推荐用于对大型未排序列表进行排序。

### 快速排序

![](img/d30fe075b79bcfb1f5ef7440f98517d8_580_0.png)

![](img/d30fe075b79bcfb1f5ef7440f98517d8_581_0.png)

```
// Sorts a subarray by quicksort
// Input: A subarray of A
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
upper = right
while lower < upper
    while A[lower] <= pivot
        lower = lower + 1
    while A[upper] > pivot
        upper = upper - 1
    if lower < upper then
        swap A[lower] and A[upper]
swap A[left] and A[upper] // upper is the pivot position
return upper
```

最坏情况时间复杂度：O(n²)
最佳情况时间复杂度：O(nlogn)
平均时间复杂度：O(nlogn)
空间复杂度：O(nlogn)
快速排序所需的空间非常少，只需要 O(nlogn) 的额外空间。
快速排序不是一种稳定的排序技术，因此在排序过程中可能会改变列表中两个相似元素的出现顺序。

### 外部排序

外部排序也使用分治算法进行。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_582_0.png)

### 二分查找

我们从排序数组中获取中间点，并开始与所需值进行比较。
注意：二分查找要求数组已排序，否则无法应用二分查找。

```
// Searches a value in a sorted array using binary search
// Input: A sorted array A and a key K
// Output: The index of K or -1
Algorithm BinarySearch(A[0..N - 1], N, K)
    low = 0
    high = N-1
    while low <= high do
        mid = ⌊(low + high)/2⌋
        if K = A[mid] then
            return mid
        else if A[mid] < K
            low = mid + 1
        else
            high = mid - 1
    return -1
```

```
// Searches a value in a sorted array using binary search
// Input: A sorted array A and a key K
// Output: The index of K or -1
Algorithm BinarySearch(A[], low, high, K)
    if low > high
        return -1
    mid = ⌊(low + high)/2⌋
    if K = A[mid] then
        return mid
    else if A[mid] < K
        return BinarySearch(A[], mid + 1, high, K)
    else
        return BinarySearch(A[], low, mid - 1, K)
```

时间复杂度：O(logn)。如果你注意上面的程序，你会发现我们始终取一半输入并丢弃另一半。因此二分查找的递推关系为 T(n) = T(n/2) + c。使用分治主定理，我们得到 T(n) = O(logn)。
空间复杂度：O(1)

### 幂函数

```
// Compute Nth power of X using divide and conquer using recursion
// Input: Value X and power N
// Output: Power(X, N)
Algorithm Power(X, N)
if N = 0
    return 1
else if N % 2 == 0
    Value = Power(X, N/2)
    return Value * Value
else
    Value = Power(X, N/2)
    return Value * Value * X
```

### 凸包

按 X 坐标对点进行排序。将点分为相等的两半 A 和 B。
递归计算 HA 和 HB。合并 HA 和 HB 以获取 CH

![](img/d30fe075b79bcfb1f5ef7440f98517d8_584_0.png)

```
LowerTangent(HA, HB)
A = rightmost point of HA
B = leftmost point of HB
While ab is not a lower tangent for HA and HB do
  While ab is not a lower tangent to HA do
    a = a - 1 (move a clockwise)
  While ab is not a lower tangent to HB do
    b = b + 1 (move b counterclockwise)
Return ab
```

同样，找到上切线并合并两个凸包。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_585_0.png)

初始排序需要 O(nlogn) 时间
递推关系 T(N) = 2T(N/2) + O(N)
其中，O(N) 时间用于合并过程中的切线计算
最终时间复杂度将为 T(N) = O(nlogn)。

### 最近点对

给定二维平面上的 N 个点，找出两个点，使它们之间的距离最小。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_586_0.png)

暴力算法会取每个点，并计算它与平面中所有其他点的距离。然后跟踪最小距离点和最小距离。最近点对将在 O(n²) 时间内找到。

假设有一条垂直线，将图分为两个独立部分（我们称之为左半部分和右半部分）。在暴力算法中，我们会注意到我们正在比较左半部分的所有点与右半部分的点。这就是我们在做一些额外工作的地方。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_586_1.png)

要找到最小值，我们只需要考虑三种情况：

- 1) 右半部分的最近点对
- 2) 左半部分的最近点对。
- 3) 两个半部分边界区域的最近点对。（灰色）

每次我们都会用一条垂直线将空间 S 分为两部分 S1 和 S2。我们将递归地计算 S1 和 S2 中的最近点对。我们将空间 S1 中的最小距离称为 δ1，空间 S2 中的最小距离称为 δ2。

我们将找到 δ = min(δ1, δ2)

现在我们将找到边界区域中的最近点对。通过从 S1 和 S2 中各取一个点，在两侧 δ 宽度的边界范围内。
候选点对 (p, q)，其中 p ∈ S1 且 q ∈ S2。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_587_0.png)

我们可以通过扫描所有点，找到所有位于该区域的点，在线性时间 **O(N)** 内找到位于该区域的点。

现在我们可以在 **O(nlogn)** 时间内按 Y 轴递增顺序对它们进行排序。
然后扫描它们，只需一次额外的线性遍历即可得到最小值。
最近点对彼此不可能相距太远。

让我们看看下一个图。

