The BinaryTreeTestHarness project contains code that you will use to test the completed BinaryTree class. You will continue to extend the BinaryTree class in the following exercises, so the BinaryTree class is not currently complete. For this reason, this exercise does not use some methods in the test harness.

The Main method contains method calls to each of the test methods that you are about to examine:

+   • In Solution Explorer, in the BinaryTreeTestHarness project, double-click Program.cs.

+   2. Examine the TestIntegerTree method.

The TestIntegerTree method tests the Remove and Contains methods, and the indexer functionality of the BinaryTree class. First, the method invokes the CreateATreeOfIntegers method to build a sample tree that contains 10 values. Then, the method invokes the WalkTree method, which prints each node value to the console in numerical order.

> Note: The CreateATreeOfIntegers method creates a Tree object that contains the values 10, 5, 11, 5, –12, 15, 0, 14, –8, and 10 in the order that the method adds them.

The method then invokes the Count method and prints the result to the console. The method casts the tree to an ICollection object, and then calls the Remove method to remove the value 11 from the tree. The method again prints the result of the Count method to the console to prove that an item has been removed.

> Note: The BinaryTree method contains two Remove methods, and in this case, the test method should invoke the interface-defined ICollection.Remove method. To enable the test method to do this, it must cast the Tree object to an ICollection object.

The method then tests the Contains method by invoking the Contains method with the value 11 (which has just been removed) and then –12 (which is known to exist in the list).

Finally, the method tests the tree indexer by first retrieving the index of the value 5 in the tree and printing the index to the console, and then using the same index to retrieve the value 5 from that position in the tree.

+   3. Examine the TestDeleteRootNodeInteger method.