

![](img/82380937858cf194794c233587bd3c1e_460_0.png)

图 10-10: 并行计算平台元素堆栈

两个主要块（由编程模型和并发运行时表示）随 .NET Framework 和 Visual C++ 2010 运行时一起提供，而集成工具是 Visual Studio 2010 的一部分。如您所见，托管代码（图 10-10 中间部分）和本机代码（图中右侧部分）有各自独立的（但非常相似）堆栈。本讨论仅涉及托管堆栈。

与开发者长期使用的基于线程的模型相反，新的编程模型是声明式的。开发者可以将算法和较长的代码拆分为更小的任务，并声明它们之间的控制流。例如，他们可以声明某些任务可以并发运行，而其他任务应按特定的、明确定义的顺序运行。按照定义的控制流执行任务是运行时的责任。线程管理、同步以及异常恢复均由运行时完成。

以下是托管代码堆栈的关键组件：

- 任务并行库 (TPL) — 这是使用高级编程概念提供此功能的运行时元素。
- 并行语言集成查询 (PLINQ) — 这利用 TPL 实现数据并行。标准 LINQ 表达式可以轻松标记为并发执行（甚至可以设置并行度），因此数据可以以多线程方式处理，而无需了解线程或 TPL 概念。
- 并发运行时 — 这负责将使用任务的概念转换为线程。它使用 ThreadPool 作为管理 .NET Framework 级别和操作系统级别线程的基本工具。
- 任务调度器 — 拥有数千个可以同时运行的任务并不意味着会启动数千个线程。任务调度器负责将任务分配给线程，同时考虑可以实现的并行度。
- 用于协调的数据结构 — 这包括高性能的无锁且线程安全的集合类，还包括用于同步和延迟初始化的其他轻量级对象。

## 并行编程架构概述

虽然图 10-10 是并行计算平台元素的很好概览，但它并未反映开发者的意图如何在并行执行中体现。图 10-11 提供了另一种架构视图，帮助您理解特定元素的作用。

![](img/82380937858cf194794c233587bd3c1e_461_0.png)

图 10-11: 并行编程架构

使用 .NET 4 Framework 开发的应用程序可能包含您打算并行运行的代码部分。您可以编写 PLINQ 查询，这些查询是扩展了用于指示并行执行的小指令的查询表达式声明。此外，您可以编写命令式算法，其中显式声明可以并发运行的部分（称为任务）。

归根结底，并行构造由线程执行。TPL 提供构造和任务调度。用于协调的数据结构为您提供具体类型（例如 ConcurrentBag、ConcurrentQueue、Barrier、CountdownEvent 等许多类型），以帮助您管理资源并同步任务。

使用任何 .NET 编译器，生成的中间语言代码将面向 TPL 层（命令式算法）或使用 PLINQ 执行引擎（声明式查询）。并行查询表达式在查询执行期间将使用 TPL 层。

## 并行 LINQ

LINQ 表达式非常适合将命令式数据处理算法转换为声明式算法。它不要求开发者使用标准编程语言指令以循环、筛选器或结果聚合的形式编写算法，而是使用查询表达式来定义开发者的意图。

PLINQ 是一种新技术，允许在拥有更多 CPU 核心的机器上并发执行 LINQ 表达式。PLINQ 的主要目的是通过更高效地利用系统资源（尤其是多核硬件）来加速内存中数据的查询执行。在此语境下，“加速”是指查询的顺序执行与其全部或部分并行模式执行之间的执行时间差异。本章后面您将了解，使用 PLINQ 非常简单。

图 10-11 向您展示了 PLINQ 对标准 LINQ 表达式执行所增加的内容。并行执行基于将原始数据划分为多个任务，使它们能够以最少的锁定和其他协调开销并行运行。标准 .NET 查询运算符在 PLINQ 执行引擎中实现，以支持并行性。在每个分区上执行查询后，部分结果应合并为最终聚合结果。

### LoremIpsumQuery 示例

PLINQ 在将顺序查询转换为并行查询方面表现出色。演示这一点的最佳方法是向您展示一个清晰指出 PLINQ 相对于命令式编程优势的示例。从本书配套网站 (www.wrox.com) 下载第 10 章的源代码时，您将找到一个名为 LoremIpsumQuery 的示例，这里将使用它来介绍 PLINQ 的优势。

LoremIpsumQuery 是一个小型 WPF 应用程序，允许您查询由 Lorem Ipsum 生成器 (http://www.lipsum.com) 生成的文本中单词的出现次数，并显示指示指定单词分布的统计信息。该程序处理 32 个预生成的文本文件，每个文件包含超过 10,000 个生成的单词。输入数据库将生成的文本合并为单行记录，包含两个字段，分别定义生成的文本文件索引（称为书籍）和文件中的单词。此数据库是 LiRecords.txt 文件，包含制表符分隔条目的单行记录。

查询结果由 IEnumerable<IResult> 表示，其中 LIResult 是一个由两个整数字段 Book 和 WordCount 组成的简单结构。图 10-12 显示了应用程序查询单词“ipsum”的统计信息。

![](img/82380937858cf194794c233587bd3c1e_462_0.png)

图 10-12: LoremIpsumQuery 示例屏幕截图

如果没有 LINQ，您可以通过简单地遍历记录并使用 Dictionary 对象统计书中指定单词的出现次数来编程实现查询。清单 10-7 展示了一种可能的实现。

## 清单 10-7: 手动查询定义

```
private IEnumerable<LIResult> ManualQuery(string wordToSearch)
{
    var result = new Dictionary<int, LIResult>();
    foreach (var record in LIRecords)
    {
        if (String.Compare(record.Word, wordToSearch, true) == 0)
        {
            LIResult book;
            if (result.TryGetValue(record.Book, out book))
                book.WordCount++;
            else
                result.Add(record.Book, new LIResult(record.Book, 1));
        }
    }
    return result.Values;
}
```

这段代码并不复杂，但阅读时需要花时间去猜测它的作用。使用 LINQ 的实现要直观得多，并立即告诉您查询的意图。清单 10-8 展示了 LINQ 实现。

## 清单 10-8: 使用 LINQ 的查询定义

```
private IEnumerable<LIResult> UsingLinq(string wordToSearch)
{
    return from record in LIRecords
           where String.Compare(record.Word, wordToSearch, true) == 0
           group record by record.Book into book
           select new LIResult(book.Key, book.Count());
}
```

LINQ 解决方案很出色，但它仍然是顺序的，因此只使用一个 CPU 核心。暂且忘记您拥有 PLINQ。清单 10-7 中的手动查询可以使用 .NET 内置的线程架构转换为多线程查询。

实现此目的有多种策略，清单 10-9 展示了其中一种。此并行算法的基本思想是根据机器中的 CPU 核心数量划分工作。

