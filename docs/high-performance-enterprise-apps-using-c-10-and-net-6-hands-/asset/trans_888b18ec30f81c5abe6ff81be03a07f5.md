

- C#: Switch 表达式中的模式匹配: https://www.thomasclaudiushuber.com/2021/02/25/c-9-0-pattern-matching-in-switch-expressions/

- 模式匹配概述: https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/functional/pattern-matching

## 第 6 章 正确使用集合。

### 简介

集合对于任何应用程序都至关重要。集合可以根据需求以多种强大的方式存储信息列表。然而，关键问题是知道何时使用它们以及为何使用它们。

### 结构

以下主题将被涵盖：

- 集合类型
- 装箱问题
- 线程安全
- 指南

### 目标

本章的目标是学习如何正确使用集合。我们将了解各种集合类型及其用途。然后，我们将查看集合中的一些指南、线程安全和装箱问题。

### 集合类型

.NET 中提供了许多不同的集合类型。表 6.1 简要说明了它们，之后我们将稍后深入探讨每种类型。

| 集合类型 | 简要描述 |
|---|---|
| ArrayList | 可以动态增大大小的数组 |
| BitArray | 表示位的布尔值数组 |
| CaseInsensitiveComparer | 确定两个对象（不区分大小写）是否相等 |
| CaseInsensitiveHashCodeProvider | 使用哈希算法忽略字符串的大小写 |
| CollectionBase | 强类型集合 |
| Comparer | 区分大小写的两对象比较器 |
| DictionaryBase | 强类型的键/值对集合 |
| Hashtable | 基于每个键的哈希代码的键/值对集合 |
| Queue | 先进先出集合 |
| ReadOnlyCollectionBase | 强类型非泛型只读集合 |
| SortedList | 可通过键或索引访问的键/值集合 |
| Stack | 后进先出集合 |
| StructuralComparisons | 对两个集合执行结构比较 |
| List | 可通过索引访问的强类型列表 |
| LinkedList | 双向链表 |
| Dictionary | 键和值的集合 |
| ConcurrentQueue | 线程安全的先进先出集合 |
| ConcurrentStack | 线程安全的后进先出集合 |
| ImmutableQueue | 不可变队列（一旦创建队列，就无法更改） |
| ImmutableStack | 不可变栈 |
| StringCollection | 字符串集合 |
| ImmutableArray | 不可变数组 |
| ListDictionary | 专用列表。本章后面将详细介绍 |
| StringDictionary | 具有强类型键和字符串类型值的哈希表 |
| SortedDictionary | 排序的键和值对 |
| ImmutableHashSet | 不可变哈希集 |
| ImmutableDictionary | 不可变字典 |
| ImmutableSortedSet | 不可变排序集 |
| ImmutableSortedDictionary | 不可变排序字典 |
| NameObjectCollectionBase | 字符串键和对象值的基类 |
| NameValueCollection | 字符串类型键和值的集合 |
| KeyedCollection | 其键嵌入在值中的集合的基类 |
| ImmutableList | 不可变列表 |

表 6.1: .NET 集合类型

以下是最常用集合的一些小示例。请注意，所有这些示例都可以通过在 Visual Studio 中创建控制台应用程序来完成。

### ArrayList

**ArrayList** 的示例如下：

```
using System;
using System.Collections;
public class ArrayList_Ex {
public static void Main() {
ArrayList aList = new ArrayList(); //Create and initialize new ArrayList.
aList.Add("Summer");
aList.Add("Autumn");
aList.Add("Winter");
aList.Add("Spring");
DisplayValues(aList);
}
public static void DisplayValues( IEnumerable tmpList ) {
foreach (Object obj in tmpList)
Console.Write("{0}", obj);
Console.ReadLine();
}
}
```

创建了一个 ArrayList，并将项目存储到其中。最后，借助 DisplayValues 方法，控制台打印 ArrayList 的内容。

### BitArray

BitArray 的示例如下：

```
using System;
using System.Collections;
public class BitArray_Ex {
public static void Main() {
int[] arrInts = new int[5] {3, 4, 5, 6, 7};
BitArray bArray = new BitArray(arrInts);
}
}
```

