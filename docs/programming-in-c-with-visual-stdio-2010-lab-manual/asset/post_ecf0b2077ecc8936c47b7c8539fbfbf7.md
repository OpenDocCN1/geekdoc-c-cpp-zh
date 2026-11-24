
- c. Call the heartBeatTimer.ReportProgress method, passing zero as the parameter.

Note: Use the += compound assignment operator to specify that the method will handle the DoWork event, define the signature of the lambda expression, and then use the => operator to denote the start of the body of the lambda expression.

- 5. Add a handler for the heartBeatTimer.ReportProgress event by using another lambda expression to create the method body. In the lambda expression body, add code to call the OnHeartBeat method, which raises the HeartBeat event.

- 6. At the end of the StartHeartBeat method, add a line of code to start the heartBeatTimer BackgroundWorker object running asynchronously.

## Task 7: Call the StartHeartBeat method when the MeasureDataDevice object starts running

- 1. In the task list, locate the TODO - Call StartHeartBeat() from StartCollecting method task, and then double-click this task. This task is located in the StartCollecting method.

- 2. Remove this comment, and add a line of code to invoke the StartHeartBeat method.

## Task 8: Dispose of the heartBeatTimer BackgroundWorker object when the MeasureDataDevice object is destroyed

- 1. In the task list, locate the TODO - dispose of the heartBeatTimer BackgroundWorker task, and then double-click this task. This task is located in the Dispose method.

- 2. Remove the comment and add code to check that the heartBeatTimer BackgroundWorker object is not null. If the heartBeatTimer object is not null, call the Dispose method of the BackgroundWorker object.

You have now updated the MeasureDataDevice abstract class to implement event handlers by using lambda expressions. To enable the application to benefit from these changes, you must modify the MeasureMassDevice class, which extends the MeasureDataDevice class.

## Task 9: Update the constructor for the MeasureMassDevice class

- 1. Open the MeasureMassDevice class file.
- 2. At the start of the class, modify the signature of the constructor to take an additional integer value named heartBeatInterval.
- 3. Modify the body of the constructor to store the value of the HeartBeatInterval member in the heartBeatInterval member.
- 4. Below the existing constructor, remove the TODO – Add a chained constructor that calls the previous constructor comment, and add a second constructor that accepts the following parameters:
  - a. A Units instance named deviceUnits.
  - b. A string instance named logFileName.
- 5. Modify the new constructor to implicitly call the existing constructor. Pass a value of 1000 as the heartBeatInterval parameter value.

## Task 10: Handle the HeartBeat event in the UI

- 1. In the task list, locate the TODO – Use a lambda expression to handle the HeartBeat event in the UI task, and then double-click this task. This task is located in the startCollecting_Click method in the code behind the MainWindow window in the Monitor project.
- 2. Remove the comment, and add a lambda expression to handle the deviceHeartBeat event. The lambda expression should take two parameters (name them o and args). In the body of the lambda expression, add code to update the heartBeatTimeStamp label with the text "HeartBeat Timestamp: timestamp" where timestamp is the value of the args.TimeStamp property.

> Hint: Set the Content property of a label to modify the text that the label displays.

## Task 11: Test the solution

- 1. Build the project and correct any errors.
- 2. Start the application.
- 3. Click Start Collecting, and verify that values begin to appear as before. Also note that the HeartBeat Timestamp value now updates once per second.
- 4. Click **Stop Collecting**, and verify that the **RawData** list box no longer updates. Note that the timestamp continues to update, because your code does not terminate the timestamp heartbeat when you stop collecting.
- 5. Click **Dispose Object**, and verify that the timestamp no longer updates.
- 6. Close the application, and then return to Visual Studio.
- 7. Close Visual Studio.

## Module 12
Lab Instructions: Using Collections and Building Generic Types

- Contents:
- Lab A: Using Collections
- Exercise 1: Optimizing a Method by Caching Data 3
- Lab B: Building Generic Types
- Exercise 1: Defining a Generic Interface 13
- Exercise 2: Implementing a Generic Interface 14
- Exercise 3: Implementing a Test Harness for the BinaryTree Project 20
- Exercise 4: Implementing a Generic Method 22

## Lab A: Using Collections

- Exercise 1: Optimizing a Method by Caching Data

| Virtual machine | 10266A-GEN-DEV |
|---|---|
| User name | Student |
| Password | Pa$$w0rd |

Estimated time: 20 minutes

### Objectives

After completing this lab, you will be able to use collection classes in applications that you develop.

### Introduction

In this lab, you will use a collection to cache data and optimize an algorithm that a method implements.

### Lab Setup

For this lab, you will use the available virtual machine environment. Before you begin the lab, you must:

- Start the 10266A-GEN-DEV virtual machine, and then log on by using the following credentials:
  - User name: Student
  - Password: Pa$$w0rd

## Lab Scenario

![](img/58e665958d3e4db56638a29e85f2aad9_220_0.png)

In an earlier project, you worked on the software for an engineering device that solved simultaneous equations by using Gaussian elimination. The functionality is fine, but the performance needs to be improved. Analysis has shown that the device frequently provides the same sets of input variables, so you have decided to add a caching capability.

### Exercise 1: Optimizing a Method by Caching Data

In this exercise, you will use a Hashtable collection to implement the memorization pattern in the Gaussian elimination method. When the calculation is complete, the result is stored in the Hashtable collection together with details of the parameters (the key will be a hash of the parameters, and the data will be a structure that holds the parameter values and the calculated result) before the method returns the result to the caller. If the method is called subsequently, the method first checks the Hashtable collection to determine whether the same parameter values have been used before. If they have, the method returns the result from the Hashtable collection rather than performing the lengthy, possibly time-consuming calculation.

The main tasks for this exercise are as follows:

- 1. Open the Collections solution.
- 2. Modify the Gauss class to implement the memorization pattern.
- 3. Test the solution.

### Task 1: Open the Collections solution

- 1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.
- 2. Open Visual Studio 2010.
- 3. Open the Collections solution in the E:\Labfiles\Lab 12\Lab A\Ex1\Starter folder.

### Task 2: Modify the Gauss class to implement the memorization pattern

- 1. In the TestHarness project, display the MainWindow.xaml window.

The MainWindow window implements a simple test harness to enable you to test the method that you will use to perform Gaussian elimination. This is a Windows® Presentation Foundation (WPF) application that enables a user to enter the coefficients for four simultaneous equations that consist of four variables (w, x, y, and z). It then uses Gaussian elimination to find a solution for these equations. The results are displayed in the lower part of the screen.

- 2. Review the task list.

- 3. In the task list, locate the TODO - Add a static Hashtable task, and then double-click this task.

This task is located in the GaussianElimination project, in the Gauss class.

- 4. At the top of the Gauss.cs file, at the end of the list of using statements, add a statement to bring the System.Collections namespace into scope.
- 5. Remove the comment, and then add code to define a static Hashtable object named results.
- 6. At the beginning of the SolveGaussian method, before the statements that create a deep copy of the parameters, add code to ensure that the results Hashtable object is initialized. Create a new instance of this object if it is currently null.
