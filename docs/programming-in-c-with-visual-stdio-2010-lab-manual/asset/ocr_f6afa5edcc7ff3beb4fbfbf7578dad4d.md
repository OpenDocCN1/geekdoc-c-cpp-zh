# Task 3: Dynamically build the date expression tree

+   1. In the task list, locate the TODO - Complete the BuildDateExpressionBody method task, and then double-click this task. This task is located in the BuildDateExpressionBody method.

The existing code in this method defines a BinaryExpression object named dateCondition. This object will be used to return the expression tree that evaluates date values. The method then checks that the dateRangeSpecified parameter is true. You will add code to this conditional statement to build an expression tree that is equivalent to the condition in the following code example.

```
item.TestDate >= startDate && item.TestDate <= endDate
```

If the user did not specify any date criteria, this method returns a null expression tree.

+   2. Delete the TODO - Complete the BuildDateExpressionBody method comment, and then add code to create a new MemberInfo object named testDateProperty. Call the GetProperty method to generate code that retrieves the TestDate property from the testResultType type parameter. Pass the string "TestDate" as the parameter to the GetProperty method.

+   3. Add code to the method to create a MemberExpression object named testDateMember. Populate the object with the value that is returned by calling the Expression.MakeMemberAccess method, passing the itemBeingQueried parameter and the testDateProperty value as parameters to the method.

> Note: A MemberExpression object is an expression that represents access to a property of the object that is being queried. In this case, the object represents the item.TestDate property.

+   4. Add code to create an Expressions.ConstantExpression object named lowerDate, and populate the object with the result of calling the Expression.Expressions.Constant method. Pass the startDate parameter as a parameter to the method call.

> Note: A ConstantExpression object is an expression that represents the results of evaluating a constant value. In this case, the object represents the value in the startDate variable.