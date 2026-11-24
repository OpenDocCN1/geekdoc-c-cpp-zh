+   a. appliedStressRangeSpecified
+   b. fromStressRange
+   c. toStressRange
+   d. testResultType
+   e. A string that contains the value "AppliedStress"
+   f. itemBeingQueried

Your code should resemble the following code example.

```
temperatureCondition = BuildNumericExpressionBody(
    temperatureRangeSpecified, fromTemperature, toTemperature,
    testResultType, "Temperature", itemBeingQueried);
appliedStressCondition = BuildNumericExpressionBody(
    appliedStressRangeSpecified, fromStressRange, toStressRange,
    testResultType, "AppliedStress", itemBeingQueried);
```

7. Add code to the method to invoke the BuildNumericExpressionBody method, and store the result in the deflectionCondition object. Pass the following values as parameters to the method call:

+   a. deflectionRangeSpecified
+   b. fromDeflection
+   c. toDeflection
+   d. testResultType
+   e. A string that contains the value "Deflection"
+   f. itemBeingQueried

Your code should resemble the following code example.

```
appliedStressCondition = BuildNumericExpressionBody(
    appliedStressRangeSpecified, fromStressRange, toStressRange,
    testResultType, "AppliedStress", itemBeingQueried);
deflectionCondition = BuildNumericExpressionBody(
    deflectionRangeSpecified, fromDeflection, toDeflection,
    testResultType, "Deflection", itemBeingQueried);
```

8. Add code to the method to invoke the BuildLambdaExpressionBody method, and store the result in a new Expressions.Expression object named body.