# Task 5: Modify the GetStressTestResult method

+   • In the GetStressTestResult method, modify the method definition to return a nullable TestCaseResult value.

Your code should resemble the following code example.

```
...
public TestCaseResult? GetStressTestResult()
{
    ...
}
...
```

# Task 6: Modify the GetStressTestResult method call

+   1. In the task list, locate the TODO - Modify call to GetStressTestResult method to handle nulls task, and then double-click this task.

+   2. Remove the comment, and then modify the code to create a nullable TestCaseResult object named currentTestResult.

Your code should resemble the following code example.

```
...
StressTestCase currentStressTest;
TestCaseResult? currentTestResult;
for (int i = 0; i < stressTestCases.Length; i++)
{...

```

+   3. In the for block, after retrieving the value of the currentTestResult object from the currentStressTest.GetStressTestResult method, add code to check whether the currentTestResult object contains a value. If a value exists, add a string that contains the StressTestResult Result and ReasonForFailure properties to the resultList list box.

Your code should resemble the following code example.

```
...
for (int i = 0; i < stressTestCases.Length; i++)
{
    currentStressTest = stressTestCases[i];
    currentTestResult.PerformStressTest();
    testList.Items.Add(currentStressTest.ToString());
    currentTestResult = currentStressTest.GetStressTestResult();
    if (currentTestResult.HasValue)
    {

```