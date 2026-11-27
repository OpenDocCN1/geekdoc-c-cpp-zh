
```cpp
116       else
117          status = false;
118
119          return status;
120       }
```

The class has two constructors, one that accepts an argument for the stack size (lines 12 through 17 of IntStack.cpp) and a copy constructor (lines 23 through 40). The first constructor dynamically allocates the stack array in line 14, initializes the stackSize member variable in line 15, and initializes the top member variable in line 16. Remember that items are stored to and retrieved from the top of the stack. In this class, the top of the stack is actually the end of the array. The variable top is used to mark the top of the stack by holding the subscript of the last element. When top holds -1, it indicates that the stack is empty. (See the isEmpty function, which returns true if top is -1, or false otherwise.) The stack is full when top is at the maximum subscript, which is stackSize - 1. This is the value that isFull tests for. It returns true if the stack is full, or false otherwise.

### Program 18-1

```cpp
// This program demonstrates the IntStack class.
#include <iostream>
#include "IntStack.h"
using namespace std;

int main()
{
   int catchVar; // To hold values popped off the stack

   // Define a stack object to hold 5 values.
   IntStack stack(5);

   // Push the values 5, 10, 15, 20, and 25 onto the stack.
   cout << "Pushing 5\n";
   stack.push(5);
   cout << "Pushing 10\n";
   stack.push(10);
   cout << "Pushing 15\n";
   stack.push(15);
   cout << "Pushing 20\n";
   stack.push(20);
   cout << "Pushing 25\n";
   stack.push(25);

   // Pop the values off the stack.
   cout << "\nPopping...\n";
   stack.pop(catchVar);
   cout << catchVar << endl;
   stack.pop(catchVar);
   cout << catchVar << endl;
   stack.pop(catchVar);
   cout << catchVar << endl;
   stack.pop(catchVar);
   cout << catchVar << endl;
   stack.pop(catchVar);
   cout << catchVar << endl;
   return 0;
}
```

### Program Output

```
Pushing 5
Pushing 10
Pushing 15
Pushing 20
Pushing 25
Popping...
25
20
15
10
5
```

In Program 18-1, the constructor is called with the argument 5. This sets up the member variables as shown in Figure 18-4. Because top is set to -1, the stack is empty.

### Figure 18-4

![](img/cb50af9c16179642c9b2f83307a76847_1077_0.png)

Figure 18-5 shows the state of the member variables after the push function is called the first time (with 5 as its argument). The top of the stack is now at element 0.

### Figure 18-5

![](img/cb50af9c16179642c9b2f83307a76847_1077_1.png)

Figure 18-6 shows the state of the member variables after all five calls to the push function. Now the top of the stack is at element 4, and the stack is full.

### Figure 18-6

![](img/cb50af9c16179642c9b2f83307a76847_1078_0.png)

Notice that the pop function uses a reference parameter, num. The value that is popped off the stack is copied into num so it can be used later in the program. Figure 18-7 depicts the state of the class members, and the num parameter, just after the first value is popped off the stack.

### Figure 18-7

![](img/cb50af9c16179642c9b2f83307a76847_1078_1.png)

The program continues to call the pop function until all the values have been retrieved from the stack.

## Implementing Other Stack Operations

More complex operations may be built on the basic stack class previously shown. In this section, we will discuss a class, MathStack, that is derived from IntStack. The MathStack class has two member functions: add() and sub(). The add() function pops the first two values off the stack, adds them together, and pushes the sum onto the stack. The sub() function pops the first two values off the stack, subtracts the second value from the first, and then pushes the difference onto the stack. The class declaration is as follows.

### Contents of MathStack.h

```cpp
// Specification file for the MathStack class
#ifndef MATHSTACK_H
#define MATHSTACK_H
#include "IntStack.h"

class MathStack : public IntStack
{
public:
// Constructor
MathStack(int s) : IntStack(s) {}

// MathStack operations
void add();
void sub();
};
#endif
```

