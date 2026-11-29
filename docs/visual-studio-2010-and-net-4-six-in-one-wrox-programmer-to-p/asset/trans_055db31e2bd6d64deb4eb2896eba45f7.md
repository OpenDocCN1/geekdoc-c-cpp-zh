

相比之下，MyDotNetException 不是 F# 异常，因此您必须通过匹配其类型以略有不同的方式捕获它：

```
try
  new MyDotNetException("error", 12) |> raise
with
  | :? MyDotNetException as ex ->
    printfn "Caught - message=%s, value=%d" ex.Message ex.Value
```

现在您已经了解了如何定义、引发和捕获 F# 和 .NET 异常，可以查看表 25-18 中其余的异常基元了。

您可以使用 failwith 或其支持格式的替代方案 failwithf 来发出一般失败信号。这将引发 System.Exception 的一个实例。通常，您应该使用不同的异常子类型来指示不同的失败原因，以便调用站点可以适当恢复，但当用于产生“一般”失败时，这两个函数是必不可少的。

使用 failwith/failwithf 引发异常的配套方式是通过 failure 主动模式来捕获异常，该模式定义在 Core.Operators 中。此主动模式匹配 System.Exception 的精确实例（而非子类型实例），并绑定其携带的消息。

考虑实现一个特殊的除法函数，用于报告两个整数的除数，但需报告除以零和除以素数的情况。重用本章前面定义的 IsPrime 函数，您可以按如下方式实现此功能。

```
let RequireNonPrime x =
  if IsPrime x then
    failwith "Prime"
  else
    x
let SpecialDiv x y =
  try
    x / (RequireNonPrime y) |> printfn "Result=%d"
  with
  | Failure msg ->
    printfn "Failure: %s" msg
  | :? System.DivideByZeroException ->
    printfn "Error: division by zero"
```

在 F# Interactive 中尝试此新函数，如下所示：

```
> SpecialDiv 1 0;;
Error: division by zero
val it : unit = ()
> SpecialDiv 1 17;;
Failure: Prime
val it : unit = ()
> SpecialDiv 10 4;;
Result=2
val it : unit = ()
```

## 计量单位

F# 一项令人印象深刻的特性是其对度量及其单位的支持。计量单位使您能够将各种单位与数值及操作这些值的函数关联起来。编译器随后将验证任何涉及带单位数量的操作是否产生正确的计量单位，从而节省宝贵时间并防止编程错误。在科学编码中使用单位，您将获益最多，但无论在何处使用各种单位进行计算，都可以（并且应该）使用它们，以确保没有错误潜入您的编程逻辑，并且您能安全地处理单位转换和不同的单位系统。

您可以通过向类型添加 Measure 特性来将其定义为计量单位类型：

```
[<Measure>]
type g

[<Measure>]
type kg
```

这定义了两个计量单位：克和千克。您可以按如下方式将这些单位标记到数值上：

```
let myWeight = 75<kg>
```

单位及其数量必须彼此紧邻，中间不能有空白，以便编译器正确推断这是一个带单位标记的数量。此值的类型将推导为数量的类型（本示例中为 int），并增强指定的单位，从而得到 int<kg>。

参与算术表达式的带单位数量将产生反映所执行算术运算的单位。该单位语言非常富有表现力，并尽可能遵循科学惯例。在此单位语言中，您可以使用以下内容：

- 文字 1 — 这表示无单位数量，相当于使用不带任何单位的数量。
- 单位 — 示例包括 kg 或 m。这些必须是作用域内的带 Measure 特性的类型。
- 幂运算 — 示例包括 kg^3 或 m^-3。幂必须是整数，可以为负数以表示倒数。
- 除法 — 示例包括 m/s^2。您可以在除法后列出以空格分隔的其他单位。它们都将被视为分母。
- 乘法 — 示例包括 kg * m。您可以省略星号，仅在要相乘的单位之间使用空格，例如 kg m。当将星号与除法一起使用时，星号后面的单位将被视为分子。
- 括号 — 示例包括 kg /(m/s)。

您组合的单位将被简化和重新排列，消除负幂，对分子和分母中的单位进行分组，并按字母顺序排序。

当您编写需要特定单位数量的函数时，必须在其定义中明确说明这一点。例如，典型的转换函数如下所示：

