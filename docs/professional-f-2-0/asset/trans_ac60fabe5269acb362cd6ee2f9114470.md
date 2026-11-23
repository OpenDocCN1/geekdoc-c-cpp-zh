

delegateExample.PerformMathOnMyProperties(addNumbersAsDelegate)
let shouldBeMinusOne =
    delegateExample.PerformMathOnMyProperties(subNumbersAsDelegate)
```

代码片段 F#CallingCSharp.fs

在此示例中，声明并使用了特定的委托类型。当方法有多个重载，这些重载接受具有相同参数和返回类型的委托时，可能需要这种约定，以消除应调用哪个方法的歧义。但是，如果不是这种情况，可以使用以下更简单、更符合 F# 惯用法的语法：

```
let simplerForm
    = delegateExample.PerformMathOnMyProperties(fun x y -> x + y)
let subSimplerForm
    = delegateExample.PerformMathOnMyProperties(fun x y -> x - y)
```

## F# 和 C# 事件

在 C# 类中使用事件相当简单。请考虑以下发布事件的类：

![](img/1a8325e3442402ea66a50047eacf6e46_282_0.png)

```
public class CSharpLibraryUsedWithFSharp
{
    public delegate void BeerFinishingHandler(string nameOfBeer);
    public event BeerFinishingHandler FinishedABeer;

    public void HaveADrinkingBinge()
    {
        if (FinishedABeer != null)
        {
            FinishedABeer("Belgian Trappist");
            FinishedABeer("Three Philosophers");
            FinishedABeer("Red Hook");
            FinishedABeer("Stella");
            FinishedABeer("Another Stella");
            //as time goes by, standards get lower
            FinishedABeer("Pabst Blue Ribbon");
            FinishedABeer("Bud Light");
            //throw a type mismatch exception?
            FinishedABeer("Zima");
        }
    }
}
```

代码片段 CSharpLibraryUsedWithFSharp.cs

在 F# 中，订阅事件与在 C# 中所做的差不多，尽管语法可以说更简洁一些：

```
let eventExample = new CSharpLibraryUsedWithFSharp()
eventExample.add_FinishedABeer( fun s -> printfn "Drank a %s" s )
do eventExample.HaveADrinkingBinge()
```

订阅事件与典型的委托传递非常相似，如前面的代码通过 add_FinishedABeer 所示。当 C# 具有公共事件时，会自动生成 add_FinishedABeer 方法，这可比作 C# 中 += 事件赋值运算符所做的操作。

当然，有时您可能希望取消订阅事件。乍一看，公开的方法 remove_FinishedABeer 看起来很有希望：

```
//won't remove the event, since it is a different function instance
eventExample.remove_FinishedABeer( fun s -> printfn "Drank a %s" s )
```

当然，问题在于 remove 方法需要知道要移除什么，因为给定事件可能有多个订阅者。前面的代码不会引发异常，但因为 fun s -> printfn "Drank a %s" s 被转换为与最初传递给 add_FinishedABeer 方法的委托不同的实例，所以它什么也不做，因为通过传递简单的 F# 函数创建的新委托找不到。

要移除订阅，我们必须保留传递用于处理事件的原始委托的引用：

![](img/1a8325e3442402ea66a50047eacf6e46_283_0.png)

```
let anotherEventExample = new CSharpLibraryUsedWithFSharp()
let handleMyBeer = new CSharpLibraryUsedWithFSharp.BeerFinishingHandler(
    fun s -> printfn "Drank a %s" s )
anotherEventExample.add_FinishedABeer( handleMyBeer )
//this remove will work, since it is the same delegate instance
anotherEventExample.remove_FinishedABeer( handleMyBeer )
```

代码片段 FSharpCallingCSharp.fs

在此示例中，创建了对委托的显式引用。之所以有效，是因为 remove 使用委托的引用相等性来指示要移除哪个委托。remove 中使用的实例必须与相应的 add 中使用的实例相同，移除才能真正生效。

## F# 到 C# 总结

虽然大多数情况下从 F# 调用 C# 很简单，但在某些情况下，C# 概念如何转换为可能希望利用该功能的 F# 代码并不完全清楚。这在传递函数、委托、处理事件以及处理 null 等非主流 F# 概念的领域尤其如此。然而，当您切换到在 C# 中使用 F# 库时，事情会变得更有趣。

## 从 C# 调用 F# 库

随着组织开始采用 F#，一个非常有说服力的用例是将用 F# 编写的执行计算和数学运算的专用模块集成到现有的 C# 程序中。大部分情况下，从 C# 代码使用 F# 程序很简单。但是，可以做某些事情，使 F# 库更易于外部程序理解，无论这些程序是用 C#、其他 CLR 语言，甚至其他 F# 程序编写的。

## 调用 F# 的基础

当 C# 调用 F# 时，发生的大部分交互都与您预期的完全一样。请考虑 F# 中的以下类型定义：

```
namespace FSharpLibraryUsedWithCSharp
open System
type FSharpLibrary() =
    member this.MethodCallNoParameters() =
        42
    member this.NoParamsMakesAReadOnlyProperty =
        "I am a property result"
    member this.MethodCallWithParameters x y =
        x + y
    member this.MethodCallWithTupleFormParameters(x,y) =
        x * y
