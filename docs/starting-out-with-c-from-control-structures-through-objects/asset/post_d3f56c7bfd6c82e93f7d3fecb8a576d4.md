
```
98 /** ****************************************************************
99 // Member function pop pops the value at the top *
100 // of the stack off, and copies it into the variable *
101 // passed as an argument. *
102 /** ****************************************************************
103
104 template <class T>
105 void Stack<T>::pop(T & item)
106 {
107 if (isEmpty())
108 {
109 cout << "The stack is empty.\n";
110 }
111 else
112 {
113 item = stackArray[top];
114 top--;
115 }
116 }
117
118 /** ****************************************************************
119 // Member function isFull returns true if the stack *
120 // is full, or false otherwise. *
121 /** ****************************************************************
122
123 template <class T>
124 bool Stack<T>::isFull()
125 {
126 bool status;
127
128 if (top == stackSize - 1)
129 status = true;
130 else
131 status = false;
132
133 return status;
134 }
135
136 /** ****************************************************************
137 // Member function isEmpty returns true if the stack *
138 // is empty, or false otherwise. *
139 /** ****************************************************************
140
141 template <class T>
142 bool Stack<T>::isEmpty()
143 {
144 bool status;
145
146 if (top == -1)
147 status = true;
148 else
149 status = false;
150
151 return status;
152 }
153 #endif
```

Program 18-3 demonstrates the Stack template. It creates a stack of strings, and then presents a menu that allows the user to push an item onto the stack, pop an item from the stack, or quit the program.

## Program 18-3

```
1 // This program demonstrates the Stack template.
2 #include <iostream>
3 #include <string>
4 #include "Stack.h"
5 using namespace std;
6
7 // Constants for the menu choices
8 const int PUSH_CHOICE = 1,
9 POP_CHOICE = 2,
10 QUIT_CHOICE = 3;
11
12 // Function prototypes
13 void menu(int &);
14 void getStackSize(int &);
15 void pushItem(Stack<string>&);
16 void popItem(Stack<string>&);
17
18 int main()
19 {
20 int stackSize; // The stack size
21 int choice; // To hold a menu choice
22
23 // Get the stack size.
24 getStackSize(stackSize);
25
26 // Create the stack.
27 Stack<string> stack(stackSize);
28
29 do
30 {
31 // Get the user's menu choice.
32 menu(choice);
33
34 // Perform the user's choice.
35 if (choice != QUIT_CHOICE)
36 {
37 switch (choice)
38 {
39 case PUSH_CHOICE:
40 pushItem(stack);
41 break;
42 case POP_CHOICE:
43 popItem(stack);
44 }
45 } while (choice != QUIT_CHOICE);
46
47 return 0;
48 }
```

### Program 18-3 (continued)

```
50 /**********************************************************************
51 // The getStackSize function gets the desired *
52 // stack size, which is assigned to the *
53 // reference parameter. *
54 //**********************************************************************
55 void getStackSize(int &size)
56 {
57 // Get the desired stack size.
58 cout << "How big should I make the stack? ";
59 cin >> size;
60
61 // Validate the size.
62 while (size < 1)
63 {
64 cout << "Enter 1 or greater: ";
65 cin >> size;
66 }
67 }
68
69 /**********************************************************************
70 // The menu function displays the menu and gets *
71 // the user's choice, which is assigned to the *
72 // reference parameter. *
73 //**********************************************************************
74 void menu(int &choice)
75 {
76 // Display the menu and get the user's choice.
77 cout << "\nWhat do you want to do?\n"
78 << PUSH_CHOICE
79 << " - Push an item onto the stack\n"
80 << POP_CHOICE
81 << " - Pop an item off the stack\n"
82 << QUIT_CHOICE
83 << " - Quit the program\n\n"
84 << "Enter your choice: ";
85 cin >> choice;
86
87 // Validate the choice
88 while (choice < PUSH_CHOICE || choice > QUIT_CHOICE)
89 {
90 cout << "Enter a valid choice: ";
91 cin >> choice;
92 }
93 }
94
95 /**********************************************************************
96 // The pushItem function gets an item from the *
97 // user and pushes it onto the stack. *
98 //**********************************************************************
99 void pushItem(Stack<string> &stack)
```

