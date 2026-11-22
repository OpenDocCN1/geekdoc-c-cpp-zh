

## 删除抑制规则

- 3. 运行新分析：
  - 选择 File > New > Analysis。
  - 高亮显示“检测死锁和数据竞争”分析。
  - 单击“开始”按钮。

您应该注意到，之前的所有错误都不再显示。

- 4. 启动新分析，但在单击“开始”按钮之前，修改“项目属性”窗口中的抑制模式：
  - 选择 File > New > Analysis。
  - 高亮显示“检测死锁和数据竞争”分析。
  - 单击“项目属性”按钮。
  - 在“项目属性”对话框的“高级”部分中，将抑制模式设置为“标记问题”，然后单击“确定”。
  - 单击“开始”按钮。

- 5. 在新分析中：
  - 在“代码位置”窗格中，右键单击其观察项之一。
  - 从下拉菜单中选择“不抑制”选项。
  - 在“删除私有抑制”窗口中，选中文件名（窗口上半部分）旁边的复选框。
  - 单击“移除”按钮。

第一个数据竞争问题（p1）及其观察项不再显示为删除线。

- 6. 运行新分析。

您应该看到，现在显示了 p1 问题。

## 按类型抑制

- 7. 删除所有抑制规则（如步骤 4 至 6 所示）。

- 8. 运行新分析，但在单击“开始”之前，请确保“项目属性”窗口中选择了“删除问题”。

- 9. 抑制所有数据竞争：
  - 选择 p1 数据竞争问题。
  - 在“代码位置”窗格中，右键单击其观察项之一。
  - 从下拉菜单中选择“抑制”选项。
  - 在“创建私有抑制”窗口中，单击第一行的行号列。这样您可以访问一个下拉菜单，在其中应选择 * (任意)。
  - 对其余行重复此操作。
  - 单击“创建”按钮。

现在所有数据竞争问题都显示为删除线。请注意，P1 问题的“读取”观察项未显示为删除线。这是因为在创建抑制规则时，所有行都带有“写入”描述。

- 10. 如果需要，您可以重新创建抑制规则，并将“写入”条目更改为 * (任意)，如步骤 9 所示。现在所有观察项都将被抑制。

### 修复数据竞争

在程序中检测到死锁或数据竞争后，需要修复它们。Cilk Plus、OpenMP 和 TBB 各自都有有助于此的构造。请记住，您可以从一个并行模型中借用构造并在另一个模型中使用它们（参见第 1 章中的“选择合适的并行构造”部分）。

您可以使用以下策略来处理数据竞争：

- 使用局部变量而非共享变量。
- 重构代码或更改算法。
- 使用设计为可安全跨线程共享的对象。
- 使用原子操作。
- 使用锁或其他同步构造来强制实现互斥。

在决定使用某个构造之前，您应先看看是否可以通过使用局部变量或重构代码来修复数据竞争问题。

### 使用 Cilk Plus

您可以使用三种不同类型的 Cilk Plus 对象来处理共享数据：

- 缩减器
- 持有器
- 自定义缩减器

本书未介绍自定义缩减器。有关更多信息，请参阅随 Intel 编译器分发的在线帮助。

Cilk Plus 没有可用的锁，但您可以使用 TBB 中的同步对象或操作系统提供的系统锁。

## Cilk Plus 缩减器

Cilk Plus 缩减器是用于满足在并行代码中使用共享变量需求的对象。从概念上讲，缩减器可以被视为共享变量。但是，在运行时，每个线程都可以访问该变量的自己的私有副本，即 *视图*，并且仅在此副本上工作。当并行线程结束时，它们对变量的视图的结果会异步合并到单个共享变量中。这消除了数据竞争的可能性，而无需耗时的锁。

第 3 章中的清单 3-3 使用 `cilk::reducer_opadd` 来克服由 `sum` 和 `total` 共享变量引起的数据竞争。每种类型的缩减器都有自己的默认初始化值，但您可以在声明它们时自行初始化。在清单 3-3 中，值被显式设置为零（这也恰好是 `reducer_opadd` 的默认值）：

```
// define check sum and total as reduction variables
cilk::reducer_opadd<long int> sum(0);
cilk::reducer_opadd<double> total(0.0);
```

每种类型的 Cilk Plus 缩减器都有自己的头文件，应予以包含。对于 `reducer_opadd`，该头文件为：

```
#include <cilk/reducer_opadd.h>
```