```

![](img/1a8325e3442402ea66a50047eacf6e46_284_0.png)

代码片段 FSharpCallingCSharp.fs

如前面在 F# 中定义的类型和函数所示，给定的 F# 类型可以定义成员的各种方式。从 C# 方面来看，对 MethodCallNoParameters 的调用如下所示：

```
var someFSharpObject = new FSharpLibrary();
var simpleFunction = someFSharpObject.MethodCallNoParameters();
```

最重要的是，如果所需的签名是零参数方法，而不是属性，则应在 F# 中的成员名称后加上一组空括号。如果没有括号，该成员将采用只读属性的形式：

```
var withoutParmsIAmAProperty = someFSharpObject.NoParamsMakesAReadOnlyProperty;
```

调用带有参数的成员，无论这些参数在 F# 中是以元组形式定义的，都像在 C# 中像正常参数一样操作：

```
var withParameters = someFSharpObject.MethodCallWithParameters(1, 2);
var withParametersTupleForm =
    someFSharpObject.MethodCallWithTupleFormParameters(1, 2);
```

值得注意的是，尽管在 F# 程序内部，元组形式会被传递给 MethodCallWithTupleFormParameters，但从 C# 程序这样做是行不通的：

```
//worth mentioning that this does not *not* compile
var passingAsTupleAsParameters =
    someFSharpObject.
    .MethodCallWithTupleFormParameters(new Tuple<int, int>(1, 2));
```

## C# 程序中的 F# 元组

虽然不建议在外部 API 中将元组用作外部返回值，但如果从 F# 函数向 C# 程序返回元组，它将采用 .NET 4.0 中新元组类型的形式。请考虑前一节中定义的类型上的以下 F# 成员：

```
member this.MemberThatReturnsATuple() =
    ("Aaron", "Erickson", 37, new DateTime(2010, 3, 1))
```

从 C# 程序员的角度来看，此成员将返回类型为 Tuple<string, string, int, DateTime> 的对象。

```
var someTuple = someSharpObject.MemberThatReturnsATuple();
    var firstValue = someTuple.Item1;
    var secondValue = someTuple.Item2;
    var thirdValue = someTuple.Item3;
    var lastValue = someTuple.Item4;
```

元组非常有用，但从 C# 程序的角度来看，它们不够描述性，尤其是在使用它们的上下文之外，因为 Item1、2、3 等项的名称并不能真正描述太多内容。

## 从 C# 处理 F# 记录

F# 记录通常作为包含只读属性的容器传递给 C#。请考虑在 F# 中定义的以下简单记录类型，以及 FSharpLibrary 中返回记录实例的成员：

```
type PersonRecord = (FirstName:string;LastName:string;Age:int)
```

```
type FSharpLibrary() =
    member this.MemberReturnsARecord() =
        (FirstName="Aaron";LastName="Erickson";Age=37)
```

这是 F# 程序向 C# 程序返回信息的常见方式。尤其是考虑到 F# 处理对象的情况不那么常见，因此，某种会被视为不良实践、备受诟病的“贫血领域”对象，在通过 F# API 等集成界面移动信息时，完全没问题。

从 C# 的角度来看，这段代码并不寻常：

```
var someRecord = someSharpObject.MemberReturnsARecord();
    var firstName = someRecord.FirstName;
    var lastName = someRecord.LastName;
    var age = someRecord.Age;
```

记录类型中的每个属性都按预期工作。如我们所料，F# 对象的属性是不可变的，就像在 F# 那一侧一样。

从 C# 创建 F# 记录也很简单：

```
//creation of a record (notice the generated ctor)
var aPerson = new PersonRecord("Matthew", "Erickson", 8);
```

值得注意的是，当 F# 编译记录时，它会生成适当的构造函数，用于对记录中的不可变值进行初始填充。以这种方式使用的记录并非不好

