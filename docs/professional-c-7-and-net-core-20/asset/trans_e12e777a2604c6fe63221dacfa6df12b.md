

expression，有关表达式的一些信息会写入控制台。根据表达式的类型，会递归调用 DisplayTree（代码文件 ExpressionTreeSample/Program.cs）：

```
static void DisplayTree(int indent, string message,
    Expression expression)
{
    string output = $"{(string.Empty.PadLeft(indent, ' '))} {message} +
        $"{NodeType} ({expression.NodeType}): Expr: ({expression})";
    indent += 2;
    switch (expression.NodeType)
    {
        case ExpressionType.Lambda:
            Console.WriteLine(output);
            LambdaExpression lambdaExpr = (LambdaExpression)expression;
            foreach (var parameter in lambdaExpr.Parameters)
            {
                DisplayTree(indent, "Parameter:", parameter);
                DisplayTree(indent, "Body", lambdaExpr.Body);
                break;
            }
        case ExpressionType.Constant:
            ConstantExpression constExpr = (ConstantExpression)expression;
            Console.WriteLine($"{output} Const Value: {constExpr.Value}");
            break;
        case ExpressionType.Parameter:
            ParameterExpression paramExpr = (ParameterExpression)expression;
            Console.WriteLine($"{output} Param Type: {paramExpr.Type.Name}");
            break;
        case ExpressionType.Equal:
        case ExpressionType.AndAlso:
        case ExpressionType.GreaterThan:
            BinaryExpression binExpr = (BinaryExpression)expression;
            if (binExpr.Method != null)
                Console.WriteLine($"{output} Method: {binExpr.Method.Name}");
            else
            {
                Console.WriteLine(output);
            }
            DisplayTree(indent, "Left", binExpr.Left);
            DisplayTree(indent, "Right", binExpr.Right);
            break;
        case ExpressionType.MemberAccess:
            MemberExpression memberExpr = (MemberExpression)expression;
            Console.WriteLine($"{output} Member Name: {memberExpr.Member.Name} " +
                $"Type: {memberExpr.Expression}");
            DisplayTree(indent, "Member Expr", memberExpr.Expression);
            break;
        default:
            Console.WriteLine();
            Console.WriteLine($"{expression.NodeType} {expression.Type.Name}");
            break;
    }
}
```

> 注意 方法 DisplayTree 不处理所有表达式类型——仅处理以下示例表达式所使用的类型。

用于显示树的表达式已是众所周知的表达式。它是一个带有 Racer 参数的 lambda 表达式，表达式的主体仅在赛车手赢得超过六场比赛时才获取来自巴西的赛车手：

```
Expression<Func<Racer, bool>> expression =
    r => r.Country == "Brazil" && r.Wins > 6;
```

查看树结果，你可以从输出中看到 lambda 表达式由 Parameter 和 AndAlso 节点类型组成。AndAlso 节点类型左侧是 Equal 节点类型，右侧是 GreaterThan 节点类型。AndAlso 节点类型左侧的 Equal 节点类型左侧是 MemberAccess 节点类型，右侧是 Constant 节点类型，以此类推：

```
Lambda! NodeType: Lambda, Expr: => ((r.Country == "Brazil") AndAlso (r.Wins > 6))
> Parameter! NodeType: Parameter, Expr: r Param Type: Racer
> Body! NodeType: AndAlso, Expr: ((r.Country == "Brazil") AndAlso (r.Wins > 6))
> Left! NodeType: Equal, Expr: (r.Country == "Brazil") Method: op_Equality
> Left! NodeType: MemberAccess, Expr: r.Country Property: Country, Type: String
>>>> Member Expr! NodeType: Parameter, Expr: r Param Type: Racer
>>>> Right! NodeType: Constant, Expr: "Brazil" Const Value: Brazil
> Right! NodeType: GreaterThan, Expr: (r.Wins > 6)
> Left! NodeType: MemberAccess, Expr: r.Wins Member Name: Wins, Type: Int32
>>>> Member Expr! NodeType: Parameter, Expr: r Param Type: Racer
>>>> Right! NodeType: Constant, Expr: 6 Const Value: 6
```

