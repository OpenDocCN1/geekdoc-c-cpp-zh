

## 摘要

在本章中，你了解了如何使用集合类实现 IEnumerable<T> 和 IEnumerator<T> 接口，以使应用程序能够遍历集合中的项。你还了解了如何使用迭代器实现枚举器。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行，并转到第 20 章，“解耦应用程序逻辑和处理事件”。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果出现保存对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行此操作 |
| :--- | :--- |
| 使集合类可枚举，从而支持 foreach 构造 | 实现 IEnumerable 接口并提供返回 IEnumerator 对象的 GetEnumerator 方法。例如：
public class Tree<TItem> : IEnumerable<TItem>
{
    ...
    IEnumerator<TItem> GetEnumerator()
    {
        ...
    }
} |
| 不使用迭代器实现枚举器 | 定义实现 IEnumerator 接口并提供 Current 属性和 MoveNext 方法（以及可选的 Reset 方法）的枚举器类。例如：
public class TreeEnumerator<TItem> : IEnumerator<TItem>
{
    ...
    Item Current
    {
        get
        {
            ...
        }
    }
    bool MoveNext()
    {
        ...
    }
} |
| 使用迭代器定义枚举器 | 实现枚举器以指示应返回哪些项（使用 yield 语句）以及以什么顺序返回。例如：
IEnumerator<TItem> GetEnumerator()
{
    for (...)
    {
        yield return ...
    }
} |

## 解耦应用程序逻辑和处理事件

完成本章后，你将能够：

- 声明委托类型以创建方法签名的抽象，并通过委托调用方法。
- 定义 lambda 表达式以指定委托要执行的代码。
- 使用事件启用通知。
- 了解 Windows 用户界面如何利用事件处理用户交互。
- 使用委托处理事件。

本书中的许多示例和练习都非常强调仔细定义类和结构以强制实施封装。这样一来，这些类型中方法的实现可以更改，而不会过度影响使用它们的应用程序。然而，有时不可能或不希望封装类型的全部功能。例如，类中方法的逻辑可能取决于哪个组件或应用程序调用该方法，而该组件或应用程序可能需要在其操作中执行一些特定于应用程序或组件的处理。但是，在构建此类类并实现其方法时，你可能不知道哪些应用程序和组件会使用它，并且需要避免在代码中引入可能限制类使用的依赖项。委托提供了理想的解决方案，使你能够完全将方法中的应用程序逻辑与调用它们的应用程序解耦。

C# 中的事件支持相关场景。你在本书练习中编写的大部分代码都假设语句按顺序执行。虽然这是最常见的情况，但你会发现有时需要中断正常的执行流程来执行另一项更重要的任务。完成该任务后，程序可以从中断处继续执行。

这种程序风格的经典示例是你在图形应用程序练习中一直在使用的通用 Windows 平台 (UWP) 窗体。窗体显示按钮和框等控件。当你单击按钮或在框中键入文本时，你期望窗体立即响应——这意味着应用程序必须暂时停止当前操作来处理你的输入。这种操作模式不仅适用于图形用户界面 (GUI)，也适用于任何必须紧急执行操作的应用程序——例如，如果核电站反应堆过热，则关闭反应堆。

为了处理这种类型的处理，运行时必须提供两件事：指示发生紧急情况的方法，以及在紧急事件发生时应运行的代码的指定方式。事件与委托结合，为你提供了可以用来实现遵循此方法的系统的基础结构。

## 理解委托

委托是对方法的引用。委托之所以得名，是因为它们在被调用时会将处理“委托”给引用的方法。委托是一个非常简单的概念，但具有极其强大的含义。让我来解释一下。

通常，当你编写调用方法的语句时，你会指定方法的名称（以及可能属于该方法的对象或结构）。从你的代码中可以清楚地看出你正在运行哪个方法以及何时运行它。请看下面调用 Processor 对象的 performCalculation 方法的简单示例（此方法的作用或 Processor 类的定义方式与此讨论无关）：

```
Processor p = new Processor();
p.performCalculation();
```

你可以将对方法的引用分配给委托，就像将 int 值分配给 int 变量一样。下一个示例创建一个名为 performCalculationDelegate 的委托，它引用 Processor 对象的 performCalculation 方法。我故意省略了声明委托的语句中的一些元素，因为理解概念比担心语法更重要。（你很快就会看到完整的语法。）

```
Processor p = new Processor();
delegate ... performCalculationDelegate ...;
performCalculationDelegate = p.performCalculation;
```

请记住，将方法引用分配给委托的语句不会在那个点运行该方法；方法名称后面没有括号，并且你不指定任何参数（如果方法接受参数的话）。这只是一个赋值语句。

将 Processor 对象的 performCalculation 方法的引用存储在委托中后，应用程序随后可以通过委托调用该方法，如下所示：

```
performCalculationDelegate();
```

这看起来像普通的方法调用。如果你不知道其他情况，看起来你可能实际上正在运行名为 performCalculationDelegate 的方法。但是，公共语言运行时 (CLR) 知道这是一个委托，因此它会检索委托引用的方法并运行它，而不是运行委托本身。稍后，你可以更改委托引用的方法，因此调用委托的语句每次执行时可能实际上会运行不同的方法。此外，委托一次可以引用多个方法（可以将其视为方法引用的集合）。当你调用委托时，它引用的所有方法都将运行。

注意 如果你熟悉 C++，委托类似于函数指针。但是，与函数指针不同，委托是完全类型安全的。你可以使委托仅引用与委托签名匹配的方法，并且不能调用不引用有效方法的委托。

## .NET 类库中的委托示例

Microsoft .NET 类库为其许多类型大量使用委托。两个示例在第 18 章“使用集合”中：List<T> 类的查找方法和存在方法。如你可能记得，这些方法搜索 List<T> 集合，要么返回匹配项，要么测试匹配项的存在。当 List<T> 类的设计者实现它时，他们完全不知道你的应用程序代码中什么实际上构成匹配，因此他们让你通过以谓词形式提供自己的代码来定义该匹配。谓词实际上只是一个恰好返回布尔值的委托。

以下代码应该帮助你回忆如何使用查找方法（以粗体显示）：

```
struct Person
{
    public int ID { get; set; }
    public string Name { get; set; }
    public int Age { get; set; }
}

List<Person> personnel = new List<Person>()
{
    new Person() { ID = 1, Name = "John", Age = 53 },
    new Person() { ID = 2, Name = "Sid", Age = 28 },
    new Person() { ID = 3, Name = "Fred", Age = 34 },
    new Person() { ID = 4, Name = "Paul", Age = 22 }
};

...

// Find the member of the List that has an ID of 3
Person match = personnel.Find(p => p.ID == 3);
```

List<T> 类公开的其他使用委托执行其操作的方法示例包括 Average、Max、Min、Count 和 Sum。这些方法将 Func 委托作为参数。Func 委托引用返回值（函数）的方法。在以下示例中，Average 方法用于计算 personnel 集合中项的平均年龄（Func<T> 委托只是返回集合中每个项的 Age 字段中的值），Max 方法用于确定 ID 最高的项，Count 方法计算 Age 值在 30 到 39 之间（包含）的项数。

```
double averageAge = personnel.Average(p => p.Age);
Console.WriteLine($"Average age is {averageAge}");
...
```

