
```
{
    node.CopyNodeToThis(node.LeftTree);
}
else
// The tree node has two children - replace the tree node's value
// with its "in order successor" node value and then remove the
// in order successor node.
{
    // Find the in order successor - the leftmost descendant of
    // its RightTree node.
    Tree<TItem> successor = GetLeftMostDescendant(node.RightTree);

    // Copy the node value from the in order successor.
    node.NodeData = successor.NodeData;

    // Remove the in order successor node.
    if (node.RightTree.RightTree == null &&
        node.RightTree.LeftTree == null)
    {
        node.RightTree = null; // The successor node had no
                               // children.
    }
    else
    {
        node.RightTree.Remove(successor.NodeData);
    }
}
```

- 11. After the RemoveNodeWithChildren method, add the CopyNodeToThis method, as the following code example shows. The RemoveNodeWithChildren method calls this method to copy another node's property values into the current node. You can either type this code manually or use the Mod12CopyNodeToThis code snippet.

```csharp
private void CopyNodeToThis(Tree<TItem> node)
{
    this.NodeData = node.NodeData;
    this.LeftTree = node.LeftTree;
    this.RightTree = node.RightTree;
}
```

- 12. After the CopyNodeToThis method, add the GetLeftMostDescendant method, as the following code example shows. The RemoveNodeWithChildren method also calls this method to retrieve the leftmost descendant of a tree node. You can either type this code manually or use the Mod12GetLeftMostDescendant code snippet.

```csharp
private Tree<TItem> GetLeftMostDescendant(Tree<TItem> node)
{
    while (node.LeftTree != null)
    {
        node = node.LeftTree;
    }
    return node;
}
```

- 13. Build the solution and correct any errors.

## Exercise 3: Implementing a Test Harness for the BinaryTree Project

In this exercise, you will modify the test harness to use the BinaryTree project.

The main tasks for this exercise are as follows:

- 1. Open the GenericTypes solution.
- 2. Import the TestHarness project.
- 3. Complete the test harness.
- 4. Test the BinaryTree project.

### Task 1: Open the GenericTypes solution

> **Note:** Perform this task only if you have not been able to complete Exercise 2. If you have defined the **IBinaryTree** interface and built the **Tree** class successfully, proceed directly to **Task 3: Complete the test harness.**

- Open the GenericTypes solution in the E:\Labfiles\Lab 12\Lab B\Ex3\Starter folder.

### Task 2: Import the TestHarness project

> **Note:** Perform this task only if you have completed Exercise 2 successfully.

- 1. Import the TestHarness project in the E:\Labfiles\Lab 12\Lab B\Ex3\Starter\TestHarness folder into the GenericTypes solution.
- 2. In the TestHarness project, update the reference to the BinaryTree project.
- 3. Set the TestHarness project as the startup project.

### Task 3: Complete the test harness

- 1. Open the Program.cs file.
- 2. In the Main method, add code to instantiate a new BinaryTree object named tree, using int as the type parameter. Pass the value 5 to the constructor. This code creates a new binary tree of integers and adds an initial node that contains the value 5.
- 3. Add code to the Main method to add the following values to the tree, in the following order:
  - a. 1
  - b. 4
  - c. 7
  - d. 3
  - e. 4
- 4. Add code to the Main method to perform the following actions:
  - a. Print the message "Current Tree: " to the console, and then invoke the WalkTree method on the tree object.
  - b. Print the message "Add 15" to the console, and then add the value 15 to the tree.
  - c. Print the message "Current Tree: " to the console, and then invoke the WalkTree method on the tree object.
  - d. Print the message "Remove 5" to the console, and then remove the value 5 from the tree.
  - e. Print the message "Current Tree: " to the console, and then invoke the WalkTree method on the tree object.
  - f. Pause at the end of the method until ENTER is pressed.
- 5. Build the solution and correct any errors.

### Task 4: Test the BinaryTree project

- 1. Run the application.
- 2. Verify that the output in the console window resembles the following code example. Note that the data in the binary tree is sorted and is displayed in ascending order.

```
Current Tree:
1
3
4
4
5
7
Add 15
Current Tree:
1
3
4
4
5
7
15
Remove 5
Current Tree:
1
3
4
4
7
15
```

- 3. Press ENTER to close the console window, and then return to Visual Studio.

## Exercise 4: Implementing a Generic Method

In this exercise, you will define a generic method called BuildTree that creates an instance of the generic binary tree. The method will take a params array of a type that a type parameter specifies, and construct the binary tree by using the data in this array. The binary tree will be returned from the method.

The main tasks for this exercise are as follows:

- 1. Open the GenericTypes solution.
- 2. Create the BuildTree method.
- 3. Modify the test harness to use the BuildTree method.

### Task 1: Open the GenericTypes solution

- Open the GenericTypes solution in the E:\Labfiles\Lab 12\Lab B\Ex4\Starter folder.

**Note:** The GenericTypes solution in the Ex4 folder is functionally the same as the code that you completed in Exercise 3. However, it includes an updated task list and a new test project to enable you to complete this exercise.

### Task 2: Create the BuildTree method

- 1. Review the task list.
- 2. In the task list, locate the TODO - Add the BuildTree generic method task, and then double-click this task. This task is located at the end of the Tree class.
- 3. Remove the TODO - Add the BuildTree generic method comment, and then add a public static generic method named BuildTree to the Tree class. The type parameter for the method should be called TItem, and the method should return a generic Tree<TItem> object. The TItem type parameter must represent a type that implements the generic IComparable interface. The method should take two parameters: a TItem object called nodeValue and a params array of TItem objects called values.
- 4. In the BuildTree method, add code to construct a new Tree object that uses the data that is passed in as the parameters by performing the following actions:
  - a. Define a new Tree object named tree that uses the TItem type parameter, and initialize the new Tree object by using the nodeValue parameter.
  - b. Iterate through the values array, and add each value in the array to the tree object.
  - c. Return the tree object at the end of the method.

### Task 3: Modify the test harness to use the BuildTree method

- 1. In the task list, locate the TODO - Modify the test harness to use the BuildTree method task, and then double-click this task. This task is located in the Main method of the Program.cs class file in the TestHarness project.
- 2. In the Main method, remove the existing code that instantiates the tree object and adds the first five values to the tree. Replace this code with a statement that calls the BuildTree method to create a new Tree object named tree, based on the integer type, with the following integer values:
  - a. 1
  - b. 4
  - c. 7
  - d. 3
  - e. 4
  - f. 5
- 3. Build the solution and correct any errors.
- 4. Run the application.
- 5. Verify that the output in the console window resembles the following code example.

```
Current Tree:
1
3
4
4
5
7
Add 15
Current Tree:
1
3
4
4
5
7
15
Remove 5
Current Tree:
1
3
4
4
7
15
```

- 6. Press ENTER to close the console window.
- 7. Close Visual Studio.

## Module 13

### Lab Instructions: Building and Enumerating Custom Collection Classes

Contents:

- Exercise 1: Implementing the IList<TItem> Interface 4
- Exercise 2: Implementing an Enumerator by Writing Code 18
- Exercise 3: Implementing an Enumerator by Using an Iterator 28
