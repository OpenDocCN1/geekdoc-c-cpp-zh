

表示一个谓词，并将其转换为与 T-SQL 兼容的表达式（在本示例的范围内）。该任务由以下代码完成。请注意，实现相当敏捷（针对错误处理添加了一些小的扩展）——仅实现了当前任务所需的精确功能，这降低了示例的复杂性，但使得无数其他执行分支未被考虑。

```csharp
static string ConvertExpressionToTSQL(Expression expression) {
    switch (expression.NodeType) {
        case ExpressionType.Lambda:
            return ConvertLambdaExpressionToTSQL(
                (LambdaExpression)expression);
        case ExpressionType.Call:
            return ConvertMethodCallExpressionToTSQL(
                (MethodCallExpression)expression);
        case ExpressionType.Constant:
            return ConvertConstantExpressionToTSQL(
                (ConstantExpression)expression);
        case ExpressionType.MemberAccess:
            return ConvertMemberExpressionToTSQL(
                (MemberExpression)expression);
        default:
            return "Unsupported expression type";
    }
}
```

```csharp
static string ConvertLambdaExpressionToTSQL(
    LambdaExpression lambdaExpression) {
    // skipping things here, only interested in the body
    return ConvertExpressionToTSQL(lambdaExpression.Body);
}
```

```csharp
static string ConvertMethodCallExpressionToTSQL(
    MethodCallExpression methodCallExpression) {
    // the only method that's currently supported for an actual
    // conversion is String.Contains
    var stringContainsMethodInfo = typeof(String).GetMethod("Contains");
    if (methodCallExpression.Method == stringContainsMethodInfo) {
        return String.Format("CHARINDEX('{0}', {1}) > 0",
            ConvertExpressionToTSQL(methodCallExpression.Arguments[0]),
            ConvertExpressionToTSQL(methodCallExpression.Object));
    } else
        return ConvertUnknownMethodCallExpressionToTSQL(
            methodCallExpression.Method.Name, methodCallExpression.Arguments);
}
```

```csharp
static string ConvertMemberExpressionToTSQL(
    MemberExpression memberExpression) {
    return memberExpression.Member.Name;
}
```

```csharp
static string ConvertConstantExpressionToTSQL(
    ConstantExpression constantExpression) {
    return constantExpression.Value.ToString();
}

static string ConvertUnknownMethodCallExpressionToTSQL(
    string methodName,
    ReadOnlyCollection<Expression> methodArguments) {
    // try to build a somewhat helpful string for
    // method calls that aren't supported
    StringBuilder builder = new StringBuilder();
    builder.AppendFormat("UnsupportedMethod({0}", methodName);
    bool firstArg = true;
    foreach (var argument in methodArguments) {
        if (firstArg) {
            builder.Append(", ");
        }
        else {
            firstArg = false;
            builder.Append(ConvertExpressionToTSQL(argument));
        }
    }
    builder.Append(")");
    return builder.ToString();
}
```

查看这段代码，你可能会注意到它与 ExpressionDumper 的实现有相似之处。事实上，两者都是将给定表达式转换为其他格式的算法——对于 ExpressionDumper 来说是可读的输出格式，而对于本示例来说则是 SQL 格式。

## 生成表达式

从分析表达式到构建表达式的步骤并不困难。借助 ExpressionDumper 和 C# 编译器（就目前而言）的支持，可以轻松找出常见表达式在树中的表示方式。Expression 类拥有大量辅助函数，可轻松在运行时构建新的表达式树。这些表达式树随后可用于任何使用函数传递（通过编译表达式树）的 API，或直接使用表达式树的 API（例如 LINQ）。这可以是一种现代形式的动态查询，使用表达式树作为中间步骤，从而提高灵活性、安全性和类型安全性。

