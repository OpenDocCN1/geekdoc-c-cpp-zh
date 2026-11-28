list the top of the stack and use a pointer top to point to the first node in the list. This pointer is initialized to nullPtr by the stack constructor, to signify that the stack is created empty. Dynamic stacks have no statically allocated array to fill up, so there is no overflow exception. However, the class defines an Underflow exception, to be thrown when there is an attempt to pop an empty stack.

The member functions of this stack class are shown here:

```
Contents of DynIntStack.cpp
1 #include <iostream>
2 #include "DynIntStack.h"
3 #include <cstddef>
4 using namespace std;
5
6
7 //******************************************************************
8 // Member function push pushes the argument onto *
9 // the stack. *
10 //******************************************************************
11 void DynIntStack::push(int num)
12 {
13 top = new StackNode(num, top);
14 }
15
16 //******************************************************************
17 // Member function pop removes the value at the top *
18 // of the stack and copies it into the variable *
19 // passed as an argument. *
20 //******************************************************************
21 void DynIntStack::pop(int &num)
22 {
23 StackNode *temp;
24
25 if (isEmpty()) { throw DynIntStack::Underflow(); }
26 else
27 {
28 // Pop value off top of stack
29 num = top->value;
30 temp = top;
31 top = top->next;
32 delete temp;
33 }
34
35 //******************************************************************
36 // Member function isEmpty returns true if the stack *
37 // is empty, or false otherwise. *
38 //******************************************************************
39 bool DynIntStack::isEmpty() const
40 {
41 return top == nullPtr;
42 }
43
44 //******************************************************************
45 // Destructor. *
46 //******************************************************************
```