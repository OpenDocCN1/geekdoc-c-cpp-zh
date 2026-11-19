including class inheritance, inheritance-based class hierarchy, polymorphic pointer, virtual functions, and late binding. In Section 3.5, C++ exceptions and exception handling are discussed.

# 3.1 A long program example: a queue and a priority queue written in C++

In this section, we present a complete C++ program that illustrates various features that we will discuss in the following sections:

+   - class definition;
+   - the in-class implementation of member functions and the out-class implementation of member functions using scope resolution operators;
+   - constructor and destructor;
+   - overloading of member functions;
+   - creation of stack and heap objects;
+   - access of class members using dot operator and pointer-to-member operators.

The following program is only explained through comments embedded in the program in this section. Different parts of the program will be further explained and studied in the following sections.

```
#include <iostream>
using namespace std;
class Queue { // Class definition
private: // private members can only be accessed in the class
int queue_size;
protected: // protected members can be accessed in derived classes
int *buffer; // pointer to first element of array
int front; // used for removing an element from the queue
int rear; // used for adding an element into the queue
static int counter; // It must be initialized outside the class
public: // public members can be accessed by all functions
Queue(void) { // constructor with no parameters
front = 0;
rear = 0;
queue_size = 10;
buffer = new int[queue_size]; // create a heap object of array
if (buffer != NULL) counter++; // counting objects
}
Queue(int n) { // overloaded constructor with one parameter
front = 0;
rear = 0;
queue_size = n;
buffer = new int[queue_size]; // create a heap object of array
if (buffer != NULL) counter++; // counting objects
}
virtual ~Queue(void) { // destructor
delete buffer; // You must use "delete [] buffer;" if buffer points
```