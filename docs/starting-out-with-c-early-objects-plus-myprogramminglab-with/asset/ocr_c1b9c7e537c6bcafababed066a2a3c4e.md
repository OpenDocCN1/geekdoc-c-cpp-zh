# Chapter 19

+   1. root node

+   3. leaf node

+   5. inorder, preorder, and postorder

```
7. struct TreeNode
{
    int value;
    TreeNode *left, *middle, *right;
};
```

+   9. To traverse a ternary tree in preorder, visit the root, then traverse the left, middle,
+   and right subtrees.
+   
+   preorder(ternarytree)
+   If (ternarytree != NULL)
+       visit the root
+       preorder left subtree of ternarytree
+       preorder middle subtree of ternarytree
+       preorder right subtree of ternarytree
+   End If
+   End preorder

+   11. We must decide whether to visit the root right after the traversal of the left subtree
+   or right after the traversal of the middle subtree.

```
13. int largest(TreeNode *tree)
Set a pointer p to the root node of tree
While node at p has a right child Do
    Set p to the right child of the node at p
End While
return value in the node at p
End largest
```

```
15. int smallest(TreeNode *tree)
Set a pointer p to the root node of tree
While node at p has a left child Do
    Set p to the left child of the node at p
End While
return value in the node at p
End smallest
```

+   17. 3 7 9 10 12 14 18 20 22 24 30

+   19. 3 10 9 7 14 20 18 30 24 22 12