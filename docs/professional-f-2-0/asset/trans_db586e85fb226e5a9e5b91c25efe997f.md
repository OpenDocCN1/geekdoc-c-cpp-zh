

to, 现实是，如果一种语言无法建立在已经完成的工作之上，它就永远不会获得显著的使用。

## 从 F# 调用 C# 库

鉴于 .NET 平台上编写的大量代码是用 C# 编写的，如果不在某个时点调用 C# 代码，几乎不可能编写出有意义的 F# 程序。本节涵盖简单情况，更有趣的是，一些从 F# 方面难以处理的更复杂情况。

## 简单方法调用场景

绝大多数 F# 到 C# 的集成场景都是直观的。请考虑下面这个有些平凡的 C# 类：

```
namespace CSharpLibrary
{
    public class CSharpLibraryUsedWithFSharp
    {
        public int SomeMutableProperty { get; set; }
        public int AnotherMutableProperty { get; set; }

        public CSharpLibraryUsedWithFSharp()
        {
        }

        public bool SomeFunction(int firstParam, int secondParam)
        {
            return true;
        }
    }
}
```

如果这个类位于名为 CSharpLibrary 的项目中，该项目编译为类库，在从 F# 项目引用该库后，可以编写以下内容来调用 SomeFunction：

```
module FSharpCallingCSharp
open System
open CSharpLibrary
// typical call to C#
let newCSharpObject = new CSharpLibraryUsedWithFSharp()
let someResult = newCSharpObject.SomeFunction(42, 69)
```

在 F# 中处理 C# 对象的语义与在 C# 中处理 C# 对象并没有太大区别。C# 中的最后两行几乎看起来没有任何区别：

```
var newCSharpObject = new CSharpLibraryUsedWithFSharp();
var someResult = newCSharpObject.SomeFunction(42, 69);
```

在这个层面上，从 C# 迁移到 F# 只是将 var 替换为 let 并删除分号的简单问题。你可能会好奇，这有什么大不了的。然而，正如预期的那样，幕后还有更多内容。当尝试使用 F# 管道语法调用 C# 方法时，这一点变得尤为明显：

![](img/1a8325e3442402ea66a50047eacf6e46_279_0.png)

//this works
// alsoResult = (42, 69) |> newCSharpObject.SomeFunction
//but you can't do this stuff
let wontWork = newCSharpObject.SomeFunction 42 69
let alsoWontWork = 69 |> 42 |> newCSharpObject.SomeFunction
let neitherWillThisAttemptedCurryingExample = 69 |> newCSharpObject.SomeFunction
代码片段 FSharpCallingCSharp.fs

以管道形式来看，这更清楚的是，从 F# 角度看，带有多个参数的方法实际上是一个带有单个参数的方法，该参数以元组形式从 F# 呈现。因此，在 F# 中使用 C# 函数时，通常不会有相同的函数组合选项。请考虑以下常见的 F# 柯里化示例：

```
let someFSharpFunction a b = a + b
let curriedFunction = 42 |> someFSharpFunction
let actualResult = 69 |> curriedFunction
```

虽然前面的内容在 F# 中是一个简单的练习，但对在 C# 中定义的方法这样做，如果可能的话，大多数人也不会认为是优雅的方式。

## C# 对象构造

在 F# 中构造 C# 对象大多很简单：

```
let newCSharpObject = new CSharpLibraryUsedWithFSharp()
```

F# 中的 new 设施大多按 C# 开发者预期的方式工作。带参数的构造也采用熟悉的形式：

```
let paramsOnly = new CSharpLibraryUsedWithFSharp(11,22)
```

在 C# 3.0 中，引入了一项新功能，即对象初始化器，它允许提供（通常为）可变属性的初始属性值。F# 中的属性初始化也差不多：

```
let initializersOnly =
    new CSharpLibraryUsedWithFSharp(
        SomeMutableProperty = 55,
        AnotherMutableProperty = 56)
```

F# 方面的关键区别在于使用的是括号，而不是像 C# 中那样的花括号。如果要将显式构造函数参数与属性初始化器混合使用，显式参数应放在前面：

