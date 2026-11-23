

![](img/9fdff676649c44eb6299d9627f96c2c3_289_0.png)

图 9-3

## 摘要

使用 .NET Framework 时，你可用的数据类型有很多。在你的应用程序中（尤其是专注于提交和检索数据的应用程序），最常用的类型之一是字符串数据类型。字符串的重要性正是本书有一整章专门介绍如何在应用程序中使用和操作字符串数据类型的原因。

过去，使用字符串时，通过连接根据需要对字符串进行拆分和组合是很常见的。使用 .NET Framework，你可以使用 StringBuilder 类以比以前更好的性能完成大量此类任务。

最后，但同样重要，使用正则表达式进行高级字符串操作是搜索和验证字符串的绝佳工具。

## 集合

### 本章内容？

- 了解集合接口和类型
- 使用列表、队列和栈
- 使用链表和排序列表
- 使用字典和集合
- 使用位数组和位向量
- 评估性能

### 本章的 WROX.COM 代码下载

本章的 wrox.com 代码下载位于 http://www.wrox.com/remtitle.cgi?isbn=1118314245 的“下载代码”选项卡中。本章的代码分为以下主要示例：

- 列表示例
- 队列示例
- 链表示例
- 排序列表示例
- 字典示例
- 集合示例
- 可观察集合示例
- 位数组示例
- 管道示例

### 概述

在第 6 章“数组和元组”中，你了解了数组以及 Array 类实现的接口。数组的大小是固定的。如果元素的数量是动态的，你应该使用集合类而不是数组。

List<T> 是一个可与数组相比较的集合类；但还有其他几种集合：队列、栈、链表、字典和集合。其他集合类用于访问集合中元素的 API 部分不同，并且内存中存储项目的内部结构通常也不同。本章介绍了所有这些集合类及其差异（包括性能差异）。

你还可以阅读关于位数组和可从多个线程使用的并发集合的内容。

> NOTE .NET Framework 1.0 版仅包含非泛型集合类，例如 ArrayList 和 Hashtable。CLR 2.0 添加了对泛型的支持并添加了泛型集合类。本章仅关注较新的一组集合类，忽略旧集合类，因为新应用程序不需要它们。

### 集合接口和类型

大多数集合类可以在 System.Collections 和 System.Collections.Generic 命名空间中找到。泛型集合类位于 System.Collections.Generic 命名空间中。针对特定类型专门化的集合类位于 System.Collections.Specialized 命名空间中。线程安全的集合类位于 System.Collections.Concurrent 命名空间中。

当然，分组集合类还有其他方式。集合可以根据集合类实现的接口分为列表、集合和字典。

> NOTE 关于 IEnumerable 和 IEnumerator 接口的详细信息，可在第 6 章中阅读。

下表描述了集合和列表实现的接口。

| INTERFACE | DESCRIPTION |
| :--- | :--- |
| `IEnumerable<T>` | foreach 语句需要 IEnumerable 接口。此接口定义了 GetEnumerator 方法，该方法返回实现 IEnumerator 接口的枚举器。 |
| `ICollection<T>` | 由泛型集合类实现 ICollection<T>。通过它，可以获取集合中的项目数（Count 属性），并将集合复制到数组中（CopyTo 方法）。还可以向集合添加和删除项目（Add、Remove、Clear）。 |
| `IList<T>` | IList<T> 接口用于可按位置访问元素的列表。此接口定义了索引器，以及从特定位置插入或删除项目的方法（Insert、RemoveAt 方法）。IList<T> 派生自 ICollection<T>。 |
| `ISet<T>` | 由集合实现此接口。集合允许将不同集合合并为并集、获取两个集合的交集，以及检查两个集合是否重叠。`ISet<T>` 派生自 `ICollection<T>`。 |
| `IDictionary<TKey, TValue>` | 由带有键和值的泛型集合类实现接口 `IDictionary<TKey, TValue>`。通过此接口，可以访问所有键和值，可以使用键类型的索引器访问项目，并可以添加或删除项目。 |
| `ILookup<TKey, TValue>` | 与 `IDictionary<TKey, TValue>` 接口类似，查找具有键和值。但是，使用查找时，集合可以包含一个键对应的多个值。 |
| `IComparer<T>` | 由比较器实现接口 `IComparer<T>`，并用于使用 `Compare` 方法对集合中的元素进行排序。 |
| `IEqualityComparer<T>` | 由可用于字典键的比较器实现 `IEqualityComparer<T>`。通过此接口，可以比较对象是否相等。自 .NET 4 起，数组和元组也实现了此接口。 |
| `IProducerConsumerCollection<T>` | 接口 `IProducerConsumerCollection<T>` 是 .NET 4 中新增的，用于支持新的线程安全集合类。 |

