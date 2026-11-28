underflow notifies the caller of an error in the program’s logic. Unlike overflow, stack underflow can be avoided by careful programming. Therefore, programs should not use try/catch to handle underflow. Instead, they should ensure that underflow cannot occur by calling isEmpty before calling pop.

# Stack Templates

The stack classes shown in this chapter work only with integers. A stack template can be easily designed to work with any data type. This is left as a Programming Challenge for you to complete.

# 18.2 Dynamic Stacks

CONCEPT: A stack may be implemented as a linked list and expand or shrink with each push or pop operation.

A dynamic stack is built on a linked list instead of on an array. A stack based on a linked list offers two advantages over a stack based on an array. First, there is no need to specify the starting size of the stack. A dynamic stack simply starts as an empty linked list, then expands by one node each time a value is pushed. Second, a dynamic stack will never be full, as long as the system has enough free memory.

In this section we will look at a dynamic stack class, DynIntStack. This class is a dynamic version of the IntStack class previously discussed. The class declaration is shown here:

```
Contents of DynIntStack.h
1 #ifndef DYNINTSTACK_H
2 #define DYNINTSTACK_H
3
4 class DynIntStack
5 {
6 private:
7   class StackNode
8   {
9     friend class DynIntStack;
10    int value;
11    StackNode *next;
12    // Constructor
13    StackNode(int value1, StackNode *next1 = NULL)
14    {
15      value = value1;
16      next = next1;
17    }
18  };
19   StackNode *top;
20 public:
21   DynIntStack() { top = NULL; }
```