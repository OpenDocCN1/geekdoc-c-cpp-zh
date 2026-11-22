

你可以遵循多种策略来调查多个并行区域（站点）机会：

- > 深度优先 — 在选择另一个区域之前，先让一个区域经过所有步骤；你可以专注于一个代码区域的行为。
- > 广度优先 — 让所有区域一起经过这些步骤；你可以专注于每个工具提供的目的和信息。
- > 修改后的深度优先 — 让每个区域经过最终正确性检查步骤，然后将所有区域一起转换为并行构造；你的程序尽可能长时间保持串行，从而保留相同测试套件结果的优势。

## 查找文档

Advisor 提供大量文档，你可以通过以下任一方式访问：

- > 帮助 ➤ Intel Parallel Studio 2011 ➤ 并行工作室帮助 ➤ Advisor 帮助
- > 帮助 ➤ Intel Parallel Studio 2011 ➤ 入门 ➤ Advisor 教程
- > Workflow 选项卡及其指向 Advisor 帮助的热链接
- > Visual Studio 上下文相关的 F1 帮助
- > 在任何 Advisor 报告中右键单击，并选择“下一步我该做什么？”

## NQueens 示例程序入门

本章使用随 Advisor 附带的 NQueens 示例程序来演示 Advisor 的工作原理。清单 10-1 显示了两个函数，setQueen() 和 solve()，它们是分析的重点。

```
LISTING 10-1: The setQueen() and solve() functions

void setQueen(int queens[], int row, int col)
{
    int i = 0;

    for (i=0; i<row; i++) {
        // vertical attacks
        if (queens[i]==col)
            return;
        // diagonal attacks
        if (abs(queens[i]-col) == (row-i) )
            return;
    }

    // column is ok, set the queen
    queens[row]=col;

    if (row==g_nsize-1)
    {
nroOfSolutions ++;

} else {
    // try to fill next row
    for (i=0; i<q_nsize; i++)
        setQueen(queens, row+1, i);
    }
}
}

void solve(int size)
{
    q_nsize = size;

    for(int i=0; i<q_nsize; i++)
    {
        // create separate array for each recursion
        int* pNQ = new int[q_nsize];

        // try all positions in first row
        setQueen(pNQ, 0, i);

        delete pNQ;
    }
}
```

NQueens 程序计算在 n×n 棋盘上放置 n 个皇后且互不攻击的方法数。它会打印结果和已用时间。该程序中 n 的默认值为 13。NQueens 算法按以下方式进行。solve() 函数中的循环在第一行的每一列放置一个皇后，然后调用 setQueen() 函数在剩余行中放置皇后。setQueen() 函数尝试在下一行的每一列放置一个皇后。如果“不合适”，setQueen() 会转到下一列。如果还有更多行，它会在下一行上递归调用自身；否则，已找到一个解，全局变量 nroOfSolutions 加 1——在这些情况下，setQueen() 也会转到下一列。

你可以在 Parallel Studio 2011 安装文件夹（通常为 C:\Program Files\Intel\Parallel Studio 2011）的 Samples\<locale> 文件夹中找到随 Advisor 附带的 nqueens_Advisor.zip 文件。将文件解压到可写文件夹。启动 Visual Studio 2005、2008 或 2010，打开该文件夹中的解决方案文件 nqueens_Advisor\nqueens_Advisor.sln；对于 VS 2008 或 2010，.sln 文件将被转换——遵循向导的说明。

图 10-3 显示了 Advisor 工具栏，它出现在 Visual Studio 工具栏区域。它是调用 Advisor 和 Advisor 工具的几种方式之一。

你应该从打开 Workflow 选项卡开始。除了使用工具栏外，你还可以从 Workflow 选项卡启动三个分析工具，方法是单击相应的按钮，或选择 VS Tools ▶ Intel Parallel Advisor 2011。

![](img/6cf231bd95f5ddb5207149d4a602ff55_314_0.png)

## 调查站点

