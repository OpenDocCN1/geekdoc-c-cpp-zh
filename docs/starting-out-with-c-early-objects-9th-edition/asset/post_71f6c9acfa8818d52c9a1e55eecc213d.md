
## CHAPTER 19 Binary Trees

- TOPICS
- 19.1 Definition and Applications of Binary Trees
- 19.2 Binary Search Tree Operations
- 19.3 Template Considerations for Binary Search Trees
- 19.4 Tying It All Together: Genealogy Trees

### 19.1 Definition and Applications of Binary Trees

> CONCEPT: Binary trees differ from linked lists in that where a node in a linked list may have at most one successor, a node in a binary tree can have up to two successors.

A binary tree is a collection of nodes in which each node is associated with up to two successor nodes, respectively called the left and right child. Not every node in the binary tree will have two children: One or both nodes may be omitted. A node in a binary tree that has no children is called a leaf node.

A node that has children is said to be the parent of its children. For a nonempty collection of nodes to qualify as a binary tree, every node must have at most one parent, and there must be exactly one node with no parent. The one node that has no parent is called the root of the binary tree. An empty collection of nodes is regarded as constituting an empty binary tree.

There is some similarity between a linked list and a binary tree. The root of a binary tree corresponds to the head of a list, a child of a binary tree node corresponds to a successor node in a list, and the parent of a binary tree node corresponds to the predecessor of a node in the list. And of course, the analog of the empty list is the empty binary tree.

### Implementation of Binary Trees

Binary trees are used to store values in their nodes. A node in a binary tree will therefore be a structure or class object that contains a member for storing the value, as well as two members that point to nodes that are the left and right children of that node:

```
struct TreeNode
{
    int value;
    TreeNode *left;
    TreeNode *right;
};
```

A binary tree is itself represented by a pointer to the node that is the root of the tree. An example binary tree, with the values stored in the nodes not shown, is illustrated in Figure 19-1. The left or right pointer in a node is set to nullptr if that node does not possess the corresponding child.

### Figure 19-1

![](img/b0fd593dc94af7459b788a558d2ae110_1160_0.png)

Binary trees are called trees because they resemble an upside-down tree. Any nonempty tree can be partitioned into its root node, its left subtree, and its right subtree. Intuitively, a subtree is an entire branch of the tree, from one particular node down. Figure 19-2 shows the left subtree of the binary tree depicted in Figure 19-1.

### Applications of Binary Trees

Searching any linear data structure, such as an array or a standard linked list, is slow when the structure holds a large amount of information. This is because of the sequential nature of linear data structures. Binary trees and their generalizations are excellent data structures for searching large amounts of information. They are commonly used in database applications to organize key values that index database records. When used to facilitate

### Figure 19-2

![](img/b0fd593dc94af7459b788a558d2ae110_1161_0.png)

searches, a binary tree is called a *binary search tree*. Binary search trees are the primary focus of this chapter.
Information is stored in binary search trees in a way that makes searching for information in the tree simple. For example, look at Figure 19-3.

### Figure 19-3

![](img/b0fd593dc94af7459b788a558d2ae110_1161_1.png)

The figure depicts a binary search tree where each node stores a letter of the alphabet. Notice that the root node holds the letter M. The left child of the root node holds the letter F, and the right child holds R. Values are stored in a binary search tree so that a node's left child holds data whose value is less than the node's data, and the node's right child holds data whose value is greater than the node's data. This is true for all nodes in the tree that have children.

In fact, in a binary search tree, all the nodes to the left of a node hold values less than the node's value. Likewise, all the nodes to the right of a node hold values that are greater than the node's data. When an application is searching a binary search tree, it starts at the root node. If the root node does not hold the search value, the application branches either to the left or right child, depending on whether the search value is less than or greater than the value at the root node. This process continues until the value is found or it is determined that the search value is not in the tree. Figure 19-4 illustrates the search pattern for finding the letter P in the binary tree shown.

### Figure 19-4

![](img/b0fd593dc94af7459b788a558d2ae110_1162_0.png)

This manner of searching a binary tree is reminiscent of the binary search technique that is used on sorted arrays. Assuming that the binary tree is balanced (meaning that at each node, the left and right subtrees have approximately the same number of nodes), the search will reduce the size of the tree remaining to be searched by one-half at each step. This makes it possible to search trees with very large amounts of information in a relatively small number of steps.

### Checkpoint

- 19.1 Describe the difference between a binary tree and a linked list.
- 19.2 What is a root node?
- 19.3 What is a child node?
- 19.4 What is a leaf node?
- 19.5 What is a subtree?
- 19.6 Why are binary trees suitable for algorithms that must search large amounts of information?

### 19.2 Binary Search Tree Operations

CONCEPT: Many operations may be performed on a binary search tree, including creating a binary search tree, inserting, finding, and deleting nodes.

In this section you will learn some basic operations that may be performed on a binary search tree. We will study a simple class that implements a binary tree for storing integer values.

### Creating a Binary Search Tree

We will demonstrate the fundamental binary tree operations using the IntBinaryTree class. The basis of our binary tree node is the following structure declaration:

```
struct TreeNode
{
   int value;
   TreeNode *left;
   TreeNode *right;
   TreeNode(int value1,
              TreeNode *left1 = nullptr,
              TreeNode *right1 = nullptr)
   {
      value = value1;
      left = left1;
      right = right1;
   }
};
```

Notice that each node of the tree has a value member, as well as two pointers to keep track of the left and right children of the node. The class will only be used by methods of the following IntBinaryTree class.

### Contents of IntBinaryTree.h

```
1 class IntBinaryTree
2 {
3    private:
4    // The TreeNode struct is used to build the tree.
5    struct TreeNode
6    {
7       int value;
8       TreeNode *left;
9 TreeNode *right;
10 TreeNode(int value1,
11         TreeNode *left1 = nullptr,
12         TreeNode *right1 = nullptr)
13 {
14     value = value1;
15     left = left1;
16     right = right1;
17 }
18 };
19 
20 TreeNode *root; // Pointer to the root of the tree
21 
22 // Various helper member functions.
23 void insert(TreeNode *&, int);
24 void destroySubtree(TreeNode *);
25 void remove(TreeNode *&, int);
26 void makeDeletion(TreeNode *&);
27 void displayInOrder(TreeNode *) const;
28 void displayPreOrder(TreeNode *) const;
29 void displayPostOrder(TreeNode *) const;
30 
31 public:
32 // These member functions are the public interface.
33 IntBinaryTree() // Constructor
34 {
35     root = nullptr;
36 }
37 ~IntBinaryTree() // Destructor
38 {
39     destroySubtree(root);
40 }
41 void insert(int num)
42 {
43     insert(root, num);
44 }
45 bool search(int) const;
46 void remove(int num)
47 {
48     remove(root, num);
49 }
50 void showInOrder(void) const
51 {
52     displayInOrder(root);
53 }
54 void showPreOrder() const
55 {
56     displayPreOrder(root);
57 }
58 void showPostOrder() const
59 {
60     displayPostOrder(root);
61 }
62 };
```
