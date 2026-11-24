```
if (this.LeftTree != null)
{
    foreach (TItem item in this.LeftTree.Reverse())
    {
        yield return item;
    }
}
```

+   5. Build the solution and correct any errors:
+   * On the Build menu, click Build Solution.

# Task 3: Use the BinaryTreeTestHarness application to test the solution

+   1. In the BinaryTreeTestHarness project, open the Program.cs file.

This version of the BinaryTreeTestHarness project contains the same code and performs the same tests as in Exercise 2. Now that you have implemented the Reverse method in the Binary Tree object, the test application should not encounter the NotImplementedException exception in the TestIteratorsIntegers, TestIteratorsStrings, and TestIteratorsTestResults methods.

+   2. Run the BinaryTreeTestHarness application:
+   * On the Debug menu, click Start Without Debugging.

+   3. Verify that the output in the console window matches the following code example.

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