使用 Expression<T> 类型的示例包括 Entity Framework Core 和 WCF 数据服务的客户端提供程序。这些技术定义带有 Expression<T> 参数的方法。这样，访问数据库的 LINQ 提供程序可以通过读取表达式来从数据库获取数据，从而创建运行时优化的查询。

## LINQ 提供程序

.NET 包含多个 LINQ 提供程序。LINQ 提供程序为特定数据源实现标准查询运算符。LINQ 提供程序可能实现比 LINQ 定义的更多扩展方法，但标准运算符至少必须实现。LINQ to XML 实现了与 XML 特别有用的其他方法，例如由 System.Xml.Linq 命名空间中的 Extensions 类定义的 Elements、Descendants 和 Ancestors 方法。

LINQ 提供程序的实现是根据命名空间和第一个参数的类型选择的。实现扩展方法的类所在的命名空间必须被打开；否则，扩展类不在作用域内。LINQ to Objects 定义的 Where 方法与 LINQ to Entities 定义的 Where 方法的参数不同。

LINQ to Objects 的 Where 方法由 Enumerable 类定义：

```
public static IEnumerable<TSource> Where<TSource>(
    this IEnumerable<TSource> source, Func<TSource, bool> predicate);
```

在 System.Linq 命名空间中，还有另一个实现 Where 运算符的类。此实现由 LINQ to Entities 使用。你可以在 Queryable 类中找到该实现：

```
public static IQueryable<TSource> Where<TSource>(
        this IQueryable<TSource> source,
        Expression<Func<TSource, bool>> predicate);
```

这两个类都在 System.Core 程序集的 System.Linq 命名空间中实现。编译器如何选择要使用的方法，Expression 类型有什么神奇之处？无论 lambda 表达式是使用 Func<TSource, bool> 参数还是 Expression<Func<TSource, bool>> 参数传递，lambda 表达式都是相同的——只有编译器的行为不同。选择是根据 source 参数完成的。编译器根据其参数选择最匹配的方法。Entity Framework Core 概念的属性是 DbSet<TEntity> 类型。DbSet<TEntity> 实现 IQueryable<TEntity>，因此 Entity Framework Core 使用 Queryable 类的 Where 方法。

## 摘要

本章描述并演示了 LINQ 查询以及查询所基于的语言构造，例如扩展方法和 lambda 表达式。你已经了解了各种 LINQ 查询运算符——不仅用于数据源的筛选和排序，还用于分区、分组、转换、联接等等。

通过并行 LINQ，你了解了较长的查询如何轻松并行化。

本章另一个重要概念是表达式树。表达式树使得可以在运行时构建到数据源的查询，因为树存储在程序集中。你可以在第 26 章中阅读其巨大优势。LINQ 是一个非常深入的主题，你可以参考附加章节 2 了解将 LINQ 与 XML 数据一起使用的信息。其他第三方提供程序也可供下载，例如 LINQ to MySQL、LINQ to Amazon、LINQ to Flickr、LINQ to LDAP 和 LINQ to SharePoint。无论你拥有何种数据源，使用 LINQ 都可以使用相同的查询语法。

下一章介绍函数式编程。许多较新的 C# 功能都基于这种编程范式。

## 13
## 使用 C# 进行函数式编程

## 本章内容

- 函数式编程概述
- 表达式主体成员
- 扩展方法
- using static 声明
- 局部函数
- 元组
- 模式匹配

## 本章的 WROX.COM 代码下载

你可以在 www.wrox.com 上找到本章的 wrox.com 代码下载。源代码也可在 https://github.com/ProfessionalCSharp/ProfessionalCSharp7 的 FunctionalProgramming 目录中找到。

本章的代码分为以下主要示例：

- ExpressionBodiedMembers
- LocalFunctions
- Tuples
- PatternMatching

## 什么是函数式编程？

C# 从来就不是纯粹的面向对象编程语言。从一开始，C# 就是一种面向组件的编程语言。面向组件是什么意思：C# 提供面向对象编程语言也使用的继承和多态；此外，

