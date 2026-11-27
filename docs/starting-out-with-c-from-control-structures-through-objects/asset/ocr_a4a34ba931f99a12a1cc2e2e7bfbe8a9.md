It will be left as a Programming Challenge for you to implement the mult(), div(), and mod() functions that will complete the MathStack class.

# A Static Stack Template

The stack classes shown previously in this chapter work only with integers. A stack template can be easily designed to work with any data type, as shown by the following example:

# Contents of Stack. h

```
1 #ifndef STACK_H
2 #define STACK_H
3 #include <iostream>
4 using namespace std;
5
6 // Stack template
7 template <class T>
8 class Stack
9 {
10 private:
11 T *stackArray;
12 int stackSize;
13 int top;
14
15 public:
16 // Constructor
17 Stack(int);
18
19 // Copy constructor
20 Stack(const Stack&);
21
22 // Destructor
23 ~Stack();
24
25 // Stack operations
26 void push(T);
27 void pop(T &);
28 bool isFull();
29 bool isEmpty();
30 };
31
32 ************************************************************************
33 // Constructor
34 ************************************************************************
35
36 template <class T>
37 Stack<T>::Stack(int size)
38 {
39 stackArray = new T[size];
40 stackSize = size;
41 top = -1;
42 }
```