```
let paramsAndInitializers =
    new CSharpLibraryUsedWithFSharp(
        11,
        22,
        SomeMutableProperty = 55,
        AnotherMutableProperty = 56)
```

## F#、C# 和 null

惯用的 F# 代码尽可能避免使用 null，而是倾向于使用选项类型来表达值缺失的情况。然而，存在一些情况，你可能需要调用确实需要提供适当 C# 风格参数的 C# 代码：

```
//this works
let shouldBeTrue = String.IsNullOrEmpty(null)
//this does not work
let doesNotCompile = String.IsNullOrEmpty(None)
```

需要注意的是，在 F# 的世界里，大多数时间都应避免使用 null。当调用可能返回 null 的 C# 代码时，通常更安全的做法是检查该条件并在问题源头将其包含，如下所示：

![](img/1a8325e3442402ea66a50047eacf6e46_280_0.png)

//pretend this is your normal null spewing C# function
let someRandomStringFunctionThatMightReturnNull =
    match DateTime.Now.Day with
    | 31 -> "This is a 31st Day in a 31 Day Month, Yipee*"
    | _ -> null

//this is how you will protect against such functions in your F# code
let wontBeNull =
    match someRandomStringFunctionThatMightReturnNull with
    | null -> None
    | v -> Some(v)
代码片段 FSharpCallingCSharp.fs

在前面的示例中，someRandomStringFunctionThatMightReturnNull 代表一个典型的 C# 函数，它违反了 F# 关于避免 null 的规则。这个函数不是惯用的 F#，但有助于说明 C# 程序有时会返回给我们什么。wontBeNull 值调用该函数，但在 match 语句中进行调用，如果返回 null，则将其转换为 None，否则，如果存在这样的值，则生成带有嵌入值的 Some。在调用非 F# 库（包括 C# 程序）时，应使用此模式，这些库要么：

- a. 已知在某些情况下会返回 null
- b. 来自可能返回 null 的外部 API——或者不确定其是否会返回 null

精明的 C# 程序可能会注意到，带有简单类型的选项，例如 `Some(42)`，实际上与 C# 中的 `Nullable<int>` 相似。事实上，它们在某些方面是相似的。然而，在 F# 中，`Some(x)` 允许 x 为任何类型的对象，这使程序员不仅在表达“对象缺失”的意图时更加明确，还允许处理非对象和对象的泛型函数始终使用相同的结构来区分 `Some(T)` 和 `None`。

## F# 和 C# 期望委托的方法

调用期望委托参数的 C# 方法，虽然不难，但也不完全直观。F# 函数到 C# 特定委托签名没有自动转换。请考虑以下 C# 代码：

![](img/1a8325e3442402ea66a50047eacf6e46_281_0.png)

```csharp
public class CSharpLibraryUsedWithFSharp
{
    public int SomeMutableProperty { get; set; }
    public int AnotherMutableProperty { get; set; }

    public delegate int BinaryIntegerMathOp(int op1, int op2);

    public CSharpLibraryUsedWithFSharp()
    {
    }

    public int PerformMathOnMyProperties(BinaryIntegerMathOp op)
    {
        return op(SomeMutableProperty, AnotherMutableProperty);
    }
}
```
代码片段 CSharpLibraryUsedWithFSharp.cs

已声明一个名为 `BinaryIntegerMathOp` 的委托类型，它接受两个整数并将其转换为单个整数。方法 `PerformMathOperationOnMyProperties` 接受 `BinaryIntegerMathOp` 作为参数并返回操作结果。

以下是 C# 程序员在使用 F# 时可能首先采用的解决问题的方法：

![](img/1a8325e3442402ea66a50047eacf6e46_281_1.png)

```fsharp
let delegateExample = new CSharpLibraryUsedWithFSharp(
    SomeMutableProperty = 55,
    AnotherMutableProperty = 56)
let addNumbersAsDelegate =
    new CSharpLibraryUsedWithFSharp.BinaryIntegerMathOp(
        fun x y -> x + y)

let subNumbersAsDelegate =
    new CSharpLibraryUsedWithFSharp.BinaryIntegerMathOp(
        fun x y -> x - y)
let shouldBe11 =

