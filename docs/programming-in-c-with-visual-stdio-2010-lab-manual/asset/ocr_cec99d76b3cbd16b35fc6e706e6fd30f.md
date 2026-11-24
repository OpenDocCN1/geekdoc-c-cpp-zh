# Task 3: Modify the parameterized constructor to initialize the TestCaseResult member

+   - In the StressTest parameterized constructor, remove the comment TODO – Initialize TestCaseResult to null, and then add code to initialize the TestCaseResult member to null.

# Task 4: Modify the PerformStressTest method

+   1. In the PerformStressTest method, remove the comment TODO – Update the PerformStressTest method and work with the nullable type, and then add code to declare a new TestCaseResult variable named currentTestCase.
+   2. Modify the if statement to perform the following tasks:
+      a. In all instances, modify the currentTestCase object rather than the TestCaseResult member.
+      b. At the end of the if block, assign the currentTestCase object to the TestCaseResult member.
+   3. Modify the else block to perform the following tasks:
+      a. Modify the currentTestCase object rather than the TestCaseResult member.
+      b. At the end of the if block, store the currentTestCase object in the TestCaseResult member.

# Task 5: Modify the GetStressTestResult method

+   - In the GetStressTestResult method, modify the method definition to return a nullable TestCaseResult value.

# Task 6: Modify the GetStressTestResult method call

+   1. In the task list, locate the TODO - Modify call to GetStressTestResult method to handle nulls task, and then double-click this task.
+   2. Remove the comment, and then modify the code to create a nullable TestCaseResult object named currentTestResult.
+   3. In the for block, after retrieving the value of the currentTestResult object from the currentStressTest.GetStressTestResult method, add code to check whether the currentTestResult object contains a value. If a value exists, add a