
## Task 8: Use the BinaryTreeTestHarness application to test the solution

- 1. In the BinaryTreeTestHarness project, open the Program.cs file.

This version of the BinaryTreeTestHarness project contains the same code and performs the same tests as in Exercise 1. However, it has been updated to test the enumerator functionality that you just added.

- 2. Examine the TestIteratorsIntegers method.

This method tests the iterator functionality that you just implemented, by using the same integer tree as in Exercise 1. The method builds the tree by invoking the CreateATreeOfIntegers method, and then uses a foreach statement to iterate through the list and print each value to the console. The method then attempts to iterate through the tree in reverse order, and print each item to the console.

> Note: You will add the functionality to enable reverse iteration of the tree in the next exercise. It is expected that attempting to reverse the tree will throw a NotImplementedException exception. The TestIteratorsIntegers method will catch this exception when it occurs, and print a message to the console.

- 3. Examine the TestIteratorsStrings method.

This method uses similar logic to the TestIteratorsIntegers method to test the iterator functionality of the BinaryTree object, but it uses the same string-based tree as the one you used in Exercise 1. The method uses the CreateATreeOfStrings method to build the tree, iterates through the tree, and then prints all items to the console. This method also attempts to display the data in the tree in reverse order, and will encounter a NotImplementedException exception (you will implement this feature in the next exercise).

- 4. Examine the TestIteratorsTestResults method.

This method uses similar logic to the TestIteratorsIntegers and TestIteratorsStrings methods to test the iterator functionality of the BinaryTree object. It uses a TestResult-based tree by invoking the CreateATreeOfTestResults method as in Exercise 1.

- 5. Run the BinaryTreeTestHarness application.

- 6. Verify that the output in the console window matches the following code example.

```
TestIntegerTree()
WalkTree()
-12
-8
0
5
5
10
10
11
14
15
Count: 10
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

This output matches the TestIntegerTree method output from Exercise 1, and confirms that you have not compromised existing functionality by adding the iterator functionality.

- 7. Press ENTER, and then verify that the output in the console window matches the following code example.

```
TestDeleteRootNodeInteger()
Before
-12
-8
0
5
5
10
10
11
14
15
Remove 10 twice
After
-12
-8
0
5
5
11
14
15
```

This output matches the **TestDeleteRootNodeInteger** method output from Exercise 1, and again confirms that existing functionality works as expected.

- 8. Press ENTER, and then verify that the output in the console window matches the following code example.

```
TestIteratorsIntegers()
In ascending order
-12
-8
0
5
5
10
10
11
14
15
In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

Note that the items in the list are displayed in numerical order, and note that the **Reverse** method displays a message that indicates that the **Reverse** functionality is not yet implemented.

- 9. Press ENTER, and then verify that the output in the console window matches the following code example.

```
TestStringTree()
WalkTree()
a279
d776
e762
he24
ho24
k203
k203
p936
r483
z837
Count: 10
Remove("p936")
Count: 9
Contains("p936"): False
Contains("a279"): True
IndexOf("he24"): 3
tree[3]: he24
```

This output matches the TestStringTree method output from Exercise 1.

- 10. Press ENTER, and then verify that the output in the console window matches the following code example.

```
TestDeleteRootNodeString()
Before
a279
d776
e762
h624
h624
h624
k203
k203
p936
p936
r483
z837
Remove k203 twice
After
a279
d776
e762
h624
h624
h624
p936
p936
r483
z837
```

This output matches the TestDeleteRootNodeString method output from Exercise 1.

- 11. Press ENTER, and then verify that the output in the console window matches the following code example.

```
TestIteratorsStrings()

In ascending order
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837

In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

Note that this represents the same test as you performed in step 8. It uses string data to verify the iterator functionality, and all items are displayed in alphabetical order.

- 12. Press ENTER, and then verify that the output in the console window matches the following code example.

```
TestTestResultTree()

WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

Count: 10
Remove(def266)

Count: 9
Contains(def266): False
Contains(def0): True
IndexOf(def114): 3
tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
```

This output matches the TestTestResultTree method output from Exercise 1.

- 13. Press ENTER, and then verify that the output in the console window matches the following code example.

```
TestDeleteRootNodeTestResults()

Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

Remove def190 twice

After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

This output matches the TestDeleteRootNodeTestResults method output from Exercise 1.

- 14. Press ENTER, and then verify that the output in the console window matches the following code example.

```
TestIteratorsTestResults()

In ascending order
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 152, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

Note that this represents the same test as you performed in steps 8 and 11. It uses TestResult object data to verify the iterator functionality, and all items are displayed in numerical order based on the value of the Deflection property.

- 15. Press ENTER twice to return to Visual Studio.

## Exercise 3: Implementing an Enumerator by Using an Iterator

The existing enumerator enables an application to iterate through the contents of a BinaryTree object in ascending order. However, some applications need to be able to iterate through a BinaryTree object in descending order. You have been asked to add a second enumerator to the BinaryTree class that can help to perform this task.

You will add an enumerator that enables a program to iterate through a BinaryTree object in reverse order. You will implement this enumerator by using an iterator.

The main tasks for this exercise are as follows:

- 1. Open the CustomCollections solution.
- 2. Add an enumerator to return an enumerator that iterates through data in reverse order.
- 3. Use the BinaryTreeTestHarness application to test the solution.

### Task 1: Open the CustomCollections solution

- Open the CustomCollections solution in the E:\Labfiles\Lab 13\Ex3\Starter folder.