### 列表

对于动态列表，.NET Framework 提供了泛型类 `List<T>`。此类实现 `IList`、`ICollection`、`IEnumerable`、`IList<T>`、`ICollection<T>` 和 `IEnumerable<T>` 接口。

以下示例使用类 `Racer` 的成员作为要添加到集合的元素，以表示一级方程式赛车手。该类有五个属性：`Id`、`FirstName`、`LastName`、`Country` 和获胜次数。通过类的构造函数，可以传递赛车手的姓名和获胜次数来设置成员。方法 `ToString` 被重写以返回赛车手的姓名。类 `Racer` 还实现了泛型接口 `IComparable<T>` 用于对赛车手元素进行排序，以及 `IFormattable`（代码文件 `ListSamples/Racer.cs`）：

```csharp
[Serializable]
public class Racer : IComparable<Racer>, IFormattable
{
    public int Id { get; private set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Country { get; set; }
    public int Wins { get; set; }

    public Racer(int id, string firstName, string lastName,
        string country)
    {
        this.Id = id;
        this.FirstName = firstName;
        this.LastName = lastName;
        this.Country = country;
        this.Wins = 0;
    }

    public Racer(int id, string firstName, string lastName,
        string country, int wins)
    {
        this.Id = id;
        this.FirstName = firstName;
        this.LastName = lastName;
        this.Country = country;
        this.Wins = wins;
    }

    public override string ToString()
    {
        return String.Format("{0} {1}", FirstName, LastName);
    }

    public string ToString(string format, IFormatProvider formatProvider)
    {
        if (format == null) format = "N";
        switch (format.ToUpper())
        {
            case "N": // name
                return ToString();
            case "F": // first name
                return FirstName;
            case "L": // last name
                return LastName;
            case "W": // Wins
                return String.Format("{0}, Wins: {1}", ToString(), Wins);
            case "C": // Country
                return String.Format("{0}, Country: {1}", ToString(), Country);
            case "A": // All
                return String.Format("{0}, Wins: {1}, Country: {2}", ToString(), Wins, Country);
            default:
                throw new FormatException(String.Format(formatProvider,
                    "Format {0} is not supported", format));
        }
    }

    public string ToString(string format)
    {
        return ToString(format, null);
    }

    public int CompareTo(Racer other)
    {
        if (other == null) return -1;
        int compare = string.Compare(this.LastName, other.LastName);
        if (compare == 0)
            return string.Compare(this.FirstName, other.FirstName);
        return compare;
    }
}
```

### 创建列表

可以通过调用默认构造函数来创建列表对象。使用泛型类 `List<T>` 时，必须在声明中指定列表值的类型。以下代码演示了如何声明带 `int` 的 `List<T>` 和 `Racer` 元素的列表。`ArrayList` 是一个非泛型列表，其元素接受任何 `Object` 类型。

使用默认构造函数会创建一个空列表。一旦向列表中添加元素，列表的容量就会扩展以允许四个元素。如果添加第五个元素，列表的大小将调整为允许八个

