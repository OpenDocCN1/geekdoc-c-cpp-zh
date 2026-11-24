b. Iterate through the **values** array, and add each value in the array to the **tree** object.
c. Return the **tree** object at the end of the method.
Your code should resemble the following code example.

```
public static Tree<TreeItem> BuildTree<TreeItem>
(TreeItem nodeValue, params TreeItem[] values)
where TreeItem : IComparable<TreeItem>
{
    Tree<TreeItem> tree = new Tree<TreeItem>(nodeValue);
    foreach (TreeItem item in values)
    {
        tree.Add(item);
    }
    return tree;
}
```

# Task 3: Modify the test harness to use the BuildTree method

+   1. In the task list, locate the TODO - Modify the test harness to use the BuildTree method task, and then double-click this task.

This task is located in the **Main** method of the Program.cs class file in the TestHarness project.

+   2. In the **Main** method, remove the existing code that instantiates the **tree** object and adds the first five values to the tree. Replace this code with a statement that calls the **BuildTree** method to create a new **Tree** object named **tree**, based on the integer type, with the following integer values:

+   a. 1
+   b. 4
+   c. 7
+   d. 3
+   e. 4
+   f. 5

Your code should resemble the following code example.