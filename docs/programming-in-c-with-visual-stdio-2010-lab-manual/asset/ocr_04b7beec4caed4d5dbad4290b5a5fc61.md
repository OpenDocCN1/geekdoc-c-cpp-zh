# ▶ Task 5: Define the LINQ query

+   1. In the task list, locate the TODO - Define the LINQ query task, and then double-click this task. This task is located in the CreateQuery method.

+   2. Replace the existing code in the method with code that defines an IEnumerable<TestResult> object called query. Initialize the query variable with a LINQ query that retrieves all of the TestResult objects in the stressData tree that meet the following criteria. The query should order returned values by the TestDate property. The query should evaluate each object by using the following criteria.
+   a. The value of the TestDate property is greater than or equal to the dateStart parameter value.
+   b. The value of the TestDate property is less than or equal to the dateEnd parameter value.
+   c. The value of the Temperature property is greater than or equal to the temperatureStart parameter value.
+   d. The value of the Temperature property is less than or equal to the temperatureEnd parameter value.
+   e. The value of the AppliedStress property is greater than or equal to the appliedStressStart parameter value.
+   f. The value of the AppliedStress property is less than or equal to the appliedStressEnd parameter value.
+   g. The value of the Deflection property is greater than or equal to the deflectionStart parameter value.
+   h. The value of the Deflection property is less than or equal to the deflectionEnd parameter value.

+   3. At the end of the method, return the query object.

+   4. Build the solution and correct any errors.

# ▶ Task 6: Execute the query

+   1. In the task list, locate the TODO - Execute the LINQ query task, and then double-click this task. This task is located in the FormatResults method. This method takes an enumerable collection of TestResult objects as a parameter and generates a string that contains a formatted list of TestResult objects. The