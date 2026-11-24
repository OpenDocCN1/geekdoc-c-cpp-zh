```
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 129, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

Note that this represents the same test as you performed in steps 8 and 11. It uses TestResult object data to verify the iterator functionality, and all items are displayed in numerical order based on the value of the Deflection property.

+   15. Press ENTER twice to return to Visual Studio.

# Exercise 3: Implementing an Enumerator by Using an Iterator

The existing enumerator enables an application to iterate through the contents of a BinaryTree object in ascending order. However, some applications need to be able to iterate through a BinaryTree object in descending order. You have been asked to add a second enumerator to the BinaryTree class that can help to perform this task.

You will add an enumerator that enables a program to iterate through a BinaryTree object in reverse order. You will implement this enumerator by using an iterator.

The main tasks for this exercise are as follows:

+   1. Open the CustomCollections solution.
+   2. Add an enumerator to return an enumerator that iterates through data in reverse order.
+   3. Use the BinaryTreeTestHarness application to test the solution.

# Task 1: Open the CustomCollections solution

+   Open the CustomCollections solution in the E:\Labfiles\Lab 13\Ex3\Starter folder.