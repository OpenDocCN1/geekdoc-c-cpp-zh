# Binary Tree

A binary tree is a type tree in which each node has at most two children (0, 1 or 2), which are referred to as the left child and the right child.

Below is a node of the binary tree with "a" stored as data and whose left child (lChild) and whose right child (rchild) both pointing towards NULL.

![](bbox=[0.383, 0.273, 0.617, 0.342])

Below is a structure used to define node, we have typedef node pointer to treeptr

```
struct treeNode_t{
    int value;
    treeNode_t * lChild;
    treeNode_t * rChild;
};
typedef treeNode_t* treePtr;
```

Below is a binary tree whose nodes contains data from 1 to 10