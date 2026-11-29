

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| seg | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| x | 5 | 7 | 6 | 3 | 9 | 4 | 5 | 2 | 6 |
| 结果 | 空 | 5 | 5 | 空 | 3 | 3 | 3 | 空 | 2 |

然后在调用 `do_in_parallel` 执行 `segmented_copy_scan_body` 后，我们得到

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| seg | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| x | 5 | 7 | 6 | 3 | 9 | 4 | 5 | 2 | 6 |
| 结果 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 2 | 2 |

再次说明，此操作的分段版本与其非分段对应版本具有相同的并行运行时间，O(n/p + beta log p)。

```
# Perform a segmented copy-scan operation on a list x of data, with
# a 0-1 list seg of segment bits. Like a regular copy-scan, but
# restarts the scan for each position i such that seg[i] is 1.
# Assumes that seg[0] is 1. Assumes that there are p processors, n
# > p, m = n / p, and processor i works on x[i*m through x[i*m +
# m-1]. Takes O(m + beta log p) time in parallel.
def segmented_copy_scan(x, seg):
    result = segmented_scan(x, seg, copy, None)
    do_in_parallel(segmented_copy_scan_body, result, seg, x, m)
    barrier()
    return result

# Where seg[i] is 1, just copy x[i] into result[i].
def segmented_copy_scan_body(i, j, result, seg, x, m):
    if seg[i*m + j] == 1:
        result[i*m + j] = x[i*m + j]
```

清单 9.13 函数 segmented_copy_scan 和 segmented_copy_scan_body。

### 9.7.4 分段归约

要执行分段归约，先执行分段包含扫描，然后在结果上执行后向分段复制扫描。此操作将每个分段归约的结果放入其分段中的所有项目。

如何执行后向分段复制扫描？几乎只需反转列表 x 和 seg，执行正常（前向）复制扫描，然后再反转结果即可。同样，使用竖线划分分段（稍后您将看到我们为何不显示 seg）。

| | 5 | 7 | 6 | 3 | 9 | 4 | 5 | 2 | 6 |
|---|---|---|---|---|---|---|---|---|---|
| x | | | | | | | | | |
| 反转后的 x | 6 | 2 | 5 | 4 | 9 | 3 | 6 | 7 | 5 |
| 复制扫描 | 6 | 6 | 5 | 5 | 5 | 5 | 6 | 6 | 6 |
| 再次反转 | 6 | 6 | 6 | 5 | 5 | 5 | 5 | 6 | 6 |

该示例展示了思路，但我们不能仅仅反转 seg 来指示每个分段的起始位置。反转 seg 会将 1 放在每个分段的最后一个位置，而不是第一个位置：

| | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|
| seg | | | | | | | | | |
| x | 5 | 7 | 6 | 3 | 9 | 4 | 5 | 2 | 6 |
| 反转后的 seg | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 |
| 反转后的 x | 6 | 2 | 5 | 4 | 9 | 3 | 6 | 7 | 5 |

然而请注意，如果位置 i 结束一个分段，那么位置 i + 1 必须开始下一个分段。因此，为 x 的反转版本创建正确的分段位，我们只需将反转后的分段位向右移动一位，并将索引 0 处空出的位填充为 1。

清单 9.14 展示了如何按给定位移量（由参数 amount 指示）并行移位列表，并用参数 fill 给定的值填充空出的位置。如果 amount 为正，则向右移位；如果 amount 为负，则向左移位。清单 9.14 还给出了并行反转列表的代码。因此，现在后向分段复制扫描变得简单：

```
# Like segmented_copy_scan, but copies the last item in each
# segment throughout the segment.
def backward_segmented_copy_scan(x, seg):
    return reverse(segmented_copy_scan(reverse(x),
                                       shift(reverse(seg), 1, 1)))
```

因此，分段归约如下：

```
# Perform a segmented reduction operation, copying the result
# of the reduction within each segment throughout the segment. The
# reduction operator is op, and the identity value for op is
# ident. Assumes that there are p processors, n > p, m = n / p, and
# processor i works on x[i*m] through x[(i*m + m-1]. Takes O(m +
# beta log p) time in parallel.
def segmented_reduce(x, seg, op, ident):
    return backward_segmented_copy_scan(segmented_inclusive_scan(x,
                                                                 seg, op, ident), seg)
```

```
# Return a list that is the same as list x, but with all items
# shifted to the right by amount positions. If amount is negative,
# then shift to the left. Fill in evacuated positions with the
# parameter fill. Assumes that there are p processors, n > p, m = n
# / p, and processor i works on x[i*m + m-1]. Takes
# O(m + beta) time in parallel.
def shift(x, beta, amount, fill):
    n = m * p
    result = [None] * n
    do_in_parallel(shift_body, result, x, amount, fill, n, m)
    barrier()
    return result
```

