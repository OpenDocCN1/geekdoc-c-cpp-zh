
```
if (this.LeftTree != null)
{
    foreach (TItem item in this.LeftTree.Reverse())
    {
        yield return item;
    }
}
```

- 5. Build the solution and correct any errors:
  - On the Build menu, click Build Solution.

## Task 3: Use the BinaryTreeTestHarness application to test the solution

- 1. In the BinaryTreeTestHarness project, open the Program.cs file.

This version of the BinaryTreeTestHarness project contains the same code and performs the same tests as in Exercise 2. Now that you have implemented the Reverse method in the Binary Tree object, the test application should not encounter the NotImplementedException exception in the TestIteratorsIntegers, TestIteratorsStrings, and TestIteratorsTestResults methods.

- 2. Run the BinaryTreeTestHarness application:
  - On the Debug menu, click Start Without Debugging.

- 3. Verify that the output in the console window matches the following code example.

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
```

```
Count: 10
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

This output matches the TestIntegerTree method output from Exercises 1 and 2, and confirms that you have not compromised existing functionality by adding the reverse iterator functionality.

- 4. Press ENTER, and then verify that the output in the console window matches the following code example.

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

This output matches the TestDeleteRootNodeInteger method output from Exercises 1 and 2, and again confirms that the existing functionality works as expected.

- 5. Press ENTER, and then verify that the output in the console window matches the following code example.

```
TestIteratorsIntegers()
In ascending order
-12
-8
0
5
5
5
10
10
11
14
15
In descending order
15
14
11
10
10
5
5
5
0
-8
-12
```

This output is similar to the TestIteratorsIntegers method in Exercise 2, but the Reverse method is now implemented, so the tree is also displayed in descending numerical order.

- 6. Press ENTER, and then verify that the output in the console window matches the following code example.

```
TestStringTree()
WalkTree()
a279
d776
```

```
e762
h624
h624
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
IndexOf("h624"): 3
tree[3]: h624
```

This output matches the TestStringTree method output from Exercises 1 and 2.

- 7. Press ENTER, and then verify that the output in the console window matches the following code example.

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
k203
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
```

```
h624
p936
r483
z837
```

This output matches the TestDeleteRootNodeString method output from Exercises 1 and 2.

- 8. Press ENTER, and then verify that the output in the console window matches the following code example.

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
k203
p936
r483
z837

In descending order
z837
r483
p936
k203
k203
k203
h624
h624
e762
d776
a279
```

This tests string data to verify the iterator functionality, and all items are displayed in alphabetical order, and then reverse alphabetical order.

- 9. Press ENTER, and then verify that the output in the console window matches the following code example.

```
TestTestResultTree()

WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
```

```
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 126, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 366, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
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

This output matches the TestTestResultTree method output from Exercises 1 and 2.

- 10. Press ENTER, and then verify that the output in the console window matches the following code example.

```
TestDeleteRootNodeTestResults()
Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 126, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 366, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Remove def190 twice
After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
```

```
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

This output matches the TestDeleteRootNodeTestResults method output from Exercises 1 and 2.

- 11. Press ENTER, and then verify that the output in the console window matches the following code example.

```
TestIteratorsTestResults()

In ascending order
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

In descending order
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
```

This test uses TestResult object data to verify iterator functionality. Therefore, all items are displayed in numerical order based on the value of the Deflection property, and then the list is reversed to display data in descending numerical order based on the value of the Deflection property.

- 12. Press ENTER twice to return to Visual Studio.
