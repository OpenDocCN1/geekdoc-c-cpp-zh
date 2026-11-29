

```
// Make sure that last segment is there
|> fun (segments, current, _) ->
    match current with
    | [] -> segments
    | _ ->
        current :: segments
// Filter out "empty" and single segments
|> List.filter (function | [] | [_] -> false | _ -> true)
|> List.iter (fun segment ->
    // Draw each segment
    ctx.DrawCurve(pen, segment |> Array.ofList)
)
// Take a plot info object and draw it in a new window.
let Plot input =
    let form = new Form(Text=input.Formula)
    let bmp = new Bitmap(Width, HEIGHT, Imaging.PixelFormat.Format16bppRgb555)
    let ctx = System.Drawing.Graphics.FromImage bmp
    let pbox = new PictureBox()
    pbox.Image <- bmp
    pbox.Width <- bmp.Width
    pbox.Height <- bmp.Height
    pbox.Location <- Point(0, 0)
    form.Width <- bmp.Width + 30
    form.Height <- bmp.Height + 50
    form.Controls.Add pbox
    form.Show()
    match input.Formula with
    | Language.Expression (formula, Language.Eof) ->
        try
            input.To - input.From
            |> fun range ->
                // input.From .. (range / (float POINTS)) .. input.To ]
                // Calculate all Y's, returning None for undefined values.
                |> List.map (fun x ->
                    try
                        EvalAt input.Variable formula x
                        |> fun y ->
                            if y = infinity || y = -infinity then
                                None
                            else
                                Some y
                        with
                        | _ -> None
                    |> fun values ->
                        draw input.FromY input.ToY values ctx
                )
        with
        | e : Message ->
            |> sprintfn "Can not evaluate formula - %s"
            |> failwith
    | _ ->
        "Can not parse formula" |> failwith

## 运行函数绘图器

虽然你可以围绕之前构建的函数绘图器功能构建一个令人印象深刻的 UI，但测试它的最简单方法是通过 F# 交互式。你可以突出显示所有代码并将其发送到一个干净的交互式会话。此时，你可以开始实验。

```fsharp
> open Plotter.Client;;
> let pi = { Variables="x"; From= -2.*System.Math.PI;
    To= 2.*System.Math.PI; FromY = -10.; ToY = 10.;
    Formula="sin(cos(x)*x*)" };
val pi : PlotInfo = {Variable = "x";
    From = -6.283185307;
    To = 6.283185307;
    FromY = -10.0;
    ToY = 10.0;
    Formula = "sin(cos(x)*x*)"}
