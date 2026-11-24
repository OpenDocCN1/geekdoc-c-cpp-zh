# Task 4: Modify the PerformStressTest method

+   1. In the task list, locate the TODO - Update the PerformStressTest method task, and then double-click this task. This task is located in the StressTestCase class, in the PerformStressTest method.

+   2. In the PerformStressTest method, delete the TODO - Update the PerformStressTest method comment, and then add code to update the failureData member of the TestCaseResult object with a random number to simulate the data that is retrieved from the stress-testing equipment.

Hint: Use the Rand member of the Utility static class to generate a random number. This method contains a method called Next that returns a random number in a specified range. Pass the value int.MaxValue as the parameter to the Next method to generate a random number between 0 and this value. The value int.MaxValue field specifies the maximum value that the integer type supports.

Your code should resemble the following code example.

```
public void PerformStressTest()
{
    ...
    tcr.reasonForFailure = failureReasons[Utility.rand.Next(5)];
    tcr.failureData = Utility.Rand.Next(int.MaxValue);
    statistics.IncrementTests(false);
    ...
}
```

# Task 5: Display the failure data

+   1. In the task list, locate the TODO - Update the UI to display the binary string task, and then double-click this task. This task is located in the MainWindow class, in the doTests_Click method.

+   2. Modify the doTests_Click method to append the binary data that is contained in the failureData member to the failure information that is displayed in the user interface; append a space character followed by the result of the ToBinaryString method call to the end of the string that is added to the resultList.Items collection.

Your code should resemble the following code example.