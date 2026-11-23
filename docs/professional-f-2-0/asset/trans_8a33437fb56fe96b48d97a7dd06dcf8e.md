

## 比较约束

比较约束要求类型支持执行比较操作：

```
type MustBeComparable<'a when 'a : comparison>(data : 'a) =
    member it.Greater(other : 'a) =
        data > other
    member it.Lesser(other : 'a) =
        data < other
```

当然，类型如何实现其小于或大于支持完全取决于该类型本身，只要它满足这两个操作的基本签名即可。

## null 约束

null 约束只是在约束子句中列出 null：

```
type MustBeNullable<'a when 'a : null>(data : 'a) =
    class
    end
```

使用时，这会告诉编译器类型参数必须是“可为 null 的”，即常量值 null 是其可接受的值。在 .NET 4.0 中，这意味着每种类型（归功于 .NET 2.0 引入的可为 null 的类型）都是可接受的；唯一的例外是 F# 列表、元组、函数、类、记录或联合类型。

## 构造函数约束

顾名思义，构造函数约束要求给定的构造函数成员存在且可访问：

```
type MustBeConstructible<'a when 'a : (new : unit -> 'a)> =
    member it.NewIt() =
        new 'a()
```

这在给定组件需要在特定上下文中实例化的情况下特别有用——不必使用反射来调用构造函数，可以放心地直接调用构造函数（并且性能更好），因为编译器已确保其存在。

## 值类型和引用类型约束

有时，需要将可接受的类型限制为值类型集或引用类型集：

```
type MustBeStruct<'a when 'a : struct()> =
    class
    end

type MustBeClass<'a when 'a : not struct()> =
    class
    end
```

请注意，`not` 并不是类型约束的一般“反向”，而是引用类型约束的正式部分。也就是说，我们不能编写 "not null" 来创建“不可为 null”的类型约束。

## 其他约束

其他约束类型（枚举类型约束、委托约束和非托管约束）可用，但 F# 文档将其标记为“不打算用于常见用途”。显式成员约束也被贴上了这样的标签，但它在 F# 代码和示例中出现得足够多，因此了解如何读取它是个好主意，即使不建议随意使用。

## 静态解析的类型参数

在某些情况下，F# 编译器可以完全消除泛型类型参数，并简单地在编译时将类型参数替换为实际类型。声明类型参数时，这类类型参数使用插入符号（`^`）而不是单引号字符表示，并且它们最常与前一节列出的类型约束一起使用。特别是，它们在 F# 库中被频繁使用，因此 F# 开发者至少应该能够读懂它们。

顾名思义，静态解析的类型参数与“常规”类型参数的主要区别在于，静态解析的类型参数在编译时被替换（类似于 C++ 模板参数），而不是在运行时用于实例化泛型类型，如“经典” .NET 泛型那样。因此，“常规”泛型与静态解析类型参数泛型之间存在一些差异。

首先，静态解析的类型参数不能用于类型——只有方法和函数（在第三部分“函数式编程”中描述）可以拥有静态解析的类型参数。例如，可以编写一个执行一些奇怪或高度专业化数学运算的泛型函数：

```fsharp
let inline ( +# ) ( x : ^a ) ( y : ^a ) =
    x + y

let result = 1 +# 2
System.Console.WriteLine("result = {0}", result)
```

此外，如前面的示例所示，静态解析的类型参数可以用于内联函数，而“常规”泛型参数则不能。（函数和内联函数在第 13 章中有更多描述。）

由于静态解析的类型参数在编译时解析，它们允许一种额外的泛型约束类型。

## 显式成员约束

显式成员约束告诉编译器确保给定成员存在于类型上，例如方法或属性：

```fsharp
type MustBeDoItable<'a when 'a : (member DoIt : unit -> unit)>() =
    class
    end
```

