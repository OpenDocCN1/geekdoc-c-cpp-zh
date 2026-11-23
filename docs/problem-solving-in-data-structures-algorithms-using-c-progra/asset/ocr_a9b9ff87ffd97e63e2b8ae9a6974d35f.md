```
21.             {
22.                 root->rChild=insertNode(value, root->rChild);
23.             }
24.         }
25.         return root;
26.     }
```

```
1.     void insertNode(int value, treePtr * ptrRoot)
2.     {
3.         *ptrRoot = insertNode(value,*ptrRoot);
4.     }
```

Complexity Analysis: Time Complexity: O(n), Space Complexity: O(n)

# Find Node

Find the node with the value given.

Solution: The value greater than the current node value will be in the right child sub-tree and the value smaller than the current node is in the left child sub-tree.

# Example 10.32:

```
1.     treePtr findNode(treePtr root, int value)
2.     {
3.         if(!root)
4.             return NULL;
5.         if(root->value == value)
6.             return root;
7.         else
8.         {
9.             if(root->value > value)
10.                 return findNode(root->lChild, value);
11.             else
12.                 return findNode(root->rChild, value);
13.         }
```