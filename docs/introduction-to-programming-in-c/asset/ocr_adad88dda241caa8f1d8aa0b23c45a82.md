# 15.2 A Small Linked-List Example of Composition

The previous example demonstrated composition between two objects of different classes. Composition may also be used when one object of a class points to another object of the same class, or if a defined pointer field points to the first of a list of objects in a class. The latter case is commonly referred to by the name Linked List. A very small example program demonstrating such a list, which is assigned only one member node, is given below. Each entry in a linked list is commonly called a Node.

In this example, a Node class is defined. This class contains two data members: one to contain a single character and the other to contain a pointer to a next Node. Three methods are defined for this class: (1) a default constructor, which creates the placeholder Node used by the caller, (2) a method called putOneNode, which creates a single list element in dynamic Heap memory, and (3) another method called getChar, which retrieves the character data from that element. You will notice that the getChar method returns the value in the data member x to the calling program.

```
class Node {
private:
    char x;
    Node* nextPtr;
public:
    Node() {};
    Node* putOneNode (Node*, char);
    char getChar() { return x; }
};
```