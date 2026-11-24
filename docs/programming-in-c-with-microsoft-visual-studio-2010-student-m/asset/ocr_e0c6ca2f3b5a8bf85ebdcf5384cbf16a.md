Your code should resemble the following code example.

```
if (dateRangeSpecified)
{
    ...
    Expressions.BinaryExpression lowerDateCondition =
        Expressions.Expression.GreaterThanOrEqual(
            testDateMember, lowerDate);
    // Generate the expression:
    // item.TestDate <= endDate
    Expressions.ConstantExpression upperDate =
        Expressions.Expression.Constant(endDate);
    Expressions.BinaryExpression upperDateCondition =
        Expressions.Expression.LessThanOrEqual(
            testDateMember, upperDate);
}
```

+   7. Add to the expressions in the lowerDate and upperDate ExpressionTree objects into a single Boolean expression tree that returns true if both conditions are true or false otherwise; call the Expressions.Expression.AndAlso static method to combine the expressions together, and store the result in the dateCondition object.

Note: The Expressions.Expression.AndAlso method combines the two discrete expressions that you just created, “item.TestDate >= startDate” and “Item.TestDate <= endDate” into a BinaryExpression object that represents the expression “Item.TestDate >= startDate && Item.TestDate <= endDate”.

Your code should resemble the following code example.

```
if (dateRangeSpecified)
{
    // Combine the expressions with the && operator.
    dateCondition = Expressions.Expression.AndAlso(
        lowerDateCondition, upperDateCondition);
}
```

+   8. Build the project and correct any errors:

+   • On the Build menu, click Build Solution. Correct any errors.