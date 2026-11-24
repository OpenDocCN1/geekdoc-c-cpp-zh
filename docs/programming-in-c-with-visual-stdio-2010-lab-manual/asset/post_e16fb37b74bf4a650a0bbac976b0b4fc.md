
## Task 5: Define the LINQ query

- 1. In the task list, locate the TODO - Define the LINQ query task, and then double-click this task. This task is located in the CreateQuery method.

- 2. Replace the existing code in the method with code that defines an IEnumerable<TestResult> object called query. Initialize the query variable with a LINQ query that retrieves all of the TestResult objects in the stressData tree that meet the following criteria. The query should order returned values by the TestDate property. The query should evaluate each object by using the following criteria.
  - a. The value of the TestDate property is greater than or equal to the dateStart parameter value.
  - b. The value of the TestDate property is less than or equal to the dateEnd parameter value.
  - c. The value of the Temperature property is greater than or equal to the temperatureStart parameter value.
  - d. The value of the Temperature property is less than or equal to the temperatureEnd parameter value.
  - e. The value of the AppliedStress property is greater than or equal to the appliedStressStart parameter value.
  - f. The value of the AppliedStress property is less than or equal to the appliedStressEnd parameter value.
  - g. The value of the Deflection property is greater than or equal to the deflectionStart parameter value.
  - h. The value of the Deflection property is less than or equal to the deflectionEnd parameter value.

- 3. At the end of the method, return the query object.

- 4. Build the solution and correct any errors.

## Task 6: Execute the query

- 1. In the task list, locate the TODO - Execute the LINQ query task, and then double-click this task. This task is located in the FormatResults method. This method takes an enumerable collection of TestResult objects as a parameter and generates a string that contains a formatted list of TestResult objects. The parameter is the item that the CreateQuery method returns. Iterating through this list runs the LINQ query.

- 2. Delete the TODO - Execute the LINQ query comment, and then add code to the FormatResults method to perform the following task:

  - For each item that the query returns, format and append the details of each item to the builder StringBuilder object. Each item should be formatted to display the following properties in a double-tab delimited format:
    - i. TestDate
    - ii. Temperature
    - iii. AppliedStress
    - iv. Deflection

- 3. Build the solution and correct any errors.

## Task 7: Run the query by using a BackgroundWorker object

- 1. In the task list, locate the TODO - Add a BackgroundWorker DoWork event handler to invoke the query operation task, and then double-click this task. This task is located in the DisplayResults_Click method. This method calls the CreateQuery method to generate the LINQ query that matches the criteria that the user specifies, and it then runs the query to generate and format the results by using a BackgroundWorker object called workerThread.

- 2. Delete the TODO - Add a BackgroundWorker DoWork event handler to invoke the query operation comment, and then define an event handler for the workerThread.DoWork event. Add code to the event handler to invoke the FormatResults method, passing the query object as the parameter to the method. Store the value that the method returns in the Result parameter of the DoWork event handler.

- 3. Build the solution and correct any errors.

## Task 8: Display the results

- 1. Below the event handler for the DoWork event, add an event handler for the workerThread.RunWorkerComplete event. Add code to the event handler to perform the following tasks:
  - a. Update the results.Text property with the value of the Result parameter of the RunWorkerComplete event handler.
  - b. Enable the displayResults button.
  - c. Update the statusMessage status bar item to “Ready”.

- 2. Build the solution and correct any errors.

## Task 9: Test the solution

- 1. Run the application.

- 2. Click Display, and make a note of the Time (ms) value that is displayed next to the Display button.

- 3. Click Display two more times. The times for these operations will probably be lower than the time that the initial query took because the various internal data structures have already been initialized. Make a note of these times.

**Note:** The time that is displayed is the time that is required to fetch the data by using the LINQ query, but not the time that is taken to format and display this data. This is why the “Fetching results” message appears for several seconds after the data has been retrieved.

- 4. When the query is complete, examine the contents of the box in the lower part of the window. The search should return 40,641 values.

- 5. Use the DatePicker and slider controls to modify the search criteria to the values in the following table, and then click Display again.

| Criteria | Value |
|---|---|
| Test Date | From 02/01/2009 To 02/28/2009 |
| Temperature | From 250 to 450 |

- 6. When the query is complete, examine the contents of the box in the lower part of the window. The search should return 1,676 values. Note the time that it took to complete the search—the time should be less than the times that you recorded in Step 3. Keep a note of these values for comparison in Exercise 2.

- 7. Close the Stress Data Analyzer window, and then return to Visual Studio.

Currently, any search through the data uses all four criteria—date, temperature, applied stress, and deflection—regardless of the values that are specified in the UI. If the user does not change the default values for any criteria, the LINQ query that the application generates still contains criteria for each field. This is rather inefficient. However, you can construct dynamic LINQ queries to enable you to generate a custom query that is based only on the criteria that are specified at run time. You will implement this functionality in the next exercise.

## Exercise 2: Building Dynamic LINQ Queries

In this exercise, you will extend the WPF application to enable users to specify the sort sequence and limit the number of rows that are retrieved. You will modify the application to build a dynamic LINQ query that matches the users' specifications, run it, and display the results.

The main tasks for this exercise are as follows:

- 1. Open the StressDataAnalyzer solution.
- 2. Dynamically build a lambda expression for the query criteria.
- 3. Dynamically build the date expression tree.
- 4. Dynamically build numeric expression trees.
- 5. Combine the expression trees.
- 6. Build a lambda expression for the OrderBy statement.
- 7. Examine the CreateQuery method.
- 8. Test the solution.

## Task 1: Open the StressDataAnalyzer solution

- 1. Open the StressDataAnalyzer solution in the E:\Labfiles\Lab 14\Ex2\Starter folder.
- 2. Review the task list.
- 3. Examine the modified UI for the StressDataAnalyzer application. Note the following features of the application:

  - The UI is an extended version of that used in Exercise 1. The user can specify which criteria to apply by using check boxes. Any criteria that are not selected are not included in the LINQ query.
  - The user can change the order in which the data is displayed by selecting the appropriate option button in the Order By section of the window.
  - The user can limit the number of items that a query returns by selecting the Limit check box and by using the slider control to specify the number of items.

## Task 2: Dynamically build a lambda expression for the query criteria

- 1. In the task list, locate the TODO - Complete the BuildLambdaExpressionForQueryCriteria method task, and then double-click this task. This task is located in the BuildLambdaExpressionForQueryCriteria method.

The BuildLambdaExpressionForQueryCriteria method dynamically constructs a lambda expression from the values that are passed in as parameters. There are 12 parameters, which are divided into four groups. The dateRangeSpecified parameter is a Boolean value that indicates whether the user has selected the date criteria in the window, and the startDate and endDate parameters contain the start date and end date values that the user specifies. If the dateRangeSpecified parameter is false, the date is not included in the criteria for matching stress data. The same logic applies to the remaining parameters.

The value that the BuildLambdaExpressionForQueryCriteria method returns is an Expression object. The Expression type represents a strongly typed lambda expression as a data structure in the form of an expression tree. The type parameter is a delegate that indicates the form of the lambda expression. In the BuildLambdaExpressionForQueryCriteria method, the lambda expression takes a TestResult object and returns a Boolean value that indicates whether this object should be included in the results that are generated by running the lambda expression.

The existing code in this method creates a reference to an Expression object named lambda. You will add code to populate this object with an expression tree that represents a lambda expression that matches the query criteria that the 12 parameters specify. If the user does not specify any query criteria, this method returns a null value.
