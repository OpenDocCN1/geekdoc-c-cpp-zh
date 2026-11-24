+   2. In the task list, locate the TODO - Update unit tests to resolve errors task, and then double-click this task. This task is located in the StressTestCaseTest unit test class.

+   3. In the StressTestCaseConstructorTest method, comment out the five Assert statements that cause errors.

+   4. Update the method to verify that the constructed object contains the correct member values by performing the following tasks:

> Hint: You cannot access the member data directly because you have just declared private members. The ToString method returns a string representation of the object, including the member data.

+   a. Before you instantiate the target object, declare a new string named expected and populate the string with the following data that represents the expected results of the test.

```
Material: Composite, CrossSection: CShaped, Length: 5000mm, Height: 32mm, Width: 18mm, No Stress Test Performed
```

+   b. At the end of the method, add an Assert statement that checks whether the expected string matches the output of the target.ToString method.

+   5. Update the StressTestCaseConstructorTest1 method and resolve the errors by performing the following tasks:

+   a. Comment out the five existing Assert statements.

+   b. Before the method creates the target object, create a new string that contains the expected result from a default StressTestCase class. This string is the same as the string that the previous test expects.

+   c. At the end of the method, add an Assert statement that checks whether the expected string matches the output of the target.ToString method.

+   6. Rebuild the solution and correct any errors.

+   7. Run all of the tests in the solution, and then verify that all of the tests execute successfully.