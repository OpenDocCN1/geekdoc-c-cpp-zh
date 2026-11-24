# Lab B: Creating and Using Indexers

# Exercise 1: Implementing an Indexer to Access Bits in a Control Register

# Task 1: Open the starter project

+   1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.

+   2. Open Microsoft Visual Studio 2010:

+   Click Start, point to All Programs, click Microsoft Visual Studio 2010, and then click Microsoft Visual Studio 2010.

+   3. Open the Module10 solution in the E:\Labfiles\Lab 10\Lab B\Ex1\Starter folder:

+   a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.

+   b. In the Open Project dialog box, move to the E:\Labfiles\Lab 10\Lab B\Ex1\Starter folder, click Module10.sln, and then click Open.

# Task 2: Add an indexer to the ControlRegister class

+   1. Review the task list:

+   a. If the task list is not already visible, on the View menu, click Task List.

+   b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

+   2. Open the ControlRegister.cs file:

+   In Solution Explorer, double-click ControlRegister.cs.

+   3. Remove the comment TODO: Add an indexer to enable access to individual bits in the control register and add a public indexer to the class. The indexer should take an int called index as the parameter and return an int.

Your code should resemble the following code example.

```
public int this[int index]
{
}
```