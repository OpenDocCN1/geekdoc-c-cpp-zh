GenerateResult method of the TestManager class returns. The GenerateResult method simulates running a stress test and returns a TestCaseResult object that contains the result of the test and the reason for any failure.

# Task 5: Display the array contents

+   Locate the comment TODO - Display the TestCaseResult data. Delete the comment, and then add code that iterates through the results array. For each value in the array, perform the following tasks:

+   a. Evaluate the result value. If the result value is TestResult.Pass, increment the passCount value.
+   b. If the result value is TestResult.Fail, increment the failCount value, and add the ReasonForFailure string to the reasonsList list box that is displayed in the window.

Note: To add an item to a list box, you use the ListBox.Items.Add method and pass the item to add to the list as a parameter to the method.

# Task 6: Test the solution

+   1. Build the application and correct any errors.
+   2. Run the application.
+   3. In the MainWindow window, click Run Tests.
+   Verify that the Successes and Failures messages are displayed. Also verify that a message appears in the Failures list if failures occur.
+   4. Click Run Tests again to simulate running another batch of tests and display the results of these tests.
+   5. Close the application, and then return to Visual Studio.

# Exercise 3: Using a Class to Model a More Complex Type

In this exercise, you will define another type called StressTestCase that represents a stress test case for a girder. This type will be more complex than the