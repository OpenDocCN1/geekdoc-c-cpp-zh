

属性，然后列表被反转以根据 **Deflection** 属性的值以数字降序显示数据。

12. 按 Enter 键两次以返回 Visual Studio。

## 实验室回顾

### 复习问题

1. 在实验中，你实现了 **IList<T>** 接口。在自定义类中，什么情况下会使用 **IList<T>** 接口？
2. 在实验中，你公开了第二个枚举器以按逆序遍历集合。迭代器如何使你能够用最少的代码实现枚举器？

## 模块回顾与要点

- 复习问题
- 最佳实践

### 复习问题

1. 开发自定义集合类有哪些优势？
2. 你希望确保自定义集合类可以使用 foreach 语句进行枚举，并且需要为你的类型支持集合初始化器。你将采取哪些步骤来实现这一点？
3. 你开发一个自定义集合类。使用你的类的应用程序需要以多种不同的方式遍历存储在集合类中的数据，并以不同的顺序获取数据。你将如何在自定义集合类中实现此功能，以及你将如何为遍历集合类中的数据提供默认顺序？

### 与开发自定义集合类相关的最佳实践

根据你自己的工作情况，补充或修改以下最佳实践：

- 实现适当的接口，以确保你的类与 C# 中的标准集合处理构造兼容。
- 开发自定义集合类时，始终优先使用泛型接口而非非泛型接口。

### 与实现枚举器相关的最佳实践

根据你自己的工作情况，补充或修改以下最佳实践：

- 实现 IEnumerable<T> 接口，为你的类型定义默认枚举器。
- 通过在自定义集合类中使用属性或方法来公开其他枚举器。
- 使用迭代器实现枚举器，以最大限度地减少代码中出错的可能性。

## 模块 14

### 使用 LINQ 查询数据

内容：

- 课程 1：使用 LINQ 扩展方法和查询运算符 14-3
- 课程 2：构建动态 LINQ 查询和表达式 14-28
- 实验：使用 LINQ 查询数据 14-47

### 模块概述

- 使用 LINQ 扩展方法和查询运算符
- 构建动态 LINQ 查询和表达式

本模块向你介绍语言集成查询 (LINQ) 查询，并说明如何在 Microsoft® .NET Framework 应用程序中使用它们来处理数据。本模块还说明静态 LINQ 查询与动态 LINQ 查询之间的区别，并描述如何使用动态 LINQ 创建在运行时构建的高度灵活的查询。

### 目标

完成本模块后，你将能够：

- 描述如何使用 LINQ 扩展方法和查询运算符。
- 描述如何构建动态 LINQ 查询和表达式。

### 课程 1：使用 LINQ 扩展方法和查询运算符

- LINQ 的用途是什么？
- 查询数据并构建结果集
- 筛选数据
- 排序数据
- 分组数据并执行聚合计算
- 连接来自不同数据集的数据
- 使用 C# LINQ 查询运算符
- 查询的延迟求值和提前求值

本课程向你介绍 .NET Framework 的 LINQ 功能。通过使用 LINQ，你可以将应用程序用于查询数据的机制从应用程序代码中抽象出来。本课程将向你介绍一些基本概念和功能，这些概念和功能将使你能够在应用程序中使用 LINQ。

### 目标

完成本课程后，你将能够：

- 描述 LINQ 的用途。
- 描述如何使用 Select 扩展方法查询数据并构建可枚举结果。
- 描述如何使用 Where 扩展方法筛选数据。
- 描述如何对数据进行排序。
- 描述如何对数据进行分组并执行聚合计算。
- 描述如何连接来自不同数据集的数据。
- 描述 LINQ 运算符如何映射到 LINQ 扩展方法。
- 描述 LINQ 如何使用延迟求值，并描述如何强制对 LINQ 查询进行提前求值。

### LINQ 的用途是什么？

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_330_0.png)

### 关键点

