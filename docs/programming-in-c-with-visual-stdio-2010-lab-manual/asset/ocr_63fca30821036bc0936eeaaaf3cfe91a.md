```
// Build Boolean expressions for each of the possible criteria
// that the user specifies.
// These methods calls may return null if the user did not
// specify criteria for a property.
dateCondition = BuildDateExpressionBody(
    dateRangeSpecified, startDate, endDate,
    testResultType, itemBeingQueried);
... }
```

+   5. Add code to the method to invoke the BuildNumericExpressionBody method, and store the result in the temperatureCondition object. Pass the following values as parameters to the method call:

+   a. temperatureRangeSpecified
+   b. fromTemperature
+   c. toTemperature
+   d. testResultType
+   e. A string that contains the value "Temperature"
+   f. itemBeingQueried

> Note: The BuildNumericExpressionBody method also returns a BinaryExpression object that will form part of the dynamic LINQ query. In this case, the data that this part of the query checks will contain numeric data rather than a DateTime value, and the name of the field that is being checked is Temperature. You will update the BuildNumericExpressionBody method later in the lab.

Your code should resemble the following code example.

```
dateCondition = BuildDateExpressionBody(
    dateRangeSpecified, startDate, endDate,
    testResultType, itemBeingQueried);
temperatureCondition = BuildNumericExpressionBody(
    temperatureRangeSpecified, fromTemperature, toTemperature,
    testResultType, "Temperature", itemBeingQueried);
```

+   6. Add code to the method to invoke the BuildNumericExpressionBody method, and store the result in the appliedStressCondition object. Pass the following values as parameters to the method call: