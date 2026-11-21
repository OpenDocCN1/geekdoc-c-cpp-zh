12. Replace the // Insert the new item into the left subtree comment with the following block of code:

```
if (this.LeftTree == null)
{
    this.LeftTree = new Tree<TItem>(newItem);
}
else
{
    this.LeftTree.Insert(newItem);
}
```

These statements check whether the left subtree is empty. If so, a new tree is created using the new item and it is attached as the left subtree of the current node; otherwise, the new item is inserted into the existing left subtree by calling the Insert method recursively.

13. Replace the // Insert the new item into the right subtree comment with the equivalent code that inserts the new node into the right subtree:

```
if (this.RightTree == null)
{
    this.RightTree = new Tree<TItem>(newItem);
}
else
{
    this.RightTree.Insert(newItem);
}
```

14. Add another public method called WalkTree to the Tree<TItem> class after the Insert method. This method walks through the tree, visiting each node in sequence and printing out its value. The method definition should look like this:

```
public void WalkTree()
{
}
```

15. Add the following statements to the WalkTree method. These statements implement the algorithm described earlier for printing the contents of a binary tree:

```
if (this.LeftTree != null)
{
    this.LeftTree.WalkTree();
}
Console.WriteLine(this.NodeData.ToString());
if (this.RightTree != null)
{
    this.RightTree.WalkTree();
}
```