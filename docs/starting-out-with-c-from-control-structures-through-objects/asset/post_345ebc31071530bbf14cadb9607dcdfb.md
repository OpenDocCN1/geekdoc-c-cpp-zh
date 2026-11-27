
TreeNode *&nodePtr

The nodePtr parameter is not simply a pointer to a TreeNode structure, but a reference to a pointer to a TreeNode structure. This means that any action performed on nodePtr is actually performed on the argument that was passed into nodePtr. The reason for this will be explained momentarily.

The if statement in line 14 determines whether nodePtr points to NULL:

```
if ( nodePtr == NULL) // Insert the node.
   nodePtr = newNode;
```

If nodePtr points to NULL, it is at the end of a branch and the insertion point has been found. nodePtr is then made to point to newNode, which inserts newNode into the tree. This is why the nodePtr parameter is a reference. If it weren't a reference, this function would be making a copy of a node pointer to the new node, not the actual node in the tree.

If nodePtr doesn't point to NULL, the following else if statement in line 16 executes:

```
else if ( newNode->value < nodePtr->value) insert(nodePtr->left, newNode); // Search the left branch.
```

If the new node's value is less than the value pointed to by nodePtr, the insertion point is somewhere in the left subtree. If this is the case, the insert function is recursively called in line 17 with nodePtr->left passed as the subtree argument.

If the new node's value is not less than the value pointed to by nodePtr, the else statement in line 18 executes:

```
else insert(nodePtr->right, newNode); // Search the right branch.
```

The else statement recursively calls the insert function called with nodePtr->right passed as the subtree argument.

Program 20-1 demonstrates these functions.

## Program 20-1

```
// This program builds a binary tree with 5 nodes.
#include <iostream>
#include "IntBinaryTree.h"
using namespace std;
int main()
{
   IntBinaryTree tree;
   cout << "Inserting nodes. ";
   tree.insertNode(5);
   tree.insertNode(8);
   tree.insertNode(3);
   tree.insertNode(12);
   tree.insertNode(9);
   cout << "Done.\n";
   return 0;
}
```

Figure 20-5 shows the structure of the binary tree built by Program 20-1.

## Figure 20-5

![](img/cb50af9c16179642c9b2f83307a76847_1171_0.png)

> NOTE: The shape of the tree is determined by the order in which the values are inserted. The root node in the diagram above holds the value 5 because that was the first value inserted. By stepping through the function, you can see how the other nodes came to appear in their depicted positions.

> NOTE: If the new value being inserted into the tree is equal to an existing value, the insertion algorithm inserts it to the right of the existing value.

## Traversing the Tree

There are three common methods for traversing a binary tree and processing the value of each node: inorder, preorder, and postorder. Each of these methods is best implemented as a recursive function. The algorithms are described as follows:

- **Inorder traversal**
  1. The current node's left subtree is traversed.
  2. The current node's data is processed.
  3. The current node's right subtree is traversed.

- **Preorder traversal**
  1. The current node's data is processed.
  2. The current node's left subtree is traversed.
  3. The current node's right subtree is traversed.

- **Postorder traversal**
  1. The current node's left subtree is traversed.
  2. The current node's right subtree is traversed.
  3. The current node's data is processed.

The IntBinaryTree class can display all the values in the tree using all three of these algorithms. The algorithms are initiated by the following inline public member functions:

```
void displayInOrder() const
{ displayInOrder(root); }

void displayPreOrder() const
{ displayPreOrder(root); }

void displayPostOrder() const
{ displayPostOrder(root); }
```

Each of the public member functions calls an overloaded recursive private member function, and passes the root pointer as an argument. The recursive functions, which are very simple and straightforward, are shown here:

