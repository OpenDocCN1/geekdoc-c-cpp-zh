leftmost descendant of a tree node. You can either type this code manually or use the Mod12GetLeftMostDescendant code snippet.

```
private Tree<TItem> GetLeftMostDescendant(Tree<TItem> node)
{
    while (node.LeftTree != null)
    {
        node = node.LeftTree;
    }
    return node;
}
```

13. Build the solution and correct any errors.

# Exercise 3: Implementing a Test Harness for the BinaryTree Project

In this exercise, you will modify the test harness to use the BinaryTree project.

The main tasks for this exercise are as follows:

+   1. Open the GenericTypes solution.
+   2. Import the TestHarness project.
+   3. Complete the test harness.
+   4. Test the BinaryTree project.

# Task 1: Open the GenericTypes solution

Note: Perform this task only if you have not been able to complete Exercise 2. If you have defined the IBinaryTree interface and built the Tree class successfully, proceed directly to Task 3: Complete the test harness.

+   - Open the GenericTypes solution in the E:\\Labfiles\\Lab 12\\Lab B\\Ex3\\Starter folder.

# Task 2: Import the TestHarness project

Note: Perform this task only if you have completed Exercise 2 successfully.