# # Exercise 2: Implementing an Enumerator by Writing Code

The BinaryTree class must support the C# foreach statement to iterate through the contents of a BinaryTree object. You will implement the GetEnumerator method of the IEnumerable<T> interface in the BinaryTree class to return an enumerator that the foreach statement can use.

You will implement the Dispose, MoveNext, and Reset methods and the Current property. You will then modify the generic version of the GetEnumerator method of the BinaryTree class to return an instance of this enumerator, and you will test the enumerator by using a foreach loop.

The main tasks for this exercise are as follows:

+   1. Open the CustomCollections solution.
+   2. Create the TreeEnumerator class.
+   3. Add class-level variables and a constructor.
+   4. Add a method to populate the queue.
+   5. Implement the IEnumerable<T> and IEnumerator methods.
+   6. Implement the IDisposable interface.
+   7. Modify the Tree class to return a TreeEnumerator object.
+   8. Use the BinaryTreeTestHarness application to test the solution.

# ## Task 1: Open the CustomCollections solution

+   * Open the CustomCollections solution in the E:\Labfiles\Lab 13\Ex2\Starter folder.

Note: The CustomCollections solution in the Ex2 folder is functionally the same as the code that you completed in Exercise 1. However, it includes an updated task list and an updated test harness to enable you to complete this exercise.

# ## Task 2: Create the TreeEnumerator class

+   * In the BinaryTree project, add a new class named TreeEnumerator. This class should implement the IEnumerator interface, and should take a type parameter, TItem, where the TItem type implements the IComparable interface.