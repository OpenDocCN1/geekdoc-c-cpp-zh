# Exercise 2: Implementing a Generic Interface

# Task 1: Open the GenericTypes solution

Note: Perform this task only if you have not been able to complete Exercise 1. If you have defined the IBinaryTree interface successfully, proceed directly to Task 2: Create the Tree class.

+   Open the GenericTypes solution in the E:\Labfiles\Lab 12\Lab B\Ex2\Starter folder:

+   a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.

+   b. In the Open Project dialog box, move to the E:\Labfiles\Lab 12\Lab B \Ex2\Starter folder, click GenericTypes.sln, and then click Open.

# Task 2: Create the Tree class

+   1. In the BinaryTree project, add a new class named Tree:

+   a. In Solution Explorer, right-click the BinaryTree project, point to Add, and then click Class.

+   b. In the Add New Item - BinaryTree dialog box, in the Name box, type Tree and then click Add.

+   2. Modify the Tree class definition. This class should be a public generic class that takes a single type parameter called TItem and implements the IBinaryTree interface. The TItem type parameter must implement the generic IComparable interface.

Your code should resemble the following code example.

```
...
namespace BinaryTree
{
    public class Tree<TItem> : IBinaryTree<TItem>
    where TItem : IComparable<TItem>
    {
    }
}
...
```

+   3. Add the following automatic properties to the Tree class: