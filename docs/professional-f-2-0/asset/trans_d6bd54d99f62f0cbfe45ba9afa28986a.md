

此外，第四种子句类型是通配符模式，用于不需要异常实例且 F# 程序员希望有“捕获-all”情况的场景。通配符模式由 _ 字符给出。

请注意，如前例所示，try...with 构造是一个表达式，因此会产生一个值。这意味着，与前面描述的 if 构造类似，try...with 的各个“分支”都必须产生类型兼容的值；在前面的例子中，try 块的主体和每个 with 子句都返回一个字符串（然后作为整个表达式的结果返回）。

## try...finally

try...finally 异常处理形式与 try...with 类似，区别在于 finally 子句未指定异常实例，因为无论受保护块如何退出，它都会执行。请注意，与其姐妹语言 C# 类似，如果从受保护块内抛出异常，finally 子句不会处理该异常，而只是执行，然后允许异常继续向上传播到调用栈。

```
let results =
    try
        12 / 0
    finally
        System.Console.WriteLine("In finally block")
```

同样，与 try...with 形式一样，try...finally 形式是一个表达式，意味着它会产生返回值；但是，因为 finally 子句本身不是实际结果，而只是提供清理的一种方式，从 finally 子句“返回”值不会对代码产生任何影响。换句话说，前面示例的这个版本

```
let results =
    try
        12 / 0
    finally
        System.Console.WriteLine("In finally block")
        5
```

不会产生值 5，但仍会将异常传播到更高的栈帧，因为异常尚未被捕获。

还可以使用 rethrow 重新抛出在 catch 块中抛出并捕获的异常。

与所有 .NET 语言一样，重新抛出异常会导致运行时立即开始在当前栈帧之上查找 catch 处理程序——抛出的异常和重新抛出的异常之间没有区别。

## 引发和抛出异常

在 F# 中引发异常是通过 raise 完成的，如下所示：

```
try
    raise (new System.Exception("I don't wanna!"))
finally
    System.Console.WriteLine("In finally block")
```

在 F# 中引发异常的行为实际上与在 C# 中使用 `throw` 或在 Visual Basic 中使用 `Throw` 相同，即构造一个 `exception` 实例（捕获当时线程堆栈的快照），并立即开始退出栈帧以查找合适的异常处理程序。

## 定义新异常类型

尽管 .NET 异常类型的全部范围都可供 F# 程序员引发，但一般来说，抛出一个不特定于该库的异常类型被视为不良做法；换句话说，在设计新组件时，F# 程序员应小心定义特定于该组件的异常类型，以便捕获异常的程序员可以区分不同组件抛出的异常并相应处理。

F# 提供了两种定义新异常类型的机制：一种与其余 .NET 生态系统提供最大兼容性，另一种只需微小工作量。第一种是以类似 C# 或 Visual Basic 的方式定义新类类型，在第 8 章中有更详细讨论：只需创建一个直接或间接从 System.Exception 派生的新类。

第二种涉及 F# `exception` 关键字，在最简单的情况下，定义一个继承自 F# 基异常类 `exn` 的异常类型：

```
exception MyException
```

以这种方式定义的 `MyException` 类型定义了一个新的 .NET 类类型，如果用 C# 编写，则如下所示：

```
public class MyExceptionException : Exception
{
    public MyExceptionException() { ... }
    public int CompareTo(Exception ex) { ... }
    public int CompareTo(object o) { ... }
    public bool Equals(Exception ex) { ... }
    public bool Equals(object o) { ... }
    public int GetHashCode() { ... }
    public int GetStructuralHashCode() { ... }
}
```

请注意类名——F# 编译器已悄悄将后缀 `Exception` 追加到在 F# 中定义的异常类型名称，因为这是 .NET 约定，所有异常类型名称都应如此命名。在 F# 内部，这没有影响，但从其他语言调用 F# 代码时，需要考虑这一点。

## 摘要

F# 的控制处理原语大部分与其他语言的控制原语相同，区别在于函数（在第 13 节中描述）通常会介入，接管 C# 和 Visual Basic 程序员习惯使用其他语言构造来处理的某些流程控制行为。例如，大部分命令式循环（while/do 和简单的 `for` 表达式）将改为使用递归和模式匹配来编写。F# 中的大部分流程控制构造可以完全使用模式匹配构造来重写，如在第 6 节中更详细讨论。

