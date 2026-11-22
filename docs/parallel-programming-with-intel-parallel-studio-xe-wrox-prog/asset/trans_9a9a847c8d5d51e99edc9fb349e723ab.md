

![](img/6cf231bd95f5ddb5207149d4a602ff55_295_0.png)

### 图 9-9: 引入原子操作后的时间轴

![](img/6cf231bd95f5ddb5207149d4a602ff55_295_1.png)

### 图 9-10: 检查 CPU 使用率下降

查看 PrintProgress 函数中调用 printf 的代码，你可以看到，每当百分比值是 10 的倍数时，就会调用 printf：

```
21:     if ( Percent % 10 == 0 )
22:         printf( "%s%d%s", CursorBack, Percent );
```

其意图是在工作每增加 10 个百分点后在屏幕上显示进度。

查看时间轴的长度，你可以看到它大约有 0.13 秒长——执行一次 printf 竟然需要这么长时间！你应该怀疑这段代码有问题，并且导致了 CPU 使用率中的九个下降点。

当你发现一段可能导致问题的代码时，可以尝试的一个快速测试是将其注释掉，看看会有什么不同。图 9-11 显示了注释掉第 21 行和第 22 行后的应用程序时间轴。你可以看到 CPU 使用率的下降点已经消失，证实了第 21 行和第 22 行是原因。

![](img/6cf231bd95f5ddb5207149d4a602ff55_296_0.png)

### 图 9-11: 移除 printf 后的应用程序时间轴

Amplifier XE 不会告诉你如何修复程序算法中的问题，但它会让你观察任何异常行为。

在第 21 行和第 22 行中，问题的原因是 printf 不仅在首次达到能被 10 整除的百分比值时被调用，而且会反复调用，直到 Percent % 10 == 0 的求值结果为 false。

通过将代码修改为清单 9-1 的样子（你将在活动 9-4 中执行此操作），printf 应该在每个 10 个百分点的增量时只被调用一次；代码更改已高亮显示：

```
LISTING 9-1: The modified PrintProgress function

12: // Display progress
13: void PrintProgress(int Range)
14: {
15: static int Percent = 0;
16: static int lastPercentile = 0;
17: #pragma omp atomic
18: gProgress++;
19: Percent = (int) ((float)gProgress/(float)Range * 200.0f + 0.5f);
20: if ( Percent % 10 == 0 )
21: {
22: // we should only call this if the value is new!
23: if(lastPercentile < Percent / 10)
24: {
25: printf("%s%d%s", CursorBack, Percent);
26: lastPercentile++;
27: }
28: }
29: }
```

## 活动 9-4: 分析算法

在此活动中，你将使用 Amplifier XE 的 GUI 版本来检查活动 9-1 的时间轴，并修复已识别的同步问题。你可以在 Linux 或 Windows 上运行此活动。

### 检查 CPU 使用率下降

- 1. 打开 Amplifier XE 的 GUI 版本，使用你在活动 9-3 的步骤 8 中记下的结果目录。（你应该将 `r000cc` 替换为你的结果目录名称。）
  `amplxe-gui r000cc`

- 2. 单击 Bottom-up 按钮显示 Bottom-up 页面。

- 3. 在 Timeline 窗格中：
  - 选择 CPU 使用率中的一个下降点。
  - 右键单击并选择 Zoom in and Filter by Selection。
  - 将调用堆栈模式（见屏幕右下角）更改为用户 "functions + 1"。
  
  你应该会发现，所选时间轴中涉及的函数是 `printf`，大多数线程处于等待状态。

- 4. （可选）如果你愿意，可以通过注释掉 `ParallelPrime.cpp` 的第 21 行和第 22 行，然后重新生成并重新运行分析来证明 `printf` 函数是问题所在。

### 纠正问题

- 5. 在 `ParallelPrime.cpp` 中编辑 `PrintProgress` 函数，使其与清单 9-1 相同。

- 6. 重新生成并运行修改后的程序（参见活动 9-1 的步骤 2–6）。

- 7. 打开 Amplifier XE 的 GUI 版本，使用你在步骤 6 中记下的结果目录。（你应该将 `r000cc` 替换为你的结果目录名称。）
  `amplxe-gui r000cc`

- 8. 单击 Bottom-up 按钮显示 Bottom-up 页面。查看时间轴。CPU 使用率的下降点应该已经消失。

