

然而，F# 编译器最终（通过一个警告）揭示了 F# 希望 EntryPoint 使用的惯用方式：在模块级别函数上：

```
type App() =
    member public __.Main(args) =
        System.Console.WriteLine("Hello world!")
        0
```

```
[<EntryPoint>]
let Main(args) =
    let app = new App()
    app.Main(args)
```

或者，App 中的方法也可以是静态的，尽管常见的 .NET 惯用法认为，拥有一个单例 App 对象实例可以是存放单例数据和设置的有用位置。

请注意，F# 编译器将强制要求标记了 EntryPoint 的方法接受一个参数（表示传递给应用程序的命令行参数的字符串数组），并隐式返回 int（应用程序的“退出代码”）。

当然，与所有 .NET 应用程序一样，命令行参数始终可以通过 System.Environment 方法 GetCommandLineArgs() 检索，退出代码可以在终止前通过 System.Environment.ExitCode 属性或 System.Environment.Exit() 方法调用设置，因此不需要显式的 EntryPoint。

## 已弃用

当 System.Obsolete 特性定义在类型、方法、命名空间、模块或其他 F# 元素上时，当代码（无论是 F# 还是其他语言）使用该元素时，可以生成一个警告：

```
open System

type ObsoleteExperiment() =
    [<Obsolete>]
    member __.TestMethod() =
        System.Console.WriteLine("Don't use this!")
```

```
let e = new ObsoleteExperiment()
e.TestMethod()
```

编译时，对 TestMethod() 的调用会生成 F# 编译器的警告：“此构造已弃用。” 因为这是 BCL 级别的特性，更重要的是，其他编译器（例如 C# 或 Visual Basic 编译器）也会遵循该特性并发出类似或相同的警告。

如果被弃用功能的作者愿意，还可以向客户端传递一条消息，说明为什么不应使用此特定构造：

```
type ObsoleteExperiment() =
    [<Obsolete("This method really just sucks")>]
    member e.AnotherMethod() =
        null.ToString()
```

此消息随后会出现在编译器警告中，紧跟在标准的“此构造已弃用”文本之后。

如预期，此特性应仅在代码重构期间使用，以向客户端指示此构造最终可能会被删除（删除时会破坏客户端代码）。实际上，Obsolete 还有一个有趣的副作用：带有 Obsolete 注释的方法不会出现在 Visual Studio IntelliSense 下拉列表中，这是为了尽量减少其在新代码或重构客户端代码中的使用。

## 条件编译

System.Diagnostics.Conditional 特性将代码标记为条件编译，具体取决于编译期间是否指定了编译器定义的字符串（通常是 "DEBUG"，表示 Debug 生成的编译器定义字符串）为“开启”。如果在编译期间不存在该字符串，则对带有 Conditional 注释的方法的调用根本不会发生。

例如，考虑这个类：

```
open System
open System.Diagnostics
type ConditionalDemo(data : string, count : int) =
    [<Conditional("DEBUG")>]
    member c.DumpInternals() =
        Console.WriteLine("(data: {0}, count: {1})",
            data, count)
    override c.ToString() =
        String.Format("ConditionalDemo()")
```

DumpInternals 方法实际上只会在调试生成期间执行，因为方法调用的编译仅在将 "DEBUG" 字符串作为编译器标志传递的条件下才会发生：

```
let cd = new ConditionalDemo("password*", 5)
Console.WriteLine(cd.ToString())
cd.DumpInternals()
```

因此，最后一行（对 DumpInternals 的调用）将仅出现在 Debug 生成中。

此特性旨在让 .NET 开发人员免于使用 #if/#endif 标记将调试或诊断代码括起来，以将其排除在 Release 生成之外。

## 参数数组

当 System.ParamArray 特性定义在方法（或函数）参数列表的最后一个参数上时，它告诉 .NET 环境将此视为可变参数方法：

```
open System
type ParamArrayExperiment () =
    member e.TestMethod( [<ParamArray>] args : obj array ) =
        for o in args do
            System.Console.WriteLine(o.ToString())
```

```
let e = new ParamArrayExperiment ()
e.TestMethod("one", 2, 3.0)
e.TestMethod("This is just one argument")
e.TestMethod() // No arguments, empty array
```

