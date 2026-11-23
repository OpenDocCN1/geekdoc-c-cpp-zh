```
6.             return 1;
7.         else
8.             return (numLeaves(root->rChild) + numLeaves(root-
>lChild );
9.         }
```

Complexity Analysis: Time Complexity: O(n), Space Complexity: O(n)

# Print Mirror

Solution: Print mirror tree is very simple in place of printing the left child first print the right child first so that the tree is printed is PreOrder traversal of mirror of the input tree.

# Example 10.15:

```
1.         void printMirror(treePtr root) /* pre order */
2.         {
3.             if(root != NULL)
4.             {
5.                 printf(" %d ", root->value);
6.                 printMirror(root->rChild);
7.                 printMirror(root->lChild);
8.                 return;
9.             }
10.            else
11.                return;
12.        }
```

Complexity Analysis: Time Complexity: O(n), Space Complexity: O(n)

# Identical

Solution: Two trees have identical values if at each level the value is equal.

# Example 10.16:

```
1.         int identical(treePtr root1, treePtr root2)
```