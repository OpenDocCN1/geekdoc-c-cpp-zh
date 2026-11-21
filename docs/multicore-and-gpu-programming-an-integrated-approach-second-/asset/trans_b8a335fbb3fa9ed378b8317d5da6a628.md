

### 列表 2.3：计算数组部分和的顺序伪代码。

```
S[0] = A[0];
for(int i=1; i < N; i++)
    S[i] = S[i-1] + A[i];
```

该算法的一种变体（由 Hillis 和 Steele [31] 提出）是计算不断增大的数字组的部分和：首先是大小为两的组，然后是大小为四的组，然后是大小为八的组，等等：

### 列表 2.4：计算整数数组部分和的替代顺序伪代码。

```
// Input array A of size N
// Uses two arrays for calculating the sum, each of size N
int S[2][N];

S[1][0] = A[0];
Sold[0] = A[0];

int *Snew, *Sold, *aux;
Snew = S[0];
Sold = A;
aux = S[1];

int step=1;
while(step<N){
    while (pos < k) {
        // copy the elements not to be updated
        while(pos < step) {
            Snew[pos] = Sold[pos];
            pos++;
        }
        // accumulate pairs of elements distance "step" apart
        while(pos < k) {
            Snew[pos] = Sold[pos - step] + Sold[pos];
            pos += 2*step;
        }
    }
    Snew = Snew;
    Sold = aux;
    aux = Sold;
    oldStep = step;
    step *= 2;
}
// result is in array Sold
}
```

列表 2.4 中针对大小为 N = 9 的数组的代码跟踪如图 2.9 所示。在计算过程中使用两个数组来保存结果数组的值，这是由以下事实决定的：第 14 行的 while 循环的每次迭代都必须在不触及旧值的情况下完成。

第 30-32 行的交换代码确保新计算的 S 值将用于后续计算。对于循环的第一次迭代（step=1），使用输入数组 A 而不是 Sold，从而无需最初将 A 复制到 Sold。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_70_0.png)

### 图 2.9：列表 2.4 中针对大小为 N = 9 的数组的代码执行步骤示意图。step 变量标记所进行的加法集合。每条边表示单元格值的累积，箭头指向目标单元格。

列表 2.4 并未改进列表 2.3 的时间复杂度。恰恰相反：其时间复杂度为 O(NlgN) 步，比 N - 1 有显著增加。然而，它适合并行执行！第 15 行 while 循环每次迭代的最多 N 个步骤都可以并行完成。在下一次迭代开始之前，所有节点应当同步（通过屏障），以便在下一次迭代中使用更新后的 S 数组值。

如果有 N - 1 个处理器可用，它们可以在 O(lgN) 时间内运行列表 2.4 的算法，从而获得潜在的加速比

speedup = \(\frac{N - 1}{\lceil lg N \rceil}\)。（2.13）

当然，拥有那么多处理器对于任何实际问题来说都是不现实的，这反过来意味着，P 个可用节点中的每个都应分配一组每次迭代中执行的更新。并行伪代码如下所示：

### 列表 2.5：由 P 个节点计算整数数组部分和的并行程序伪代码。假设各个节点由从 0 开始的唯一 ID 标识。

```
// Input array A of size N
// Output: partial sums for calculating the sum, each of size N
int s[2][N];
s[0][0] = A[0];
s[1][0] = A[0];

int *Snew, *Sold, *aux;
Sold = s[0];
Snew = s[1];

aux = S[1];
int step=1;
int oldStep=0;

while(step < k) {
parallel do {
{
int pos=oldStep + ID;
// copy the elements not to be updated
while(pos < k) {
Snew[pos] = Sold[pos];
pos += P;
}
// accumulate pairs of elements distance "step" apart
while(pos < k) {
Snew[pos] = Sold[pos - step] + Sold[pos];
pos += P;
}
}
}
barrier();

Sold = Snew;
Snew = aux;
aux = Sold;
oldStep = step;
step = 2 * step;
}

// result is in array Sold
}
```

步骤数为 \(\sum_{i=0}^{lg(N)} (N - 2^i) \approx \sum_{i=0}^{lg(N)} (N - 2^i) = N(lg N + 1) - \sum_{i=0}^{lg N} 2^i = N(lg N + 1) - (2^{lg N + 1} - 1) = N(lg N + 1) - 2N + 1 = Nlg N - N + 1\)。

在列表 2.5 中第 18-33 行的并行循环中，由 ID 标识的每个计算节点更新元素 \(S[ID \oplus oldStep]\) 等的部分和。只要 \(N\) 是 2 的幂且能被 \(P\) 整除，每个节点都会被分配相同的工作量。