```
let GramsToKilos (x: int<g>) = x / 1000<g/kg>
```

请注意，除法将抵消克单位并产生千克。明确说明返回类型及其单位也有助于捕获编程错误：

```
let BadGramsToKilos (x: int<g>) : int<kg> = x / 1000<g>
```

在此，编译器会告诉您您正在尝试返回一个整数值，而该函数定义为返回 int<kg>。通过向除数添加正确的单位，您可以解决此问题。

带单位的值与不带单位的相同值不兼容。这是确保类型系统能帮助您在基于单位的计算中查找编程错误的基础。但是，偶尔您可能需要访问带单位增强值中携带的数值——例如，如果您想打印某人的体重。在这种情况下，您可以定义带反向单位的转换，方法是将千克值乘以常量 1<1/kg>，也可以通过应用适当的泛型转换函数 int 或 float 来简单地丢弃单位标记：

```
> let a = 1<kg>;;
val a : int<kg> = 1
> a * 1<1/kg>;;
val it : int = 1
> float a;;
val it : float = 1.0
> int a;;
val it : int = 1
```

单位也可以以泛型方式处理。例如，您可能希望拥有一个聚合数据类型，其中各个部分共享相同的单位。您可以通过在泛型类型变量上使用 Measure 特性来定义此类类型：

```
type Expr<[<Measure>] 'U> =
    | Constant of int<'U>
    | Binop of (int<'U> -> int<'U> -> int<'U>) * Expr<'U> * Expr<'U>
    static member Sum (e1, e2) = Binop ( ( + ), e1, e2)
    static member Diff (e1, e2) = Binop ( ( - ), e1, e2)
    static member Prod (e1, e2) = Binop ( ( * ), e1, e2)
    static member Div (e1, e2) = Binop ( ( / ), e1, e2)
```

在此，您定义了一个表达式类型，类似于本章前面在判别联合讨论中看到的类型。但此新类型针对特定计量单位 ‘U 进行了泛化。其两种基本形状都携带此度量，因此您要么拥有一个具有所需单位的整数常量，要么拥有一个携带两个本身具有此单位的操作数的二元运算。

此类型上的四个静态成员提供了一种构造此类型值的便捷方式，但仍遵循任何表达式都必须用相同单位进行量化的约束。因此，以下代码将无法工作：

```
let a = Expr<kg>.Sum(Constant 12<kg>, Constant 2<g>)
```

但一旦将第二个常量转换为千克，一切就没问题了，编译器会欣然接受您的表达式。

正如本节所示，计量单位为您的 F# 编码体验带来了巨大价值。它们不仅有助于生成在处理各种测量计算时免于典型且易犯错误的代码，还能使您的程序更易于理解，单位将指导读者。

您可能会好奇在计算中使用单位的成本。好消息是，这不涉及运行时成本。单位信息仅在编译期间用于驱动编译器并定位潜在的编程错误。一旦程序编译完成，此信息将被丢弃，您的程序将仿佛未使用计量单位一样执行。

## 惰性计算

如前面在本章中所见，序列提供了一种重要方式来表达惰性计算，即按需枚举的元素序列，这确实足以模拟大多数需要惰性求值的场景。另一种最容易获得的方式是直接使用 Lazy 值。

*惰性计算* 实际上是需要被调用才能产生结果的函数，而不是立即产生这些结果。请考虑以下示例：

```
let eagerResult = LongRunningComputation ()
let lazyResult = fun () -> LongRunningComputation ()
```

eagerResult 和 lazyResult 之间的区别在于，后者被包装在匿名函数中，因此其值是一个必须先调用的函数，以返回 LongRunningComputation 的结果。

这基本上就是显式惰性值背后的想法。惰性值是 System.Lazy 类的实例，这是一个标准的 .NET 4.0 类，用于表示惰性值。直接使用这个类有点麻烦，因此您会在 Microsoft.FSharp.Control.Lazy 模块中找到实用函数，而 *lazy* 关键字则让您使用起来乐在其中。例如，您按如下方式创建一个新的惰性值：

```
let a = lazy (LongRunningComputation ())
```

这大致相当于前面定义 lazyResult，因为它必须被“触发”以求值其携带的惰性计算。您可以通过调用 Value 成员来完成此操作：

```
a.Value
```

