
## Exercise

- 1) Implement queue using dynamic memory allocation. Such that the implementation should follow the following constraints.

- a) The user should use memory allocation from the heap using malloc() function. In the above code make this change in the init() function. In this, you need to take care of the max value in the queue structure. (You do not need # define).

- b) Once you are done with the above exercise and you are able to test your queue. Then you can add some more complexity to your code. In enqueue() function when the queue is full in place of printing “Queue is full” you should allocate more space using realloc() function call.

- c) Once you are done with the above exercise. Now in dequeue function once you are below half of the capacity of the queue, you need to decrease the size of the queue by half. You should add one more variable “min” to queue structure so that you can track what is the original value capacity passed at init() function. Moreover, the capacity of the queue will not go below the value passed in the init() function.

(If you are not able to solve the above exercise, then have a look into stack chapter, where we have done similar for stack)

- 2) Implement the below function for the queue:

- a. IsEmpty: This is left as an exercise for the user. Take a variable, which will take care of the size of a queue if the value of that variable is zero, isEmpty should return 1 (true). If the queue is not empty, then it should return 0 (false).

- b. Size: Use the size variable to be used under size function call. Size() function should return the number of elements in the queue.

- 3) Implement stack using a queue. Write a program for this problem. You can use just one queue.

- 4) Write a program to Reverse a stack using queue

- 5) Write a program to Reverse a queue using stack

- 6) Write a program to solve Josephus problem (algo already discussed.). There are n people standing in a queue waiting to be executed. The counting begins at the front of the queue. In each step, k number of people are dequeued and again enqueued one by one from the queue. Then the next person is executed. The elimination proceeds around the circle until only the last person remains, who is given freedom. Find that position where you want to stand and gain your freedom.

- 7) Write a CompStack() function which takes a pointer to two stack structure as an argument and return true or false depending upon whether all the elements of the stack are equal or not. You are given isEqual(int, int ) which will compare and return 1 if both values are equal and 0 if they are different.

## CHAPTER 10: TREE

### Introduction

We have already read about various linear data structures like an array, linked list, stack, queue etc.
Both array and linked list have a drawback of linear time required for searching an element.

A tree is a nonlinear data structure, which is used to represent hierarchical relationships (parent-child relationship). Each node is connected by another node by directed edges.

### Example 1: Tree in organization

![](img/d30fe075b79bcfb1f5ef7440f98517d8_337_0.png)

### Example 2: Tree in a file system

![](img/d30fe075b79bcfb1f5ef7440f98517d8_338_0.png)

### Terminology in tree

![](img/d30fe075b79bcfb1f5ef7440f98517d8_339_0.png)

**Root**: The root of the tree is the only node without any incoming edges. It is the top node of a tree.

**Node**: It is a fundamental element of a tree. Each node has data and two pointers, which point to null or its child.

**Edge**: It is also a fundamental part of a tree, which is used to connect two nodes.

**Path**: A path is an ordered list of nodes that are connected by edges.

**Leaf**: A leaf node is a node that has no children.

**Height of the tree**: The height of a tree is the number of edges on the longest path between the root and a leaf.

**The level of node:** The level of a node is the number of edges on the path from the root node to that node.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_340_0.png)

**Children:** Nodes that have incoming edges from the same node to be said to be the children of that node.

**Parent:** Node is a parent of all the child nodes, which are linked by outgoing edges.

**Sibling:** Nodes in the tree that are children of the same parent are said to be siblings

**Ancestor:** A node reachable by repeated moving from child to parent.

### Binary Tree

A binary tree is a type tree in which each node has at most two children (0, 1 or 2), which are referred to as the left child and the right child.

Below is a node of the binary tree with "a" stored as data and whose left child (lChild) and whose right child (rChild) both pointing towards NULL.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_341_0.png)

Below is a structure used to define node, we have typedef node pointer to treePtr

```
struct treeNode_t{
    int value;
    treeNode_t * lChild;
    treeNode_t * rChild;
};
typedef treeNode_t* treePtr;
```

Below is a binary tree whose nodes contains data from 1 to 10

![](img/d30fe075b79bcfb1f5ef7440f98517d8_342_0.png)

6,4,2,5,1,3,8,7,9,10

In the rest of the book, binary tree will be represented as below:

![](img/d30fe075b79bcfb1f5ef7440f98517d8_342_1.png)

### Properties of Binary tree are:

- 1. The maximum number of nodes on level i of a binary tree is 2^i , where i >= 1
- 2. The maximum number of nodes in a binary tree of depth k is 2^(k+1), where k >= 1
- 3. There is exactly one path from the root to any nodes in a tree.
- 4. A tree with N nodes have exactly N-1 edges connecting these nodes.
- 5. The height of a complete binary tree of N nodes is log2N.

### Types of Binary trees

### Complete binary tree

In a complete binary tree, every level except the last one is completely filled. All nodes in the left are filled first, then the right one. A binary heap is an example of a complete binary tree.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_344_0.png)

### Full/ Strictly binary tree

The full binary tree is a binary tree in which each node has exactly zero or two children.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_345_0.png)

### Perfect binary tree

The perfect binary tree is a type of full binary tree in which each non-leaf node has exactly two child nodes.
All leaf nodes have identical path length and all possible node slots are occupied

![](img/d30fe075b79bcfb1f5ef7440f98517d8_345_1.png)

### Right skewed binary tree

A binary tree in which each node is having either a right child or no child (leaf) is called as right skewed binary tree

![](img/d30fe075b79bcfb1f5ef7440f98517d8_346_0.png)

### Left skewed binary tree

A binary tree in which each node is having either a left child or no child (leaf) is called as Left skewed binary tree

![](img/d30fe075b79bcfb1f5ef7440f98517d8_346_1.png)

### Height-balanced Binary Tree

A height-balanced binary tree is a binary tree such that the left & right subtrees for any given node differ in height by max one.

Note: Each complete binary tree is a height-balanced binary tree

![](img/d30fe075b79bcfb1f5ef7440f98517d8_347_0.png)

AVL tree and RB tree are an example of height balanced tree we will discuss these trees in advanced tree topic.

### Problems in Binary Tree

### Create a Complete binary tree

Create a binary tree given a list of values in an array.

Solution: Since there is no order defined in a binary tree, so nodes can be inserted in any order so it can be a skewed binary tree. But it is inefficient to do anything in a skewed binary tree so we will create a Complete binary tree. At each node, the middle value stored in the array is assigned to node and left of array is passed to the left child of the node to create left sub-tree. And right portion of array is passed to right child of the node to create right sub-tree.

#### Example 10.1:

```
treePtr CompleteBinaryTree(int* arr, int start, int size)
{
    treePtr root = NULL;

    root = createNode(arr[start]);

    int left = 2 * start + 1;
    int right = 2 * start + 2;

    if(left < size)
        root->lChild = CompleteBinaryTree(arr, left, size);
    if (right < size)
        root->rChild = CompleteBinaryTree(arr, right, size);

    return root;
}
```

```
treePtr createNode(int val)
{
    treePtr root = (treePtr)malloc(sizeof(treeNode_t));
    root->value = val;
    root->lChild = root->rChild = NULL;
    return root;
}
```
