
- a. appliedStressRangeSpecified
- b. fromStressRange
- c. toStressRange
- d. testResultType
- e. A string that contains the value "AppliedStress"
- f. itemBeingQueried

Your code should resemble the following code example.

```
temperatureCondition = BuildNumericExpressionBody(
    temperatureRangeSpecified, fromTemperature, toTemperature,
    testResultType, "Temperature", itemBeingQueried);
appliedStressCondition = BuildNumericExpressionBody(
    appliedStressRangeSpecified, fromStressRange, toStressRange,
    testResultType, "AppliedStress", itemBeingQueried);
```

- 7. Add code to the method to invoke the BuildNumericExpressionBody method, and store the result in the deflectionCondition object. Pass the following values as parameters to the method call:

- a. deflectionRangeSpecified
- b. fromDeflection
- c. toDeflection
- d. testResultType
- e. A string that contains the value "Deflection"
- f. itemBeingQueried

Your code should resemble the following code example.

```
appliedStressCondition = BuildNumericExpressionBody(
    appliedStressRangeSpecified, fromStressRange, toStressRange,
    testResultType, "AppliedStress", itemBeingQueried);
deflectionCondition = BuildNumericExpressionBody(
    deflectionRangeSpecified, fromDeflection, toDeflection,
    testResultType, "Deflection", itemBeingQueried);
```

- 8. Add code to the method to invoke the BuildLambdaExpressionBody method, and store the result in a new Expressions.Expression object named body. Pass the dateCondition, temperatureCondition, appliedStressCondition, and deflectionCondition objects as parameters to the method.

**Note:** The BuildLambdaExpressionBody method takes the four expression objects, each of which evaluate a single property in a TestResult object, and combines them into a complete lambda expression that evaluates all of the properties that the user specifies criteria for. You will complete the BuildLambdaExpressionBody method later in the lab.

Your code should resemble the following code example.

```
if (dateRangeSpecified || temperatureRangeSpecified ||
    appliedStressRangeSpecified || deflectionRangeSpecified)
{
    ...

    // Combine the Boolean expressions together into a single body.
    Expressions.Expression body = BuildLambdaExpressionBody(
        dateCondition, temperatureCondition,
        appliedStressCondition, deflectionCondition);

    ...
}
```

- 9. Add code to the method to invoke the Expression.Lambda generic method, and store the response in the lambda object. The Expression.Lambda method should construct a lambda expression from the body of the lambda expressions in the body Expression object and the itemBeingQueried ParameterExpression object. Specify the delegate type Func<TestResult, bool> as the type parameter of the method.

**Hint:** The static Expression.Lambda method constructs an expression tree that represents a completed lambda expression, including the data that is being queried by the expression.

Your code should resemble the following code example.

```
if (dateRangeSpecified || temperatureRangeSpecified ||
    appliedStressRangeSpecified || deflectionRangeSpecified)
{
    ...

    // Build the lambda expression by using the parameter and the
    // body expressions.
}
```

lambda = Expressions.Expression.Lambda<Func<TestResult, bool>>(body, itemBeingQueried); }

- 10. Build the project and correct any errors:

  - On the Build menu, click Build Solution. Correct any errors.

## Task 3: Dynamically build the date expression tree

- 1. In the task list, locate the TODO - Complete the BuildDateExpressionBody method task, and then double-click this task. This task is located in the BuildDateExpressionBody method.

The existing code in this method defines a BinaryExpression object named dateCondition. This object will be used to return the expression tree that evaluates date values. The method then checks that the dateRangeSpecified parameter is true. You will add code to this conditional statement to build an expression tree that is equivalent to the condition in the following code example.

```
item.TestDate >= startDate && item.TestDate <= endDate
```

If the user did not specify any date criteria, this method returns a null expression tree.

- 2. Delete the TODO - Complete the BuildDateExpressionBody method comment, and then add code to create a new MemberInfo object named testDateProperty. Call GetProperty method to generate code that retrieves the TestDate property from the testResultType type parameter. Pass the string "TestDate" as the parameter to the GetProperty method.

Your code should resemble the following code example.

```
if (dateRangeSpecified) {
// Generate the expression:
// item.TestDate >= startDate
MemberInfo testDateProperty =
testResultType.GetProperty("TestDate");
...
}
```

- 3. Add code to the method to create a MemberExpression object named testDateMember. Populate the object with the value that is returned by calling the Expression.MakeMemberAccess method, passing the itemBeingQueried parameter and the testDateProperty value as parameters to the method.

**Note:** A MemberExpression object is an expression that represents access to a property of the object that is being queried. In this case, the object represents the item.TestDate property.

Your code should resemble the following code example.

```
if (dateRangeSpecified)
{
    MemberInfo testDateProperty =
        testResultType.GetProperty("TestDate");

    Expressions.MemberExpression testDateMember =
        Expressions.Expression.MakeMemberAccess(
            itemBeingQueried, testDateProperty);
}
```

- 4. Add code to create an Expressions.ConstantExpression object named lowerDate, and populate the object with the result of calling the Expressions.Expression.Constant method. Pass the startDate parameter as a parameter to the method call.

**Note:** A ConstantExpression object is an expression that represents the results of evaluating a constant value. In this case, the object represents the value in the startDate variable.

Your code should resemble the following code example.

```
if (dateRangeSpecified)
{
    ...
    Expressions.MemberExpression testDateMember =
        Expressions.Expression.MakeMemberAccess(
            itemBeingQueried, testDateProperty);

    Expressions.ConstantExpression lowerDate =
    Expressions.Expression.Constant(startDate);
}
```

- 5. Add code to create an Expressions.BinaryExpression object named lowerDateCondition, and populate the object with the result of calling the Expressions.Expression.GreaterThanOrEqual method. Pass the testDateMember and lowerDate objects as parameters to the method call.

Note: The GreaterThanOrEqual method generates a binary expression that combines the testDateMember object (representing the “this.startDate” portion of the expression) and the lowerDate object (representing the “startDate” portion of the expression) to generate a tree for the expression “this.startDate >= startDate”.

Your code should resemble the following code example.

```
if (dateRangeSpecified)
{
    ...
    Expressions.ConstantExpression lowerDate =
    Expressions.Expression.Constant(startDate);
    Expressions.BinaryExpression lowerDateCondition =
    Expressions.Expression.GreaterThanOrEqual(
    testDateMember, lowerDate);
}
```

- 6. By using the same principles that you saw in Steps 4 and 5, add code to perform the following tasks:

- a. Create a ConstantExpression object named upperDate by passing the endDate parameter as a parameter to the method call.

- b. Create a BinaryExpression object named upperDateCondition by invoking the Expression.LessThanOrEqual method. Pass the testDateMember and upperDate objects as parameters to the method call.

Note: This code should build the second part of the date evaluation expression, which represents “endDate <= testDateMember”.

Your code should resemble the following code example.

```
if (dateRangeSpecified)
```
