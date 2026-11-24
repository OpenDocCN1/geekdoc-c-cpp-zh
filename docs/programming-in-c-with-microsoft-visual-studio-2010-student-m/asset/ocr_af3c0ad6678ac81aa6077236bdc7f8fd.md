+   a. In Solution Explorer, right-click the Solution 'Module 10' node, point to Add, and then click Existing Project.

+   b. In the Add Existing Project dialog box, move to the E:\Labfiles\Lab 10\Lab C\Ex3\Starter\Exercise3TestHarness folder, click the Exercise3TestHarness project file, and then click Open.

+   2. Set the Exercise3TestHarness project as the startup project for the solution:

+   • In Solution Explorer, right-click Exercise3TestHarness, and then click Set as Startup Project.

# Task 2: Add code to test the operators in the Matrix class

+   1. Review the task list:

+   a. If the task list is not already visible, on the View menu, click Task List.

+   b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

+   2. Open the Program.cs file:

+   • In Solution Explorer, double-click Program.cs.

+   3. Review the Main method.

This method creates two 3x3 square matrices called matrix1 and matrix2 and populates them with sample data. The method then displays their contents to the console by using the ToString method.

+   4. Remove the TODO comment:

+   • Delete the following line of code.

```
// TODO: Add code to test the operators in the Matrix class.
```

+   5. Add a statement to write the message "Matrix 1 + Matrix 2:" to the console.

Your code should resemble the following code example.

```
Console.WriteLine("Matrix 1 + Matrix 2 :");
```

+   6. Add a statement to create a new Matrix object called matrix3 and populate it with the sum of the matrix1 and matrix2 objects.

Your code should resemble the following code example.