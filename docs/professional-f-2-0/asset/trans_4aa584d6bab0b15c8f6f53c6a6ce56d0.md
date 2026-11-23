
## 查询处理

这个库真正有用的部分是将惯用的 F# 代码转换为 SQL。但是，要使其工作，需要以下内容：

```
let makeSimpleSelect table fields =
    let commaSeparatedFields = fields |> ConvertToCommaSeparatedString
    sprintf "select %s from %s" commaSeparatedFields table
```

这个第一个例程接受一个表名和一个表示数据库字段的 seq<string>。然后它生成一个我们通常用于单个表的典型 SQL 查询。例如，传入 Person 和 [FirstName,LastName] 将生成：

select firstname,lastname from person

这是一个不错的开头，但如果你希望能够随记录类型一起传递更复杂的谓词，还需要做更多工作。更复杂的查询需要解析表达式并构建表示它的树结构，以便将其转换为 SQL。首先以判别联合的形式定义以下树结构：

```
type ParseNode =
    | EqualNode of Type list * Expr list
    | AndNode of ParseNode option * ParseNode option
    | OrNode of ParseNode option * ParseNode option
    //Other nodes as needed
```

前面的示例是可表示解析树的简化版本。它将以等式测试作为树中的终端节点，这些节点可以与 and 和 or 的各种组合结合。例如 p.FirstName = "Aaron" and (p.LastName = "Erickson" or p.LastName="Burr") 可能如下所示：

![](img/1a8325e3442402ea66a50047eacf6e46_302_0.png)

两个例程将使用此树。一个需要获取 F# 引用的谓词并生成树；另一个将递归遍历树以生成等效的 SQL 代码。

## 生成解析树

首先声明一个上下文，我们将从中运行包含连接对象的查询：

```
type forDataContext =
    val connection : SqlConnection
    new(connectionString) = { connection = connectionString |> MakeConnection }
    with
    interface IDisposable with
    member disposable.Dispose() =
        disposable.connection.Close()
```

在此类型中，创建了依赖于此共享上下文的成员。第一个是生成解析树的例程：

```
static member private ParseCriteria<'a> (criteria:Expr<'a -> bool>) =
    let rec predicateParser expr =
        match expr with
        | SpecificCall <@ (=) @> (optionExpr, types, exprs) -> Some(EqualNode(types, exprs))
        | SpecificCall <@ (&&) @> (optionExpr, types, exprs) -> Some(AndNode(predicateParser exprs.[0], predicateParser exprs.[1]))
        | SpecificCall <@ (||) @> (optionExpr, types, exprs) -> Some(OrNode(predicateParser exprs.[0], predicateParser exprs.[1]))
        | Patterns.IfThenElse (left, middle, right) ->
            match middle with
            | Patterns.Call(optionExpr, types, exprs) -> Some(AndNode(predicateParser left, predicateParser middle))
            | Patterns.Value(value, valueType) -> Some(OrNode(predicateParser left, predicateParser right))
            | _ -> None
        | _ -> None
```

使用 ParseCriteria 的总体目标是获取引用的谓词并生成一个 SQL 字符串和一系列有序参数，这些参数将应用于该字符串以执行查询。包含 Microsoft.FSharp.Quotations 和 Microsoft.FSharp.Quotations.DerivedPatterns 命名空间使此解析变得简单得多。大部分工作由递归的 predicateParser 例程完成，它递归遍历提供的谓词，将表达式树映射为我们可以更轻松使用的内容。

SpecificCall 是一个活动模式，用于将给定的引用表达式（例如 <@ (=) @>）与树中包含的内容进行匹配。在 F# 中，这对于 EqualNode 类型效果很好，匹配时它会发出一个 EqualNode，其中包含可用于生成等式 SQL 表达式的一对表达式和类型。

SpecificCall 的其他实例在人们预期它们会工作的某些情况下起作用，如果存在，它们将发出相应的 AndNode 或 OrNode。AndNode 和 OrNode 都接受两个参数，分别用于左侧和右侧，这些参数将通过对提供的表达式树的相应左侧和右侧进行递归调用 predicateParser 来提供。

当然，还有一种特殊情况，即有时会对树应用优化。如果出于某种原因，引用的 and 或 or 被转换为谓词中的 IfThenElse 调用，则也需要处理这些情况。IfThenElse 是另一个可用于匹配该情况的活动模式。And 和 Or 都会以可识别的方式转换为 IfThenElse。如果 IfThenElse 中的中间节点是 Call，则可以推断它是从 (&&) 转换而来，并相应地处理。如果它是 Value，则可以推断它是从 (||) 转换而来。