要获取缩减变量的最终合并值，请使用 `get_value()` 方法：

```
printf("Time Elapsed %10d Msecs Totals %f Check Sum = %ld\n",
       (int)elapsedtime, total.get_value(), sum.get_value());
```

如果 Cilk Plus 缩减器库中可用的缩减器都不符合您的需求，您可以编写自己的缩减器。有关编写自定义缩减器的示例，请参阅随 Intel 编译器分发的在线帮助。

## Cilk Plus 持有器

持有器与 Cilk Plus 缩减器类似，可用于提供可在并行代码中使用的变量。但是，Cilk Plus 持有器不会在并行线程之外保留所有视图。将根据持有器策略保留一个视图，该策略可以是 `holder_keep_indeterminate`、`include_holder_keep_last`、`holder_keep_last_copy`、`holder_keep_last_swap` 或 `holder_keep_last_move` 之一。有关这些策略的更多信息，请参阅 Intel 编译器在线帮助。模板定义中的默认策略是 `holder_keep_indeterminate`：

```
template <typename Type,
 holder_policy Policy = holder_keep_indeterminate,
 typename Allocator = std::allocator<Type> >
class holder
{
 //etc.
 };
```

您可以使用持有器来提供线程本地存储的等效物。您甚至可以用自己的类封装持有器，以减少必须进行的代码编辑量。第 16 章“并行化旧版代码”中包含定义自定义包装器的示例。清单 8-1 介绍了使用 Cilk Plus 持有器的示例以及如何创建自己的包装器。

## 清单 8-1：使用 Cilk Plus 持有器

![](img/95510668a15e5b51abb9eb70491c7c24_268_0.png)

```
1: #include <cilk/holder.h>
2:
3: cilk::holder<int> g;
4:
5: // code that uses Cilk Plus holder
6: void test1()
7: {
8:     int i;
9:     g() = 8;
10:    cilk_spawn
11:    {
12:        g()=100;
13:        i = g();
14:    }
15:    g()=37;
16:    cilk_sync;
17: }
18:
19: // template for wrapper
20: template <typename T>
21: class myholder
22: {
23:     private:
24:     cilk::holder<T> m_holder;
25:     public:
26:     myholder<T>& operator=(const T &rhs)
27:     {
28:         m_holder() = rhs;return *this;
29:     }
30:     operator T&() { return m_holder(); }
31: };
32:
33: // code that uses the wrapper
34: myholder<int> h;
35: void test2()
36: {
37:     int i;
38:     h = 8;
39:    cilk_spawn
40:    {
41:        h=100;
42:        i = h;
43:    }
44:    h = 37;
45:    cilk_sync;
46: }
```

第 3 行声明了一个 cilk::holder，它在 cilk_spawn/cilk_sync 并行代码（第 10-16 行）中使用。请注意，要访问 g 变量的值，必须使用函数运算符：

```
12: g()=100;
13: i = g();
```

在第 34 行，h 变量使用一个包装器模板，该包装器在第 20–31 行中定义。您会立即注意到，访问 h 变量不需要使用函数运算符：

```
41: h=100;
42: i = h;
```

cilk::holder 和 myholder 模板都提供可安全用于并行代码的变量。每个并行线程都将变量视为其自己的私有变量，而不会发生任何数据竞争。

## 使用 OpenMP

OpenMP 提供了多种可用于实现互斥的构造，包括锁、临界区、原子操作和缩减子句。

## 使用锁

本章前面您已经了解了如何使用 OpenMP 锁来强制实现互斥。使用锁时要小心；很容易忘记释放锁。许多程序员更喜欢在代码中不使用任何锁。如果可能，请避免使用锁。

## 使用临界区

以下代码展示了如何使用 #pragma omp critical 构造来保护共享变量。您可以使用此代码替换清单 8-3 中第 10–17 行的现有代码。在此示例中，临界构造已被赋予名称（您可以使用任何名称）。

```
#pragma omp critical(gsum1)
gsum1 += sum1;
#pragma omp critical(gsum2)
gsum2 += sum2;
```

任何没有名称的 #pragma omp critical 语句都会被赋予相同的匿名名称。

## 使用原子操作

以下代码展示了如何使用原子操作来强制实现互斥。您可以使用原子操作来保护内存更新。例如，在变量 gsum1 之前放置 #pragma omp atomic 指令可确保没有数据竞争：

```
#pragma omp atomic
gsum1 += sum1;
#pragma omp critical
gsum2 += sum2;
```

