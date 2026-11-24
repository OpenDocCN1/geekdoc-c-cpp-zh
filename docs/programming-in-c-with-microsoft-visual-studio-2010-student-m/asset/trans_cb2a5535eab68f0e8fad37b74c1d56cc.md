


## default 关键字

初始化类型的成员始终是良好的做法，在定义泛型类型时也是如此。你通常通过提供一个或多个构造函数来实现这一点。但是，如果你想根据类型参数将成员初始化为默认值，则不总是容易指定该默认值应该是什么。C# 提供了 **default** 关键字，你可以使用它来解决此问题，如以下代码示例所示。

```
class PrintableCollection<TItem>
{
    TItem[] data;
    int index;
    TItem tempData;
    ...

    public PrintableCollection()
    {
        this.tempData = default(TItem);
        ...
    }
    ...
}
```

**注意：** 不要在托管类型的构造函数名称中包含类型参数。

default 关键字为指定为类型参数的类型生成有意义的默认值。当编译器为泛型类型生成代码时，它会将默认构造替换为取决于成员具体类型的默认值。对于引用类型，默认值将为 null；对于数值类型，默认值将为零。对于结构，default 关键字将根据成员是值类型还是引用类型，将结构的每个成员初始化为零或 null。

**问题：** 当你不知道类型且无法确定该类型是否公开构造函数时，如何实例化变量？

## 向泛型类型添加约束

| 约束 | 说明 |
|---|---|
| where T : struct | 类型参数必须是值类型 |
| where T : class | 类型参数必须是引用类型 |
| where T : new() | 类型参数必须具有公共无参构造函数 |
| where T : <基类名称> | 类型参数必须是指定的基类，或从中派生 |
| where T : <接口名称> | 类型参数必须是指定的接口，或实现该接口 |
| where T : U | 为 T 提供的类型参数必须是为 U 提供的参数，或从中派生 |

### 关键点

定义泛型类型时，你可能需要限制可用于类型参数的类型，以确保它们满足某些标准或符合特定要求。例如，如果你定义前一个主题中所示的 PrintableCollection 类，则可以指定该类只能用于实现名为 IPrintable 的接口的类型（该接口定义名为 Print 的方法），从而知道如何格式化和打印自身。

在 C# 中，你可以使用约束来限制可与泛型类及其他类型一起使用的类型。要添加约束，请在类定义后使用 where 关键字。以下代码示例演示了如何指定 PrintableCollection 类型的类型参数必须实现 IPrintable 接口。

```
class PrintableCollection<TItem> where TItem : IPrintable
{
    TItem[] data;
    ...
    public void PrintItems()
    {
    foreach (TItem item in data)
    {
        item.Print(); // item implements IPrintable, so it is safe
        // to call the Print method.
    }
    }
}
```

你可以为定义的每个类型参数添加一个 `where` 子句，并且可以对每个类型使用多个约束。通过用逗号分隔每个约束来定义多个约束，就像类实现多个接口一样。

下表总结了可用于约束泛型类型的子句。

| 约束 | 说明 |
| :--- | :--- |
| where T : struct | 类型参数必须是值类型。可以指定除 Nullable 以外的任何值类型。 |
| where T : class | 类型参数必须是引用类型；这也适用于任何类、接口、委托或数组类型。 |
| where T : new() | 类型参数必须具有公共无参数构造函数。与其他约束一起使用时，new() 约束必须指定在最后。 |
| where T : <基类名称> | 类型参数必须是指定的基类，或从中派生。 |
| where T : <接口名称> | 类型参数必须是指定的接口，或实现该接口。可以指定多个接口约束。约束接口也可以是泛型的。 |
| where T : U | 为 T 提供的类型参数必须是为 U 提供的参数，或从中派生。这称为裸类型约束。 |

以下代码示例演示了如何约束两个类型参数。`T` 类型参数必须实现 `IComparable` 和 `IDisposable` 接口。`Y` 类型参数必须直接或间接从 `T` 派生（或与 `T` 相同），并提供默认构造函数。

```
class MyClass<T>
    where T : IComparable, IDisposable
    where Y : T, new()
{
}
```

**问题：** 如何确保在创建泛型类的实例时，为类型参数使用引用类型？

### 其他阅读材料

有关约束的详细信息，请参阅 [类型参数上的约束（C# 编程指南）](http://go.microsoft.com/fwlink/?LinkId=192966) 页面。

## 演示：定义泛型类型

在此演示中，你将了解如何：

- 定义泛型类型
- 在简单应用程序中使用泛型类型

### 关键点

在此演示中，你将了解如何：

- 定义泛型类型。
- 在简单应用程序中使用泛型类型。

### 演示步骤

- 1. 启动 Visual Studio。
- 2. 打开 Module 12、Demo2 入门解决方案。
- 3. 打开 Printer.cs 文件，然后查看 Printer 类。

Printer 类是一个泛型类，接受名为 DocumentType 的单个类型参数。该类的目的是表示能够打印特定类型文档的打印机。

- 4. 取消注释创建名为 `printQueue` 的新 `Queue<>` 对象的代码，使用 `DocumentType` 类型指定 `Queue` 对象的类型。此集合类以先进先出 (FIFO) 方式存储项目。

- 5. 取消注释 `AddDocumentToQueue` 方法。此方法使用泛型类型参数定义可用作参数的类型。

- 6. 取消注释 `PrintDocuments` 方法。此方法从队列中移除项目，并对每个项目调用 `Print` 方法。

- 7. 打开 Program.cs 文件，然后查看 Program 类。

**Program** 类当前创建三个 **Report** 对象和三个 **ReferenceGuide** 对象。**Report** 和 **ReferenceGuide** 类都实现 **IPrintable** 接口，但除此之外没有任何关联。

- 8. 取消注释指定 **Report** 类型创建 **Printer** 类新实例并将三个报表添加到打印队列的代码。

- 9. 取消注释在 **reportPrinter** 对象上调用 **PrintDocuments** 方法的代码。这将调用 **Printer** 类中的方法并从打印队列中移除每个项目。

- 10. 取消注释指定 **ReferenceGuide** 类型创建 **Printer** 类新实例并将三个参考指南添加到打印队列的代码。

- 11. 取消注释在 **referenceGuidePrinter** 对象上调用 **PrintDocuments** 方法的代码。这将调用 **Printer** 类中的方法并从打印队列中移除每个项目。

- 12. 运行应用程序。
- 13. 关闭应用程序。
- 14. 关闭 Visual Studio。

**问题：** 当你尝试在调用使用泛型类型的方法时使用错误的类型，会发生什么情况？