回顾第 1 章“当今的并行”中关于 Amdahl's Law 的讨论，该定律指出并行加速度受程序保持串行部分的执行时间限制。显而易见的结论是，你需要发现串行程序花费最多时间的地方，并将重点放在那里，以找到最有效的并行加速度。

这就是调查工具帮助你完成的工作：它运行并分析程序，以显示程序花费时间的位置。

在这一步中，你的目标是找到候选并行区域。你来做决定——调查工具提供计时信息，并帮助你浏览程序。你可能已经心中有了候选区域，但无论如何都要运行 Survey 分析，以便获得关于程序各部分花费时间的定量数据。

如果你正在进行串行优化，你会找到具有最高自身时间的热点，并减少那里的时间（即，通过减少执行的指令数量）。查看其他位置对串行执行时间没有帮助！

相比之下，在进行并行优化时，你不需要只关注热点——你还可以沿着从应用程序入口点到热点的循环和函数调用链，寻找具有高总时间的候选并行区域，即在那里及在被调用函数中（包括热点）花费的时间。这是因为并行优化的目标是将执行时间（执行的指令）*分布*到尽可能多的任务/核心上。并行程序通常比串行程序执行更多的指令（由于任务开销），但它消耗的*已用时间*更少，因为工作在多个核心上同时分布在多个任务中。

## 运行 Survey 分析

要运行 Survey 分析，首先构建程序的发布配置。为了获得最佳结果，打开调试信息，以便调查工具可以访问符号，并关闭内联，以便源级调用链中的所有函数都出现在 Survey 报告中。Survey 分析开销很低——它允许程序以接近全速执行——因此请使用按正常方式使用程序的数据集。使用 Advisor 工具栏、Workflow 选项卡或 Tools Intel Parallel Advisor 2011 菜单启动 Survey 分析。

## Survey 报告

NQueens 的 Survey 报告有几个列（参见图 10-4）：

- **函数调用站点和循环** — 从主入口点开始的调用/循环链（左上角）。所有不同的链都会出现，按总时间最高排序在顶部。你可以使用 [+] 或 [-] 分别打开/关闭调用链。
- **总时间百分比（和总时间）** — 分别表示在函数或循环及从此位置调用的所有函数中花费的已用时间百分比和实际时间（用于估计并行区域可能覆盖的时间）。
- **自身时间** — 仅在函数或循环中花费的已用时间（用于查找热点）。
- **源位置** — 函数或循环的文件名和行号。

![](img/6cf231bd95f5ddb5207149d4a602ff55_316_0.png)

**图 10-4：** NQueens 的 Survey 报告

### 查找候选并行区域

基本策略是沿着“函数调用站点和循环”列中的热点调用/循环链，从左上角向右下角查找候选并行区域：

- > 数据并行性 — 循环可能是有希望的并行区域，因为如果循环体的每个实例都可以是一个任务，那么你自然会创建大量任务（每次迭代一个任务）来分布执行。这就是为什么 Survey 报告同时显示循环和调用。
- > 任务并行性 — 或者（或在同一调用/循环链上作为候选循环的补充），查找一个具有高总时间的函数 F，它直接调用几个也具有高总时间的函数 G 和 H——例如，F: 60%，G: 40%，H: 20%。对 G 和 H 的调用可以放在两个不同的任务中并行执行，假设 G 和 H 是“独立”的。这可以提供似乎仅限于 2 个核心的扩展（但请参见以下“嵌套并行性”要点）。
- > 嵌套并行性 — 同一调用链上有几个候选区域；内部并行区域“嵌套”在外部并行区域中。例如：
  - >> 几个直接嵌套的循环。如果你选择外层的 m 次迭代和内层的 n 次迭代作为任务，将会有 m*n 个并行任务执行内层循环的主体。
  - >> 递归函数中的任务并行性。例如：
    ```
    Qsort (array) {
        Partition array into [less_eq_array, "center" element, greater_array];
        Qsort(less_eq_array);
        Qsort(greater_array);
    }
    ```

使用任务并行性时，两个递归 Qsort 调用发生在不同的任务中。在递归的每个级别，你会得到 2、4、8、16、... 个并行任务。因此，使用这种递归

