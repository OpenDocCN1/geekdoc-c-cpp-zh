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
        //
        // item.<Property> >= LowerRange
        MemberInfo testProperty =
            testResultType.GetProperty(propertyName);

        Expressions.MemberExpression testMember =
            Expressions.Expression.MakeMemberAccess(
            itemBeingQueried, testProperty);

        Expressions.ConstantExpression lowerValue =
            Expressions.Expression.Constant(LowerRange);

        Expressions.BinaryExpression lowerValueCondition =
            Expressions.Expression.GreaterThanOrEqual(
            testMember, LowerValue);
        ...
    }
}
```

+   3. Add code to generate the second half of the target expression by performing the following tasks:

+   a. Create a ConstantExpression object named upperValue by invoking the static Expression.Constant method. Pass the upperRange parameter as a parameter to the method call.

+   b. Create a BinaryExpression object named upperValueCondition, which combines the testMember and upperValue expression objects into a LessThanOrEqual binary expression.

> Hint: Your code should build the second half of the target expression, which represents "itemPropertyName <= upperRange", where PropertyName represents the value of the propertyName parameter. Your code should again use similar syntax to that used to generate the expression in Task 3.