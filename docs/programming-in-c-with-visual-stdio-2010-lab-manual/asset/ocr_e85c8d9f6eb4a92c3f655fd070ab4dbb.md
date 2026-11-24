# Task 1: Open the starter project

+   1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.
+   2. Open Visual Studio 2010.
+   3. Import the code snippets from the E:\Labfiles\Lab 10\Snippets folder.
+   4. Open the Module10 solution in the E:\Labfiles\Lab 10\Lab A\Ex1\Starter folder.

# Task 2: Add properties to the IMeasuringDeviceWithProperties interface

+   1. In Visual Studio, review the task list.
+   2. Open the IMeasuringDeviceWithProperties.cs file.
+   3. Remove the comment TODO: Add properties to the interface..
+   4. Add a read-only property to the interface of type Units called UnitsToUse.
+   5. Add a read-only property to the interface of type int[] called DataCaptured.
+   6. Add a read-only property to the interface of type int called MostRecentMeasure.
+   7. Add a read/write property to the interface of type string called LoggingFileName.
+   8. Build the solution and correct any errors.

# Exercise 2: Implementing Properties in a Class

# Scenario

In this exercise, you will modify the existing MeasureDataDevice class (which currently implements the IMeasuringDevice interface) to implement the IMeasuringDeviceWithProperties interface. When you implement the LoggingFileName property, you will implement logic in the set accessor that checks whether the log file is open, and if it is open, closes the file and opens a new log file with the updated name.

The main tasks for this exercise are as follows:

+   1. Open the starter project.