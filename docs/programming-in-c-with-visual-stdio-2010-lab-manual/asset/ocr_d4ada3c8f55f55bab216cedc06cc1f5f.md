# Scenario

Some of the encryption algorithms used by devices that Fabrikam, Inc. builds require calculating the GCD of sets of numbers, not just pairs. You have been asked to provide implementations of the Euclid algorithm that can calculate the GCD of three, four, or five integers.

The process for finding the GCD of three numbers x, y, and z is straightforward:

+   1. Calculate the GCD of x and y by using the algorithm for two numbers, and store the result in a variable r.
+   2. Calculate the GCD of r and z. The result is the GCD of x, y, and z.

You can apply the same technique to calculate the GCD of four or five integers:

+   • GCD(w, x, y, z) = GCD(w, GCD(x, y, z))
+   • GCD(v, w, x, y, z) = GCD(v, GCD(w, x, y, z))

The main tasks for this exercise are as follows:

+   1. Open the starter project.
+   2. Add overloaded methods to the GCDAlgorithms class.
+   3. Test the overloaded methods.
+   4. Create unit tests for the overloaded methods.

# Task 1: Open the starter project

+   • Open the Euclid solution in the E:\\Labfiles\\Lab 3\\Ex2\\Starter folder. This solution contains a completed copy of the code from Exercise 1.

# Task 2: Add overloaded methods to the GCDAlgorithms class

+   1. In Visual Studio, review the task list.
+   2. Use the Task List window to navigate to the TODO Exercise 2, Task 2 task.
+   3. In the GCDAlgorithms class, remove the TODO Exercise 2, Task 2 comment, and then declare an overloaded version of the FindGCEuclid method. The method should accept three integer parameters called a, b, and c, and return an integer value.