## 复合类型

### 本章内容

- 理解选项类型
- 使用元组
- 使用数组、列表和序列
- 创建和使用映射和集合

与许多其他 .NET 语言一样，F# 不仅提供一组用于描述数据基本原子（字符串、整数等）的原始类型，还提供一组用于将这些原子聚合为更大结构的类型。这些 _复合类型_ 也内置于语言中，在某些情况下直接镜像 .NET 基类库或 CLR 中的功能。

在许多情况下，F# 开发者会发现，这些复合类型可以用于其他语言开发者通常需要创建完整类类型的场景。例如，与许多函数式语言一样，F# 开发者可以发现，一组函数加上一个元组类型实例或列表实例就足以模拟问题领域，而无需创建独立类来表示数据。F# 库的大部分正是以这种方式构建的，封装在模块中（有关词法作用域，请参见第 11 章）。

### 选项类型

最容易理解的复合类型是 _选项类型_，它本质上是一种或/或类型，在某些方面类似于布尔数据类型，但目的和用途完全不同。

选项与布尔值类似，因为给定选项只有两个可接受值：_None_，表示没有值；_Some_，表示有值。如上述描述所容易推断，选项被用作对象导向语言传统上用于区分“无”和“有”的 null 检查的替代方案：

```
let nothing : string option = None
let something : string option = Some("Ted Neward")
System.Console.WriteLine("nothing = {0}", nothing)
System.Console.WriteLine("something = {0}", something.Value)
```

如这里所示，选项与另一种类型绑定，即作为 Some 值一部分“携带”的实际类型，在此例中为字符串。（Option 类型是泛型类型，.NET 开发者应该很熟悉，F# 中的泛型在第 10 章讨论。）F# 允许我们用两种不同方式指定选项类型：一种使用 T option 语法（如这里所示），另一种使用更类似 .NET/BCL 的语法，这对 C# 开发者来说可能更熟悉：

```
let nothing : Option<string> = None
let something : Option<string> = Some("Ted Neward")
System.Console.WriteLine("nothing = {0}", nothing)
System.Console.WriteLine("something = {0}", something.Value)
```

需要注意的是，这两种语法完全等价，生成完全相同的 IL；前者受函数式语言程序员青睐，但后者对面向对象开发者可能更舒适，直到函数式风格变得更直观。（我们在本章后面查看列表声明时会看到类似的语法。）

选项类型旨在作为一种简单类型，用于区分（如其名称所示）“一些”数据和“无”数据。从实际角度看，Option 充当一种措施，避免开发者需要担心 null 对象值，以及在忘记在解引用可能为 null 的值之前测试 null 时不可避免地抛出 NullReferenceException。因为 None 与其他任何对象一样是一个对象实例，“None 完全可以作为比较和方法调用的目标：

```
let possibleValue =
    if (System.DateTime.Now.Millisecond % 2) = 0 then
        None
    else
        Some("Have a happy day!")
    if possibleValue.IsSome then
        System.Console.WriteLine("Ah, we got a good value. Good!")
        System.Console.WriteLine(possibleValue.Value)
```

这使得使用 Option 远优于使用 null，并在很大程度上消除了运行时抛出异常的一个重要来源。（将此视为一条规范性建议：将 Option 优先于 null 作为指示缺少数据或响应的返回类型。）

如前面的代码所示，测试选项值的 Some-ness 可以有几种不同的方法。Option 类型上直接定义了几个属性，例如已经显示的 IsSome 属性，如果底层 Option 是某个值的 Some，则返回 true，就像 IsNone 在底层 Option 实例设置为 None 时返回 true 一样。访问 Some 的值是通过 Value 属性完成的，但需要注意的是，对于 None，Value 将返回 null，因此仅在 IsSome 为 true 时才访问它。

从技术上讲，这并不正确——None 值在底层实际上是 null（出于优化原因），但许多 F# API 专门编写为静默处理 null-ness。这赋予了 None 是“真实”对象值的概念。