ParamArray 特性必须出现在参数列表的最后一个参数上，并且在 ParamArray 参数之前的任何参数在调用时仍必须存在，以便方法调用能正确编译。

F# 还允许将此特性应用于传递给函数的参数：

```
let varargsFunction([<ParamArray>] args : obj array) =
    for o in args do
        System.Console.WriteLine(o.ToString())
```

然而，仅仅因为我们可以将特性放在函数上，并不意味着 F# 允许使用可变参数样式调用函数：

```
varargsFunction("one", 2, 3.0)
// error: This expression was expected to have type obj array
// but here has type 'a * 'b * 'c
```

这里的问题是，从语法上讲，F# 希望将逗号分隔的列表视为构成传递给函数的单个参数的元组类型实例，而不是将它们收集到数组中进行传递。因此，从惯用法上讲，ParamArray 仅用于类的方法。

> 请注意，调用该函数的其他 .NET 语言可能会将其视为可变参数数组，具体取决于语言的详细信息；有关更多详细信息，请参见第 18 章。

## Struct、Class、AbstractClass、Interface、Literal 和 Measure

这些特性是 F# 特有的，用于描述 F# 类型应如何映射到底层 CLR（在 Struct、Class、AbstractClass 或 Interface 的情况下）、F# 类型应如何编译（在 Literal 的情况下），或 F# 类型应如何相对于其他 F# 类型来查看（在 Measure 的情况下）。

Struct 在第 7 章中描述，Class 和 AbstractClass 在第 8 章中描述，Interface 在第 9 章中描述。Literal 和 Measure 在第 3 章中描述。

## 程序集特性

各种 Assembly 特性用于配置 F# 在编译期间将发出到已编译程序集中的程序集级别清单元数据。这些与 Visual Studio 编译器从“属性”页面为 Visual C# 和 Visual Basic 项目生成的特性相同，但考虑到 F# 最近才加入 Visual Studio 家族，希望设置这些值的 F# 开发人员应假设他们需要“手动”完成，即在项目的一个 .fs 文件中使用 assembly 前缀指定这些特性。例如，要将程序集标记为版本 1.0.0.0，所有者为 Neward and Associates，一个 .fs 文件应包含：

```
open System.Reflection

[<assembly:AssemblyVersion("1.0.0.0")>]
[<assembly:AssemblyCopyright("© 2010 Neward & Associates")>]
do
()
```

请注意，要将特性“附加”到类型或函数级别之外的内容，F# 编译器要求所有程序集级别特性都附加到文件顶层声明的 do 块上。通常，将这些特性放入包含程序入口点的同一文件中（如果指定了入口点）通常是最简单的。

这些特性（AssemblyFileVersion、AssemblyDescription、AssemblyTitle、AssemblyCopyright、AssemblyTrademark、AssemblyCompany、AssemblyKeyFile 等）在 System.Reflection 命名空间的 MSDN 文档中有更详细的描述——除了 F# 语法之外，它们与 C# 或 Visual Basic 中描述的示例完全相同。

## 默认成员

当用于类型时，此特性指示该类型的默认成员，通常在其他 .NET 语言中用作访问索引器属性的简写方式。

## Serializable 和 NonSerialized

Serializable 特性用于将类型标记为可序列化，这是一种过程，通过该过程对象实例可以被减少为字节流，然后从同一字节流中重新实例化，并包含序列化时所具有的相同字段数据。NonSerialized 特性用于将字段标记为在标记了 Serializable 的类型中免于此序列化过程。

有关 Serializable 和 NonSerialized 的更多详细信息，请参阅 MSDN 文档和 System.Runtime.Serialization 命名空间。

## 自动打开

这是仅适用于 F# 的特性，可在程序集级别使用。使用时，它接受一个字符串作为参数，指示命名空间或模块名称。引用此程序集时，此特性中指定的命名空间或模块会自动打开，就像 F# 程序员在引用该程序集的脚本或源文件中键入了 open <namespace> 一样。

在 F# 之外它没有意义。

## 其他特性

.NET BCL 中充满了用于各种技术特定场景的其他特性，例如 Windows Communication Foundation (WCF) 代码中用于指示服务和客户端通信绑定的自定义特性。这些特性的使用遵循与前面特性相同的模式，对这些特性的更深入介绍将随第 IV 部分“应用程序”中的相应文本一起提供。

