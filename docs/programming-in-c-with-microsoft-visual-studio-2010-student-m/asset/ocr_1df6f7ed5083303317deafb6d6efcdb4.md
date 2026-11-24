8. Add code to the method to invoke the BuildLambdaExpressionBody method, and store the result in a new Expressions.Expression object named body. Pass the dateCondition, temperatureCondition, appliedStressCondition, and deflectionCondition objects as parameters to the method.

Note: The BuildLambdaExpressionBody method takes the four expression objects, each of which evaluate a single property in a TestResult object, and combines them into a complete lambda expression that evaluates all of the properties that the user specifies criteria for. You will complete the BuildLambdaExpressionBody method later in the lab.

Your code should resemble the following code example.

```
if (dateRangeSpecified || temperatureRangeSpecified ||
appliedStressRangeSpecified || deflectionRangeSpecified)
{
    ...

    // Combine the Boolean expressions together into a single body.
    // Expressions.Expression body = BuildLambdaExpressionBody(
    //     dateCondition, temperatureCondition,
    //     appliedStressCondition, deflectionCondition);
    ...
}
```

9. Add code to the method to invoke the Expression.Lambda generic method, and store the response in the lambda object. The Expression.Lambda method should construct a lambda expression from the body of the lambda expressions in the body Expression object and the itemBeingQueried ParameterExpression object. Specify the delegate type Func<TestResult, bool> as the type parameter of the method.

Hint: The static Expression.Lambda method constructs an expression tree that represents a completed lambda expression, including the data that is being queried by the expression.

Your code should resemble the following code example.

```
if (dateRangeSpecified || temperatureRangeSpecified ||
appliedStressRangeSpecified || deflectionRangeSpecified)
{
    ...
}
```