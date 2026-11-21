
## Variations on Linked Lists

In this subsection we give you a hint of the many data structures that can be created using nodes and pointers. We briefly describe two additional data structures, the doubly linked list and the binary tree.

An ordinary linked list allows you to move down the list in only one direction (following the links). A node in a doubly linked list has two links, one link that points to the next node and one that points to the previous node. Diagrammatically, a doubly linked list looks like the sample list in Display 13.11. The node class for a doubly linked list could be as follows:

```
struct Node {
    int data;
    Node *forward_link;
    Node *back_link;
};
```

Rather than a single pointer to the head node, a doubly linked list normally has a pointer to each of the two end nodes. You can call these pointers front and back, although the choice of which is front and which is back is arbitrary. The definitions of constructors and some of the functions in the doubly linked list class will have to change (from the singly linked case) to accommodate the extra link.

A tree is a data structure that is structured as shown in Display 13.12. In particular, in a tree you can reach any node from the top (root) node by some path that follows the links. Note that there are no cycles in a tree. If you follow the links, you eventually get to an "end." Note that each node has two links that point to other nodes (or the value NULL). This sort of tree is called a binary tree, because each node has exactly two links. There are other kinds of trees with different numbers of links in the nodes, but the binary tree is the most common case.

A tree is not a form of linked list, but does use links (pointers) in ways that are similar to how they are used in linked lists. The definition of the node type for a binary tree is essentially the same as what it is for a doubly linked list, but the two links are usually named using some form of the words left and right. The following is a node type that can be used for constructing a binary tree:

```
struct TreeNode
{
    int data;
    TreeNode *left_link;
    TreeNode *right_link;
};
```

In Display 13.12, the pointer named root points to the root node (“top node”). The root node serves a purpose similar to that of the head node in an ordinary linked list (Display 13.10). Any node in the tree can be reached from the root node by following the links.

The term tree may seem like a misnomer. The root is at the top of the tree and the branching structure looks more like a root branching structure than a tree branching structure. The secret to the terminology is to turn the picture (Display 13.12) upside down. The picture then does resemble the branching structure of a tree and the root node is where the tree’s root would begin. The nodes at the ends of the branches with both link instance variables set to NULL are known as **leaf nodes**, a terminology that may now make some sense.

Although we do not have room to pursue the topic in this book, binary trees can be used to efficiently store and retrieve data.

## Linked Lists of Classes

In the preceding examples we created linked lists by using a struct to hold the contents of a node within the list. It is possible to create the same data structures using a class instead of a struct. The logic is identical except the syntax of using and defining a class should be substituted in place of that for a struct.

Displays 13.13 and 13.14 illustrate how to define a Node class. The data variables are declared private using the principle of information hiding, and public methods have been created to access the data value and next node in the link. Display 13.15 creates a short list of five nodes by inserting new nodes onto the front of the list. The head_insert function is logically identical to the same function defined in Display 13.4 except the constructor defined for the Node class is used to set the data.

### DISPLAY 13.11 A Doubly Linked List

![](img/5a11fc34633840a56950175c34ea4b9c_790_0.png)

### DISPLAY 13.12 A Binary Tree

![](img/5a11fc34633840a56950175c34ea4b9c_791_0.png)

### DISPLAY 13.13 Interface File for a Node Class

```cpp
//This is the header file for Node.h. This is the interface for
//a node class that behaves similarly to the struct defined
//in Display 13.4
namespace linkedListofClasses
{
    class Node
    {
    public:
        Node();
        Node(int value, Node *next);
        //Constructors to initialize a node
        int getData( ) const;
        //Retrieve value for this node
        Node *getLink( ) const;
        //Retrieve next Node in the list
        void setData(int value);
        //Use to modify the value stored in the list
        void setLink(Node *next);
        //Use to change the reference to the next node
    private:
        int data;
        Node *link;
    };
    typedef Node* NodePtr;
} //linkedListofClasses
//Node.h
```

### DISPLAY 13.14 Implementation File for a Node Class

```
//This is the implementation file Node.cpp.
//It implements logic for the Node class. The interface
//file is in the header file Node.h
#include <iostream>
#include "Node.h"
namespace linkedlistofclasses
{
    Node::Node( ) : data(0), link(NULL)
    {
        //deliberately empty
    }
    Node::Node(int value, Node *next) : data(value), link(next)
    {
        //deliberately empty
    }
//Accessor and Mutator methods follow
    int Node::getData( ) const
    {
        return data;
    }
    Node* Node::getLink( ) const
    {
        return link;
    }
    void Node::setData(int value)
    {
        data = value;
    }
    void Node::setLink(Node *next)
    {
        link = next;
    }
} //linkedlistofclasses
//Node.cpp
```

### DISPLAY 13.15 Program Using the Node Class (part 1 of 3)

```
//This program demonstrates the creation of a linked list
//using the Node class. Five nodes are created, output, then
//destroyed.
```

### DISPLAY 13.15 Program Using the Node Class (part 2 of 3)

```
4 #include <iostream>
5 #include "Node.h"
6
7 using namespace std;
8 using namespace linkedListOfClasses;
9
10 //This function inserts a new node onto the head of the list
11 //and is a class-based version of the same function defined
12 //in Display 13.4.
13 void head_insert(NodePtr& head, int the_number)
14 {
15 NodePtr temp_ptr;
16 //The constructor sets temp_ptr->link to head and
17 //sets the data value to the_number
18 temp_ptr = new Node(the_number, head);
19 head = temp_ptr;
20 }
21
22 int main()
23 {
24 NodePtr head, tmp;
25
26 //Create a list of nodes 4 -> 3 -> 2 -> 1 -> 0
27 head = new Node(0, NULL);
28 for (int i = 1; i < 5; i++)
29 head_insert(head, i);
30 }
31
32 //Iterate through the list and display each value
33 tmp = head;
34 while (tmp != NULL)
35 cout << tmp->getData() << endl;
36 tmp = tmp->getLink();
37 }
38
39 //Delete all nodes in the list before exiting
40 //the program.
41 tmp = head;
42 while (tmp != NULL)
43 NodePtr nodeToDelete = tmp;
44 tmp = tmp->getLink();
45 delete nodeToDelete;
46 }
47 return 0;
48 }
49 }
```

### Sample Dialogue

```
4
3
2
1
0
```

## 13.2 STACKS AND QUEUES

> But many who are first now will be last, and many who are last now will be first.
> MATTHEW 19:30

Linked lists have many applications. In this section we give two samples of what they can be used for. We use linked lists to give implementations of two data structures known as a stack and a queue. In this section we always use regular linked lists and not doubly linked lists.

### Stacks

A stack is a data structure that retrieves data in the reverse of the order in which the data is stored. Suppose you place the letters "A", "B", and then "C" in a stack. When you take these letters out of the stack, they will be removed in the order "C", "B", and then "A". This use of a stack is diagrammed in Display 13.16. As shown

### DISPLAY 13.16 A Stack

![](img/5a11fc34633840a56950175c34ea4b9c_795_0.png)