我们创建一个整数数组，然后使用整数数组填充 BitArray。

### CaseInsensitiveComparer 和 CaseInsensitiveHashCodeProvider

这两个集合的用法示例如下：

```
using System;
using System.Collections;
using System.Globalization;
public class Comparer_Ex {
public static void Main() {
Hashtable hashNormal = new Hashtable(); //Create a Hashtable
hashNormal.Add("ONE", "Summer");
hashNormal.Add("TWO", "Autumn");
hashNormal.Add("THREE", "Winter");
hashNormal.Add("FOUR", "Spring");
//Hashtable with case-insensitive code provider and case-insensitive comparer
Hashtable hashCompare = new Hashtable( new CaseInsensitiveHashCodeProvider(), new CaseInsensitiveComparer());
hashCompare.Add("ONE", "Summer");
hashCompare.Add("TWO", "Autumn");
hashCompare.Add("THREE", "Winter");
hashCompare.Add("FOUR", "Spring");
// Search for a key in both Hashtables
Console.WriteLine("ONE is in hashNormal: {0}",
    hashNormal.ContainsKey("one"));
Console.WriteLine("ONE is in hashCompare: {0}",
    hashCompare.ContainsKey("one"));
}
}
```

我们创建两个 Hashtable 并在两者中存储相同的信息。然后，我们在两个 Hashtable 中搜索一个键。结果分别为 false 和 true。原因在于第一个 Hashtable 期望具有精确大小写的键，而第二个忽略所搜索键的大小写并返回 true。

### Queue

如何在队列中存储项目并访问它们的示例如下：

```
using System;
using System.Collections;
public class Queue_Ex {
public static void Main() {
Queue qQueue = new Queue(); //Create and initialize a new Queue
qQueue.Enqueue("Summer");
qQueue.Enqueue("Autumn");
qQueue.Enqueue("Winter");
qQueue.Enqueue("Spring");
DisplayValues(qQueue);
}
public static void DisplayValues(IEnumerable tmpQue) {
foreach (Object obj in tmpQue)
Console.Write("{0}", obj);
Console.WriteLine();
}
}
```

我们使用 `Enqueue` 方法将项目添加到 `Queue`，然后使用 for 循环遍历项目，并借助 `DisplayValues` 方法显示它们。

### SortedList

`SortedList` 的快速示例如下：

```
using System;
using System.Collections;
public class SortedList_Ex {
public static void Main() {
SortedList sList = new SortedList(); //Create and initialize a new SortedList.
sList.Add("Third", "Summer");
sList.Add("First", "Autumn");
sList.Add("Fourth", "Winter");
sList.Add("Second", "Spring");
DisplayValues(sList);
}
public static void DisplayValues(SortedList tmpList) {
for ( int i = 0; i < tmpList.Count; i++ ) {
Console.WriteLine( "\t{0}:\t{1}", tmpList.GetKey(i), tmpList.GetByIndex(i) );
}
Console.ReadLine();
}
}
```

我们在这里做的是设置列表的键和值，因为这是一个排序列表；结果将如下所示：

- Summer
- Winter
- Spring
- Summer

### Stack

栈是后进先出列表，类似于一叠书。以下是如何在其中存储信息的小示例：

```
using System;
using System.Collections;
public class Stack_Ex {
public static void Main() {
Stack sStack = new Stack(); //Create and initialize a new Stack.
sStack.Push("Summer");
sStack.Push("Autumn");
sStack.Push("Winter");
sStack.Push("Spring");
DisplayValues(sStack);
}
public static void DisplayValues(IEnumerable tmpCollection) {
foreach (Object obj in tmpCollection)
Console.Write( " {0}", obj );
Console.ReadLine();
}
}
```

在存储并遍历栈中的项目后，**Console** 将显示结果。**Console** 将按以下顺序显示项目：

- Spring
- Winter
- Autumn
- Summer

本课末尾的 *参考文献* 部分为所有其他集合类型提供了更多见解。

### 何时选择哪种集合类型

为正确目的使用集合对性能至关重要。在本主题中，我们将快速探讨哪种集合类型适用于