以下是 add 函数的表达式树：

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
}
```

这样的树使得查看正在使用的元素变得容易，借助 Expression 类中的辅助函数，构建相同的树也同样容易。以下是此函数的代码：

```csharp
ParameterExpression xParam = Expression.Parameter(typeof(int), "x");
ParameterExpression yParam = Expression.Parameter(typeof(int), "y");

var addExpr = Expression.Lambda<Func<int, int, int>>(
    Expression.Add(xParam, yParam), xParam, yParam);
```

从最内层元素开始，Expression.Add 用于创建子类型为 Add 的 BinaryExpression。它会传入用于操作的两个参数。结果随后传递给辅助 lambda Lambda<>，后者返回一个完全类型化的表达式树。第二行中 xParam、yParam 参数的略显奇怪的重复只是偶然——辅助函数 Lambda 将 lambda 表达式所采用的所有参数列表作为其最终参数。

本章的示例源代码包含一个稍微复杂的示例，用于为以下表达式构建表达式树：

```
(x, y) => (x + 11) > 30 && x < y
```

下载示例中的 SQL 转换算法也已扩展，因此可以处理各种 BinaryExpression 类型以及 ParameterExpression。以下是替换后的 ConvertExpressionToTSQL 方法，以及一些新的辅助方法。

```csharp
static string ConvertExpressionToTSQL(Expression expression) {
    switch (expression.NodeType) {
        case ExpressionType.Lambda:
            return ConvertLambdaExpressionToTSQL(
                (LambdaExpression)expression);
        case ExpressionType.Call:
            return ConvertMethodCallExpressionToTSQL(
                (MethodCallExpression)expression);
        case ExpressionType.Constant:
            return ConvertConstantExpressionToTSQL(
                (ConstantExpression)expression);
        case ExpressionType.MemberAccess:
            return ConvertMemberExpressionToTSQL(
                (MemberExpression)expression);
        case ExpressionType.Parameter:
            return ConvertParameterExpressionToTSQL(
                (ParameterExpression)expression);
        case ExpressionType.GreaterThan:
            return ConvertBinaryExpressionToTSQL(
                (BinaryExpression)expression);
        case ExpressionType.GreaterThanOrEqual:
            return ConvertBinaryExpressionToTSQL(
                (BinaryExpression)expression);
        case ExpressionType.LessThan:
            return ConvertBinaryExpressionToTSQL(
                (BinaryExpression)expression);
        case ExpressionType.LessThanOrEqual:
            return ConvertBinaryExpressionToTSQL(
                (BinaryExpression)expression);
        case ExpressionType.Equal:
            return ConvertBinaryExpressionToTSQL(
                (BinaryExpression)expression);
        case ExpressionType.AndAlso:
            return ConvertBinaryExpressionToTSQL(
                (BinaryExpression)expression);
        case ExpressionType.OrElse:
            return ConvertBinaryExpressionToTSQL(
                (BinaryExpression)expression);
        case ExpressionType.Add:
            return ConvertBinaryExpressionToTSQL(
                (BinaryExpression)expression);
        case ExpressionType.Subtract:
            return ConvertBinaryExpressionToTSQL(
                (BinaryExpression)expression);
        case ExpressionType.Multiply:
            return ConvertBinaryExpressionToTSQL(
                (BinaryExpression)expression);
        case ExpressionType.Divide:
            return ConvertBinaryExpressionToTSQL(
                (BinaryExpression)expression);
        default:
            return "unsupported expression type";
    }
}
```

```csharp
static string ConvertParameterExpressionToTSQL(
    ParameterExpression expression) {
    return expression.Name;
}
```

```csharp
static string ConvertBinaryExpressionToTSQL(
    BinaryExpression expression) {
    string op = "UNKNOWN_BINOP";
    switch (expression.NodeType) {
        case ExpressionType.GreaterThan:
            op = ">";
            break;
        case ExpressionType.GreaterThanOrEqual:
            op = ">=";
            break;
        case ExpressionType.LessThan:
            op = "<";
            break;
        case ExpressionType.LessThanOrEqual:
            op = "<=";
```

