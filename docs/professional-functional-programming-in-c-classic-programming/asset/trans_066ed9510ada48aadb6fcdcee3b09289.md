
这几乎就像是，你现在可以在自己的代码中使用一点编译器功能了。但这些示例在你意识到用于表示代码的数据结构也可以在运行时分析和创建之前，似乎有点没意义。C# 编译器中的直接支持是一种捷径——当然是一个非常重要的捷径，但仍然只是拼图的一部分。

## 分析表达式

将代码视为数据这一想法背后的主要驱动因素之一，是它使你能够在运行时分析代码。这有时是出于理解代码做什么的需求——例如，出于日志记录或调试目的——但它还使你能够在运行时将代码翻译成最适合手头任务的执行格式。

本章的示例项目包含一个名为 ExpressionDumper 的类，它会层次遍历表达式树，并将所有元素的信息输出到控制台或其他流中。对于 addExpr 表达式，调用 ExpressionDumper.Output() 将呈现以下层次结构：

```
LambdaExpression (
    Parameters:
        ParameterExpression (x)
        ParameterExpression (y)
    Body:
        BinaryExpression:Add (
            Left:
                ParameterExpression (x)
            Right:
                ParameterExpression (y)
        )
)
```

这是熟悉表达式树所使用结构的最简单方法之一：利用 C# 编译器从代码生成树的能力，使用 ExpressionDumper 输出它们，并查看某些结构是如何表示的。

以下代码显示了 ExpressionDumper 类中的一个核心方法（为简洁起见，仅显示前 20 行）：

```
private static void Output(Expression expression, TextWriter textWriter,
                           int indent) {
    switch (expression.NodeType) {
        case ExpressionType.Add:
            Output((BinaryExpression) expression, textWriter, indent);
            break;
        case ExpressionType.AddChecked:
            Output((BinaryExpression) expression, textWriter, indent);
            break;
        case ExpressionType.And:
            Output((BinaryExpression) expression, textWriter, indent);
            break;
        case ExpressionType.AndAlso:
```

![](img/19ce05d83a9118fa54c72204e3284ad6_83_0.png)

```
Output((BinaryExpression) expression, textWriter, indent);
break;
case ExpressionType.ArrayLength:
    Output((UnaryExpression) expression, textWriter, indent);
    break;
case ExpressionType.ArrayIndex:
    Output((BinaryExpression) expression, textWriter, indent);
...
    break;
```

代码片段 ExpressionDumper.cs

表达式树使用一种语法树中非常常见的结构。层次结构中可包含的每个元素都派生自一个公共基类，并且每种可能的类型都有一个派生类。但与此同时，公共基类具有一个枚举类型的字段，你可以使用它在执行任何强制转换之前检查类型。首先查看枚举字段，比使用运行时类型信息来发现特定元素的类型要高效得多。ExpressionDumper 只需检查枚举 ExpressionType 的所有可能元素，并调用 Output 函数的其他重载，这些重载处理特定于类型的输出。

表达式树可表示的语言元素存在某些限制。在 .NET 3.5 中，这很容易总结：只要表达式具有表达式主体，就支持表达式。C# 3.0 的语言支持涵盖完全相同的功能。在 .NET 4.0 中，事情有点令人困惑，因为 .NET Framework 中表达式树的功能集已扩展，但语言版本 4.0 的 C# 功能集保持不变。

.NET 4.0 除了表达式之外还涵盖语句。尚不支持新类型的声明；这被留作未来版本的目标。关于动态生成表达式的下一节包含 .NET 4.0 特定功能的示例。

在实际应用中，分析表达式树的目的通常是将其翻译成另一种表示相同或类似表达式的格式。该功能最初是在 .NET 和 C# 3.0 中与 LINQ 一起引入的，LINQ 基础设施提供的与数据库无关的查询支持是需要表达式树分析的最常见场景。

自定义 LINQ 提供程序的完整示例超出了本书的范围，因为 LINQ 可扩展性基础设施中存在复杂的方面，这些方面与函数式编程无关。尽管如此，将表达式树转换为可由其他引擎解释的格式这一想法是有用且常见的。考虑这个 LINQ 表达式：

```
var peopleWithInTheirName =
from p in people
where p.Name.Contains("i")
select p;
```

这个有效的小查询会找到集合 people 中所有 Name 属性返回的字符串包含 "i" 的元素。当然，这段代码由一个名为 Person 的类型支持，该类型声明了 string 类型的 Name 属性，还有一个名为 people 的数据源。在本章的示例代码中，people 只是一个 List<Person>，但 LINQ 系统也可以处理并非真正列表的数据源。数据源类可以实现一些接口，通过这些接口，LINQ 与数据源交互，以便将实际查询代码翻译成数据源所偏好的任何格式。

例如，想象名为 people 的东西代表数据库中的一个表。该数据库可能理解 SQL，在这种情况下，使用 SQL 语言来执行查询名称中包含 "i" 的元素会好得多。使用 SQL 时，查询将在数据库服务器上运行，只有满足条件的元素才会返回到客户端应用程序。这就是 LINQ 支持的内容：在 C# 代码中编写查询，该查询可以翻译成在数据库服务器上运行的查询，或者你能想出的任何其他查询格式。

示例中查询的关键部分是 where 子句。其他部分并非无关紧要，但为了简化示例，where 子句就足够了。对于 LINQ，C# 编译器将类似示例的查询表达式翻译成一系列链式方法调用，而像 where 子句这样的元素会被翻译成 lambda 表达式。前面示例中的 where 子句会产生这个 lambda 表达式：

```
p => p.Name.Contains("i")
```

该表达式接受一个对象 p，并返回特定条件对该对象是否为真。这种表达式称为谓词，.NET Framework 中为这些表达式预定义了一个委托类型，称为 Predicate<T>：

```
Predicate<Person> nameContainsI = p => p.Name.Contains("i");
```

Predicate<T> 在功能上等同于 Func<T, bool>；它将类型 T 的项作为参数，并返回一个 bool 值，指示给定参数是否满足某个标准。现在可以对列表中的每个 Person 对象调用此谓词委托，它将返回 true 或 false，以指示每个元素是否应包含在结果列表中。如果需要对谓词进行进一步分析，则应以表达式的形式创建它：

```
Expression<Predicate<Person>> nameContainsI = p => p.Name.Contains("i");
```

要在数据库服务器上的 SQL 查询中执行类似操作，此谓词必须翻译成 SQL 兼容的查询字符串。像 Contains 这样的高级字符串操作在 SQL 中未标准化，因此翻译必须针对目标数据库系统。对于 T-SQL（即 Microsoft SQL Server 使用的 SQL 方言），该表达式可能是这样的：

```
CHARINDEX('i', Name) > 0
```

这有点简化，省略了可能需要包含特定表名以补充列名的部分。尽管如此，任务很明确：获取一个表达式
