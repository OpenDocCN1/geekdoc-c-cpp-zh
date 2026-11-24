# Task 1: Open the GenericTypes solution

Note: Perform this task only if you have not been able to complete Exercise 1. If you have defined the IBinaryTree interface successfully, proceed directly to Task 2: Create the Tree class.

+   Open the GenericTypes solution in the E:\Labfiles\Lab 12\Lab B\Ex2\Starter folder.

# Task 2: Create the Tree class

+   1. In the BinaryTree project, add a new class named Tree.

+   2. Modify the Tree class definition. This class should be a public generic class that takes a single type parameter called TItem and implements the IBinaryTree interface. The TItem type parameter must implement the generic IComparable interface.

+   3. Add the following automatic properties to the Tree class:

+   a. A TItem property named NodeData.

+   b. A generic Tree<TItem> property named LeftTree.

+   c. A generic Tree<TItem> property named RightTree.

+   4. Add a public constructor to the Tree class. The constructor should take a single TItem parameter called nodeValue. The constructor should initialize the NodeData member by using the nodeValue parameter, and then set the LeftTree and RightTree members to null.

+   5. After the constructor, define a method called Add. This method should take a TItem object as a parameter, but not return a value.

+   6. In the Add method, add code to insert the newItem object into the tree in the appropriate place by performing the following tasks:

+   a. Compare the value of the newItem object with the value of the NodeData property. Both items implement the IComparable interface, so use the CompareTo method of the NodeData property. The CompareTo method returns zero if both items have the same value, a positive value if the value of the NodeData property is greater than the value of the newItem object, and a negative value if the value of the NodeData property is less than the value of the newItem object.