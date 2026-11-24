
```csharp
}
else
{
    body = Expressions.Expression.AndAlso(
        body, temperatureCondition);
}
...
}
```

- 4. Repeat the logic in Step 3 and add the expression tree that the appliedStressCondition parameter defines to the body expression tree.
- Your code should resemble the following code example.

```csharp
private Expressions.Expression BuildLambdaExpressionBody(...)
{
    ...
    // Repeat the same logic for the remaining condition expressions.
    if (appliedStressCondition != null)
    {
        if (body == null)
        {
            body = appliedStressCondition;
        }
        else
        {
            body = Expressions.Expression.AndAlso(
                body, appliedStressCondition);
        }
    }
    ...
}
```

- 5. Repeat the logic in Step 3 and add the expression tree that the deflectionCondition parameter defines to the body expression tree.
- Your code should resemble the following code example.

```csharp
private Expressions.Expression BuildLambdaExpressionBody(...)
{
    ...
    // Repeat the same logic for the remaining condition expressions.
    ...
    if (deflectionCondition != null)
```

```csharp
{
    if (body == null)
    {
        body = deflectionCondition;
    }
    else
    {
        body = Expressions.Expression.AndAlso(
            body, deflectionCondition);
    }
}
...
```

- 6. Build the project and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

## Task 6: Build a lambda expression for the OrderBy statement

- 1. In the task list, locate the TODO - Create the type reference and ParameterExpression in the BuildLambdaExpressionForOrderBy method task, and then double-click this task. This task is located in the BuildLambdaExpressionForOrderBy method.

The purpose of this method is to construct an expression that specifies the order in which the data should be retrieved. The parameter to this method is a value in the OrderByKey enumeration. This enumeration is defined as part of the application and contains the following values: ByDate, ByTemperature, ByAppliedStress, ByDeflection, and None. The following code example shows the form of the lambda expression that this method generates.

```
item => item.Property
```

In this example, Property references the property from the TestResult type that corresponds to the parameter that is passed into the method. If the user does not specify a sort key, this method returns a null value.

- 2. Delete the TODO - Create the type reference and ParameterExpression in the BuildLambdaExpressionForOrderBy method comment, and then add code to the method to create the ParameterExpression object that defines the parameter for the lambda expression by performing the following tasks:

Note: You will need to create a Type reference to the TestResult object, and the lambda expression should refer to the object item.

- a. Create a Type reference named testResultType by using the typeof operator and passing a TestResult object as a parameter.
- b. Create a ParameterExpression object named itemBeingQueried by using the static Expressions.Expression.Parameter method. Specify the testResultType object and a string that contains the text "item" as parameters to the method.

Your code should resemble the following code example.

```csharp
private Expressions.Expression<Func<TestResult, ValueType>>
BuildLambdaExpressionForOrderBy(OrderByKey orderByKey)
{
    ...

    if (orderByKey != OrderByKey.None)
    {
        // Create the expression that defines the parameter for the
        // lambda expression.
        // The type is TestResult, and the lambda expression refers to
        // it with the name "item".

        Type testResultType = typeof(TestResult);
        Expressions.ParameterExpression itemBeingQueried =
            Expressions.Expression.Parameter(testResultType, "item");
        ...
    }
    ...
}
```

- 3. In the BuildLambdaExpressionForOrderBy method, replace the TODO - Create a MemberExpression and MemberInfo object comment with code to perform the following tasks:

- a. Create a MemberExpression object named sortKey, and initialize this object to null.
- b. Create a MemberInfo object named property, and initialize this object to null.

Your code should resemble the following code example.

```csharp
if (orderByKey != OrderByKey.None)
{
    ...

    // Create the expression that will define the sort key that
    // the lambda expression returns.
    //
    // This expression will reference one of the properties in the
    // TestResult structure depending on the key that the user
    // specifies.

    Expressions.MemberExpression sortKey = null;
    MemberInfo property = null;

    ...
}
```

- 4. Replace the TODO - Evaluate the orderByKey parameter to determine the property to sort by comment with code to evaluate the orderByKey parameter. Use the GetProperty method of the testResultType variable to generate code that retrieves the corresponding property value from the item that is specified as the parameter to the lambda expression. Store the result in the property variable. The following table lists the name of each property to use, depending on the value of the orderByKey parameter.

| orderByKey value | testResultType property to use |
|---|---|
| ByDate | "TestDate" |
| ByTemperature | "Temperature" |
| ByAppliedStress | "AppliedStress" |
| ByDeflection | "Deflection" |

Note: Near the beginning of the BuildLambdaExpressionForOrderBy method, a conditional statement prevents the method from performing this code if the orderByKey parameter has the value OrderByKey.None; therefore, you do not need to check for this value.

Your code should resemble the following code example.

```csharp
if (orderByKey != OrderByKey.None)
{
    ...

    MemberInfo property = null;

    switch(orderByKey)
    {
        case OrderByKey.ByDate:
            // If the user selected the date column, set the property
            // object to TestDate.
            property = testResultType.GetProperty("TestDate");
            break;

        case OrderByKey.ByTemperature:
            // If the user selected the temperature column, set the
            // property object to Temperature.
            property = testResultType.GetProperty("Temperature");
            break;

        case OrderByKey.ByAppliedStress:
            // If the user selected the applied stress column, set the
            // property object to AppliedStress.
            property = testResultType.GetProperty("AppliedStress");
            break;

        case OrderByKey.ByDeflection:
            // If the user selected the deflection column, set the
            // property object to Deflection.
            property = testResultType.GetProperty("Deflection");
            break;
    }

    ...
}
```

- 5. Replace the TODO - Construct the expression that specifies the OrderBy field comment with code that retrieves the value that the property variable specifies from the item that the itemBeingQueried variable specifies. To do this, call the static Expressions.Expression.MakeMemberAccess method, and pass the itemBeingQueried expression tree and the property object as parameters to this method.

Your code should resemble the following code example.

```csharp
if (orderByKey != OrderByKey.None)
{
    ...

    // Construct an expression that specifies the value in the field
    // that the property object references in the TestResult object.

    sortKey = Expressions.Expression.MakeMemberAccess(
        itemBeingQueried, property);
    ...
}
```

- 6. Replace the TODO - Create a UnaryExpression object to convert the sortKey object to a ValueType comment with code to create a new UnaryExpression object named convert by invoking the static Expressions.Expression.Convert method. Pass the sortKey object and the type of the ValueType object as parameters to the method call. This step is necessary because the possible sort keys are all value types, and they must be converted to ValueType objects for the ordering to function correctly.

Your code should resemble the following code example.

```csharp
if (orderByKey != OrderByKey.None)
{
    ...
    // Cast the sortKey object to a ValueType object (ValueType is the
    // ancestor of all value types, including DateTime and short).
    Expressions.UnaryExpression convert =
        Expressions.Expression.Convert(sortKey, typeof(ValueType));
    ...
}
```

- 7. Replace the TODO - Create the OrderBy lambda expression comment with code to combine the converted unary expression that contains the sort key and the itemBeingQueried variable into a lambda expression by using the static Expression.Lambda generic method. Specify the type Func<TestResult, ValueType> as the type parameter to the Lambda method; the resulting lambda expression takes a TestResult object as the parameter and returns a ValueType object.

Your code should resemble the following code example.

```csharp
if (orderByKey != OrderByKey.None)
{
    ...
    // Build the lambda expression by using the parameter and the
    // expression that contains the sort key.
    Lambda = Expressions.Expression.Lambda<
        Func<TestResult, ValueType>>(convert, itemBeingQueried);
}
```

- 8. Build the project and correct any errors:
