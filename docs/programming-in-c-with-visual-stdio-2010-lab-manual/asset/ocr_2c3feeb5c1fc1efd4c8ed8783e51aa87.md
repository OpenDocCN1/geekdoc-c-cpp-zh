+   3. Modify the test harness to use the BuildTree method.

# Task 1: Open the GenericTypes solution

+   • Open the GenericTypes solution in the E:\Labfiles\Lab 12\Lab B\Ex4\Starter folder.

**Note:** The GenericTypes solution in the Ex4 folder is functionally the same as the code that you completed in Exercise 3. However, it includes an updated task list and a new test project to enable you to complete this exercise.

# Task 2: Create the BuildTree method

+   1. Review the task list.

+   2. In the task list, locate the TODO - Add the BuildTree generic method task, and then double-click this task. This task is located at the end of the Tree class.

+   3. Remove the TODO - Add the BuildTree generic method comment, and then add a public static generic method named BuildTree to the Tree class. The type parameter for the method should be called Treeltem, and the method should return a generic Tree<Treeltem> object. The Treeltem type parameter must represent a type that implements the generic IComparable interface. The method should take two parameters: a Treeltem object called nodeValue and a params array of Treeltem objects called values.

+   4. In the BuildTree method, add code to construct a new Tree object that uses the data that is passed in as the parameters by performing the following actions:

+   a. Define a new Tree object named tree that uses the Treeltem type parameter, and initialize the new Tree object by using the nodeValue parameter.

+   b. Iterate through the values array, and add each value in the array to the tree object.

+   c. Return the tree object at the end of the method.