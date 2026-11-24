```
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

+   4. Replace the TODO - Evaluate the orderByKey parameter to determine the property to sort by comment with code to evaluate the orderByKey parameter. Use the GetProperty method of the testResultType variable to generate code that retrieves the corresponding property value from the item that is specified as the parameter to the lambda expression. Store the result in the property variable. The following table lists the name of each property to use, depending on the value of the orderByKey parameter.

| orderByKey value | testResultType property to use |
|---|---|
| ByDate | "TestDate" |
| ByTemperature | "Temperature" |
| ByAppliedStress | "AppliedStress" |
| ByDeflection | "Deflection" |

Note: Near the beginning of the BuildLambdaExpressionForOrderBy method, a conditional statement prevents the method from performing this code if the orderByKey parameter has the value OrderByKey None; therefore, you do not need to check for this value.

Your code should resemble the following code example.