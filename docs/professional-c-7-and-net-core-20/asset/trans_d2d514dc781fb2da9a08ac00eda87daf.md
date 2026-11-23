

```csharp
if (privateTeams.Add("Williams"))
{
    Console.WriteLine("Williams added");
}

if (companyTeams.Add("McLaren"))
{
    Console.WriteLine("McLaren was already in this set");
}
```

这两个 Add 方法的结果写入控制台：

Williams 已添加
McLaren 已在此集合中

方法 IsSubsetOf 和 IsSupersetOf 将一个集合与实现 IEnumerable<T> 接口的集合进行比较并返回布尔结果。在此，IsSubsetOf 验证 traditionalTeams 中的每个元素是否都包含在 companyTeams 中，情况正是如此；IsSupersetOf 验证 traditionalTeams 相对于 companyTeams 是否有任何额外元素：

```csharp
if (traditionalTeams.IsSubsetOf(companyTeams))
{
    Console.WriteLine("traditionalTeams is subset of companyTeams");
}
if (companyTeams.IsSupersetOf(traditionalTeams))
{
    Console.WriteLine("companyTeams is a superset of traditionalTeams");
}
```

此验证的输出如下：

traditionalTeams 是 companyTeams 的子集
companyTeams 是 traditionalTeams 的超集

Williams 也是一支传统车队，因此此团队被添加到 traditionalTeams 集合中：

```csharp
traditionalTeams.Add("Williams");
if (privateTeams.Overlap(traditionalTeams))
{
    Console.WriteLine("At least one team is the same with traditional " +
        "and private teams");
}
```

因为存在重叠，结果如下：

至少有一支车队与传统车队和私人车队相同。

引用新 SortedSet<string> 的变量 allTeams 通过调用 UnionWith 方法，用 companyTeams、privateTeams 和 traditionalTeams 的并集填充：

```csharp
var allTeams = new SortedSet<string>(companyTeams);
allTeams.UnionWith(privateTeams);
allTeams.UnionWith(traditionalTeams);
Console.WriteLine();
Console.WriteLine("all teams:");
foreach (var team in allTeams)
{
    Console.WriteLine(team);
}
```

此处返回所有车队，但每支车队仅列出一次，因为集合仅包含唯一值；并且由于容器是 SortedSet<string>，结果是有序的：

- Ferrari
- Force India
- Lotus
- McLaren
- Mercedes
- Red Bull
- Sauber
- Toro Rosso
- Williams

方法 ExceptWith 从 allTeams 集合中移除所有私人车队：

```csharp
allTeams.ExceptWith(privateTeams);
WriteLine();
WriteLine("no private team left");
foreach (var team in allTeams)
{
    Console.WriteLine(team);
}
```

集合中剩余的元素不包含任何私人车队：

- Ferrari
- McLaren
- Mercedes

## 性能

许多集合类提供与其他类相同的功能；例如，SortedList 提供与 SortedDictionary 几乎相同的功能。然而，性能往往存在很大差异。一个集合占用内存较少，而另一个集合类在检索元素时更快。MSDN 文档通常提供有关集合方法的性能提示，以大 O 表示法提供操作所需时间的信息：

- O(1)
- O(log n)
- O(n)

O(1) 表示无论集合中有多少项，此操作所需的时间都是恒定的。例如，ArrayList 具有一个具有 O(1) 行为的 Add 方法。无论列表中有多少元素，在列表末尾添加新元素始终需要相同的时间。Count 属性提供项数，因此很容易找到列表的末尾。

O(n) 表示对集合执行操作需要最坏情况下的 N 时间。如果需要重新分配集合，ArrayList 的 Add 方法可能是 O(n) 操作。更改容量会导致列表被复制，复制时间随每个元素线性增加。

O(log n) 表示操作所需时间随集合中每个元素而增加，但每个元素的时间增加不是线性的，而是对数的。SortedDictionary<Key, Value> 对集合内的插入操作具有 O(log n) 行为；SortedList<Key, Value> 对相同功能具有 O(n) 行为。在此，SortedDictionary<Key, Value> 要快得多，因为将元素插入树结构比插入列表更高效。

下表列出了集合类及其在添加、插入和删除项等不同操作方面的性能。使用此表，您可以为自己的用途选择最佳集合类。左列列出集合类。Add 列提供有关向集合添加项的时序信息。List<T> 和 HashSet<T> 类定义 Add 方法以向集合添加项。对于其他集合类，使用不同的方法向集合添加元素；例如，Stack<T> 类定义 Push 方法，Queue<T> 类定义 Enqueue 方法。您也可以在表中找到此信息。

如果单元格中有多个大 O 值，原因是如果集合需要调整大小，调整大小需要一段时间。例如，对于 List<T> 类，添加项需要 O(1)。如果集合的容量不够大且集合需要调整大小，则调整大小需要 O(n) 时间。集合越大，调整大小操作所需时间越长。最好通过将集合的容量设置为可容纳所有元素的值来避免调整大小。

如果表格单元格包含 n/a，则该操作不适用于此集合类型。

| 集合 | 添加 | 插入 | 删除 | 项 | 排序 | 查找 |
|---|---|---|---|---|---|---|
| List<T> | 如果集合必须调整大小，则为 O(1) 或 O(n) | O(n) | O(n) | O(1) | O(n log n)，最坏情况 O(n^2) | O(n) |
| Stack<T> | Push，O(1)，如果堆栈必须调整大小则为 O(n) | n/a | Pop，O(1) | n/a | n/a | n/a |
| Queue<T> | Enqueue，O(1)，如果队列必须调整大小则为 O(n) | n/a | Dequeue，O(1) | n/a | n/a | n/a |
| HashSet<T> | 如果集合必须调整大小，则为 O(1) 或 O(n) | Add，O(1) 或 O(n) | O(1) | n/a | n/a | n/a |
| SortedSet<T> | 如果集合必须调整大小，则为 O(1) 或 O(n) | Add，O(1) 或 O(n) | O(1) | n/a | n/a | n/a |
| LinkedList<T> | AddLast，O(1) | Add After，O(1) | O(1) | n/a | n/a | O(n) |
| Dictionary<TKey, TValue> | O(1) 或 O(n) | n/a | O(1) | O(1) | n/a | n/a |
| SortedDictionary<TKey, TValue> | O(log n) | n/a | O(log n) | O(log n) | n/a | n/a |
| SortedList<TKey, TValue> | 对于未排序数据为 O(n)，对于列表末尾为 O(log n)，如果需要调整大小则为 O(n) | n/a | O(n) | 读/写为 O(log n)，如果键在列表中则为 O(log n)，如果键不在列表中则为 O(n) | n/a | n/a |

## 摘要

本章介绍了使用不同类型的泛型集合。数组大小固定，但可以使用列表来创建动态增长的集合。对于先进先出的元素访问，有队列；对于后进先出操作，可以使用栈。链表允许快速插入和删除元素，但搜索速度慢。对于键和值，可以使用字典，搜索和插入元素速度快。集合适用于唯一项，可以是有序的 (sortedset<T>) 或无序的 (hashset<T>)。

第 11 章“特殊集合”详细介绍了一些特殊集合类。

## 特殊集合

### 本章内容

- 使用位数组和位向量
- 使用可观察集合
- 使用不可变集合
- 使用并发集合

### 本章 Wrox.com 代码下载

本章的 Wrox.com 代码下载位于 http://www.wrox.com 的“下载代码”选项卡中。源代码也可在 https://github.com/ProfessionalCSharp/ProfessionalCSharp7/ 的 SpecialCollections 目录中找到。

本章代码分为以下主要示例：

- BitArray 示例
- BitVector 示例
- 可观察集合示例
- 不可变集合示例
- 管道示例

### 概述

第 10 章“集合”介绍了列表、队列、栈、字典和链表。本章继续介绍特殊集合，例如用于处理位的集合、更改时可观察的集合、不可更改的集合以及可从多个线程同时访问的集合。

### 使用位

如果需要处理多个位，C# 7 提供了二进制文本和数字分隔符等扩展，这些内容在第 2 章“核心 C#”和第 6 章“运算符和强制转换”中介绍。使用二进制数据时，可以使用类 BitArray 和结构 BitVector32。

