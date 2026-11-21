> Note If the class library project is not part of the same solution as the project that uses it, you must add a reference to the assembly (the .dll file) and not to the class library project. You do this by selecting the assembly from the Browse tab in the Add Reference dialog box. You will use this technique in the final set of exercises in this chapter.

+   5. In the Code and Text Editor window displaying the Program class, add the following using directive to the list at the top of the class:
+   using BinaryTree;

+   6. Add the statements in bold type in the following code to the Main method:

```
static void Main(string[] args)
{
    Tree<int> tree1 = new Tree<int>(10);
    tree1.Insert(5);
    tree1.Insert(11);
    tree1.Insert(51);
    tree1.Insert(-52);
    tree1.Insert(15);
    tree1.Insert(0);
    tree1.Insert(14);
    tree1.Insert(-8);
    tree1.Insert(10);
    tree1.Insert(8);
    tree1.Insert(8);
    tree1.WalkTree();
}
```

These statements create a new binary tree for holding ints. The constructor creates an initial node containing the value 10. The Insert statements add nodes to the tree, and the WalkTree method prints out the contents of the tree, which should appear sorted in ascending order.

> Note Remember that the int keyword in C# is actually just an alias for the System.Int32 type; whenever you declare an int variable, you are actually declaring a struct variable of type System.Int32. The System.Int32 type implements the IComparable and IComparable<T> interfaces, which is why you can create Tree<int> objects. Similarly, the string keyword is an alias for System.String, which also implements IComparable and IComparable<T>.

+   7. On the Build menu, click Build Solution. Verify that the solution compiles, and correct any errors if necessary.

+   8. Save the project, and then on the Debug menu, click Start Without Debugging.

The program runs and displays the values in the following sequence:
-12, -8, 0, 5, 5, 8, 8, 10, 10, 11, 14, 15