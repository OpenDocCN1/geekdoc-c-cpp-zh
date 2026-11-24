```
...
for (int i = 0; i < results.Length; i++)
{
    if (results[i].Result == TestResult.Pass)
        passCount++;
    else
    {
        failCount++;
        reasonsList.Items.Add(results[i].ReasonForFailure);
    }
}
...
```

# Task 6: Test the solution

+   1. Build the application and correct any errors:
+      * On the Build menu, click Build Solution. Correct any errors.
+   
+   2. Run the application:
+      * On the Debug menu, click Start Without Debugging.
+   
+   3. In the MainWindow window, click Run Tests.
+   
+      Verify that the Successes and Failures messages are displayed. Also verify that a message appears in the Failures list if failures occur.
+   
+   4. Click Run Tests again to simulate running another batch of tests and display the results of these tests.
+   
+   5. Close the application, and then return to Visual Studio.

# Exercise 3: Using a Class to Model a More Complex Type

# Task 1: Open the Classes solution

+   * Open the Classes solution in the E:\Labfiles\Lab 6\Ex3\Starter folder:
+     a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
+     b. In the Open Project dialog box, move to the E:\Labfiles\Lab 6\Ex3\Starter folder, click Classes.sln, and then click Open.