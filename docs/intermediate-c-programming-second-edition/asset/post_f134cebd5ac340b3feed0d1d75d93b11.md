
distinguish the data stored in different nodes. (2) The key must be distinct. (3) The keys must be totally ordered. If a and b are the keys in two different nodes, then either a < b or a > b must be true. Since the keys must be distinct, the case a equal to b does not exist. Transitivity must be satisfied (if a < b and b < c, then a < c). For example, integers, characters, floating-point numbers, and strings all support total ordering. Complex numbers are not totally ordered and cannot be used as the attributes for binary search trees. (4) For any node with key p, all keys in the entire left subtree must be smaller than p. All keys in the entire right subtree must be greater than p. Figure 21.2 is an example of a binary search tree. Below is the header file for a binary search tree. It shows the structure definition for a tree node and gives function declarations for binary search trees.

```
#ifndef TREE_H
// #endif TREE_H
#define TREE_H
#include <stdio.h>
typedef struct treenode
{
struct treenode * left;
struct treenode * right;
int value;
} TreeNode;
// insert a value v to a binary search tree, return the new root
TreeNode * Tree_insert(TreeNode * root, int v);
// search a value in a binary search tree starting with root,
// return the node whose value is v, or NULL if no such node exists
TreeNode * Tree_search(TreeNode * root, int v);
// delete the node whose value is v in a binary search
// tree starting with root, return the root of the
// remaining tree, or NULL if the tree is empty
TreeNode * Tree_delete(TreeNode * root, int v);
void Tree_print(TreeNode * root); // print the stored values
void Tree_destroy(TreeNode * root); // delete every node
#endif
```

A binary search tree has similar functionality to a linked list: both structures support insert, search, and delete. The differences are (1) the internal organization of the data and (2) The efficiency of these operations. A linked list can be considered a special case of a binary tree where every node uses only one link, and the other link is always NULL.

## 21.3 Insert Data into a Binary Search Tree

```
TreeNode * root = NULL; // good habit to initialize
root = malloc(sizeof(TreeNode));
root -> left = NULL;
root -> right = NULL;
root -> value = 917;
```

This node is called the root because it has no parent. It is also a leaf node because it has no children. It is a good programming habit to always set the root to NULL. We have seen many problems when pointers are not correctly initialized because the programmers forget. Some people says, “Unnecessary initialization slows down a program.” That is true. The program will be slower by a nanosecond. However, the human time to find and correct such mistakes is much longer.

The Tree_insert function can insert a value to a new (i.e., when root is NULL) or an existing tree (i.e., when root is not NULL). An auxiliary function TreeNode_construct is used to allocate memory and initialize the attributes. Using TreeNode_construct ensures that all attributes (especially, left and right) are properly initialized. When inserting a new value into a binary search tree, a new leaf node is created.

```
// CH21:treeinsert.c
#include "tree.h"
#include <stdio.h>
static TreeNode * TreeNode_construct(int val)
{
    TreeNode * tn;
    tn = malloc(sizeof(TreeNode));
    tn -> left = NULL; // important: initialize to NULL
    tn -> right = NULL;
    tn -> value = val;
    return tn;
}
TreeNode * Tree_insert(TreeNode * tn, int val)
{
    if (tn == NULL) {
        return TreeNode_construct(val); // empty, create a node
    }
    if (val == (tn -> value)) // do not insert the same value
    {
        return tn;
    }
    if (val < (tn -> value)) // go to the left side
    {
        tn -> left = Tree_insert(tn -> left, val);
    }
    else // go to the right side
    {
        tn -> right = Tree_insert(tn -> right, val);
    }
    return tn;
}
```

This is an example of calling the Tree_insert function:

```
TreeNode * root = NULL;
root = Tree_insert(root, 917);
root = Tree_insert(root, -504);
```

After inserting two values, the tree has two nodes, as illustrated in Figure 21.3. The Tree_insert function uses recursion. It first checks whether the tree is empty (line 15). If it is empty, a new TreeNode is created and returned. Next, the function checks whether the value is already in the tree. If this value matches the node’s value, this value is not inserted. This ensures that all values in the tree are distinct. Line 19 checks whether the value to insert is smaller. If it is, this value should be inserted to the left side of the tree. Otherwise, it should be inserted to the right side of the tree. Please remember to return tn at line 23. This ensures that the original tree is intact. Figure 21.4 shows a binary search tree as values are inserted. The first inserted value is the tree's root.

![](img/53ef1200f60fbd6d474acc5e9724d107_291_0.png)

FIGURE 21.3: A binary search tree with two tree nodes.

## 21.4 Search a Binary Search Tree

To find whether a given number is stored in a binary search tree, the search function compares the number with the value stored at the root. If the two values are the same, then we know that the value is stored in the tree. If the number is greater than the value stored at the root, then it is impossible to find the value on the left side of the tree. Thus, the entire left subtree is discarded. If the number is smaller than the value stored at the root, then it is impossible to find the value on the right side of the tree. The entire right subtree is discarded. This property is applied recursively until either (1) no node is available to search or (2) the value is found. This is precisely why this structure is called a binary search tree. It is a tree that naturally supports searches. In each step, either the left subtree or the right subtree is discarded. In general, searching binary search trees is far more efficient than searching linked lists. It is most efficient when the left side and the right side of each node have the same number of nodes and half of the nodes can be discarded after only one comparison. The following shows how to implement Tree_search.

```
// CH21:treesearch.c
#include "tree.h"
TreeNode * Tree_search(TreeNode * tn, int val)
{
    if (tn == NULL) // cannot find
    {
        return NULL;
    }
    if (val == (tn -> value)) // found
    {
        return tn;
    }
    if (val < (tn -> value)) // search the left side
    {
        return Tree_search(tn -> left, val);
    }
    return Tree_search(tn -> right, val);
}
```

Note the similarities to the binary search over an array as described in Section 16.1. A binary search tree is more flexible than a sorted array because a binary search tree supports efficient insertion and deletion.

## 21.5 Print a Binary Tree

The code listing below shows an example of printing a tree using pre-order, in-order, and post-order traversals.

TABLE 21.1: Traversing the three binary search trees in Figure 21.5 (a)-(c).

| | (a) | (b) | (c) |
|---|---|---|---|
| pre-order | 8 4 11 | 11 8 4 | 4 8 11 |
| in-order | 4 8 11 | 4 8 11 | 4 8 11 |
| post-order | 4 11 8 | 4 8 11 | 11 8 4 |

Visiting every node in a tree is also called traversing the tree. Every node is visited once, and only once. Traversing a tree has three steps: (1) Visiting the node's left side (subtree); (2) Visiting the node's right side; (3) Printing the node's value. There are 3! = 6 ways to order these three steps but (1) usually precedes (2). The three ways to implement traversing are:

- 1. Pre-order traversal: The three steps are ordered as (3) → (1) → (2).
- 2. In-order traversal: The three steps are ordered as (1) → (3) → (2). For a binary search tree, in-order will print the values in the ascending order.
- 3. Post-order traversal: The three steps are ordered as (1) → (2) → (3).

It is important to understand these three traversal methods because each one is useful in different circumstances, as will become apparent later in this book.

```
// CH21:treeprint.c

#include "tree.h"
static void TreeNode_print(TreeNode *tn)
{
    fprintf(stdout, "%d ", tn -> value);
}
```
