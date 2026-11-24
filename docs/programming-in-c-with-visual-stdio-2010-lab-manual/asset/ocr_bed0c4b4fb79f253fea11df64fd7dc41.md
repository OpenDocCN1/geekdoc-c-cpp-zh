# Exercise 3: Implementing an Extension Method

In this exercise, you will add a long integer field to the TestCaseResult struct to hold this information. You will update the PerformStressTest method in the StressTestCase class to populate this field with simulated results. To display the data in this field as a binary string, you will add an extension method called ToBinaryString to the System.Int64 struct.

The main tasks for this exercise are as follows:

+   1. Open the StressTesting solution.
+   2. Define a new extension method.
+   3. Modify the TestCaseResult struct to include a long field.
+   4. Modify the PerformStressTest method.
+   5. Display the failure data.
+   6. Test the solution.
+   7. Examine and run unit tests.

# Task 1: Open the StressTesting solution

+   * Open the StressTesting solution in the E:\Labfiles\Lab 7\Ex3\Starter folder. This solution contains a copy of the solution from the previous exercise.

# Task 2: Define a new extension method

+   1. In the StressTest project, add a new public static class named Extensions, in a file named Extensions.cs:
+      a. In Solution Explorer, right-click the StressTest project, point to Add, and then click Class.
+      b. In the Add New Item - StressTest dialog box, in the Name box, type Extensions and then click Add.
+      c. Modify the Extensions class definition. This class should be a public static class.
+   2. In the Extensions class, add a new public static extension method named ToBinaryString. The method should take a 64-bit integer parameter named i and return a string value.