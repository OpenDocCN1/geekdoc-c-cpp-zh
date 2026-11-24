
- 3. Set the TestHarness project as the startup project:
  - In Solution Explorer, right-click TestHarness, and then click Set as Startup Project.

## Task 3: Complete the test harness

- 1. Open the Program.cs file:
  - In Solution Explorer, in the TestHarness project, double-click Program.cs.

- 2. In the Main method, add code to instantiate a new IBinaryTree object named tree, using int as the type parameter. Pass the value 5 to the constructor. This code creates a new binary tree of integers and adds an initial node that contains the value 5.

Your code should resemble the following code example.

```
...
static void Main(string[] args)
{
    IBinaryTree<int> tree = new Tree<int>(5);
}
...
```

- 3. Add code to the Main method to add the following values to the tree, in the following order:
  - a. 1
  - b. 4
  - c. 7
  - d. 3
  - e. 4

Your code should resemble the following code example.

```
...
static void Main(string[] args)
{
    IBinaryTree<int> tree = new Tree<int>(5);
    tree.Add(1);
    tree.Add(4);
    tree.Add(7);
    tree.Add(3);
    tree.Add(4);
}
...
```

- 4. Add code to the Main method to perform the following actions:
  - a. Print the message "Current Tree." to the console, and then invoke the WalkTree method on the tree object.
  - b. Print the message "Add 15" to the console, and then add the value 15 to the tree.
  - c. Print the message "Current Tree." to the console, and then invoke the WalkTree method on the tree object.
  - d. Print the message "Remove 5" to the console, and then remove the value 5 from the tree.
  - e. Print the message "Current Tree." to the console, and then invoke the WalkTree method on the tree object.
  - f. Pause at the end of the method until ENTER is pressed.

Your code should resemble the following code example.

```
...
static void Main(string[] args)
{
    ...
    Console.WriteLine("Current Tree: ");
    tree.WalkTree();
    Console.WriteLine("Add 15");
    tree.Add(15);
    Console.WriteLine("Current Tree: ");
    tree.WalkTree();
    Console.WriteLine("Remove 5");
    tree.Remove(5);
    Console.WriteLine("Current Tree: ");
    tree.WalkTree();
    Console.ReadLine();
}
...
```

- 5. Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

## Task 4: Test the BinaryTree project

- 1. Run the application:
  - On the Debug menu, click Start Without Debugging.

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
4
7
15
```

- 3. Press ENTER to close the console window, and then return to Visual Studio.

## Exercise 4: Implementing a Generic Method

### Task 1: Open the GenericTypes solution

- Open the GenericTypes solution in the E:\Labfiles\Lab 12\Lab B\Ex4\Starter folder:
  - a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
  - b. In the Open Project dialog box, move to the E:\Labfiles\Lab 12\Lab B\Ex4\Starter folder, click GenericTypes.sln, and then click Open.

Note: The GenericTypes solution in the Ex4 folder is functionally the same as the code that you completed in Exercise 3. However, it includes an updated task list and a new test project to enable you to complete this exercise.

### Task 2: Create the BuildTree method

- 1. Review the task list:
  - a. If the task list is not already visible, on the View menu, click Task List.
  - b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

- 2. In the task list, locate the TODO - Add the BuildTree generic method task, and then double-click this task. This task is located at the end of the Tree class.

- 3. Remove the TODO - Add the BuildTree generic method comment, and then add a public static generic method named BuildTree to the Tree class. The type parameter for the method should be called TreeItem, and the method should return a generic Tree<TreeItem> object. The TreeItem type parameter must represent a type that implements the generic IComparable interface.

The method should take two parameters: a TreeItem object called nodeValue and a params array of TreeItem objects called values.

Your code should resemble the following code example.

```
public static Tree<TreeItem> BuildTree<TreeItem>
(TreeItem nodeValue, params TreeItem[] values)
where TreeItem : IComparable<TreeItem>
{
}
```

- 4. In the BuildTree method, add code to construct a new Tree object by using the data that is passed in as the parameters by performing the following actions:
  - a. Define a new Tree object named tree by using the TreeItem type parameter, and initialize the new Tree object by using the nodeValue parameter.
  - b. Iterate through the **values** array, and add each value in the array to the **tree** object.
  - c. Return the **tree** object at the end of the method.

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

### Task 3: Modify the test harness to use the BuildTree method

- 1. In the task list, locate the TODO - Modify the test harness to use the BuildTree method task, and then double-click this task.

This task is located in the **Main** method of the Program.cs class file in the TestHarness project.

- 2. In the **Main** method, remove the existing code that instantiates the **tree** object and adds the first five values to the tree. Replace this code with a statement that calls the **BuildTree** method to create a new **Tree** object named **tree**, based on the integer type, with the following integer values:
  - a. 1
  - b. 4
  - c. 7
  - d. 3
  - e. 4
  - f. 5

Your code should resemble the following code example.

```
static void Main(string[] args)
{
    IBinaryTree<int> tree =
        Tree<int>.BuildTree<int>(new int[]{4, 7, 3, 4, 5});
    Console.WriteLine("Current Tree: ");
    ...
}
```

- 3. Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

- 4. Run the application:
  - On the Debug menu, click Start Without Debugging.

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

- 7. Close Visual Studio:
  - In Visual Studio, on the File menu, click Exit.

## Building and Enumerating Custom Collection Classes

## Lab 13: Building and Enumerating Custom Collection Classes

### Exercise 1: Implementing the IList<TItem> Interface

#### Task 1: Open the CustomCollections solution

- 1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.

- 2. Open Microsoft Visual Studio 2010:
  - Click Start, point to All Programs, click Microsoft Visual Studio 2010, and then click Microsoft Visual Studio 2010.

- 3. Open the CustomCollections solution in the E:\Labfiles\Lab 13\Ex1\Starter folder:
  - a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
  - b. In the Open Project dialog box, move to the E:\Labfiles\Lab 13\Ex1\Starter folder, click CustomCollections.sln, and then click Open.

#### Task 2: Modify the Tree class to implement the IList<TItem> interface

- 1. Review the task list:
  - a. If the task list is not already visible, on the View menu, click Task List.
  - b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

- 2. In the task list, locate the TODO - Implement the generic IList<TItem> interface task, and then double-click this task.
  This task is located in the Tree class.

- 3. Remove the TODO - Implement the generic IList<TItem> interface comment, and then modify the class definition to implement the generic IList