所有这些的结果是，只要表达式符合规则，我们就能从中更清晰地生成 SQL，如下所示：

![](img/1a8325e3442402ea66a50047eacf6e46_304_0.png)

```
let paramEnumerator =
    let paramNames = 1
    |> Seq.unfold (fun i -> Some(i+1,i))
    |> Seq.map (fun i -> sprintf "param%i" i)
    paramNames.GetEnumerator()

let nextParam() =
    paramEnumerator.MoveNext() |> ignore
    paramEnumerator.Current

let paramList = new System.Collections.Generic.List<string * obj>()

let rec queryString (treeNode:ParseNode option) =
    match treeNode with
    | Some(node) ->
        match node with
        | EqualNode (left,right) ->
            match (right.[0],right.[1]) with
            | (Patterns.PropertyGet (option,property,someList),
               Patterns.Value(value,ValueType)) ->
                let p = nextParam()
                paramList.Add (p, option.GetPropertyValue(property.Name, p))
                sprintf "%s = @%s" property.Name p
            | _ -> raise (InvalidOperationException())
        | AndNode (left,right) ->
            sprintf "(%s and %s)" (queryString left) (queryString right)
        | OrNode (left,right) ->
            sprintf "(%s or %s)" (queryString left) (queryString right)
    | None -> "*"
```

这里需要做几件事。第一步是生成将转换为整体 SQL 查询末尾 where 子句的 SQL。下一步是生成一组参数对象，这些对象将与 ADO.NET 命令对象一起用于串联查询参数。

为了创建参数列表，需要使用一个可添加项并保存参数名称和值的可变列表结构。还需要一个生成唯一参数名称的东西。这些参数需要在解析过程中按需生成。paramEnumerator 是一个实用程序，可用于作为查询中保证唯一的参数的某种分发器。nextParam() 函数执行此生成器，由 queryString 在执行工作时使用。然后 paramList 用于在 queryString 工作时累积这些参数。

queryString 的真正工作是处理各种节点情况，要么仅生成 SQL（EqualNode 的情况），要么——在 AndNode 或 OrNode 的情况下——获取递归 queryString 调用的结果并将结果组合在一起，形成适当的语法。

所有这些都汇总在 ParseCriteria 的完整实现中：

![](img/1a8325e3442402ea66a50047eacf6e46_305_0.png)

// 获取谓词
// 生成由以下内容组成的元组：
// 参数化 SQL * 参数
static member private ParseCriteria<'a> (criteria:Expr<'a -> bool>) =

```
let rec predicateParser expr =
    match expr with
    | SpecificCall <@ (=) @> (optionExpr, types, exprs) -> Some(EqualNode(types, exprs))
    | SpecificCall <@ (&&) @> (optionExpr, types, exprs) -> Some(AndNode(predicateParser exprs.[0], predicateParser exprs.[1]))
    | SpecificCall <@ (||) @> (optionExpr, types, exprs) -> Some(OrNode(predicateParser exprs.[0], predicateParser exprs.[1]))
    | Patterns.IfThenElse (left, middle, right) ->
        match middle with
        | Patterns.Call(optionExpr, types, exprs) -> Some(AndNode(predicateParser left, predicateParser middle))
        | Patterns.Value(value, valueType) -> Some(OrNode(predicateParser left, predicateParser right))
        | _ -> None
    | _ -> None
```

```
let parsedResult =
    match criteria with
    | Patterns.Lambda(var, lambda) -> predicateParser lambda
    | _ -> None
```

```
let paramEnumerator =
    let paramNames = 1
    |> Seq.unfold (fun i -> Some(i+1,i))
    |> Seq.map (fun i -> sprintf "param%i" i)
    paramNames.GetEnumerator()
```

```
let nextParam() =
    paramEnumerator.MoveNext() |> ignore
    paramEnumerator.Current
```

```
let paramList = new System.Collections.Generic.List<string * obj>()
```

```
let rec queryString (treeNode:ParseNode option) =
    match treeNode with
    | Some(node) ->
        match node with
        | EqualNode (left,right) ->
            match (right.[0],right.[1]) with
            | (Patterns.PropertyGet (option, property, someList),
               Patterns.Value(value, valueType)) ->
                let p = nextParam()
                paramList.Add (p, option.GetPropertyValue(property.Name, p))
                sprintf "%s = @%s" property.Name p
            | _ -> raise (InvalidOperationException())
        | AndNode (left,right) ->
            sprintf "(%s and %s)" (queryString left) (queryString right)
        | OrNode (left,right) ->
            sprintf "(%s or %s)" (queryString left) (queryString right)
    | None -> "*"