大多数应用程序都会执行某种数据处理。这种处理可能很简单；例如，应用程序可能会从文件中检索应用程序配置设置列表。但是，它也可能很复杂；例如，应用程序可能会对关系数据库中的 500 万条记录执行批量更新。历史上，执行此类操作的逻辑与应用程序的架构和数据结构紧密耦合。这意味着，如果数据结构发生变化，你可能还需要对处理此数据的数据处理逻辑进行相当大的更改。

但是，在生成 .NET Framework 应用程序时，你可以利用 LINQ。LINQ 通过提供从应用程序代码中抽象查询数据所需机制的功能，简化了数据处理逻辑的开发。

LINQ 使用与用于查询关系数据库的结构化查询语言 (SQL) 语句类似的语法。通过使用 LINQ，你提供应用程序应检索的数据的高级描述，但不需要指示如何检索数据。LINQ 提供程序会获取此描述并为你生成相应的代码。

LINQ 提供程序是实现必要接口以向你的代码公开查询功能的组件。每个 LINQ 提供程序都针对特定类型的数据源进行了定制。以下列表突出显示了一些可用的 LINQ 提供程序：

- LINQ to XML
- LINQ to Objects
- LINQ to Entities
- LINQ to SQL
- LINQ to DataSets
- LINQ to SystemSearch

注意：你还可以通过创建自己的提供程序来扩展 LINQ。创建自定义提供程序超出了本课程的范围。

问题：简要总结 LINQ 的用途。

### 补充阅读

有关 LINQ 的更多信息，请参阅 http://go.microsoft.com/fwlink/?LinkId=192977 处的语言集成查询 (LINQ) 页面。

### 查询数据并构建结果集

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_332_0.png)

### 关键点

LINQ 提供各种功能，使你能够查询数据并构建内存中数据集。LINQ 通过 System.Linq 命名空间中存在的一系列扩展方法公开这些功能。

注意：本主题侧重于如何通过 System.Linq 命名空间中类型定义的扩展方法使用 LINQ 功能。替代方法是使用 LINQ 运算符，本课程稍后将介绍。

LINQ 中最基本的功能之一是能够从集合中投影数据。例如，你可能有一个 Customer 对象列表，并且可能希望派生一个仅包含每个客户姓氏的第二个列表。你可以使用 foreach 语句遍历整个集合并提取所需数据，如以下代码示例所示。

```
IEnumerable<Customer> customers = new[]
{
    new Customer{ FirstName = "Luka", LastName="Abrus", Age = 41},
    new Customer{ FirstName = "Syed", LastName="Abbas", Age = 23},
    new Customer{ FirstName = "Keith", LastName="Harris", Age = 59},
    new Customer{ FirstName = "David", LastName="Pelton", Age = 25},
    new Customer{ FirstName = "John", LastName="Peoples", Age = 37},
    new Customer{ FirstName = "Toni", LastName="Poe", Age = 29},
    new Customer{ FirstName = "Jeff", LastName="Price", Age = 74}
};
```

```
List<string> customerLastNames = new List<string>();
foreach (Customer customer in customers)
{
    customerLastNames.Add(customer.LastName);
}
```

一个更简单、更直观的解决方案是使用 LINQ 提供的 Select 扩展方法。

### 使用 Select 扩展方法

Select 扩展方法可用于任何实现泛型 IQueryable<T> 或 IEnumerable<T> 接口的可枚举集合类。Select 方法的最简单形式采用一个泛型委托，用于标识要投影的数据。实现此委托的最简单方法是使用 Lambda 表达式。以下代码示例演示了如何使用 Select 扩展方法从 Customer 对象数组中派生姓氏列表。

```
IEnumerable<string> customerLastNames =
    customers.Select(cust => cust.LastName);
```

Select 方法返回的值是对可枚举集合的引用。你可以遍历此集合以获取和处理数据。以下代码示例遍历前一次 Select 方法调用返回的集合，然后显示结果。

```
foreach (string name in customerLastNames)
{
    Console.WriteLine(name);
}
```

