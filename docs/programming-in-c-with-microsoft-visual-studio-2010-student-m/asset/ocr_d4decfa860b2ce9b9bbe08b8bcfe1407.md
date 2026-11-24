+   3. Set the TestHarness project as the startup project:

+   • In Solution Explorer, right-click TestHarness, and then click Set as Startup Project.

# Task 3: Complete the test harness

+   1. Open the Program.cs file:

+   • In Solution Explorer, in the TestHarness project, double-click Program.cs.

+   2. In the Main method, add code to instantiate a new IBinaryTree object named tree, using int as the type parameter. Pass the value 5 to the constructor. This code creates a new binary tree of integers and adds an initial node that contains the value 5.

Your code should resemble the following code example.

```
...
static void Main(string[] args)
{
    IBinaryTree<int> tree = new Tree<int>(5);
}
...
```

+   3. Add code to the Main method to add the following values to the tree, in the following order:

+   a. 1
+   b. 4
+   c. 7
+   d. 3
+   e. 4

Your code should resemble the following code example.

```
...
static void Main(string[] args)
{
    IBinaryTree<int> tree = new Tree<int>(5);
    tree.Add(1);
    tree.Add(4);
```