```
... select result;
 return query;
}
```

+   4. Build the solution and correct any errors:

+   • On the Build menu, click Build Solution. Correct any errors.

# # Task 6: Execute the query

+   1. In the task list, locate the TODO - Execute the LINQ query task, and then double-click this task. This task is located in the FormatResults method. This method takes an enumerable collection of TestResult objects as a parameter and generates a string that contains a formatted list of TestResult objects. The parameter is the item that the CreateQuery method returns. Iterating through this list runs the LINQ query.

+   2. Delete the TODO - Execute the LINQ query comment, and then add code to the FormatResults method to perform the following task:

+   • For each item that the query returns, format and append the details of each item to the builder StringBuilder object. Each item should be formatted to display the following properties in a double-tab delimited format:

+   i. TestDate
+   ii. Temperature
+   iii. AppliedStress
+   iv. Deflection

Your code should resemble the following code example.

```
private string FormatResults(IEnumerable<TestResult> query)
{
    ...
    builder.Append("TestDate\t\tTemperature\tApplied Stress\tDeflection\n");
    // Iterate through the results and format each item found.
    foreach (var item in query)
    {
        builder.Append(String.Format("{0:d}\t\t{1}\t\t{2}\t\t{3}\n",
```