## 进行进一步分析和调优

你已经对代码进行了一些分析并修复了两个编程问题。在修复了 `PrintProgress` 中的两个问题后，新的并发分析将揭示代码的另一部分 `GetPrimes$omp$parallel_for@85` 作为最大的并发热点（参见图 9-12）。

![](img/6cf231bd95f5ddb5207149d4a602ff55_298_0.png)

### 图 9-12: 新的并发热点

在 Bottom-up 页面中双击热点 `GetPrimes$omp$parallel_for@57` 会发现，该热点位于函数 `GetPrimes` 的临界区中，如图 9-13 所示。请注意，由于前面各节所做的更改，图中的行号不再与清单 9-4 的行号匹配。`GetPrimes` 函数在 `Start` 值和 `End` 值之间的每个偶数上递增，并通过调用 `IsPrime` 函数来测试每个数字是否为素数。

![](img/6cf231bd95f5ddb5207149d4a602ff55_298_1.png)

### 图 9-13: 新并发热点的源代码

临界区应用于第 57 行，其中全局变量 `gNumPrimes` 被递增，然后用作索引，以便将当前素数（保存在变量 `i` 中）存储到全局数组 `gPrimes` 中。

到现在你应该知道如何修复这个问题了——使用原子指令而不是 `#pragma omp critical`。通过将该行拆分为两行，你可以将 `#pragma omp critical` 应用于 `gNumPrimes` 的递增：

```
// old code
56:         #pragma omp critical
57:             gPrimes[gNumPrimes++] = i;

// new code
56:         #pragma omp atomic
57:     gNumPrimes++;
58:     gPrimes[gNumPrimes] = i;
```

实现此代码后，新的分析显示性能有进一步提升。表 9-2 显示了过去三次代码更改中并行区域的性能改进情况。

### 表 9-2: 性能改进

| 版本 | 并行区域耗时（秒） | 注释 |
| :--- | :--- | :--- |
| 原始 | 8.308 | |
| #1 | 2.847 | 在 `PrintProgress` 中将 `critical` 替换为 `atomic` |
| #2 | 0.403 | 重写 `PrintProgress` |
| #3 | 0.015 | 在 `GetPrimes` 中将 `critical` 替换为 `atomic` |

图 9-14 显示了并行区域的时间轴。水平条中较深的部分表示线程运行的时间。线程的每个起点和终点都错开；当你看到这种模式时，可能意味着还有进一步调优的空间。

![](img/6cf231bd95f5ddb5207149d4a602ff55_299_0.png)

### 图 9-14: 调优前的并行区域时间轴

你可以将 `schedule` 子句与 `#pragma parallel for` 一起使用，以尝试改进负载平衡。（`schedule` 子句在第 7 章“实现并行性”中已讨论。）

大多数开发人员会尝试不同的 `schedule` 子句，并保留产生最佳结果的那个。清单 9-2 显示了 `GetPrimes` 函数的新列表，其中包含之前的更改和添加的 `schedule` 子句。使用 ISAT 工具来找到调度类型和块大小的最佳组合。你将在本章后面阅读更多关于 ISAT 的内容。

### 清单 9-2: 带有 schedule 子句的 GetPrimes 函数

```
void GetPrimes(int Start, int End)
{
    // Make Start to always be an even number
    Start += Start % 2;

    // If Start is 2 or less, then just record it
    if (Start <= 2) gPrimes[gNumPrimes++] = 2;

    #pragma omp parallel for schedule(guided, 512) num_threads(12)
    for (int i = Start; i < End; i += 2)
    {
        if (IsPrime(i))
        {
            #pragma omp atomic
            gNumPrimes++;
            gPrimes[gNumPrimes] = i;
        }
        PrintProgress(End-Start);
    }
}
code snippet Chapter9-9-2.cpp
```

图 9-15 显示了 schedule 子句的结果。请注意以下几点：

- 所有线程在大约同一时间停止运行。
- 并行区域的长度现在更短了（0.010 秒，而之前为 0.015 秒）。
- 线程的启动仍然是错开的。每个线程启动之间大约有 1ms 的延迟（0.001 秒）。这可能是 OpenMP 运行时的一个特性，无法更改。

![](img/6cf231bd95f5ddb5207149d4a602ff55_300_0.png)

### 图 9-15: 调优后的并行区域时间轴

