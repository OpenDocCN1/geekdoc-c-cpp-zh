

```
{
    ...
    Expressions.BinaryExpression lowerDateCondition =
    Expressions.Expression.GreaterThanOrEqual(
    testDateMember, lowerDate);
    //
    // Generate the expression:
    // item.TestDate <= endDate
    //
    Expressions.ConstantExpression upperDate =
    Expressions.Expression.Constant(endDate);
    Expressions.BinaryExpression upperDateCondition =
    Expressions.Expression.LessThanOrEqual(
    testDateMember, upperDate);
}
```

- 7. 添加代码，将 lowerDate 和 upperDate ExpressionTree 对象中的表达式合并为单个布尔表达式树，如果两个条件都为真则返回 true，否则返回 false；调用 Expressions.Expression.AndAlso 静态方法将表达式合并在一起，并将结果存储在 dateCondition 对象中。

> 注意：Expressions.Expression.AndAlso 方法将您刚刚创建的两个离散表达式 "item.TestDate >= startDate" 和 "item.TestDate <= endDate" 合并为一个 BinaryExpression 对象，该对象表示表达式 "item.TestDate >= startDate && item.TestDate <= endDate"。

您的代码应类似于以下代码示例。

```
if (dateRangeSpecified)
{
    // Combine the expressions with the && operator.
    dateCondition = Expressions.Expression.AndAlso(
    lowerDateCondition, upperDateCondition);
}
```

- 8. 生成项目并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 4：动态生成数值表达式树

- 1. 在任务列表中，找到“TODO - 完成 BuildNumericExpressionBody 方法”任务，然后双击该任务。此任务位于 BuildNumericExpressionBody 方法中。

此方法中的现有代码定义了一个名为 booleanCondition 的 BinaryExpression 对象。该对象将用于返回基于 short 整数值计算条件的表达式树。您将向此条件语句添加代码，以构建与以下代码示例中的表达式等效的表达式树，其中 propertyName 表示 propertyName 参数中的值。

```
item.PropertyName >= lowerRange && item.PropertyName <= upperRange
```

- 2. 删除“TODO - 完成 BuildNumericExpressionBody 方法”注释，然后通过执行以下任务来生成表达式的前半部分：

  - a. 创建一个名为 testProperty 的新 MemberInfo 对象。调用 GetProperty 方法，生成从 testResultType 类型参数中检索 propertyName 参数指定的属性的代码。

  - b. 创建一个名为 testMember 的 MemberExpression 对象，表示对 testProperty 对象指定的属性的访问；调用静态 Expression.MakeMemberAccess 方法，将 itemBeingQueried 参数和 testProperty 对象作为参数传递。

  - c. 通过调用 Expression.Constant 方法创建一个名为 lowerValue 的 ConstantExpression 对象。将 lowerRange 参数作为参数传递给方法调用。

  - d. 创建一个名为 lowerValueCondition 的 BinaryExpression 对象，将 testMember 和 lowerValue 表达式对象组合为 GreaterThanOrEqual 二元表达式。

> 提示：您的代码应构建目标表达式的前半部分，该部分表示“item.PropertyName >= lowerRange”，其中 PropertyName 表示 propertyName 参数的值。您的代码应使用与生成任务 3 中表达式时类似的语法。

您的代码应类似于以下代码示例。

```
private Expressions.BinaryExpression BuildNumericExpressionBody(bool
rangeSpecified, short lowerRange, short upperRange, Type
testResultType, string propertyName, Expressions.ParameterExpression
itemBeingQueried)
{
    ...
    if (rangeSpecified)
    {
        // Generate the expression:
        // item.<Property> >= lowerRange
        MemberInfo testProperty =
            testResultType.GetProperty(propertyName);
        Expressions.MemberExpression testMember =
            Expressions.Expression.MakeMemberAccess(
            itemBeingQueried, testProperty);
        Expressions.ConstantExpression lowerValue =
            Expressions.Expression.Constant(lowerRange);
        Expressions.BinaryExpression lowerValueCondition =
            Expressions.Expression.GreaterThanOrEqual(
            testMember, lowerValue);
        ...
    }
}
```

- 3. 通过执行以下任务来添加代码以生成目标表达式的后半部分：

  - a. 通过调用静态 Expression.Constant 方法创建一个名为 upperValue 的 ConstantExpression 对象。将 upperRange 参数作为参数传递给方法调用。

  - b. 创建一个名为 upperValueCondition 的 BinaryExpression 对象，将 testMember 和 upperValue 表达式对象组合为 LessThanOrEqual 二元表达式。

> **提示：** 您的代码应构建目标表达式的后半部分，该部分表示 "item.PropertyName <= upperRange"，其中 PropertyName 表示 propertyName 参数的值。您的代码应再次使用与生成任务 3 中表达式时类似的语法。

您的代码应类似于以下代码示例。

```
if (rangeSpecified)
{
    ...
    // Generate the expression:
    // item.<Property> <= upperRange
    // Expressions.ConstantExpression upperValue =
    //     Expressions.Expression.Constant(upperRange);

    Expressions.BinaryExpression upperValueCondition =
        Expressions.Expression.LessThanOrEqual(
            testMember, upperValue);
}
```

- 4. 在方法末尾，添加代码，将 booleanCondition 对象设置为使用静态 Expressions.Expression.AndAlso 方法合并 lowerValueCondition 和 upperValueCondition 表达式的表达式。

您的代码应类似于以下代码示例。

```
if (rangeSpecified)
{
    ...
    // Combine the expressions with &&
    booleanCondition =
        Expressions.Expression.AndAlso(
            lowerValueCondition, upperValueCondition);
}
```

- 5. 生成项目并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

# 任务 5：合并表达式树

- 1. 在任务列表中，找到“TODO - 完成 BuildLambdaExpressionBody 方法”任务，然后双击该任务。此任务位于 BuildLambdaExpressionBody 方法中。

此方法采用四个参数，用于定义用户可输入的每个可能条件的表达式树。如果缺少任何条件，则相应的表达式树为 null。此方法的目的是将这些表达式树合并在一起，形成一个包含用户输入的所有条件的总体表达式树。

此方法中的现有代码创建一个名为 body 的 Expression 对象。该对象将包含构成 LINQ 查询主体的合并二元表达式。如果用户未指定任何条件，则 body 对象将分配给包含布尔常量 true 的表达式树。此表达式树会导致检索所有项目。

- 2. 删除“TODO - 完成 BuildLambdaExpressionBody 方法”注释，然后添加代码以检查 dateCondition 参数是否为 null。如果不是，请将 body 对象设置为 dateCondition 表达式树。您的代码应类似于以下代码示例。

```
private Expressions.Expression BuildLambdaExpressionBody(...)
{
    ...
    Expressions.Expression body = null;
    if (dateCondition != null)
    {
        body = dateCondition;
    }
    ...
}
```

- 3. 添加代码以检查 temperatureCondition 参数是否为 null，如果不是，请执行以下任务：

  - a. 如果 body 对象为 null，请将 body 对象设置为 temperatureCondition 表达式树。

  - b. 如果 body 对象不为 null，请使用静态 Expressions.Expression.AndAlso 方法将 body 对象中的表达式树与 temperatureCondition 参数中的表达式树合并。将结果分配给 body 对象。

您的代码应类似于以下代码示例。

```
private Expressions.Expression BuildLambdaExpressionBody(...)
{
    ...
    // Add the temperatureCondition expression.
    if (temperatureCondition != null)
    {
        if (body == null)
        {
            body = temperatureCondition;
        }
    }
```

