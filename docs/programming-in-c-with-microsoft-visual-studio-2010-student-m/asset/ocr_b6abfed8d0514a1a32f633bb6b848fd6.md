Note: The TestResult class implements the IComparable interface, and uses the Deflection property to compare instances of the TestResult object. Therefore, items in this tree are indexed by their Deflection property value.

In this case, the Remove method is tested with the TestResult object that has a Deflection value of 226. The indexer is tested with the TestResult object that has a Deflection value of 114.

+   7. Examine the TestDeleteRootNodeTestResult method.

This method uses similar logic to the TestDeleteRootNodeInteger and TestDeleteRootNodeString methods to test the Remove method functionality, using the same TestResult-based tree as the TestResultTree method. In this test, the TestResult object that has a Deflection value of 190 is removed twice to test root node removal.

+   8. Run the BinaryTreeTestHarness application:

+   • On the Debug menu, click Start Without Debugging.

+   9. Verify that the output in the console window resembles the following code example.

```
TestIntegerTree()
WalkTree()
-12
-8
0
0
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