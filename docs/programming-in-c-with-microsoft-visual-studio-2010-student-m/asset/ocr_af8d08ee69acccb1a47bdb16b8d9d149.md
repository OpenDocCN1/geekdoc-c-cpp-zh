+   a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.

+   b. In the Open Project dialog box, move to the E:\Labfiles\Lab 13\Ex2 \Starter folder, click CustomCollections.sln, and then click Open.

# Task 2: Create the TreeEnumerator class

+   • In the BinaryTree project, add a new class named TreeEnumerator. This class should implement the IEnumerator interface, and should take a type parameter, TItem, where the TItem type implements the IComparable interface:

+   a. In Solution Explorer, right-click the BinaryTree project, point to Add, and then click Class.

+   b. In the Add New Item - BinaryTree dialog box, in the Name box, type TreeEnumerator and then click Add.

+   c. In the TreeEnumerator.cs file, modify the TreeEnumerator class definition to make the class generic, based on a type parameter called TItem. Specify that the class implements the IEnumerator generic interface, and that the TItem type parameter implements the IComparable generic interface.

Your code should resemble the following code example.

```
class TreeEnumerator<TItem> : IEnumerator<TItem>
{
    where TItem : IComparable<TItem>
}
```

# Task 3: Add class-level variables and a constructor

+   1. In the TreeEnumerator class, add the following members:

+   a. A Tree<TItem> object named currentData, initialized to a null value.

This member will store the initial Tree object data that is passed to the class when it is constructed, and will be used to populate the internal queue with data. The data is also stored to enable the internal queue to reset.

+   b. A TItem object named currentItem, initialized to a default TItem object.

This member will store the last item that is removed from the queue.