+   a. Create a `ConstantExpression` object named `upperValue` by invoking the static `Expression.Constant` method. Pass the `upperRange` parameter as a parameter to the method call.

+   b. Create a `BinaryExpression` object named `upperValueCondition`, which combines the `testMember` and `upperValue` expression objects into a `LessThanOrEqual` binary expression.

**Hint:** Your code should build the second half of the target expression, which represents "`item.PropertyName <= upperRange`", where `PropertyName` represents the value of the `propertyName` parameter. Your code should again use similar syntax to that used to generate the expression in Task 3.

+   4. At the end of the method, add code to set the `booleanCondition` object to an expression that combines the `lowerValueCondition` and `upperValueCondition` expressions by using the static `Expressions.Expression.AndAlso` method.

+   5. Build the project and correct any errors.

# ▶ Task 5: Combine the expression trees

+   1. In the task list, locate the TODO - Complete the `BuildLambdaExpressionBody` method task, and then double-click this task. This task is located in the `BuildLambdaExpressionBody` method.
+   
+   This method takes four parameters that define the expression trees for each of the possible criteria that the user can enter. If any criteria are missing, the corresponding expression tree is null. The purpose of this method is to combine these expression trees together into an overall expression tree that includes all of the criteria that the user enters.
+   
+   The existing code in this method creates an `Expression` object named `body`. This object will contain the combined binary expressions that form the body of the LINQ query. If the user did not specify any criteria, the `body` object is assigned an expression tree that contains the Boolean constant `true`. This expression tree causes all items to be retrieved.

+   2. Delete the TODO - Complete the `BuildLambdaExpressionBody` method comment, and then add code to check whether the `dateCondition` parameter is null. If not, set the `body` object to the `dateCondition` expression tree.