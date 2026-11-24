+   a. dateRangeSpecified
+   b. startDate
+   c. endDate
+   d. testResultType
+   e. itemBeingQueried

Note: The BuildDateExpressionBody method returns a BinaryExpression object that checks the stress test data against the startDate and endDate values. You will update the BuildDateExpressionBody method in the following task.

+   5. Add code to the method to invoke the BuildNumericExpressionBody method, and store the result in the temperatureCondition object. Pass the following values as parameters to the method call:
+   a. temperatureRangeSpecified
+   b. fromTemperature
+   c. toTemperature
+   d. testResultType
+   e. A string that contains the value "Temperature"
+   f. itemBeingQueried

Note: The BuildNumericExpressionBody method also returns a BinaryExpression object that will form part of the dynamic LINQ query. In this case, the data that this part of the query checks will contain numeric data rather than a DateTime value, and the name of the field that is being checked is Temperature. You will update the BuildNumericExpressionBody method later in the lab.

+   6. Add code to the method to invoke the BuildNumericExpressionBody method, and store the result in the appliedStressCondition object. Pass the following values as parameters to the method call:
+   a. appliedStressRangeSpecified
+   b. fromStressRange
+   c. toStressRange
+   d. testResultType