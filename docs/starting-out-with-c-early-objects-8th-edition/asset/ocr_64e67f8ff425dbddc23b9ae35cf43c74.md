# Checkpoint

+   19.7 Describe the sequence of events in an inorder traversal.
+   19.8 Describe the sequence of events in a preorder traversal.
+   19.9 Describe the sequence of events in a postorder traversal.
+   19.10 Describe the steps taken in deleting a leaf node.
+   19.11 Describe the steps taken in deleting a node with one child.
+   19.12 Describe the steps taken in deleting a node with two children.

# 19.3 Template Considerations for Binary Search Trees

**CONCEPT:** Binary search trees may be implemented as templates, but any data types used with them must support the <, >, and == operators.

The actual implementation of a binary tree template has been left as a Programming Challenge for students who have covered Chapters 16 and 19. When designing your template, remember that any data types stored in the binary tree must support the <, >, and == operators. If you use the tree to store class objects, these operators must be overridden.

# 19.4 Tying It All Together: Genealogy Trees

Say we want to write a program that will trace peoples' ancestries and build genealogy trees. To keep track of each person's biological parents, we might use a class such as the following:

```
class Person
{
    string name;
    Person *father;
    Person *mother;
};
```

This simple class is very similar to the “node” classes we have been using to build binary trees. In maintaining genealogies, however, we are interested in recording not only a person’s ancestors, but their descendants as well. We also want to keep track of gender information to enable people using the program to distinguish between maternal and paternal relatives. The Person class, as shown above, is not adequate for these needs. We therefore modify it as shown here:

```
enum Gender {male, female};
class Person
{
    string name;
    Gender gender;
    vector<Person *> parents;
    vector<Person *> children;
};
```