第 35 行的屏障调用确保所有节点只有在所有人都完成 `parallel do` 循环后才会进入下一次迭代。

然而，鉴于并行算法复杂度的增加，自然会产生一个问题：并行代码是否能实现大于 1 的加速比。

列表 2.5 中第 16-42 行的 while 循环执行 \(\lceil lgN \rceil\) 次。在每次迭代中，`Snew` 数组中被更新的元素总数等于 \(N - oldStep\)，其中 \(step - oldStep\) 只是副本。如果假设上述列表中第 30 行的成本 \(t_c\) 主导执行时间，且 \(N\) 是 2 的幂，则可以估计总执行时间等于

\(t_{par} = t_c \left( \lceil \frac{N-1}{P} \rceil + \lceil \frac{N-2}{P} \rceil + \dots + \lceil \frac{N-2^{lgN-1}}{P} \rceil \right) = \dots\)

= \( t_c \left( \frac{N}{P} \sum_{i=0}^{\lg N - 1} 1 - \frac{1}{P} \sum_{i=0}^{\lg N - 1} 2^i \right) = t_c \left( \frac{N}{P} \lg N - \frac{1}{P} (2^{\lg N} - 1) \right) = \)
\( = t_c \left( \frac{N}{P} (\lg N - 1) + \frac{1}{P} \right) = t_c \left( \frac{N}{P} (\lg N - 1) + \frac{1}{P} \right). \quad (2.14)\)

因此，要实现大于 1 的加速比，需要

speedup = \( \frac{t_{seq}}{t_{par}} = \frac{t_c (N - 1)}{t_c \left( \frac{N}{P} (\lg N - 1) + \frac{1}{P} \right)} > 1 \Rightarrow \)
\( (N - 1) > \frac{N}{P} (\lg N - 1) + \frac{1}{P} \Rightarrow (\text{两边同时乘以 } \frac{P}{N - 1}) \)
\( P > \frac{N}{N - 1} (\lg N - 1) + \frac{1}{N - 1}. \quad (2.15)\)

对于大规模问题，上述阈值可近似为 \(\lg N - 1\)，例如，对于 \(2^{20}\) 个项目，节点数应超过 19。

由于前缀和计算是许多算法中非常常见的组件，因此值得考虑一种替代（但稍微复杂一些）的方案来并行化此计算。Blelloch [20] 提出了一种包含两个阶段的方案：**归约** 阶段和 **下行扫描** 阶段。该算法适用于大小为 2 的幂的数组，但其优点是比 Hillis-Steele 算法更高效。

Blelloch 算法通过将数组视为隐式完全二叉树的叶级来工作。在归约阶段，我们将每个内部节点的子节点相加，并将结果存储在其父节点中。通过逐层进行此操作，我们可以到达根节点，其中所有数据的总和将位于该处。通过对索引进行一些巧妙的操作，我们可以将内部节点结果存储在原始数据数组中。

在下行扫描阶段，我们将根替换为零，并反向遍历“树”，从根开始向下到达叶节点。在每一层，我们交换内部节点左右子节点的值，并将它们的和存储在右子节点中。同样，通过对索引进行适当操作，所有计算均就地进行。

两个阶段均在图 2.10 中描绘，该算法的伪代码在列表 2.6 中提供。该算法计算独占前缀和，但保留“树根”的副本足以将计算扩展到包含版本。

### 列表 2.6：Blelloch 前缀和计算并行算法的伪代码。

```
// Input array A of size N which is a power of 2
// The exclusive prefix sum is stored in-place in array A

// reduction phase
int step = 2;

int smallStep = 1;
while (smallStep < n) {
    // assume that the for is partitioned between the nodes
    #pragma omp parallel for (int i = 0; i < n; i += step)
    d[i + step - 1] += d[i + smallStep - 1];
    smallStep = step;
    step *= 2;
}
// down-sweep phase
d[n - 1] = 0;
step = n/smallStep;
smallStep /= 2;
while (smallStep > 0) {
    #pragma omp parallel for (int i = 0; i < n; i += step)
    {
        int temp = d[i + smallStep - 1];
        d[i + smallStep - 1] = d[i + step - 1];
        d[i + step - 1] += temp;
    }
    step = n/smallStep;
    smallStep /= 2;
}
```

该算法由两组并行步骤组成：第 10 行和第 23 行的并行 for 循环，它们一次处理一层并行处理。无需

![](img/3bb2d26f75394d1c5a3c31f11b290faf_73_0.png)

![](img/3bb2d26f75394d1c5a3c31f11b290faf_73_1.png)

### 图 2.10：Blelloch 算法计算八元素数组前缀和的步骤演示。

