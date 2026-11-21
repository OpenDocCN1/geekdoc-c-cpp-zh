The Insert method implements the recursive algorithm described earlier for creating an ordered binary tree. The programmer will have used the constructor to create the initial node of the tree (there is no default constructor), so the Insert method can assume that the tree is not empty. The part of the algorithm after checking whether the tree is empty is reproduced here to help you understand the code you will write for the Insert method in the following steps:

```
...
Examine the value of the node, N, of the tree, T
If the value of N is greater than that of the new item, I
Then
   If the left subtree of T is empty
   Then
      Construct a new left subtree of T with the item I as the node, and empty
      left and right subtrees
   Else
      Insert I into the left subtree of T
   End If
...
```

10. In the Insert method, add a statement that declares a local variable of type TItem, called currentNodeValue. Initialize this variable to the value of the NodeData property of the tree, as shown here:

```
public void Insert(TItem newItem)
{
   TItem currentNodeValue = this.NodeData;
}
```

11. Add the following if-else statement shown in bold type to the Insert method after the definition of the currentNodeValue variable. This statement uses the CompareTo method of the IComparable<T> interface to determine whether the value of the current node is greater than the new item is:

```
public void Insert(TItem newItem)
{
   TItem currentNodeValue = this.NodeData;
   if (currentNodeValue.CompareTo(newItem) > 0)
   {
      // Insert the new item into the left subtree
   }
   else
   {
      // Insert the new item into the right subtree
   }
}
```