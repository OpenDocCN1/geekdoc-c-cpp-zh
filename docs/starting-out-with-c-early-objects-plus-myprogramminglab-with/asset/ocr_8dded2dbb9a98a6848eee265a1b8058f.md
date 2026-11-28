+   14. Give an algorithm for a function
+   int smallest(TreeNode *tree)
+   that takes a pointer to a root of a binary search tree as parameter and returns the smallest value stored in the tree.

+   15. Give an algorithm for a function
+   void increment(TreeNode *tree)
+   that increments the value in every node of a binary tree by one.

+   16. Suppose the following values are inserted into a binary search tree, in the order given:
+   12, 7, 9, 10, 22, 24, 30, 18, 3, 14, 20
+   Draw a diagram of the resulting binary tree.

+   17. How would the values in the tree you sketched for question 16 be displayed in an inorder traversal?

+   18. How would the values in the tree you sketched for question 16 be displayed in a preorder traversal?

+   19. How would the values in the tree you sketched for question 16 be displayed in a postorder traversal?

# Soft Skills

+   20. All three binary tree traversal methods studied in this chapter traverse the left subtree before the right subtree. This is an artifact of Western culture, where people are accustomed to reading material printed on a page from left to right. In a world of increasing globalization, products and services that will be offered in foreign markets must be designed so that they can be easily altered to target different markets. Discuss with your classmates some of the ways these internationalization considerations are affecting the design of computer software and hardware today. Discuss this with a friend who has had a course in International Business, or take such a course yourself, to become better aware of some of the problems businesses face when they enter inter-national markets.

# Programming Challenges

# 1. Simple Binary Search Tree Class

Write a class for implementing a simple binary search tree capable of storing numbers. The class should have member functions

```
void insert(double x)
bool search(double x)
void inorder(vector <double> & v )
```

The insert function should not use recursion directly, or indirectly by calling a recursive function. The search function should work by calling a private recursive member function

```
bool search(double x, BTreeNode *t)
```