
Contains(def266): False
Contains(def0): True

IndexOf(def114): 3

tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date:
3/18/2010

This test is the same as the one you performed in steps 9 and 11, but this test
is based on TestResult objects. Items are displayed in numerical order based
on the value of the Deflection property.

- 14. Press ENTER, and then verify that the output in the console window matches the following code example.

```
TestDeleteRootNodeTestResults()

Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

Remove def190 twice

After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

- 15. Press ENTER twice to return to Visual Studio.

## Exercise 2: Implementing an Enumerator by Writing Code

The BinaryTree class must support the C# foreach statement to iterate through the contents of a BinaryTree object. You will implement the GetEnumerator method of the IEnumerable<T> interface in the BinaryTree class to return an enumerator that the foreach statement can use.

You will implement the Dispose, MoveNext, and Reset methods and the Current property. You will then modify the generic version of the GetEnumerator method of the BinaryTree class to return an instance of this enumerator, and you will test the enumerator by using a foreach loop.

The main tasks for this exercise are as follows:

- 1. Open the CustomCollections solution.
- 2. Create the TreeEnumerator class.
- 3. Add class-level variables and a constructor.
- 4. Add a method to populate the queue.
- 5. Implement the IEnumerable<T> and IEnumerator methods.
- 6. Implement the IDisposable interface.
- 7. Modify the Tree class to return a TreeEnumerator object.
- 8. Use the BinaryTreeTestHarness application to test the solution.

### Task 1: Open the CustomCollections solution

- Open the CustomCollections solution in the E:\Labfiles\Lab 13\Ex2\Starter folder.

> Note: The CustomCollections solution in the Ex2 folder is functionally the same as the code that you completed in Exercise 1. However, it includes an updated task list and an updated test harness to enable you to complete this exercise.

### Task 2: Create the TreeEnumerator class

- In the BinaryTree project, add a new class named TreeEnumerator. This class should implement the IEnumerator interface, and should take a type parameter, TItem, where the TItem type implements the IComparable interface.

### Task 3: Add class-level variables and a constructor

- 1. In the TreeEnumerator class, add the following members:

- a. A Tree<TItem> object named currentData, initialized to a null value.

This member will store the initial Tree object data that is passed to the class when it is constructed, and will be used to populate the internal queue with data. The data is also stored to enable the internal queue to reset.

- b. A TItem object named currentItem, initialized to a default TItem object.

This member will store the last item that is removed from the queue.

- c. A private Queue<TItem> object named enumData, initialized to a null value.

This member holds an internal queue of items that the enumerator will iterate over. You will populate this queue with the items in the Tree object.

- 2. Add a constructor. The constructor should accept a Tree<TItem> parameter named data, and should initialize the currentData member with the value of this parameter.

### Task 4: Add a method to populate the queue

- Below the constructor, add a new private method named Populate. The method should accept a Queue<TItem> parameter named enumQueue, and a Tree<TItem> parameter named tree. It should not return a value. Add code to the method to perform the following actions:

- a. If the LeftTree property of the tree parameter is not null, recursively call the Populate method, passing the enumQueue parameter and the tree.LeftTree property as parameters to the method.

- b. Add the tree.NodeData property value of the tree parameter to the enumQueue queue.

- c. If the RightTree property of the tree parameter is not null, recursively call the Populate method, passing the enumQueue parameter and the tree.RightTree property as parameters to the method.

This code walks the tree and fills the queue with each item that is found, in order.

### Task 5: Implement the IEnumerator<T> and IEnumerator methods

- 1. In the class definition, right-click **IEnumerator**, point to **Implement Interface**, and then click **Implement Interface Explicitly**.

Visual Studio will generate stubs for the methods and properties that the **IEnumerator<T>**, **IEnumerator**, and **IDisposable** interfaces expose.

- 2. Locate the **Current** property.

This property should return the last **TItem** object that was removed from the queue.

- 3. In the **get** accessor of the **Current** property, replace the existing code with code to perform the following actions:

- a. If the **enumData** member is **null**, throw a new **InvalidOperationException** exception with the message "Use MoveNext before calling Current".

- b. Return the value of the **currentItem** member.

- 4. Locate the **MoveNext** method. The method accepts no parameters and returns a Boolean value.

The **MoveNext** method should ensure that the internal queue is initialized, retrieve the next item from the internal queue, and then store it in the **currentItem** property. If the operation succeeds, the method returns **true**, otherwise, it returns **false**.

- 5. In the **MoveNext** method, replace the existing code with code to perform the following actions:

- a. If the **enumData** object is **null**, create a new queue object, and then invoke the **Populate** method, passing the new **queue** object and the **currentData** member as parameters to the method call.

- b. If the **enumData** object contains any values, retrieve the first item in the queue, store it in the **currentItem** member, and then return the Boolean value **true**.

- c. At the end of the method, return the Boolean value **false**.

- 6. Locate the **Reset** method. This method accepts no parameters, and does not return a value.

This method should reset the enumerator to its initial state. You do this by repopulating the internal queue with the data from the **Tree** object.

- 7. In the Reset method, replace the existing code with code that invokes the Populate method, passing the enumData and currentData members as parameters to the method.

- 8. Build the solution and correct any errors.

### Task 6: Implement the IDisposable interface

- 1. In the TreeEnumerator class, locate the Dispose method. This method accepts no parameters and does not return a value.

The method should dispose of the class, relinquishing any resources that may not be reclaimed if they are not disposed of explicitly, such as file streams and database connections.

> Note: The Queue object does not implement the IDisposable interface, so you will use the Dispose method of the TreeEnumerator class to clear the queue of any data.

- 2. In the Dispose method, replace the existing code with code that clears the enumQueue queue object.

> Hint: Use the Clear method of the Queue class to empty a Queue object.

- 3. Build the solution and correct any errors.

### Task 7: Modify the Tree class to return a TreeEnumerator object

- 1. In the task list, locate the TODO - Update the Tree class to return the TreeEnumerator class task, and then double-click this task.

This task is located in the Tree class.

- 2. Remove the comment. In the GetEnumerator method, replace the existing code with code that creates and initializes a new TreeEnumerator object. Specify the Item type as the type parameter, and pass the current object as the parameter to the TreeEnumerator constructor. Return the TreeEnumerator object that is created.

- 3. Build the solution and correct any errors.