The definitions of the member functions are shown here:

### Contents of MathStack.cpp

```cpp
// Implementation file for the MathStack class
#include "MathStack.h"

//********************************************************************
// Member function add. Add pops the *
// the first two values off the stack and *
// adds them. The sum is pushed onto the stack. *
//********************************************************************

void MathStack::add()
{
int num, sum;

// Pop the first two values off the stack.
pop(sum);
pop(num);

// Add the two values, store in sum.
sum += num;

// Push sum back onto the stack.
push(sum);
}

//********************************************************************
// Member function sub. sub pops the *
// first two values off the stack. The *
// second value is subtracted from the *
// first value. The difference is pushed *
// onto the stack. *
//********************************************************************

void MathStack::sub()
{
int num, diff;

// Pop the first two values off the stack.
pop(diff);
pop(num);

// Subtract num from diff.
diff -= num;

// Push diff back onto the stack.
push(diff);
}
```

The class is demonstrated in Program 18-2, a simple driver.

### Program 18-2

```cpp
// This program demonstrates the MathStack class.
#include <iostream>
#include "MathStack.h"
using namespace std;

int main()
{
   int catchVar; // To hold values popped off the stack

   // Create a MathStack object.
   MathStack stack(5);

   // Push 3 and 6 onto the stack.
   cout << "Pushing 3\n";
   stack.push(3);
   cout << "Pushing 6\n";
   stack.push(6);

   // Add the two values.
   stack.add();

   // Pop the sum off the stack and display it.
   cout << "The sum is ";
   stack.pop(catchVar);
   cout << catchVar << endl << endl;

   // Push 7 and 10 onto the stack
   cout << "Pushing 7\n";
   stack.push(7);
   cout << "Pushing 10\n";
   stack.push(10);

   // Subtract 7 from 10.
   stack.sub();

   // Pop the difference off the stack and display it.
   cout << "The difference is ";
   stack.pop(catchVar);
   cout << catchVar << endl;

   return 0;
}
```

### Program Output

```
Pushing 3
Pushing 6
The sum is 9

Pushing 7
Pushing 10
The difference is 3
```

It will be left as a Programming Challenge for you to implement the mult(), div(), and mod() functions that will complete the MathStack class.

## A Static Stack Template

The stack classes shown previously in this chapter work only with integers. A stack template can be easily designed to work with any data type, as shown by the following example:

### Contents of Stack.h

```cpp
#ifndef STACK_H
#define STACK_H
#include <iostream>
using namespace std;

// Stack template
template <class T>
class Stack
{
private:
T *stackArray;
int stackSize;
int top;

public:
// Constructor
Stack(int);

// Copy constructor
Stack(const Stack&);

// Destructor
~Stack();

// Stack operations
void push(T);
void pop(T &);
bool isFull();
bool isEmpty();
};

************************************************************************
// Constructor
************************************************************************

template <class T>
Stack<T>::Stack(int size)
{
stackArray = new T[size];
stackSize = size;
top = -1;
}

//**********************************************************************
// Copy constructor
//**********************************************************************

template <class T>
Stack<T>::Stack(const Stack &obj)
{
// Create the stack array.
if (obj.stackSize > 0)
stackArray = new T[obj.stackSize];
else
stackArray = NULL;

// Copy the stackSize attribute.
stackSize = obj.stackSize;

// Copy the stack contents.
for (int count = 0; count < stackSize; count++)
stackArray[count] = obj.stackArray[count];

// Set the top of the stack.
top = obj.top;
}

//**********************************************************************
// Destructor
//**********************************************************************

template <class T>
Stack<T>::~Stack()
{
if (stackSize > 0)
delete [] stackArray;
}

//**********************************************************************
// Member function push pushes the argument onto
// the stack.
//**********************************************************************

template <class T>
void Stack<T>::push(T item)
{
if (isFull())
{
cout << "The stack is full.\n";
}
else
{
top++;
stackArray[top] = item;
}
}
```
