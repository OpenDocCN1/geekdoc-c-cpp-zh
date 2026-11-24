```
{
    resultList.Items.Add(
        currentTestResult.Value.Result.ToString() + " " +
        currentTestResult.Value.ReasonForFailure);
}
```

# Task 7: Test the solution

+   1. Build the solution and correct any errors:
+      • On the Build menu, click Build Solution. Correct any errors.
+   2. Run the application:
+      • On the Debug menu, click Start Without Debugging.
+   3. In the MainWindow window, click Run Stress Tests.
+      Verify that the application functions in the same way as before.
+   4. Close the application, and then return to Visual Studio.

# Task 8: Update the unit tests

+   1. In the task list, locate the TODO - Examine and run unit tests updated to deal with nullable type task, and then double-click this task. This task is located in the StressTestCaseTest class.

> Note: Most of the test cases are identical to those in Exercise 3. The only changes are in the GetStressTestResult and PerformStressTestTest methods.

+   2. Examine the GetStressTestResult method.

This method creates a new StressTestCase object. It then evaluates the HasValue property on the result of the GetStressTestResult method call to verify that the property contains no value. The test then calls the PerformStressTest method, which generates a TestCaseResult value in the StressTestCase object. The test method again evaluates the HasValue property to verify that a value now exists.

+   3. Examine the changes to the PerformStressTestTest method.