这可以作为前面使用的基于继承的约束的可能替代方案，假设编译时替换是可接受的（而不是运行时替换）。但是，一般来说，如果需要指定多个成员，将这些成员放入接口并将其用作约束会更容易。

## 总结

F# 对参数化类型的支持丰富而强大，尤其是在与约束和静态解析的类型参数结合使用时，使编写可重用代码更加强大。但是，仅仅编写可重用代码只是可重用性故事的一部分；代码必须打包成一种促进可重用性并减少名称冲突的形式，这是下一章的主题。

## 打包

### 本章内容

- 了解模块和命名空间
- 在 F# 中定义程序集

虽然想象编写的类可以独立存在很美好，但现代开发环境的现实表明，一个类成千上万甚至几十万个其他类中脱颖而出，而只有有限的字符组合能产生有意义的名称。为了避免像 `OurCompanyGenericLinkedList` 这样的冗长名称，需要某种更高级的打包和语法分区系统。在 .NET 世界中，这种打包系统称为程序集，语法分区称为命名空间。作为 CLR 语言，F# 同时支持两者，但还从其函数式传统中引入了一种新机制——模块。

### 命名空间

.NET 支持一种词法作用域系统，允许同名的不同类型彼此整齐地分隔开来，这被称为命名空间。从本质上讲，命名空间只是类型名前缀，在实际使用中通常可以通过某种命名空间包含语句（例如 C# 中的 `using` 或 Visual Basic 中的 `Imports`）来避免。命名空间几乎没有运行时组件——CLR 内部通过其完全限定名引用每种类型。因此，命名空间纯粹是程序员的便利。

### 引用命名空间

在 F# 代码中，要将命名空间中的类型列表包含在顶级可访问名称列表中，请使用 `open` 关键字，后跟命名空间名称：

```
open System
open System.Diagnostics
open System.Reflection
```

可以在各种作用域中使用 open 语句，但由于该语句的效果仅在其使用点之后才会显现，一些惯用的 F# 用法认为所有此类 open 语句都应出现在 F# 源文件或脚本的顶部。

与大多数 .NET 语言一样，当命名空间通过 open 语句引用后，使用类型名时可以省略命名空间前缀：

```
Console.WriteLine("Much shorter, thank you")
```

与许多其他 .NET 语言一样，F# 会自动为 F# 程序员打开许多不同的命名空间，因为这些命名空间中的类型被认为非常常见，要求 F# 程序员手动打开它们会很麻烦。因此，每个 F# 文件在文件顶部都有一个“静默”的打开列表，仿佛开发者写了：

```
open Microsoft.FSharp.Core
open Microsoft.FSharp.Core
open Microsoft.FSharp.Core.LanguagePrimitives
open Microsoft.FSharp.Core.Operators
open Microsoft.FSharp.Core.Text
open Microsoft.FSharp.Collections
open Microsoft.FSharp.Core.ExtraTopLevelOperators
```

这个列表中最明显缺失的是任何常见的 .NET Framework 类库命名空间，例如 System。

### 定义命名空间

由于命名空间作为一种机制，用于将同名类彼此分隔并防止意外的名称冲突，因此 F# 开发者定义自己的类型所在的命名空间也很重要。在 F# 中这样做出乎意料地容易——namespace 后跟所需的命名空间会打开一个新命名空间，该命名空间保持打开状态，直到被新的命名空间声明替换。（不过，缺少命名空间声明确实意味着代码定义在“空”命名空间中——稍后会详细说明。）

因此，在 Examples 命名空间中定义类型 Person 将如下所示：

![](img/1a8325e3442402ea66a50047eacf6e46_193_0.png)

```
namespace Examples

    open System

    type Person(fn : string, ln : string, a : int) =
        member this.FirstName = fn
        member this.LastName = ln
        member this.Age = a
        override this.ToString() =
            String.Format("{0} is {1} years old",
                this.FirstName, this.LastName, this.Age)

namespace MoreExamples

type Student() =
    override this.ToString() = "Student"
```