> Plot pi;;
val it : unit = ()
```

此时，你应该会看到一个窗口弹出，如图 25-2 所示。

## 其他 .NET 语言

最后，为本章画上句号，让我们来看看关于 Iron 语言的几个基本指南。这些语言将动态功能带入 .NET 语言生态系统，为你提供另一组强大的工具集，以便与你在本章中看到的函数式范式相结合。

## IronRuby

IronRuby 是 .NET 平台上 Ruby 编程语言的一种实现，由 John Lam 主导，并运行在动态语言运行库 (DLR) 之上。DLR 的设计目的是使语言开发人员能够创建依赖动态功能（如动态鸭子类型和动态方法分发）的语言的高性能实现。

结合 CLR 和 DLR，IronRuby 和 IronPython 等 Iron 语言为开发人员提供了一种类脚本的语法和一种动态运行时模型，可有效用于快速探索和问题解决。它们还使开发人员能够利用 .NET 库及其运行时支持，开发嵌入式语言、脚本功能和其他动态扩展。

你可以在官方网站 http://www.ironruby.net/ 上了解更多有关 IronRuby 的信息。

## IronPython

IronPython 是 Iron 语言的另一个成员，是 Python 的 .NET 实现，Python 是一种流行的通用编程语言，最初由 Guido van Rossum 在 20 世纪 90 年代初设计。

你可以在 http://ironpython.net/ 上了解更多有关 IronPython 的信息。

## 摘要

在本章中，你了解了 Visual F# 的基础知识和关键特性，Visual F# 是一种在 Visual Studio 2010 中提供的新的函数式、面向对象编程语言。你了解了它的起源和设计动机，并概览了其核心函数式概念，包括不可变性、作为一等值的函数、代数数据类型、模式匹配、类型推断和惰性求值。

你了解了如何快速入门 F#，如何创建和运行 F# 项目，以及如何使用 F# 交互式设施来快速原型化 F# 程序，并在开发代码时即时尝试。

你通过一个简短的示例开始探索 F# 语法，该示例演示了定义和调用函数、绑定值、柯里化和部分函数应用，以及使用管道组合函数调用以使其更易读。随后，你学习了使用模块和命名空间来组织代码；普通、字符串和其他字面量；各种集合的语法；类型签名和注释；以及控制对代码部分的访问。

在更深入地探讨语言语法时，你了解了许多可用的运算符、条件、命令式特性（如循环和引用单元）以及类型之间转换的示例。你使用了类类型、对象和对象表达式，并概览了各种增强值和对象点表示法的面向对象工具。

你使用了匿名函数和高阶函数，并了解了延续和 CPS。你还了解了许多核心函数式数据类型（如元组、判别联合、选项值、记录和列表）。

在本章的后半部分，你探讨了一些更高级的 F# 特性，包括计算表达式（也称为 F# 工作流）、可枚举序列、范围和序列表达式、异步工作流、模式匹配、活动模式、异常、度量单位、惰性计算和引用。你了解了如何处理数据库查询。作为一个更深入的示例，你开发了一组 F# 模块，可以与 F# 交互式一起使用，从 Visual Studio 开发会话中绘制数学图表。

最后，你简要了解了 IronRuby 和 IronPython，并了解了在哪里可以获取有关这些语言的更多信息。

## 索引

### 符号

- |>（管道运算符），F# 语法，1109
- =>（lambda 运算符），1057

### A

- 关于对话框，VS 加载项向导，232
- 关于视图，MVC，770
- 抽象成员，C# 4.0，1082–1083
- 抽象语法树 (AST)，在 F# 中，1164
- Access 1.1，发布，985
- 访问控制，F#，1120
- 访问器
  - C# 语法，1046
  - 索引器，1080–1081
- Accordion 控件
  - AccordionSample.aspx，924–925
  - AccordionWithDataSample.aspx，926–927
  - 描述，908
  - 概述，924
  - 属性，928
- 操作筛选，MVC，821–822
- ActionResult 类，MVC，822–824
- 操作
  - Silverlight 和 WPF 中的设计师-开发人员协作，370
  - 在宏资源管理器中，216–217
- 操作，MVC 控制器
  - 添加，779
  - 子操作，835
  - 创建视图操作，786–787
  - 删除视图操作，787–789
  - 详细信息操作，779–782
  - 编辑视图操作，782–785
- 活动命令范围，156
- 活动文档，工具箱选项卡上的组件，187–188
- 活动模式，F#
  - 完整，1151–1152
  - 概述，1149–1151
  - 部分，1152–1154
- Active Server Pages。另请参阅 ASP (Active Server Pages)
- 活动解决方案，工具箱选项卡，187–188
- 活动状态，VisualStateGroup，335
- Active Template Library (ATL)，用于 Visual Studio 库，211
- ActiveX 控件，VB 5.0，985
- 活动，WF 4.0。另请参阅工作流活动库，WF 4.0
  - 向工作流添加流程图，500–504
  - 添加到工作流，494
  - 组装工作流，490–491
  - 在仅代码工作流中构建，508
  - 提供服务的扩展，512–513
  - 工作流活动模型更改，513–517
  - 工作流架构，511–512
  - Activity 类，WF 4.0，511–512
  - <Activity> 元素，WF，499
- 自适应（平滑）流式传输，Silverlight 媒体，349–350
- 添加按钮，代码片段管理器，52，54
- 添加新命令按钮，菜单，141–142
- 添加新项目对话框
  - 访问在线模板，124
  - 将项目模板添加到项目，69–70
  - 自定义模板。另请参阅模板，自定义
  - 项目模板层次结构，84

