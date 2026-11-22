

## 调查分析的工作原理

当您启动 Survey 分析时，它会运行当前程序。它会偶尔对程序的执行位置进行采样，计算调用链，并记录链中位于循环中的位置。当程序完成后，分析会对样本进行缩放以确定自时间和总时间，按最高总时间对调用/循环链进行排序，并显示 Survey 报告。由于 Survey 报告采用粗粒度采样，程序通常几乎没有减速。粗粒度采样已足够，因为 Survey 报告试图识别高频事件：热点和热调用链。

### 活动 10-1：对 NQueens 应用程序进行调查

在此活动中，您将对 NQueens 应用程序的串行版本运行 Survey 分析，并检查生成的报告。

- 1. 解压并打开随 Parallel Studio 2011 附带的 NQueens 示例的副本。您应该在 C:\Program Files (x86)\Intel\Parallel Studio 2011\Samples\en_US\nqueens_Advisor.zip 或 C:\Program Files\Intel\Parallel Studio 2011\Samples\en_US\nqueens_Advisor.zip 中找到该项目。请注意，该解决方案包含三个项目：1_nqueens_serial、2_nqueens_annotated 和 3_nqueens_cilk。
- 2. 将 1_nqueens_serial 项目设置为启动项目，并生成其发布配置。
- 3. 以非调试方式运行项目：窗口显示 13 个皇后的结果，并告知经过的执行时间。
- 4. 对程序运行 Survey 分析。
- 5. 探索 Survey 报告。
  - a. 打开和关闭调用/循环链。
  - b. 转到 Survey 源代码窗口，再返回。
  - c. 转到 Survey 源代码窗口和编辑器，再返回。
- 6. 在 nqueens_serial.cpp 文件中选取一些候选并行区域，并粗略估算在 4 核上的并行加速比。例如，如果您选取一个总时间占比 40% 的循环，假设完美缩放，则在 4 核上将耗时 10%，加上剩余串行部分的 60%，即 (100%)/(10%+60%) = 1.4x)。
- 7. 额外加分：查找潜在（递归）嵌套并行的情况。

## 为代码添加注释

您通过在程序中添加*注释*来向 Advisor 传达您想要尝试的候选并行区域的位置。本节描述注释模拟的并行模型、常见注释及其可表示的并行构造，以及如何将它们添加到程序中。请记住，Advisor 是在不同位置尝试并行性的一种低成本方式。注释成本低廉——请随意尝试！

Advisor 的适用性和正确性工具会运行您的串行程序，并*模拟*如果按照注释指定并行运行时的行为——也就是说，它们假装程序正在并行运行。

### 站点注释

Advisor 工具通过以下 Advisor 注释来模拟分叉-合并并行性：

- ANNOTATE_SITE_BEGIN(<同一站点名称>); — 执行此注释后，随后创建的任务属于此站点，并假装与此站点的其他任务并行运行。这类似于一个假想的“分叉”点，只不过在执行 ANNOTATE_TASK_BEGIN 之前不会创建任务。
- ANNOTATE_SITE_END(<同一站点名称>); — 执行 SITE_END 是此站点中创建的所有任务的“合并”点；执行假装在此处等待，直到所有拥有的任务都已完成——也就是说，任务*不*与 SITE_END 之后相同语法层级的代码并行运行。请注意，如果站点（动态地）嵌套在另一个站点内，嵌套站点的任务可能与属于父站点的其他任务并行运行。
- ANNOTATE_TASK_BEGIN(<任务名称>); — 执行 TASK_BEGIN 假装从这里到匹配的 ANNOTATE_TASK_END(<同一任务名称>); 执行的代码与属于拥有站点的其他“任务”并行运行。
- ANNOTATE_TASK_END(<同一任务名称>); — 执行 TASK_END 模拟相应命名任务的执行完成。

分叉-合并并行性足以模拟 Intel Cilk Plus、OpenMP 以及 Intel 线程构建块（TBB）中的大多数并行算法。以下是并行区域的一些 Advisor 注释示例：

- 循环并行性 — 要模拟循环所有迭代的循环体可能并行执行（也称为*数据并行性*）：

```
ANNOTATE_SITE_BEGIN(big_loop);
for (i = 0; i < n; i++) {
    ANNOTATE_TASK_BEGIN(loop);
    Statement1;
    ...
    Statementk;
    ANNOTATE_TASK_END(loop);
}
ANNOTATE_SITE_END(big_loop);
```

