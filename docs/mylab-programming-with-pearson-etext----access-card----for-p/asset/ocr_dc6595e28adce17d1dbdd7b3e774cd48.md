nodes at the ends of the branches with both link instance variables set to NULL are known as **leaf nodes**, a terminology that may now make some sense.

Although we do not have room to pursue the topic in this book, binary trees can be used to efficiently store and retrieve data.

# Linked Lists of Classes

In the preceding examples we created linked lists by using a struct to hold the contents of a node within the list. It is possible to create the same data structures using a class instead of a struct. The logic is identical except the syntax of using and defining a class should be substituted in place of that for a struct.

Displays 13.13 and 13.14 illustrate how to define a Node class. The data variables are declared private using the principle of information hiding, and public methods have been created to access the data value and next node in the link. Display 13.15 creates a short list of five nodes by inserting new nodes

# DISPLAY 13.13 Interface File for a Node Class

```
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
```