### Program 18-3 (continued)

```
101 {
102     string item;
103
104     // Get an item to push onto the stack.
105     cin.ignore();
106     cout << "\nEnter an item: ";
107     getline(cin, item);
108     stack.push(item);
109 }
110
111 ////////////////////////////////////////////////
112 // The PopItem function pops an item from the stack *
113 ////////////////////////////////////////////////
114 void popItem(Stack<string>& stack)
115 {
116     string item = "";
117
118     // Pop the item.
119     stack.pop(item);
120
121     // Display the item.
122     if (item != "")
123         cout << item << " was popped.\n";
124 }
```

### Program Output with Example Input Shown in Bold

How big should I make the stack? 3 [Enter]
What do you want to do?
1 - Push an item onto the stack
2 - Pop an item off the stack
3 - Quit the program
Enter your choice: 1 [Enter]
Enter an item: The Adventures of Huckleberry Finn [Enter]
What do you want to do?
1 - Push an item onto the stack
2 - Pop an item off the stack
3 - Quit the program
Enter your choice: 1 [Enter]
Enter an item: All Quiet on the Western Front [Enter]
What do you want to do?
1 - Push an item onto the stack
2 - Pop an item off the stack
3 - Quit the program
Enter your choice: 1 [Enter]
Enter an item: Brave New World [Enter]

Program 18-3 (continued)

What do you want to do?
1 - Push an item onto the stack
2 - Pop an item off the stack
3 - Quit the program
Enter your choice: 2 [Enter]
Brave New World was popped.

What do you want to do?
1 - Push an item onto the stack
2 - Pop an item off the stack
3 - Quit the program
Enter your choice: 2 [Enter]
All Quiet on the Western Front was popped.

What do you want to do?
1 - Push an item onto the stack
2 - Pop an item off the stack
3 - Quit the program
Enter your choice: 2 [Enter]
The Adventures of Huckleberry Finn was popped.

What do you want to do?
1 - Push an item onto the stack
2 - Pop an item off the stack
3 - Quit the program
Enter your choice: 2 [Enter]
The stack is empty.

What do you want to do?
1 - Push an item onto the stack
2 - Pop an item off the stack
3 - Quit the program
Enter your choice: 3 [Enter]

## 18.2 Dynamic Stacks

### CONCEPT: A stack may be implemented as a linked list, and expand or shrink with each push or pop operation.

A dynamic stack is built on a linked list instead of an array. A linked list–based stack offers two advantages over an array-based stack. First, there is no need to specify the starting size of the stack. A dynamic stack simply starts as an empty linked list, then expands by one node each time a value is pushed. Second, a dynamic stack will never be full, as long as the system has enough free memory.

In this section we will look at a dynamic stack class, `DynIntStack`. This class is a dynamic version of the `IntStack` class previously discussed. The class declaration is shown here:

## Contents of DynIntStack.h

```
// Specification file for the DynIntStack class
#ifndef DYNINTSTACK_H
#define DYNINTSTACK_H

class DynIntStack
{
   private:
      // Structure for stack nodes
      struct StackNode
      {
         int value;          // Value in the node
         StackNode *next;    // Pointer to the next node
      };

   StackNode *top;          // Pointer to the stack top

   public:
      // Constructor
      DynIntStack()
      { top = NULL; }

      // Destructor
      ~DynIntStack();

      // Stack operations
      void push(int);
      void pop(int &);
      bool isEmpty();
};
#endif
```

The StackNode structure is the data type of each node in the linked list. It has a value member and a next pointer. Notice that instead of a head pointer, a top pointer is defined. This member will always point to the first node in the list, which will represent the top of the stack. It is initialized to NULL by the constructor, to signify that the stack is empty.

The definitions of the other member functions are shown here:

## Contents of DynIntStack.cpp

```
#include <iostream>
#include "DynIntStack.h"
using namespace std;

//************************************************
// Destructor                                     *
// This function deletes every node in the list.  *
//************************************************
DynIntStack::~DynIntStack()
{
   StackNode *nodePtr, *nextNode;
```
