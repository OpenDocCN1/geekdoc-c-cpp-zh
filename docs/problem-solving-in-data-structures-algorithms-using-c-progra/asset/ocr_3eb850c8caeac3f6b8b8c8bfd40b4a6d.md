```
14.     else
15.         return NULL;
16.     }
```

Complexity Analysis: Time Complexity: O(n), Space Complexity: O(n)

# Number of Element

Solution: Number of nodes at the right child and the number of nodes at the left child is added by one and we get the total number of nodes in any tree/sub-tree.

# Example 10.13:

```
1.     int numElement(treePtr root)
2.     {
3.         if(!root)
4.             return 0;
5.         else
6.             return (1 + numElement(root->rChild) +
7.             numElement(root->lChild ));
8.     }
```

Complexity Analysis: Time Complexity: O(n), Space Complexity: O(n)

# Number of Leaf nodes

Solution: If we add the number of leaf node in the right child with the number of leaf nodes in the left child, we will get the total number of leaf node in any tree or subtree.

# Example 10.14:

```
1.     int numLeafs(treePtr root)
2.     {
3.         if(!root)
4.             return 0;
5.         if( !root->lChild && !root ->rChild )
```