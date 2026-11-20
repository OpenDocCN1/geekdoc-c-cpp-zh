

用于检查程序对自由存储区的使用时，Visual C++ 2010 提供了一系列诊断例程；这些例程使用自由存储区的特殊调试版本。这些例程在头文件 crtdbg.h 中声明。对这些例程的所有调用都会自动从程序的发布版本中删除，因此您无需担心为它们添加预处理器控制。

## 用于检查自由存储区的函数

以下是检查自由存储区操作及如何检测内存泄漏的概述。crtdbg.h 中声明的函数使用存储在 _CrtMemState 类型结构体中的自由存储区状态记录来检查自由存储区。该结构体相对简单，定义如下：

```
typedef struct _CrtMemState
{
    struct _CrtMemBlockHeader* pBlockHeader; // Ptr to most recently allocated block
    unsigned long lCounts[_MAX_BLOCKS]; // Counter for each type of block
    unsigned long lSizes[_MAX_BLOCKS]; // Total bytes allocated in each block type
    unsigned long lHighWaterCount; // The most bytes allocated at a time up to now
    unsigned long lTotalCount; // The total bytes allocated at present
} _CrtMemState;
```

您无需直接关注自由存储区状态的详细信息，因为您使用的函数会以更易读的形式呈现信息。跟踪自由存储区操作涉及相当多的函数，但您只需了解其中最有趣的五个。这些函数为您提供以下功能：

- 在任意一点记录自由存储区的状态
- 确定两个自由存储区状态之间的差异
- 输出状态信息
- 输出关于自由存储区中对象的信息
- 检测内存泄漏

以下是这些函数的声明，以及简要说明它们的功能：

```
void _CrtMemCheckpoint(_CrtMemState* state);
```

这将自由存储区的当前状态存储在 _CrtMemState 结构体中。传递给函数的参数是指向将在其中记录状态的 _CrtMemState 结构体的指针。

```
int _CrtMemDifference(const _CrtMemState* stateDiff,
                          const _CrtMemState* oldState,
                          const _CrtMemState* newState);
```

该函数将第三个参数指定的状态与您在第二个参数中指定的先前状态进行比较。差异存储在您在第一个参数中指定的 _CrtMemState 结构体中。如果状态不同，函数返回非零值（true）；否则返回 0（false）。

```
void _CrtMemDumpStatistics(const _CrtMemState* state);
```

这将参数指定的自由存储区状态信息转储到输出流中。参数指向的状态结构体可以是您使用 `_CrtMemCheckpoint()` 记录的状态，也可以是由 `_CrtMemDifference()` 生成的两个状态之间的差异。

```
void _CrtMemDumpAllObjectsSince(const _CrtMemState* state);
```

该函数转储自参数指定的自由存储区状态以来在自由存储区中分配的对象的信息；该状态已由程序中较早对 `_CrtMemCheckpoint()` 的调用记录。如果向函数传递 null，它将转储自程序执行开始以来分配的所有对象的信息。

```
int _CrtDumpMemoryLeaks();
```

这是示例中需要的函数，因为它用于检查内存泄漏并转储检测到的任何泄漏的信息。您可以随时调用此函数，但一种非常有用的机制可以在程序结束时自动调用该函数。如果启用此机制，您将自动检测程序执行期间发生的任何内存泄漏，那么让我们看看如何实现。

## 控制自由存储区调试操作

您通过设置名为 `_crtDbgFlag` 的标志（类型为 `int`）来控制自由存储区调试操作。该标志包含五个独立的控制位，包括一个用于启用自动内存泄漏检查的位。您使用以下标识符指定这些控制位：

| 标识符 | 说明 |
|---|---|
| `_CRTDBG_ALLOC_MEM_DF` | 当此位打开时，它会启用调试分配，以便可以跟踪自由存储区状态。 |
| `_CRTDBG_DELAY_FREE_MEM_DF` | 当此位打开时，它会阻止 `delete` 释放内存，以便您可以确定在低内存条件下会发生什么。 |
| `_CRTDBG_CHECK_ALWAYS_DF` | 当此位打开时，它会导致在每个 new 和 delete 操作时自动调用 `_CrtCheckMemory()` 函数。该函数验证自由存储区的完整性，例如检查块是否未通过存储超出数组范围的值而被覆盖。如果发现任何缺陷，将输出报告。这会减慢执行速度，但能快速捕获错误。 |
| `_CRTDBG_CHECK_CRT_DF` | 当此位打开时，运行时库内部使用的内存在调试操作中会被跟踪。 |
| `_CRTDBG_LEAK_CHECK_DF` | 通过自动调用 `_CrtDumpMemoryLeaks()` 在程序退出时执行泄漏检查。只有当程序未释放其分配的所有内存时，才会从此获得输出。 |

默认情况下，`_CRTDBG_ALLOC_MEM_DF` 位处于打开状态，其他所有位均处于关闭状态。您必须使用位运算符来设置和取消这些位的组合。要设置 `_crtDbgFlag` 标志，您需要将类型为 `int` 的标志传递给 `_CrtDbgFlag()` 函数，该函数实现您所需的指示器组合。这会使您的标志生效，并返回 `_CrtDbgFlag` 的先前状态。设置所需指示器的一种方法是先获取 `_crtDbgFlag` 标志的当前状态。为此，请使用参数 `_CRTDBG_REPORT_FLAG` 调用 `_CrtSetDbgFlag()` 函数，如下所示：

```
int flag = _CrtSetDbgFlag( _CRTDBG_REPORT_FLAG ); // Get current flag
```

然后，您可以通过使用位运算符将各个指示器的标识符与此标志组合来设置或取消指示器。要打开指示器，请将指示器标识符与标志进行 OR 运算。例如，要在标志中打开自动泄漏检查指示器，可以编写：

```
flag |= _CRTDBG_LEAK_CHECK_DF;
```

要关闭指示器，必须将标识符的否定与标志进行 AND 运算。例如，要关闭对库内部使用的内存的跟踪，可以编写：

```
flag &= ~_CRTDBG_CHECK_CRT_DF;
```

要使新标志生效，只需将您的标志作为参数调用 `_CrtSetDbgFlag()`：

```
_CrtSetDbgFlag(flag);
```

或者，您可以将所需指示器的所有标识符进行 OR 运算，并将结果作为参数传递给 `_CrtSetDbgFlag()`。如果您只想在程序退出时进行泄漏检查，可以编写：

```
_CrtSetDbgFlag(_CRTDBG_LEAK_CHECK_DF|_CRTDBG_ALLOC_MEM_DF);
```

如果您需要设置特定的指示器组合，而不是在程序的各个点上设置或取消位，这是最简单的方法。您几乎已经可以将动态内存调试设施应用到我们的示例中了。您只需了解如何确定自由存储区内存调试输出的去向即可。

## 自由存储区调试输出

自由存储区调试函数的输出目标不是标准输出流；默认情况下，它会发送到调试消息窗口。如果您希望在 `stdout` 上查看输出，则必须进行相应设置。这涉及两个函数：`_CrtSetReportMode()` 用于设置输出的常规目标，`_CrtSetReportFile()` 用于指定流目标。`_CrtSetReportMode()` 函数声明如下：

```
int _CrtSetReportMode(int reportType, int reportMode);
```

自由存储区调试函数会产生三种输出。每次调用 `_CrtSetReportMode()` 函数都会为第一个参数指定的输出类型设置第二个参数指定的目标。您可以使用以下标识符之一指定报告类型：