```
def shift_body(i, j, result, x, amount, fill, n, m):
    index = i*m + j
    if index < amount or index >= n + amount:
        result[index] = fill
    else:
        result[index] = x[index - amount]
```

```
# Return the reverse of a list x. Assumes that there are p
# processors, n > p, m = n / p, and processor i works on x[i*m]
# through x[i*m + m-1]. Takes O(m + beta) time in parallel.
def reverse(x):
    n = m * p
    result = [None] * n
    do_in_parallel(reverse_body, result, x, n, m)
    barrier()
    return result
```

```
def reverse_body(i, j, result, x, n, m):
    index = i*m + j
    partner_index = n - index - 1
    result[partner_index] = x[index]
```

清单 9.14 用于并行移位和反转列表的函数。

shift 和 reverse 函数的并行时间为 O(n/p + beta)，因此 segmented_reduce 的并行运行时间与 segmented_inclusive_scan 和 segmented_copy_scan 相同：O(n/p + beta log p)。

## 9.8 比较串行和并行运行时间

并行计算与串行计算之间有哪些权衡？考虑到并行计算的额外复杂性，何时采用并行计算而非串行计算才值得？在本节中，我们将对归约和扫描操作进行简单分析。

我们将从 n <= p 的归约开始。设 T 为执行一次操作的时间——即在 simple_reduce 中调用函数 op 一次，以及在并行或串行代码中重复调用 op 的每次循环迭代所产生的任何开销。设 h 为每次递归调用的开销，包括测试基本情况、创建大小减半的列表、处理 n 为奇数的情况、屏障以及进行递归调用。那么，串行执行归约操作的总时间 T_1^s 为

$T_1^s = t(n-1)$,

因为该操作必须应用 n - 1 次。并行执行归约操作的总时间 T_p 为

$T_p = (t + h) \log n$,

因为每次递归调用可以并行执行所有对 op 的调用。当 T_p < T_1^s 时，并行版本是值得的，即

$(t + h) \log n < t(n - 1)$.

两边同时除以 t 得到

$(1 + h/t) \log n < n - 1$.

两边同时以 2 为底指数化得到

$2^{(1+h/t)\log n} < 2^{n-1}$,

或

$n^{1+h/t} < 2^{n-1}$.

让我们看看 h/t 的一些可能比率。如果 h/t = 5，则当 n >= 31 时 T_p < T_1^s。如果 h/t = 10，则当 n >= 68 时 T_p < T_1^s；如果 h/t = 20，则当 n >= 154 时 T_p < T_1^s。

当 n <= p 时，扫描操作的分析类似。现在 simple_scan 的每次递归调用并行执行两次操作 op 并调用两次 barrier，因此

$T_p = 2(t + h) \log n.$

当 $T_p < T_1^*$ 时，并行版本是值得的，即

$n^{2(1+h/t)} < 2^{n-1}.$

使用与之前相同的 h/t 比率——5、10 和 20——我们得到分别当 $n \ge 76, 163, \text{和 } 358$ 时 $T_p < T_1^*$。

现在让我们看看 $n > p$ 时的归约操作。串行时间 $T_1^* = t(n - 1)$ 保持不变，但 $p$ 个处理器的并行时间变为

$T_p = m/p + \beta + (t + h) \log p.$

为了简化，已知 $\beta < h$，因此我们将 $T_p$ 界定为

$T_p < m/p + h + (t + h) \log p,$

因此，当两边同时除以 t 时，我们发现当以下条件成立时 $T_p < T_1^*$：

$n/p + h/t + (1 + h/t) \log p < n - 1.$

如果保持 h/t 比率不变并增加处理器数量 p，我们会发现 $T_p$ 低于 $T_1^*$ 的交叉点随 p 增加而增加。例如，图 9.9 显示了 h/t = 5、10 和 20 的交叉点。考虑到横轴显示 log p，我们发现这些交叉点随处理器数量增加相当缓慢。

当 $n > p$ 时，扫描操作有两次 do_in_parallel 调用和两次 barrier 调用，因此并行时间变为

$T_p = 2(m/p + \beta) + (t + h) \log p,$

我们再次将其界定为

$T_p < 2(m/p + h) + (t + h) \log p.$

再次将两边同时除以 t，我们得到当以下条件成立时 $T_p < T_1^*$：

$2(n/p + h/t) + (1 + h/t) \log p < n - 1.$

与归约操作类似，如果保持 h/t 比率不变并增加处理器数量 p，我们再次发现 $T_p$ 低于 $T_1^*$ 的交叉点随 p 增加而增加，现在适用于 $p \ge 8$。图 9.10 显示了 h/t = 5、10 和 20 的交叉点。再次说明，交叉点随 p 的值增加相当缓慢。