- 任务并行性 — 要模拟两个 Qsort 调用可能并行执行。请注意，此示例也使用递归：

```
// Qsort sorts the array a in place, and uses modeled recursive parallelism
void Qsort(array a) {
  if (a is small enough, sort it directly and return.
  // Otherwise, pick an element e from array a.
  // Rearrange the elements within a so that it is partitioned in 3 parts
  //   e = array[e]; e = elements > e]
  //   array less_eq_qsort be a reference to the first partition of a
  // Let array greater_qsort be a reference to the last partition of a
  // Recursively apply Qsort to each of these array references, in parallel.
  ANNOTATE_SITE_BEGIN(qsort);
    ANNOTATE_TASK_BEGIN(qsort_low);
      Qsort(less_eq_array);
    ANNOTATE_TASK_END(qsort_low);
    ANNOTATE_TASK_BEGIN(qsort_high);
      Qsort(greater_array);
    ANNOTATE_TASK_END(qsort_high);
  ANNOTATE_SITE_END(qsort);
}
```

- 嵌套并行性 — 此示例摘录自随 Advisor 附带的 Tachyon 光线追踪示例：

```
// Inner loop nest (simplified) from Ray Tracing sample program tachyon_Advisor.
// Two nested loops on y and x, each inner iteration renders
// one pixel in a rectangular grid.
// Processing one pixel is independent of every other pixel, so they
// can all be done in parallel. This is modeled using nested parallelism.
ANNOTATE_SITE_BEGIN(allRows);
  for (int y = istrt; y < stop; y++) {
    ANNOTATE_SITE_BEGIN(eachRow);
    ANNOTATE_SITE_BEGIN(allColumns);
      for (int x = istrt; x < stop; x++) {
        ANNOTATE_TASK_BEGIN(eachColumn);
          color_t c = render_one_pixel (x, y, .);
          put_pixel(c);
        ANNOTATE_TASK_END(eachColumn);
      }
    ANNOTATE_SITE_END(allColumns);
    ANNOTATE_TASK_END(eachRow);
  }
ANNOTATE_SITE_END(allRows);
```

### 锁注释

锁注释可用于假装保护多个任务对共享数据的访问。请注意，通常只有在运行正确性工具并发现需要修复的未受保护的数据共享情况后，才会添加锁注释。

- ANNOTATE_LOCK_ACQUIRE(<地址>) — 任务执行此注释后，建模假装没有其他任务可以进入由相同地址的 LOCK_ACQUIRE 保护的区域——也就是说，同一时间只有一个任务可以执行任何受保护的区域。
- ANNOTATE_LOCK_RELEASE(<地址>) — 执行此注释结束对应于<地址>的锁定区域——也就是说，建模可以假装另一个“等待”任务可以进入受保护的区域。

以下示例展示了如何在任务内使用锁注释来保护共享变量的递增：

```
ANNOTATE_LOCK_ACQUIRE(0); // zero is a convenient address
shared_variable ++;
ANNOTATE_LOCK_RELEASE(0);
```

虽然前面的示例显示源代码中静态匹配的成对站点和任务注释，但成对注释实际上必须在执行时匹配，因为它们在运行时产生并行建模效果。因此，如果多个执行路径正在退出此类区域，则需要有多个“关闭”注释（在此例中为两个锁释放）：

```
static int my_lock;
ANNOTATE_LOCK_ACQUIRE(&my_lock);
if (shared_variable == 0) {
    ANNOTATE_LOCK_RELEASE(&my_lock);
    return; }
shared_variable ++;
ANNOTATE_LOCK_RELEASE(&my_lock);
```

Advisor 文档中解释了其他一些特殊用途的注释。

### 添加注释

Advisor 具有一些功能，可简化在编辑器中向代码添加注释。请注意，关于并行区域的决策由您做出；Advisor 帮助您生成正确的语法。要添加注释，请执行以下步骤：

- 1. 导航到源文件中要插入注释的位置：例如，双击 Survey 报告中调用-循环链的一行以查看 Survey 源代码窗口，然后再次双击以到达编辑器。
- 2. 使用鼠标（左键单击并拖动）选择要由注释对包围的代码区域。
- 3. 右键单击并选择 Intel Parallel Advisor 2011。
- 4. 您可以选择图 10-6 中显示的一种注释类型。这将导致

![](img/95510668a15e5b51abb9eb70491c7c24_321_0.png)

图 10-6：编辑器中的注释菜单

