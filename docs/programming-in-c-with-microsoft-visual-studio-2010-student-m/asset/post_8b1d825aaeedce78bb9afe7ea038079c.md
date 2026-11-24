
Note: You will need to create a Type reference to the TestResult object, and the lambda expression should refer to the object item.

- a. Create a Type reference named testResultType by using the typeOf operator and passing a TestResult object as a parameter.
- b. Create a ParameterExpression object named itemBeingQueried by using the static Expressions.Expression.Parameter method. Specify the testResultType object and a string that contains the text "item" as parameters to the method.
- 3. In the BuildLambdaExpressionForOrderBy method, replace the TODO - Create a MemberExpression and MemberInfo object comment with code to perform the following tasks:
- a. Create a MemberExpression object named sortKey, and initialize this object to null.
- b. Create a MemberInfo object named property, and initialize this object to null.
- 4. Replace the TODO - Evaluate the orderByKey parameter to determine the property to sort by comment with code to evaluate the orderByKey parameter. Use the GetProperty method of the testResultType variable to generate code that retrieves the corresponding property value from the item that is specified as the parameter to the lambda expression. Store the result in the property variable. The following table lists the name of each property to use, depending on the value of the orderByKey parameter.

| orderByKey value | testResultType property to use |
|---|---|
| ByDate | "TestDate" |
| ByTemperature | "Temperature" |
| ByAppliedStress | "AppliedStress" |
| ByDeflection | "Deflection" |

Note: Near the beginning of the BuildLambdaExpressionForOrderBy method, a conditional statement prevents the method from performing this code if the orderByKey parameter has the value OrderByKey None; therefore, you do not need to check for this value.

- 5. Replace the TODO - Construct the expression that specifies the OrderBy field comment with code that retrieves the value that the property variable specifies from the item that the itemBeingQueried variable specifies. To do this, call the static Expressions.Expression.MakeMemberAccess method, and pass the itemBeingQueried expression tree and the property object as parameters to this method.
- 6. Replace the TODO - Create a UnaryExpression object to convert the sortKey object to a ValueType comment with code to create a new UnaryExpression object named convert by invoking the static Expressions.Expression.Convert method. Pass the sortKey object and the type of the ValueType type as parameters to the method call. This step is necessary because the possible sort keys are all value types, and they must be converted to ValueType objects for the ordering to function correctly.
- 7. Replace the TODO - Create the OrderBy lambda expression comment with code to combine the converted unary expression that contains the sort key and the itemBeingQueried variable into a lambda expression by using the static Expression.Lambda generic method. Specify the type Func<TestResult, ValueType> as the type parameter to the Lambda method; the resulting lambda expression takes a TestResult object as the parameter and returns a ValueType object.
- 8. Build the project and correct any errors.

## Task 7: Examine the CreateQuery method

- In the task list, locate the TODO - Examine the CreateQuery method task, and then double-click this task. This task is located in the CreateQuery method.

This method is the starting point for the lambda expression generation. The method accepts parameters that indicate which query criteria the lambda expression should include and the upper and lower ranges for each of these criteria.

The method first calls the BuildLambdaExpressionForQueryCriteria method to construct a lambda expression that incorporates the query criteria. It then calls the BuildLambdaExpressionForOrderBy method to construct the lambda expression that defines the sort order for retrieving the data. Note that, at this point, it is possible that either of these expressions may still be null if the user either did not specify any criteria or did not specify a sort key.

After the method creates the expression objects, it creates an IEnumerable generic collection named query that is based on the TestResult type, and it initializes the object with the data in the stressData parameter.

If the lambda expression that specifies the query criteria is not null, the method then filters the data in the IEnumerable collection by invoking the Where LINQ extension method on the collection. The parameter to the Where method is the lambda expression that contains the query criteria. Note that the Compile method of an Expression<TDelegate> object converts the expression tree into a compiled lambda expression that the CLR can execute.

If the lambda expression that defines the sort order is not null, this method then applies this lambda expression to the IEnumerable collection by using the OrderBy LINQ extension method. As before, the Compile method converts the expression tree that defines the sort key into code that can be executed by using the CLR.

If the user specifies that the query should return a limited number of rows, the Take LINQ extension method is applied to the IEnumerable collection with the limit that the user specifies.

Finally, the IEnumerable collection is returned to the caller. Note that this method does not run the LINQ query. This action occurs in the DisplayResults_Click method, when the code calls the Count method of the IEnumerable collection.

## Task 8: Test the solution

- 1. Run the application.
- 2. In the Stress Data Analyzer window, click Display to display all results with no query criteria, sort key, or limit to the number of items that are returned. Note the time that it takes to execute the query.

Note: This test is different from the test that you performed at the end of the first exercise. In the original application, the LINQ query used a lambda expression that contained criteria for all properties, whereas this test does not use any criteria. Therefore, the operation should be faster.

- 3. Select the Test Date and Temperature check boxes, modify the search criteria to the values in the following table, and then click Display again.

| Criteria | Value |
|---|---|
| Test Date | From 02/01/2009 To 02/28/2009 |
| Temperature | From 250 to 450 |

- 4. When the query is complete, examine the contents of the box in the lower part of the window. The search should return 1,676 values, as in the test in Exercise 1. However, the time it takes to execute the query should again be less than the time that you recorded in Exercise 1.
- 5. Clear the Test Date and Temperature check boxes, and then select the Limit? check box. Set the limit value to 2,000, and then click Display.

Note that when the number of rows is reduced, the time it takes to execute the query is substantially reduced.

- 6. In the Order By section, select Temperature, and then click Display again.

Note that the expression takes substantially longer to execute when a sort key is included in the expression.

- 7. Close the Stress Data Analyzer window, and then return to Visual Studio.
- 8. Close Visual Studio.

## Lab Review

### Review Questions

- In Exercise 1 of the lab, did the application perform deferred or early evaluation of the LINQ query?
- In Exercise 2, which static method did you use to construct an expression tree that represented a complete lambda expression?

### Review Questions

- 1. In Exercise 1 of the lab, did the application perform deferred or early evaluation of the LINQ query?
- 2. In Exercise 2, which static method did you use to construct an expression tree that represented a complete lambda expression?

## Module Review and Takeaways

- Review Questions
- Best Practices

### Review Questions

- 1. Which query operator would you use to implement filtering functionality on an enumerable collection?
- 2. Which extension method would you use to remove duplicate values from an enumerable collection?
- 3. How can you force early evaluation of a LINQ query?
- 4. When would you use an expression tree in an application?

### Best Practices Related to Using LINQ

Supplement or modify the following best practices for your own work situations:

- Use LINQ queries rather than manually writing your own code to retrieve data and to help reduce dependencies that your applications have on the structure that data sources use.
