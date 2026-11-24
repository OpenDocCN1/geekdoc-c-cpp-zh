Remove method to remove the value 11 from the tree. The method again prints the result of the Count method to the console to prove that an item has been removed.

**Note:** The BinaryTree method contains two Remove methods, and in this case, the test method should invoke the interface-defined ICollection.Remove method. To enable the test method to do this, it must cast the Tree object to an ICollection object.

The method then tests the Contains method by invoking the Contains method with the value 11 (which has just been removed) and then -12 (which is known to exist in the list).

Finally, the method tests the tree indexer by first retrieving the index of the value 5 in the tree and printing the index to the console, and then using the same index to retrieve the value 5 from that position in the tree.

+   3. Examine the TestDeleteRootNodeInteger method.

The TestDeleteRootNodeInteger method tests the functionality of the Remove method when it attempts to remove the tree root node. When the root node is removed from the tree, the next available node should be copied into its place to enable the tree to continue to function.

In this test, the root node has the value 10. There is a second node with the value 10, so the Remove method must be invoked twice to remove both values.

The method first invokes the CreateATreeOfIntegers method to build a sample tree, and then prints the tree to the console by invoking the WalkTree method. The method then casts the Tree object to an ICollection object, and then invokes the Remove method twice to remove both values of 10. Finally, the method again invokes the WalkTree method to verify that the tree still functions correctly.

+   4. Examine the TestStringTree method.

This method uses similar logic to the TestIntegerTree method to test the Count, Remove, Contains, and indexer method functionality. This method uses a BinaryTree object that contains the string values "k203", "h624", "p936", "h624", "a279", "z837", "e762", "+483", "d776", and "k203". In this test, the Remove method is tested by using the "p936" string value, and the indexer is tested by using the "h624" string value.

+   5. Examine the TestDeleteRootNodeString method.