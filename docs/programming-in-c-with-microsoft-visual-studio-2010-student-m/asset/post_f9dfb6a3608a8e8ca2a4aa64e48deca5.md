
## Using Collections and Building Generic Types

## Lab B: Building Generic Types

## Exercise 1: Defining a Generic Interface

### Task 1: Open the GenericTypes solution

- 1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.
- 2. Open Microsoft Visual Studio 2010:
  - Click Start, point to All Programs, click Microsoft Visual Studio 2010, and then click Microsoft Visual Studio 2010.
- 3. Import the code snippets from the E:\Labfiles\Lab 12\Lab B\Snippets folder:
  - a. In Visual Studio, on the Tools menu, click Code Snippets Manager.
  - b. In the Code Snippets Manager dialog box, in the Language drop-down list box, select Visual C#.
  - c. Click Add.
  - d. In the Code Snippets Directory dialog box, move to the E:\Labfiles\Lab 12\Lab B\Snippets folder, and then click Select Folder.
  - e. In the Code Snippets Manager dialog box, click OK.
- 4. Open the GenericTypes solution in the E:\Labfiles\Lab 12\Lab B\Ex1\Starter folder:
  - a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
  - b. In the Open Project dialog box, move to the E:\Labfiles\Lab 12\Lab B\Ex1\Starter folder, click GenericTypes.sln, and then click Open.

### Task 2: Define the generic IBinaryTree interface

- 1. Review the task list:
  - a. If the task list is not already visible, on the View menu, click Task List.
  - b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.
- 2. In the task list, locate the TODO - Define the IBinaryTree interface task, and then double-click this task. This task is located in the IBinaryTree.cs file.
- 3. In the BinaryTree namespace, define a new public generic interface named IBinaryTree. This interface should take a single type parameter named TItem. Specify that the type parameter must implement the generic IComparable interface.

Your code should resemble the following code example.

```csharp
namespace BinaryTree
{
    public interface IBinaryTree<TItem>
    where TItem : IComparable<TItem>
    {
    }
}
```

- 4. In the IBinaryTree interface, define the following public methods:
  - a. An Add method, which takes a TItem object named newItem as a parameter and does not return a value.
  - b. A Remove method, which takes a TItem object named itemToRemove as a parameter and does not return a value.
  - c. A WalkTree method, which takes no parameters and does not return a value.

Your code should resemble the following code example.

```csharp
namespace BinaryTree
{
    public interface IBinaryTree<TItem>
    where TItem : IComparable<TItem>
    {
        void Add(TItem newItem);
        void Remove(TItem itemToRemove);
        void WalkTree();
    }
}
```

- 5. Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

## Exercise 2: Implementing a Generic Interface

### Task 1: Open the GenericTypes solution

**Note:** Perform this task only if you have not been able to complete Exercise 1. If you have defined the IBinaryTree interface successfully, proceed directly to **Task 2: Create the Tree class**.

- Open the GenericTypes solution in the E:\Labfiles\Lab 12\Lab B\Ex2\Starter folder:
  - a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
  - b. In the Open Project dialog box, move to the E:\Labfiles\Lab 12\Lab B\Ex2\Starter folder, click GenericTypes.sln, and then click Open.

### Task 2: Create the Tree class

- 1. In the BinaryTree project, add a new class named Tree:
  - a. In Solution Explorer, right-click the BinaryTree project, point to Add, and then click Class.
  - b. In the Add New Item - BinaryTree dialog box, in the Name box, type Tree and then click Add.
- 2. Modify the Tree class definition. This class should be a public generic class that takes a single type parameter called TItem and implements the IBinaryTree interface. The TItem type parameter must implement the generic IComparable interface.

Your code should resemble the following code example.

```csharp
namespace BinaryTree
{
    public class Tree<TItem> : IBinaryTree<TItem>
        where TItem : IComparable<TItem>
    {
    }
}
```

- 3. Add the following automatic properties to the Tree class:
  - a. A `TItem` property named `NodeData`.
  - b. A generic `Tree<TItem>` property named `LeftTree`.
  - c. A generic `Tree<TItem>` property named `RightTree`.

Your code should resemble the following code example.

```csharp
public class Tree<TItem> : IBinaryTree<TItem>
    where TItem : IComparable<TItem>
{
    public TItem NodeData { get; set; }

    public Tree<TItem> LeftTree { get; set; }

    public Tree<TItem> RightTree { get; set; }
}
```

- 4. Add a public constructor to the `Tree` class. The constructor should take a single `TItem` parameter called `nodeValue`. The constructor should initialize the `NodeData` member by using the `nodeValue` parameter, and then set the `LeftTree` and `RightTree` members to null.

Your code should resemble the following code example.

```csharp
public class Tree<TItem> : IBinaryTree<TItem>
    where TItem : IComparable<TItem>
{
    ...

    public Tree(TItem nodeValue)
    {
        this.NodeData = nodeValue;
        this.LeftTree = null;
        this.RightTree = null;
    }

    ...
}
```

- 5. After the constructor, define a method called `Add`. This method should take a `TItem` object as a parameter, but not return a value.

```csharp
public class Tree<TItem> : IBinaryTree<TItem>
    where TItem : IComparable<TItem>
{
    ...
    public Tree(TItem nodeValue)
    {
        this.NodeData = nodeValue;
        this.LeftTree = null;
        this.RightTree = null;
    }

    public void Add(TItem newItem)
    {
    }
}
```

- 6. In the Add method, add code to insert the newItem object into the tree in the appropriate place by performing the following tasks:
  - a. Compare the value of the newItem object with the value of the NodeData property. Both items implement the IComparable interface, so use the CompareTo method of the NodeData property. The CompareTo method returns zero if both items have the same value, a positive value if the value of the NodeData property is greater than the value of the newItem object, and a negative value if the value of the NodeData property is less than the value of the newItem object.
  - b. If the value of the newItem object is less than the value of the NodeData property, perform the following actions to insert a newItem object into the left subtree:
    - i. If the LeftTree property is null, initialize it and pass the newItem object to the constructor.
    - ii. If the LeftTree property is not null, recursively call the Add method of the LeftTree property and pass the newItem object as the parameter.
  - c. If the value of the newItem object is greater than or equal to the value of the NodeData property, perform the following actions to insert the newItem object into the right subtree:
    - i. If the RightTree property is null, initialize it and pass the value of the newItem object to the constructor.
    - ii. If the RightTree property is not null, recursively call the Add method of the RightTree property and pass the newItem object as the parameter.

Your code should resemble the following code example.

```csharp
public void Add(TItem newItem)
{
    TItem currentNodeValue = this.NodeData;

    // Check if the item should be inserted in the left tree.
    // (currentNodeValue.CompareTo(newItem) > 0)
    {
        // Is the left tree null?
        if (this.LeftTree == null)
        {
            this.LeftTree = new Tree<TItem>(newItem);
        }
        else // Call the Add method recursively.
        {
            this.LeftTree.Add(newItem);
        }
    }
    else // Insert in the right tree.
    {
        // Is the right tree null?
        if (this.RightTree == null)
        {
            this.RightTree = new Tree<TItem>(newItem);
        }
        else // Call the Add method recursively.
        {
            this.RightTree.Add(newItem);
        }
    }
}
```

- 7. After the Add method, add another public method called WalkTree that does not take any parameters and does not return a value.

Your code should resemble the following code example.

```csharp
public class Tree<TItem> : IBinaryTree<TItem>
    where TItem : IComparable<TItem>
{
    ...

    public void Add(TItem newItem)
    {
    }
}
```
