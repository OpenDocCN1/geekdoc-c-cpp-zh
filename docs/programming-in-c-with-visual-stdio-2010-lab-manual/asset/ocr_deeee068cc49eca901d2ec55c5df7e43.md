+   5. In the task list, locate the TODO - Update the PerformStressTest method to handle statistics task, and then double-click this task. This method is located in the StressTestCase class.

+   6. Delete the TODO - Update the PerformStressTest method to handle statistics comment, and in the PerformStressTest method, add code to invoke the IncrementTests method on the statistics member when a test either passes or fails. If the test passes, specify the value true as the argument to the IncrementTests method. If the test fails, specify the value false as the argument to the IncrementTests method.

# Task 4: Display the statistics in the user interface

+   1. In the task list, locate the TODO - Update the UI to display statistics task, and then double-click this task. This task is located in the MainWindow class, at the end of the doTasks_Click method.

+   2. At the end of the doTasks_Click method, delete the comment and add code to perform the following tasks:

+   a. Create a new TestStatistics object named statistics. Initialize the object with the value that is returned by calling the StressTestCase.GetStatistics method.

+   b. In the statisticsLabel1 label, display the message "Number of tests: <tests>, Failures: <failures>", where tests is the number of tests that were executed, and failures is the number of tests that failed.

> Hint: Set the Content property of a Label control to display a message in that control.

+   c. Invoke the IncrementTests method on the statistics object, and pass true as a parameter.

+   d. Invoke the static GetStatistics method on the StressTestCase object, and store the result in the statistics variable.

+   e. In the statisticsLabel2 label, display the message "Number of tests: <tests>, Failures: <failures>", where tests is the number of tests that were executed, and failures is the number of tests that failed.

> Note: This demonstrates the principle of passing or returning by value. When the code first calls the GetStatistics method, a copy of the value is returned from the StressTestCase object. Therefore, when the code calls the IncrementTests method, the