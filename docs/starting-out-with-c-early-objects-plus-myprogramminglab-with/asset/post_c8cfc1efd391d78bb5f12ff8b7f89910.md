
### Program 18-2

```
// This program illustrates IntStack exception handling.
#include "IntStack.h"
#include <iostream>
using namespace std;
int main()
{
   IntStack stack(5);
   int values[] = {5, 10, 15, 20, 25};
   int value;
   try
   {
      cout << "Pushing...\n";
      for (int k = 0; k < 5; k++)
      {
         cout << " values[" << k << "] ";
         stack.push(values[k]);
      }
      cout << "\nPushing value after stack is full...";
      stack.push(30);
      cout << "\nYou should not see this!!";
      cout << "\n end!";
   }
   catch(IntStack::Overflow)
   {
      cout << "\nAn Overflow exception occurred.\n";
   }
   return 0;
}
```

### Program Output

Pushing...
5 10 15 20 25
Pushing value after stack is full...
An Overflow exception occurred.

There is a significant difference between a stack filling up and a stack becoming empty, and between the stack overflow and stack underflow exceptions. In stack overflow, a program has a value to push on a stack, but cannot continue execution because the stack is full. There is a sense in which overflow is unexpected, because a program does not normally expect to use up every slot in the stack. On the other hand, programs are usually written to remove and process all items stored on a stack, so they do expect that the stack will eventually become empty. Indeed, most algorithms that use a stack have a loop that continues to iterate as long as the stack is not empty. This is why a stack always needs an `isEmpty` function, but does not need an `isFull` function. A well-written stack-based algorithm will normally call `isEmpty` to make sure the stack is not empty before calling `pop`.

The difference between overflow and underflow can be summarized as follows. Stack overflow in push notifies the caller that the stack has run out of resources, while stack underflow notifies the caller of an error in the program’s logic. Unlike overflow, stack underflow can be avoided by careful programming. Therefore, programs should not use try/catch to handle underflow. Instead, they should ensure that underflow cannot occur by calling isEmpty before calling pop.

## Stack Templates

The stack classes shown in this chapter work only with integers. A stack template can be easily designed to work with any data type. This is left as a Programming Challenge for you to complete.

## 18.2 Dynamic Stacks

CONCEPT: A stack may be implemented as a linked list and expand or shrink with each push or pop operation.

A dynamic stack is built on a linked list instead of on an array. A stack based on a linked list offers two advantages over a stack based on an array. First, there is no need to specify the starting size of the stack. A dynamic stack simply starts as an empty linked list, then expands by one node each time a value is pushed. Second, a dynamic stack will never be full, as long as the system has enough free memory.

In this section we will look at a dynamic stack class, dynIntStack. This class is a dynamic version of the IntStack class previously discussed. The class declaration is shown here:

### Contents of DynIntStack.h

```
1 #ifndef DYNINTSTACK_H
2 #define DYNINTSTACK_H
3
4 class DynIntStack
5 {
6 private:
7 class StackNode
8 {
9 friend class DynIntStack;
10 int value;
11 StackNode *next;
12 // Constructor
13 StackNode(int value1, StackNode *next1 = NULL)
14 {
15 value = value1;
16 next = next1;
17 }
18 };
19 StackNode *top;
20 public:
21 DynIntStack() { top = NULL; }
void push(int);
void pop(int &);
bool isEmpty() const;
};
#endif
```

The StackNode class is the data type of each node in the linked list. Because it is easy to add and remove items at the beginning of the list, we make the beginning of the linked list the top of the stack and use a pointer top to point to the first node in the list. This pointer is initialized to NULL by the stack constructor, to signify that the stack is created empty.

The member functions of this stack class are shown here:

### Contents of DynIntStack.cpp

```
#include <iostream>
#include "DynIntStack.h"
using namespace std;

// ********************************
// Member function push pushes the argument onto *
// the stack. *
// ********************************
void DynIntStack::push(int num)
{
   top = new StackNode(num, top);
}
// ********************************
// Member function pop removes the value at the top *
// of the stack and copies it into the variable *
// passed as an argument. *
// ********************************
void DynIntStack::pop(int &num)
{
   StackNode *temp;
   if (isEmpty())
   {
      cout << "The stack is empty.\n";
      exit(1);
   }
   else // Pop value off top of stack
   {
      num = top->value;
      temp = top;
      top = top->next;
      delete temp;
   }
}
// ********************************
// Member function isEmpty returns true if the stack *
// is empty, or false otherwise. *
// ********************************
41 bool DynIntStack::isEmpty() const
42 {
43   if (!top)
44     return true;
45   else
46     return false;
47 }
```

The push function is particularly simple. It simply creates a new node whose value is the number to be pushed on the stack and whose successor pointer is the node that is currently the top of the stack, and then makes the newly created node the new top of the stack:

```
top = new StackNode(num, top);
```

Note that this works correctly even if the stack was empty previous to the push operation, because in that case the successor to the new node at the top of the stack will be correctly set to NULL.

Now let's look at the pop function. Just as the push function must insert nodes at the head of the list, pop must delete nodes at the head of the list. First, the function calls isEmpty to determine whether there are any nodes in the stack. If not, an error message is displayed, and the program is terminated.

```
if (isEmpty())
{
  cout << "The stack is empty.\n";
  exit(1);
}
```

If isEmpty returns false, then the following statements are executed.

```
else // Pop value off top of stack
{
  num = top->value;
  temp = top;
  top = top->next;
  delete temp;
}
```

First, a copy of the value member of the node at the top of the stack is saved in the num reference parameter. A temporary pointer temp is then set to point to the node that is to be deleted, that is, the node currently at the top of the stack. The top pointer is then set to point to the node after the one that is currently at the top. The same code will set top to NULL if there are no nodes after the one that is currently at the top of the stack. It is then safe to delete the top node through the temporary pointer.

### Program 18-3

```
1 // This program demonstrates the dynamic stack
2 // class DynIntStack.
3 #include <iostream>
4 #include "DynIntStack.h"
5 using namespace std;
6
int main()
{
   DynIntStack stack;
   int catchVar;
   cout << "Pushing 5\n";
   stack.push(5);
   cout << "Pushing 10\n";
   stack.push(10);
   cout << "Pushing 15\n";
   stack.push(15);
   cout << "Popping...\n";
   stack.pop(catchVar);
   cout << catchVar << endl;
   stack.pop(catchVar);
   cout << catchVar << endl;
   stack.pop(catchVar);
   cout << catchVar << endl;
   cout << "\nAttempting to pop again... ";
   stack.pop(catchVar);
   return 0;
}
```

### Program Output

```
Pushing 5
Pushing 10
Pushing 15
Popping...
15
10
5
Attempting to pop again... The stack is empty.
```

## 18.3 The STL stack Container*

CONCEPT: The Standard Template Library offers a stack template that may be implemented as a vector, a list, or a deque.

So far, the STL containers you have learned about are vectors and lists. The STL stack container may be implemented as a vector or a list. (It may also be implemented as a deque, which you will learn about later in this chapter.) One class is said to adapt another

* This section should be skipped if Chapter 16 has not yet been covered.
