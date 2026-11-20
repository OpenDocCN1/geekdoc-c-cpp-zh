
## Activities

- 1. Modify the Animal program in Listing 18.5 to instantiate an object of Animal or Mammal type. What does the compiler tell you and why?

- 2. Modify the Mammal13 program in Listing 18.2 to see what happens if you remove the if test in lines 56–59 and call the purr() member function in all cases. Which objects work properly and which fail?

To see solutions to these activities, visit this book's website at http://cplusplus.cadenhead.org.

## Storing Information in Linked Lists

### What You'll Learn in This Hour:

- What a linked list is
- How to create a linked list
- How to encapsulate functionality through inheritance

### Linked Lists and Other Structures

Arrays are like boxes for mailing items. They are useful containers, but are each a fixed size. If you pick a container that is too large, you waste space and may even be charged more. If you pick one that is too small, there’s not enough room to hold what you need to ship.

In programming, it’s useful to have a container that’s exactly the right size for the data it contains. One way to accomplish this is with a linked list.

A linked list is a data structure that consists of small containers that connect together. Containers, in this context, are classes that contain the objects to be held in the list. The idea is to write a class that holds one object of your data—such as one `Cat` or one `Rectangle`—and knows how to point to the next container in the list. You create one container for each object and chain them together.

These linked containers are called nodes. The first node in the list is called the `head`, and the last node in the list is called the `tail`.

Lists come in three fundamental forms. From simplest to most complex, they are:

- Singly linked
- Doubly linked
- Trees

In a singly linked list, each node points to the next one forward, but not backward. To find a particular node, you start at the top and go from node to node in sequence. A doubly linked list enables you to move backward and forward to the next node and previous node. A tree is a complex structure built from nodes, each of which can point in two or three directions. Figure 19.1 shows these three fundamental structures.

![](img/c6e027e41207f35531fd98ccb36ed4fe_301_0.png)

FIGURE 19.1 Linked lists.

Computer scientists have created even more complex and clever data structures, most of which rely on interconnecting nodes.

## Linked List Case Study

In this section, we examine a linked list in detail as a case study into how to use inheritance, polymorphism, and encapsulation to manage large projects. It's also a chance to explore how to create complex structures in C++.

### Delegation of Responsibility

A fundamental premise of object-oriented programming is that each object does one thing very well and delegates to others anything that is not part of its mission.

A car is a demonstration of this idea. The engine's job is to produce the power. Distribution of that power is not the engine's job; that is up to the transmission. Turning is not the job of the engine or the transmission; that is delegated to the wheels.

A well-designed machine has lots of small, well-understood parts, each doing its own job and working together to accomplish a greater good. A well-designed program is much the same: Each class sticks to its own assignment, but together they create a functioning program.

### Component Parts

The linked list will consist of nodes. The node class itself will be abstract; we'll use three sub-types to accomplish the work. There will be a head and tail node to manage those parts of the list and zero or more internal nodes. The internal nodes will keep track of the actual data to be held in the list.

Note that the data and the list are quite distinct. You can save any type of data you like in a list. It isn't the data that is linked together; it is the node that holds the data that is linked.

A program doesn't actually know about the nodes; it only works with the list. The list does little work, simply delegating to the nodes.

This hour's first project, the LinkedList program, demonstrates an object-oriented approach to linked lists. The program has three primary classes: Data, Node, and LinkedList. When it is run, the program asks the user for a series of integers, storing each in an object of the Data class. These objects are stored in a LinkedList object and displayed in numerical order, even if they weren't entered in that order.

The LinkedList class uses a HeadNode class that's one of three implementations of the abstract class Node. The other two are TailNode and InternalNode. Only the InternalNode objects hold data.

The full program is in Listing 19.1. The source code is heavily commented to better explain how each part works. To develop an understanding of how it works, read it beginning where the main() function starts in line 170 and hop to each constructor and member function. The comments should give you a good idea of what is taking place even before you enter the code yourself.

## LISTING 19.1 The Full Text of LinkedList.cpp

```
1: #include <iostream>
2:
3: enum { kIsSmaller, kIsLarger, kIsSame };
4:
5: // Any class in this linked list must support two
6: // functions: show (displays the value) and compare
7: // returns relative position.
8: class Data
9: {
10: public:
11: Data(int newVal):value(newVal) {}
12: Data() {}
13: int compare(const Data&);
14: void show() { std::cout << value << "\n"; }
15: private:
16: int value;
17: };
18:
19: // A function that decides where in the list a
20: // particular object belongs.
21: int Data::compare(const Data& otherData)
22: {
23: if (value < otherData.value)
24: return kIsSmaller;
25: if (value > otherData.value)
26: return kIsLarger;
27: else
28: return kIsSame;
29: }
30:
31: // forward class declarations
32: class Node;
33: class HeadNode;
34: class TailNode;
35: class InternalNode;
36:
37: // An ADT representing the node object in the list.
38: // Every derived class must override insert() and show().
39: class Node
40: {
41: public:
42: Node() {}
43: virtual ~Node() {}
44: virtual Node* insert(Data* data) = 0;
45: virtual void show() = 0;
46: private:
47: };
//
// A node to hold objects of type Data.
class InternalNode : public Node
{
public:
InternalNode(Data* data, Node* next);
virtual ~InternalNode() { delete next; delete data; }
virtual Node* insert(Data* data);
virtual void show() { data->show(); next->show(); } // delegate!
private:
Data* data; // the data itself
Node* next; // points to next node in the linked list
};
// a simple constructor
InternalNode::InternalNode(Data* newData, Node* newNext):
data(newData), next(newNext)
{
}
// A function to store a new object in the list.
// The object is passed to the node which figures out
// where it goes and inserts it into the list.
Node* InternalNode::insert(Data* otherData)
{
// is the new object bigger or smaller than me?
int result = data->compare(*otherData);

switch (result)
{
// if it is the same as me it goes first
case kIsSame: // fall through
case kIsLarger: // new data comes before me
{
InternalNode* dataNode =
new InternalNode(otherData, this);
return dataNode;
}
// it is bigger, so pass it on to the next
// node and let it handle it.
case kIsSmaller:
next = next->insert(otherData);
return this;
}
95:     return this; // appease the compiler
96: }
97:
98: // The last node in the list
99: class TailNode : public Node
100: {
101: public:
102:     TailNode() {}
103:     virtual ~TailNode() {}
104:     virtual Node* insert(Data* data);
105:     virtual void show() {}
106: private:
107: };
108: // If data comes to me, it must be inserted before me
109: // since nothing goes after the tail
110: Node* TailNode::insert(Data* data)
111: {
112:     InternalNode* dataNode = new InternalNode(data, this);
113:     return dataNode;
114: }
115:
116: // The head node, which holds no data but instead points
117: // to the beginning of the list.
118: class HeadNode : public Node
119: {
120: public:
121:     HeadNode();
122:     virtual ~HeadNode() { delete next; }
123:     virtual Node* insert(Data* data);
124:     virtual void show() { next->show(); }
125: private:
126:     Node* next;
127: };
128:
129: // The first node in the list, which creates the tail
130: HeadNode::HeadNode()
131: {
132:     next = new TailNode;
133: }
134:
135: // Since nothing comes before the head, just pass
136: // the data on to the next node
137: Node* HeadNode::insert(Data* data)
138: {
139:     next = next->insert(data);
140:     return this;
141: }
142: }
```