```
////////////////////////////////////////////////////////////////////////////
// The displayInOrder member function displays the values *
// in the subtree pointed to by nodePtr, via inorder traversal. *
////////////////////////////////////////////////////////////////////////////

void IntBinaryTree::displayInOrder(TreeNode *nodePtr) const
{
    if (nodePtr)
    {
        displayInOrder(nodePtr->left);
        cout << nodePtr->value << endl;
        displayInOrder(nodePtr->right);
    }
}

////////////////////////////////////////////////////////////////////////////
// The displayPreOrder member function displays the values *
// in the subtree pointed to by nodePtr, via preorder traversal. *
////////////////////////////////////////////////////////////////////////////

void IntBinaryTree::displayPreOrder(TreeNode *nodePtr) const
{
    if (nodePtr)
    {
        cout << nodePtr->value << endl;
        displayPreOrder(nodePtr->left);
        displayPreOrder(nodePtr->right);
    }
}

//**************************************************************
// The displayPostOrder member function displays the values *
// in the subtree pointed to by nodePtr, via postorder traversal. *
//**************************************************************

void IntBinaryTree::displayPostOrder(TreeNode *nodePtr) const
{
  if (nodePtr)
  {
    displayPostOrder(nodePtr->left);
    displayPostOrder(nodePtr->right);
    cout << nodePtr->value << endl;
  }
}
```

Program 20-2, which is a modification of Program 20-1, demonstrates each of the traversal methods.

## Program 20-2

```
1  // This program builds a binary tree with 5 nodes.
2  // The nodes are displayed with inorder, preorder,
3  // and postorder algorithms.
4  #include <iostream>
5  #include "IntBinaryTree.h"
6  using namespace std;
7
8  int main()
9  {
10   IntBinaryTree tree;
11
12   // Insert some nodes.
13   cout << "Inserting nodes.\n";
14   tree.insertNode(5);
15   tree.insertNode(8);
16   tree.insertNode(3);
17   tree.insertNode(12);
18   tree.insertNode(9);
19
20   // Display inorder.
21   cout << "Inorder traversal: \n";
22   tree.displayInOrder();
23
24   // Display preorder.
25   cout << "\nPreorder traversal: \n";
26   tree.displayPreOrder();
27
28   // Display postorder.
29   cout << "\nPostorder traversal: \n";
30   tree.displayPostOrder();
31   return 0;
32 }
```

## Program Output

Inserting nodes.
Inorder traversal:
3
5
8
9
12
Preorder traversal:
5
3
8
12
9
Postorder traversal:
3
9
12
8
5

## Searching the Tree

The IntBinaryTree class has a public member function, searchNode, that returns true if a value is found in the tree, or false otherwise. The function simply starts at the root node and traverses the tree until it finds the search value, or runs out of nodes. The code is shown here.

```
bool IntBinaryTree::searchNode(int num)
{
   TreeNode *nodePtr = root;

   while (nodePtr)
   {
      if (nodePtr->value == num)
         return true;
      else if (num < nodePtr->value)
         nodePtr = nodePtr->left;
      else
         nodePtr = nodePtr->right;
   }
   return false;
}
```

Program 20-3 demonstrates this function.

## Program 20-3

```
// This program builds a binary tree with 5 nodes.
// The SearchNode function is demonstrated.
#include <iostream>
#include "IntBinaryTree.h"
using namespace std;

int main()
{
   IntBinaryTree tree;

   // Insert some nodes in the tree.
   cout << "Inserting nodes.\n";
   tree.insertNode(5);
   tree.insertNode(8);
   tree.insertNode(3);
   tree.insertNode(12);
   tree.insertNode(9);

   // Search for the value 3.
   if (tree.searchNode(3))
      cout << "3 is found in the tree.\n";
   else
      cout << "3 was not found in the tree.\n";

   // Search for the value 100.
   if (tree.searchNode(100))
      cout << "100 is found in the tree.\n";
   else
      cout << "100 was not found in the tree.\n";
   return 0;
}
```

## Program Output

Inserting nodes.
3 is found in the tree.
100 was not found in the tree.

## Deleting a Node

VideoNote
Deleting a Node from a Binary Tree

Deleting a leaf node is not difficult. We simply find its parent and set the child pointer that links to it to NULL, then free the node's memory. But what if we want to delete a node that has child nodes? We must delete the node while at the same time preserving the subtrees that the node links to.

There are two possible situations to face when deleting a nonleaf node: the node has one child, or the node has two children. Figure 20-6 illustrates a tree in which we are about to delete a node with one subtree.
