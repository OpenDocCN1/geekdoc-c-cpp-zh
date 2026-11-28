
```cpp
void IntBinaryTree::remove(TreeNode *tree, int num)
{
    if (tree == nullptr) return;
    if (num < tree->value)
        remove(tree->left, num);
    else if (num > tree->value)
        remove(tree->right, num);
    else
    {
        // We have found the node to delete
        makeDeletion(tree);
    }
}

//********************************************************************
// makeDeletion takes a reference to a tree whose root *
// is to be deleted. If the tree has a single child, *
// the tree is replaced by the single child after the *
// removal of its root node. If the tree has two children *
// the left subtree of the deleted node is attached at *
// an appropriate point in the right subtree, and then *
// the right subtree replaces the original tree. *
//********************************************************************
void IntBinaryTree::makeDeletion(TreeNode *&tree)
{
    // Used to hold node that will be deleted
    TreeNode *nodeToDelete = tree;
    // Used to locate the point where the
    // left subtree is attached
    TreeNode *attachPoint;
    if (tree->right == nullptr)
    {
        // Replace tree with its left subtree
        tree = tree->left;
    }
    else if (tree->left == nullptr)
    {
        // Replace tree with its right subtree
        tree = tree->right;
    }
    else
    {
        // The node has two children
        {
            // Move to right subtree
            attachPoint = tree->right;
            // Locate the smallest node in the right subtree
            // by moving as far to the left as possible
            while (attachPoint->left != nullptr)
                attachPoint = attachPoint->left;

            // Attach the left subtree of the original tree
            // as the left subtree of the smallest node
            // in the right subtree
            attachPoint->left = tree->left;
        }

        // Replace the original tree with its right subtree
        tree = tree->right;
    }

    // Delete root of original tree
    delete nodeToDelete;
}

//**********************************************************************
// This function displays the values stored in a tree *
// in inorder. *
//**********************************************************************
void IntBinaryTree::displayInOrder(TreeNode *tree) const
{
    if (tree)
    {
        displayInOrder(tree->left);
        cout << tree->value << " ";
        displayInOrder(tree->right);
    }
}

//**********************************************************************
// This function displays the values stored in a tree *
// in preorder. *
//**********************************************************************
void IntBinaryTree::displayPreOrder(TreeNode *tree) const
{
    if (tree)
    {
        cout << tree->value << " ";
        displayPreOrder(tree->left);
        displayPreOrder(tree->right);
    }
}

//**********************************************************************
// This function displays the values stored in a tree *
// in postorder. *
//**********************************************************************
void IntBinaryTree::displayPostOrder(TreeNode *tree) const
{
    if (tree)
    {
        displayPostOrder(tree->left);
        displayPostOrder(tree->right);
        cout << tree->value << " ";
    }
}
```

## Checkpoint

- 19.7 Describe the sequence of events in an inorder traversal.
- 19.8 Describe the sequence of events in a preorder traversal.
- 19.9 Describe the sequence of events in a postorder traversal.
- 19.10 Describe the steps taken in deleting a leaf node.
- 19.11 Describe the steps taken in deleting a node with one child.
- 19.12 Describe the steps taken in deleting a node with two children.

## 19.3 Template Considerations for Binary Search Trees

> CONCEPT: Binary search trees may be implemented as templates, but any data types used with them must support the <, >, and == operators.

The actual implementation of a binary tree template has been left as a Programming Challenge for students who have covered Chapters 16 and 19. When designing your template, remember that any data types stored in the binary tree must support the <, >, and == operators. If you use the tree to store class objects, these operators must be overridden.

## 19.4 Tying It All Together: Genealogy Trees

Say we want to write a program that will trace peoples' ancestries and build genealogy trees. To keep track of each person's biological parents, we might use a class such as the following:

```cpp
class Person
{
    string name;
    Person *father;
    Person *mother;
};
```

This simple class is very similar to the “node” classes we have been using to build binary trees. In maintaining genealogies, however, we are interested in recording not only a person's ancestors, but their descendants as well. We also want to keep track of gender information to enable people using the program to distinguish between maternal and paternal relatives. The Person class, as shown above, is not adequate for these needs. We therefore modify it as shown here:

```cpp
enum Gender {male, female};
class Person
{
    string name;
    Gender gender;
    vector<Person *> parents;
    vector<Person *> children;
};
```

We now have a “node” that can have any number of children and any number of parents. Because each person can have at most two parents, the size of the parents vector will never exceed two.

We can make the Person class more useful by adding a constructor and several member functions. The method

```cpp
Person *addChild(string name, Gender g);
```

creates a Person object with the specified name and gender, adds a pointer p to the created object to the children of “this” Person object, and returns p to the caller. Another method,

```cpp
Person *addChild(Person *p);
```

adds a pointer to an already created Person object to the children vector of “this” Person object. The following code shows the use of these member functions to record the fact that a father f and a mother m have a child named “Charlie”:

```cpp
Person f("Frank", male);
Person m("Mary", female);
Person *pChild = m.addChild("Charlie", male);
f.addChild(pChild);
```

There is also a method

```cpp
void addParent(Person *p);
```

that is used to record the fact that one person is the parent of another. The class also has an overloaded stream operator that outputs the data in a Person object using an XML-like format. Finally, the class has several methods that can be used to access information about various members of the class objects. These additional functions can be seen in lines 29–34 of Program 19-5.

## Program 19-5

```cpp
// This program uses a generalization of binary trees to build
// genealogy trees.
#include <vector>
#include <string>
#include <iostream>
using namespace std;
enum Gender {male, female};
// Person class represents a person participating in a genealogy
class Person
{
   string name;
   Gender gender;
   vector<Person *> parents;
   vector<Person *> children;
   void addParent(Person *p) { parents.push_back(p); }
public:
   Person (string name, Gender g)
   {
       this->name = name;
       gender = g;
   }

   Person *addChild(string name, Gender g);
   Person *addChild(Person *p);

   friend ostream &operator << (ostream &out, Person p);

   // Member functions for getting various Person info
   string getName() const { return name; };
   Gender getGender() const { return gender; };
   int getNumChildren() const { return children.size(); }
   int getNumParents() const { return parents.size(); }
   Person *getChild(int k) const;
   Person *getParent(int k) const;
};

//********************************************************************
// Create a child with specified name and gender, and
// set one of the parents to be this person.
// Add the new child to the list of children for this person
//********************************************************************
Person *Person::addChild(string name, Gender g)
{
    Person *child = new Person(name, g);
    child->addParent(this); // I am a parent of this child
    children.push_back(child); // This is one of my children
    return child;
}

//********************************************************************
// Add a child to the list of children for this person
//********************************************************************
Person *Person::addChild(Person *child)
{
    child->addParent(this); // I am a parent of this child
    children.push_back(child); // This is one of my children
    return child;
}

//********************************************************************
// Return a pointer to the specified parent
//********************************************************************
Person *Person::getParent(int k) const
{
    if (k < 0 || k >= parents.size())
    {
        cout << "Error indexing parents vector." << endl;
        exit(1);
    }
    return parents[k];
}
```
