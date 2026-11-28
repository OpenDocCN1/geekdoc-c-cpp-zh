
## Program 19-5 (continued)

```
73 //***************************************************************
74 // Return a pointer to a specified child *
75 //***************************************************************
76 Person *Person::getChild(int k) const
77 {
78 if (k < 0 || k >= children.size())
79 {
80 cout << "Error indexing children's vector." << endl;
81 exit(1);
82 }
83 return children[k];
84 }
85
86 //***************************************************************
87 // Overloaded stream output operator *
88 //***************************************************************
89 ostream & operator<<(ostream & out, Person p)
90 {
91 out << "<person name = " << p.name << ">" << '\n';
92 if (p.parents.size() > 0)
93 out << " <parents>";
94 for (int k = 0; k < p.parents.size(); k++)
95 {
96 out << " " << p.parents[k]->name;
97 }
98 if (p.parents.size() > 0)
99 out << " </parents>" << '\n';
100 if (p.children.size() > 0)
101 out << " <children>";
102 for (int k = 0; k < p.children.size(); k++)
103 {
104 out << " " << p.children[k]->name;
105 }
106 if (p.children.size() > 0)
107 out << " </children>" << '\n';
108 out << "</person>" << '\n';
109 return out;
110 }
111
112 int main(int argc, char** argv)
113 {
114 // Here are the people
115 Person adam("Adam", male);
116 Person eve("Eve", female);
117 Person joan("Joan", female);
118
119 // Adam and Eve are parents of Abel
120 Person *pAbel = eve.addChild(new Person("Abel", male));
121 adam.addChild(pAbel);
122 // Abel and Joan are parents of Missy
123 Person *pMissy = joan.addChild("Missy", female);
124 pAbel->addChild(pMissy);
125 // Output all the people
126 cout << "Here are all the people:\n\n";
127 cout << adam << eve;
128 cout << *pAbel << joan;
129 cout << *pMissy << "\n";
130 // Print parents of Missy
131 cout << "Missy's parents are: " << endl;
132 for (unsigned int k = 0; k < pMissy->getNumParents(); k++)
133 {
134 Person * p = pMissy->getParent(k);
135 switch(p->getGender())
136 {
137 case female : cout << "\tMother: "; break;
138 case male: cout << "\tFather: "; break;
139 }
140 cout << p->getName() << endl;
141 }
142 return 0;
143 }
```

### Program Output

```
Here are all the people:
<person name = Adam>
<children> Abel </children>
</person>
<person name = Eve>
<children> Abel </children>
</person>
<person name = Abel>
<parents> Eve Adam </parents>
<children> Missy </children>
</person>
<person name = Joan>
<children> Missy </children>
</person>
<person name = Missy>
<parents> Joan Abel </parents>
</person>
Missy's parents are:
    Mother: Joan
    Father: Abel
```

## Review Questions and Exercises

### Fill-in-the-Blank and Short Answer

- 1. The first node in a binary tree is called the _______.
- 2. A binary tree node's left and right pointers point to the node's _______.
- 3. A node with no children is called a(n) _______.
- 4. A(n) _______ is an entire branch of the tree, from one particular node down.
- 5. The three common types of traversal with a binary tree are _______, _______, and _______.
- 6. In what ways is a binary tree similar to a linked list?
- 7. A ternary tree is like a binary tree, except each node in a ternary tree may have three children: a left child, a middle child, and a right child. Write an analog of the TreeNode declaration that can be used to represent the nodes of a ternary tree.

- 8. Imagine a tree in which each node can have up to a hundred children. Write an analog of the TreeNode declaration that can be used to represent the nodes of such a tree. A declaration such as

```
TreeNode
{
    int value;
    TreeNode *child1;
    TreeNode *child2;
    TreeNode *child3;
    .
    .
    .
};
```

that simply lists all the pointers to the hundred children is not acceptable.

### Algorithm Workbench

- 9. Propose a definition of a preorder traversal for ternary trees and give pseudocode for accomplishing such a traversal.
- 10. Propose a definition of a postorder traversal for ternary trees and give pseudocode for accomplishing such a traversal.
- 11. What problems do you encounter when you try to define the concept of an inorder traversal for ternary trees?
- 12. Assume that data is stored in a binary tree but that unlike in the case of binary search tree, no attempt is made to maintain any sort of order in the data stored. Give an algorithm for a function search that searches a binary tree for a particular value num and returns true or false according to whether the value num is found in the tree.
- 13. Give an algorithm for a function int largest(TreeNode *tree) that takes a pointer to a root of a binary search tree as parameter and returns the largest value stored in the tree.

- 14. Give an algorithm for a function
int smallest(TreeNode *tree)
that takes a pointer to a root of a binary search tree as parameter and returns
the smallest value stored in the tree.

- 15. Give an algorithm for a function
void increment (TreeNode *tree)
that increments the value in every node of a binary tree by one.

- 16. Suppose the following values are inserted into a binary search tree, in the order given:
12, 7, 9, 10, 22, 24, 30, 18, 3, 14, 20
Draw a diagram of the resulting binary tree.

- 17. How would the values in the tree you sketched for question 16 be displayed in
an inorder traversal?

- 18. How would the values in the tree you sketched for question 16 be displayed in a
preorder traversal?

- 19. How would the values in the tree you sketched for question 16 be displayed in a
postorder traversal?

### Soft Skills

- 20. All three binary tree traversal methods studied in this chapter traverse the left
subtree before the right subtree. This is an artifact of Western culture, where people
are accustomed to reading material printed on a page from left to right. In a world
of increasing globalization, products and services that will be offered in foreign
markets must be designed so that they can be easily altered to target different
markets. Discuss with your classmates some of the ways these internationalization
considerations are affecting the design of computer software and hardware today.
Discuss this with a friend who has had a course in International Business, or take
such a course yourself, to become better aware of some of the problems businesses
face when they enter international markets.

## Programming Challenges

### 1. Simple Binary Search Tree Class

Write a class for implementing a simple binary search tree capable of storing numbers.
The class should have member functions

```
void insert(double x)
bool search(double x)
void inorder(vector <double> & v )
```

The insert function should not use recursion directly or indirectly by calling a recursive
function. The search function should work by calling a private recursive member function

```
bool search(double x, BtreeNode *t)
```

The inorder function is passed an initially empty vector v: it fills v with the inorder list of numbers stored in the binary search tree. Demonstrate the operation of the class using a suitable driver program.

### 2. Tree Size

Modify the binary search tree created in the previous programming challenge to add a member function

```
int size()
```

that returns the number of items (nodes) stored in the tree. Demonstrate the correctness of the new member function with a suitable driver program.

### 3. Leaf Counter

Modify the binary search tree you created in the preceding programming challenges to add a member function

```
int leafCount()
```

that counts and returns the number of leaf nodes in the tree. Demonstrate that the function works correctly in a suitable driver program.

### 4. Tree Height

Modify the binary search tree created in the preceding programming challenges by adding a member function that computes and returns the height of the tree.

```
int height()
```

The height of the tree is the number of levels it contains. For example, the tree shown in Figure 19-10 has three levels. Demonstrate the function with a suitable driver program.

### Figure 19-10

![](img/b0fd593dc94af7459b788a558d2ae110_1186_0.png)

### 5. Tree Width

Modify the binary search tree created in the preceding programming challenges by adding a member function that computes the width of the tree.

```
int width()
```
