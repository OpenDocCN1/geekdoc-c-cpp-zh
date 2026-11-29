

- 声明每个集合类型功能的集合接口
- 实现类
- 遍历集合的枚举器（这些类似于 C++ 和 Java 等语言中的迭代器）

## 集合命名空间

.NET Framework 提供了多个专门用于集合的命名空间：

- **System.Collections** 包含存储对象的集合——类似于我们在第 19 章中定义的数据结构。此类集合可以同时存储多种不同类型的对象，因为所有 C# 类型都直接或间接派生自 object。你可能会在 C# 2.0（2005 年）引入泛型之前的旧版 C# 代码中遇到此命名空间的类，例如 ArrayList、Stack 和 Hashtable。旧版代码使用较旧的编程技术——可能包括编程语言不再支持或已被新功能取代的语言和库特性。

- **System.Collections.Generic** 包含泛型集合，例如 List<T>（第 9.4 节）和 Dictionary<K, V>（第 17.9 节）类，它们存储在创建集合时指定的类型的对象。你应该使用泛型集合——而不是基于对象的旧版集合——以利用集合处理代码的编译时类型检查。

- **System.Collections.Concurrent** 包含所谓的线程安全泛型集合，用于多线程应用程序。

- **System.Collections.Specialized** 包含针对特定场景优化的集合，例如操作位集合。

## 委托和 Lambda 表达式

在第 14.3.3 节中，我们介绍了委托的概念——一个持有方法引用的对象。委托使应用能够将方法作为数据存储，并将方法作为参数传递给另一个方法。在事件处理中，委托存储事件处理程序方法的引用，当用户与 GUI 控件交互时将调用该方法。在本章中，我们将更详细地讨论委托，并介绍 Lambda 表达式，它允许你定义可与委托一起使用的匿名方法。在这里，我们将重点介绍使用 Lambda 将方法引用传递给指定委托参数的方法。

## 函数式编程简介

到目前为止，我们已经演示了三种编程范式：

- 结构化编程（也称为过程式编程）
- 面向对象编程
- 泛型编程（我们将在本章中继续讨论）。

第 21.10–21.11 节定义并介绍了函数式编程，展示了如何将其与 LINQ to Objects 一起使用，以编写比使用其他技术编写的程序更简洁、更少错误的代码。在第 21.12 节中，只需一个额外的方法调用，我们将演示 PLINQ（并行 LINQ）如何在多核系统上显著提高 LINQ to Objects 的性能。在练习中，我们还将要求你重新审视早期的示例，并使用函数式编程技术实现它们。

## 21.2 集合概述

.NET Framework 中的所有集合类都实现了声明对各种集合类型执行操作的集合接口的某些组合。图 21.1 列出了命名空间 System.Collections.Generic 中的一些集合接口，这些接口在 System.Collections 中也有旧版基于对象的类似物。许多集合类实现了这些接口。你也可以提供针对自身要求的实现。

| 接口 | 描述 |
| :--- | :--- |
| `IEnumerable<T>` | 可枚举的对象——例如，foreach 循环可以遍历此类对象的元素。此接口包含一个方法 `GetEnumerator`，它返回一个 `IEnumerator<T>` 对象，（如你将在第 21.3 节中看到）可以手动用于遍历集合。实际上，foreach 在幕后使用集合的 `IEnumerable<T>` 对象。`ICollection<T>` 扩展 `IEnumerable<T>`，因此所有集合类都直接或间接实现 `IEnumerable<T>`。 |
| `ICollection<T>` | 接口 `IList<T>` 和 `IDictionary<K, V>` 继承自该接口。包含 `Count` 属性以确定集合的大小，`CopyTo` 方法用于将集合内容复制到传统数组，以及 `IsReadOnly` 属性。 |
| `IList<T>` | 可像数组一样操作的有序集合。提供 `[]` 运算符（称为索引器）用于通过 `int` 索引访问元素。还具有用于搜索和修改集合的方法，包括 `Add`、`Remove`、`Contains` 和 `IndexOf`。 |
| `IDictionary<K, V>` | 由类型 `K` 的任意“键”对象索引的值集合。提供索引器（`[]`）用于按键访问元素，以及用于修改集合的方法（例如，`Add`、`Remove`）。`IDictionary<K, V>` 属性 `Keys` 包含所有键，属性 `Values` 包含所有存储的值。 |

图 21.1 | 一些常见的泛型集合接口。

## 命名空间 System.Collections.Generic

使用 System.Collections.Generic 命名空间的集合，你可以指定将存储在集合中的精确类型。与基于对象的旧版集合相比，这提供了两个关键优势：

- 编译时类型检查确保你在集合中使用适当的类型，否则编译器会发出错误消息。
- 从泛型集合中检索的任何项都将具有正确的类型。使用基于对象的集合时，检索的任何项都作为对象返回。然后，你必须显式将对象转换为程序操作的类型。如果引用的对象没有适当的类型，这可能会在执行时导致 InvalidCastException。

泛型集合特别适用于存储值类型，因为它们消除了基于对象的旧版集合所需的装箱和拆箱开销。

在本章中，我们将继续讨论数据结构和集合，介绍其他内置数组功能，以及泛型 SortedDictionary 和 LinkedList 类。命名空间 System.Collections.Generic 提供了许多其他数据结构，包括 Stack<T>、Queue<T> 和 SortedList<K, V>（按键排序并可按键或索引访问的键值对集合）。图 21.2 概述了许多集合类——要查看完整列表，请访问

https://msdn.microsoft.com/library/system.collections.generic

集合类具有由其实现的接口指定的许多共同功能。一旦你知道如何使用几个集合（例如 List、Dictionary、LinkedList 和 SortedDictionary），你就可以通过其在线文档（包含示例代码）来了解如何使用其他集合。

| 类 | 实现的接口 | 描述 |
| :--- | :--- | :--- |
| **System 命名空间** | | |
| Array | IList | 所有常规数组的基类。参见第 21.3 节。 |
| **System.Collections.Generic 命名空间** | | |
| Dictionary<K, V> | IDictionary<K, V> | 泛型无序键值对集合，可按键快速访问。参见第 17.9.2 节。 |
| LinkedList<T> | ICollection<T> | 泛型双向链表。参见第 21.5 节。 |
| List<T> | IList<T> | 泛型基于数组的列表。参见第 9.4 节。 |
| Queue<T> | ICollection<T> | 泛型先进先出（FIFO）集合。有关队列的信息，请参见第 19.6 节。 |
| SortedDictionary<K, V> | IDictionary<K, V> | 按键在二叉树中对数据进行排序的字典。参见第 21.4 节。 |
| SortedList<K, V> | IDictionary<K, V> | 类似于 SortedDictionary，但内部使用数组。如果数据已存在且在插入集合之前已排序，则在 SortedList 中插入比在 SortedDictionary 中插入更快。如果数据未排序，则在 SortedDictionary 中插入更快。 |
| Stack<T> | ICollection<T> | 泛型后进先出（LIFO）集合。有关堆栈的信息，请参见第 19.5 节。 |
| **System.Collections 命名空间的旧版集合** | | |
| ArrayList | IList | 模拟常规数组，但会根据需要增长或缩小以容纳元素数量。 |

