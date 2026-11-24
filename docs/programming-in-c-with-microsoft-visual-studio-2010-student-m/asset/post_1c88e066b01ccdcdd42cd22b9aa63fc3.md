
4. Add code that iterates through the `StressTestCase` objects in the `stressTestCases` array. For each `StressTestCase` object, add code to perform the following tasks:
- a. Set the `currentTestCase` object to refer to the `StressTestCase` object.
- b. Invoke the currentTestCase.PerformStressTest method on the currentTestCase object.
- c. Add the currentTestCase object to the testList list that is displayed in the window.
- d. Invoke the currentTestCase.GetStressTestResult method, and store the result in the currentTestResult object.
- e. Add a string to the resultList list box that is displayed in the window. This string should consist of the currentTestResult.Result value and the currentTestResult.ReasonForFailure message.
- Your code should resemble the following code example.

```
for (int i = 0; i < stressTestCases.Length; i++)
{
    currentTestCase = stressTestCases[i];
    currentTestCase.PerformStressTest();
    testList.Items.Add(currentTestCase);
    currentTestResult = currentTestCase.GetStressTestResult();
    resultList.Items.Add(currentTestResult.Result + " " +
    currentTestResult.ReasonForFailure);
}
...
```

## Task 8: Test the solution

- 1. Build the solution and correct any errors:
  - * On the Build menu, click Build Solution. Correct any errors.
- 2. Run the application:
  - * On the Debug menu, click Start Without Debugging.
- 3. In the MainWindow window, click Run Stress Tests.
  Verify that the Girder Tested list contains a list of different girder compositions and the Results list contains a series of test results.
- 4. Click Run Stress Tests again. You should see a different set of results.

- 5. Close the application, and then return to Visual Studio

## Task 9: Examine and run unit tests

- 1. In the task list, locate the TODO - Examine and Run Unit Tests task, and then double-click this task. This task is located in the StressTestCaseTest class.

- 2. Examine the StressTestCaseConstructorTest method.
  This method uses the parameterized constructor to create a new StressTestCase object that uses defined values. The method then uses a series of Assert statements to ensure that the properties of the created object match the values that are passed to the constructor.

- 3. Examine the StressTestCaseConstructorTest1 method.
  This method uses the default constructor to create a new StressTestCase object, passing no parameters. The method then uses a series of Assert statements to ensure that the properties of the created object match the intended default values.

- 4. Examine the GetStressTestResultTest method.
  This method creates a new StressTestCase object and then retrieves a TestCaseResult object by calling the StressTestCase.GetStressTestResult method. The test method then uses Assert statements to ensure that the TestCaseResult.Result and TestCaseResult.ReasonForFailure properties contain the expected values.

- 5. Examine the PerformStressTestTest method.
  This method creates a StressTestCase object, calls the PerformStressTest method, and then retrieves the TestCaseResult object. The method then checks that, if the test failed, the TestCaseResult.ReasonForFailure member contains some text. If the test passed, the method uses Assert statements to verify that the ReasonForFailure member contains no data. The method iterates 30 times.

- 6. Examine the ToStringTest method.
  This method creates a default StressTestCase object, and then verifies that the object's ToString method returns a string that contains the correct details.

- 7. Run all of the tests in the solution, and verify that all of the tests execute successfully:
  - a. On the Build menu, click Build Solution.
  - b. On the Test menu, point to Run, and then click All Tests in Solution.
  - c. Wait for the tests to run, and in the Test Results window, verify that all of the tests passed.

## Exercise 4: Using a Nullable Struct

### Task 1: Open the NullableStructs solution

- * Open the NullableStructs solution in the E:\Labfiles\Lab 6\Ex4\Starter folder:
  - a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
  - b. In the Open Project dialog box, move to the E:\Labfiles\Lab 6\Ex4\Starter folder, click NullableStructs.sln, and then click Open.

### Task 2: Modify the TestCaseResult field to make it nullable

- 1. Review the task list:
  - a. If the task list is not already visible, on the View menu, click Task List.
  - b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.
- 2. In the task list, locate the TODO - Make TestCaseResult nullable task, and then double-click this task. This task is located in the StressTestTypes class.
- 3. Remove the comment, and then modify the TestCaseResult member definition to allow it to store a null value.

Your code should resemble the following code example.

```
...
public TestCaseResult? TestCaseResult;
...
```

### Task 3: Modify the parameterized constructor to initialize the TestCaseResult member

- • In the StressTestCase parameterized constructor, remove the comment TODO - Initialize TestCaseResult to null, and then add code to initialize the TestCaseResult member to null.

Your code should resemble the following code example.

```
...
public StressTestCase(Material girderMaterial,
CrossSection crossSection,
int lengthInMm,
int heightInMm,
int widthInMm)
{
this.GirderMaterial = girderMaterial;
this.CrossSection = crossSection;
this.LengthInMm = lengthInMm;
this.HeightInMm = heightInMm;
this.WidthInMm = widthInMm;
this.TestCaseResult = null;
}
...
```

### Task 4: Modify the PerformStressTest method

- 1. In the PerformStressTest method, remove the comment TODO - Update the PerformStressTest method and work with the nullable type, and then add code to declare a new TestCaseResult variable named currentTestCase.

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

- 2. Modify the if statement to perform the following tasks:

- a. In all instances, modify the `currentTestCase` object rather than the `TestCaseResult` member.
- b. At the end of the if block, assign the `currentTestCase` object to the `TestCaseResult` member.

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

- 3. Modify the else block to perform the following tasks:

- a. Modify the `currentTestCase` object rather than the `TestCaseResult` member.
- b. At the end of the if block, store the `currentTestCase` object in the `TestCaseResult` member.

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

- • In the GetStressTestResult method, modify the method definition to return a nullable TestCaseResult value.

Your code should resemble the following code example.

```
...
public TestCaseResult? GetStressTestResult()
{
    ...
}
...
```

### Task 6: Modify the GetStressTestResult method call

- 1. In the task list, locate the TODO - Modify call to GetStressTestResult method to handle nulls task, and then double-click this task.

- 2. Remove the comment, and then modify the code to create a nullable TestCaseResult object named currentTestResult.

Your code should resemble the following code example.

```
...
StressTestCase currentStressTest;
TestCaseResult? currentTestResult;
for (int i = 0; i < stressTestCases.Length; i++)
{...

```

- 3. In the for block, after retrieving the value of the currentTestResult object from the currentStressTest.GetStressTestResult method, add code to check whether the currentTestResult object contains a value. If a value exists, add a string that contains the StressTestResult Result and ReasonForFailure properties to the resultList list box.

Your code should resemble the following code example.

```
...
for (int i = 0; i < stressTestCases.Length; i++)
{
    currentStressTest = stressTestCases[i];
    currentStressTest.PerformStressTest();
    testList.Items.Add(currentStressTest.ToString());
    currentTestResult = currentStressTest.GetStressTestResult();
    if (currentTestResult.HasValue)
    {

```
