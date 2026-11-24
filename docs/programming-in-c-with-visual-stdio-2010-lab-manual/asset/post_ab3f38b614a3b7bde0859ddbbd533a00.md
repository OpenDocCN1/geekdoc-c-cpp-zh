
- On the Build menu, click Build Solution.
- On the Test menu, point to Run, and then click All Tests in Solution.
- Wait for the tests to run, and in the Test Results window, verify that all of the tests passed.

## Exercise 4: Using a Nullable Struct

### Task 1: Open the NullableStructs solution

- Open the NullableStructs solution in the E:\Labfiles\Lab 6\Ex4\Starter folder:
  - In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
  - In the Open Project dialog box, move to the E:\Labfiles\Lab 6\Ex4\Starter folder, click NullableStructs.sln, and then click Open.

### Task 2: Modify the TestCaseResult field to make it nullable

- Review the task list:
  - If the task list is not already visible, on the View menu, click Task List.
  - If the Task List is displaying User Tasks, in the drop-down list box click Comments.
- In the task list, locate the TODO - Make TestCaseResult nullable task, and then double-click this task. This task is located in the StressTestTypes class.
- Remove the comment, and then modify the TestCaseResult member definition to allow it to store a null value.

Your code should resemble the following code example.

```
...
public TestCaseResult? TestCaseResult;
...
```

### Task 3: Modify the parameterized constructor to initialize the TestCaseResult member

- In the StressTestCase parameterized constructor, remove the comment TODO – Initialize TestCaseResult to null, and then add code to initialize the TestCaseResult member to null.

Your code should resemble the following code example.

```
...
public StressTestCase(Material girdlerMaterial,
CrossSection crossSection,
int LengthInNm,
int heightInNm,
int widthInNm)
{
this.GirdlerMaterial = girdlerMaterial;
this.CrossSection = crossSection;
this.LengthInNm = lengthInNm;
this.HeightInNm = heightInNm;
this.WidthInNm = widthInNm;
this.TestCaseResult = null;
}
...
```

### Task 4: Modify the PerformStressTest method

- In the PerformStressTest method, remove the comment TODO – Update the PerformStressTest method and work with the nullable type, and then add code to declare a new TestCaseResult variable named currentTestCase.

Your code should resemble the following code example.

```
...
public void PerformStressTest()
{
TestCaseResult currentTestCase = new TestCaseResult();
// List of possible reasons for a failure.
string[] failureReasons = { "Fracture detected",
...
}
...
```

- Modify the if statement to perform the following tasks:
  - In all instances, modify the **currentTestCase** object rather than the **TestCaseResult** member.
  - At the end of the **if** block, assign the **currentTestCase** object to the **TestCaseResult** member.

Your code should resemble the following code example.

```
...
public void PerformStressTest()
{
    ...
    if (Utility.rand.Next(10) == 9)
    {
        currentTestCase.Result = TestResult.Fail;
        currentTestCase.ReasonForFailure =
            failureReasons[Utility.rand.Next(5)];
        TestCaseResult = currentTestCase;
    }
    ...
}
...
```

- Modify the **else** block to perform the following tasks:
  - Modify the **currentTestCase** object rather than the **TestCaseResult** member.
  - At the end of the **if** block, store the **currentTestCase** object in the **TestCaseResult** member.

Your code should resemble the following code example.

```
...
public void PerformStressTest()
{
    ...
    else
    {
        currentTestCase.Result = TestResult.Pass;
        TestCaseResult = currentTestCase;
    }
    ...
}
...
```

### Task 5: Modify the GetStressTestResult method

- In the GetStressTestResult method, modify the method definition to return a nullable TestCaseResult value.

Your code should resemble the following code example.

```
...
public TestCaseResult? GetStressTestResult()
{
    ...
} ...
```

### Task 6: Modify the GetStressTestResult method call

- In the task list, locate the TODO - Modify call to GetStressTestResult method to handle nulls task, and then double-click this task.
- Remove the comment, and then modify the code to create a nullable TestCaseResult object named currentTestResult.

Your code should resemble the following code example.

```
...
StressTestCase currentStressTest;
TestCaseResult? currentTestResult;
for (int i = 0; i < stressTestCases.Length; i++)
...
```

- In the for block, after retrieving the value of the currentTestResult object from the currentStressTest.GetStressTestResult method, add code to check whether the currentTestResult object contains a value. If a value exists, add a string that contains the StressTestResult Result and ReasonForFailure properties to the resultList box.

Your code should resemble the following code example.

```
...
for (int i = 0; i < stressTestCases.Length; i++)
{
    currentStressTest = stressTestCases[i];
    currentTestResult = currentStressTest.GetStressTestResult();
    resultList.Items.Add(currentTestResult.ToString());
    currentTestResult = currentStressTest.GetStressTestResult();
    if (currentTestResult.HasValue)
{
    resultList.Items.Add(
        currentTestResult.Value.Result.ToString() + " " +
        currentTestResult.Value.ReasonForFailure);
}
```

### Task 7: Test the solution

- Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.
- Run the application:
  - On the Debug menu, click Start Without Debugging.
- In the MainWindow window, click Run Stress Tests.
  Verify that the application functions in the same way as before.
- Close the application, and then return to Visual Studio.

### Task 8: Update the unit tests

- In the task list, locate the TODO - Examine and run unit tests updated to deal with nullable type task, and then double-click this task. This task is located in the StressTestCaseTest class.

> Note: Most of the test cases are identical to those in Exercise 3. The only changes are in the GetStressTestResult and PerformStressTestTest methods.

- Examine the GetStressTestResult method.

This method creates a new StressTestCase object. It then evaluates the HasValue property on the result of the GetStressTestResult method call to verify that the property contains no value. The test then calls the PerformStressTest method, which generates a TestCaseResult value in the StressTestCase object. The test method again evaluates the HasValue property to verify that a value now exists.

- Examine the changes to the PerformStressTestTest method.

This method creates a StressTestCase object and then calls the PerformStressTest method on that object. The method calls the GetStressTestResult method on the StressTestCase object and stores the result in a local nullable TestCaseResult object. The method then uses an Assert statement to evaluate the HasValue property of the TestCaseResult object to verify that the result is not null. The method then evaluates the Value property of the TestCaseResult object to determine whether the result indicates that the stress test failed or passed. If the stress test failed, an Assert statement is used to verify that the ReasonForFailure string contains a value. If the stress test passed, an Assert statement is used to verify that the ReasonForFailure string is null. The method iterates 30 times.

- Run all of the tests in the solution, and verify that all of the tests execute successfully:
  - On the Build menu, click Build Solution.
  - On the Test menu, point to Run, and then click All Tests in Solution.
  - Wait for the tests to run, and in the Test Results window, verify that all of the tests passed.
- Close Visual Studio:
  - On the File menu, click Exit.

## Module 7

## Lab Answer Key: Encapsulating Data and Methods

### Contents:

- Exercise 1: Hiding Data Members 2
- Exercise 2: Using Static Members to Share Data 7
- Exercise 3: Implementing an Extension Method 14
