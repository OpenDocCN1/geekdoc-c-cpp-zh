```
// recursive method to perform inorder traversal
private void InorderHelper(TreeNode node)
{
    if (node != null)
    {
        // traverse left subtree
        InorderHelper(node.LeftNode);
        // output node data
        Console.Write("{0} ", node.Data);
        // traverse right subtree
        InorderHelper(node.RightNode);
    }
}

// begin postorder traversal
public void PostorderTraversal()
{
    PostorderHelper(root);
}

// recursive method to perform postorder traversal
private void PostorderHelper(TreeNode node)
{
    if (node != null)
    {
        // traverse left subtree
        PostorderHelper(node.LeftNode);
        // traverse right subtree
        PostorderHelper(node.RightNode);
        // output node Data
        Console.Write("{0} ", node.Data);
    }
}
```

Fig. 19.20 | Declaration of class TreeNode and class Tree. (Part 3 of 3.)

```
// Fig. 19.21: TreeTest.cs
// Testing class Tree with a binary tree.
using System;
using BinaryTreeLibrary;

// class TreeTest declaration
class TreeTest
{
```

Fig. 19.21 | Testing class Tree with a binary tree. (Part 1 of 2.)