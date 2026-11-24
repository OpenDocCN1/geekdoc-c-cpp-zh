```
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

+   5. Replace the TODO - Construct the expression that specifies the OrderBy field comment with code that retrieves the value that the property variable specifies from the item that the itemBeingQueried variable specifies. To do this, call the static Expressions.Expression.MakeMemberAccess method, and pass the itemBeingQueried expression tree and the property object as parameters to this method.

Your code should resemble the following code example.

```
if (orderByKey != OrderByKey.None)
{
    ...

    // Construct an expression that specifies the value in the field
    // that the property object references in the TestResult object.
```