
Figure 18-2 illustrates the state of the stack after each of these push operations.

![](img/c9f24889fd2f47832bbfd58a740f2229_1634_0.png)

The pop operation retrieves (and hence, removes) a value from the stack. Suppose we issue three consecutive pop operations on the stack shown in Figure 18-2. Figure 18-3 depicts the results.

![](img/c9f24889fd2f47832bbfd58a740f2229_1634_1.png)

As you can see from Figure 18-3, the last pop operation leaves the stack empty.

For a static stack (one with a fixed size), the isFull operation returns true if the stack is full, and false otherwise. This operation is equivalent to checking whether the most recent push operation is accepted when all the stack's elements have values stored in them.

For both static and dynamic stacks we will need boolean isEmpty operation. The isEmpty operation returns true when the stack is empty, and false otherwise. This prevents an error from occurring when a pop operation is attempted on an empty stack.

## A Static Stack Class

We examine a class IntStack that stores a static stack of integers and performs the stack operations we have discussed. The class has the member variables described in Table 10-1.

## Table 10-1 Member Variables of the Stack Class

| Member Variable | Description |
|---|---|
| stackArray | A pointer to int. When the constructor is invoked, it uses stackArray to dynamically allocate an array for storage. |
| capacity | An int that holds the size of the array. This is the maximum number of elements the stack can hold, not the number of elements currently in the stack. |
| top | An integer that is used to mark the top of the stack. It specifies the position of the next item that will be added to the stack. |

The class's member functions are listed in Table 10-2.

## Table 10-2 Member Functions of the Stack Class

| Member Function | Description |
|---|---|
| Constructor | The class constructor accepts an int argument, which specifies the size of the stack. An IntStack object is instantiated as follows: IntStack stack(50); Also, the variable top is initialized to -1 to indicate that the stack is currently empty. |
| push | The push function accepts an int argument, which is pushed onto the stack. |
| pop | The pop function uses an int reference parameter. The value at the top of the stack is removed and copied into the reference parameter. |
| isEmpty | Returns true if the stack is empty, and false otherwise. The stack is empty when top is set to -1. |

**NOTE:** Even though the constructor dynamically allocates the stack array, it is still considered a static stack since the size of the stack does not change once it is allocated.

The code for the class is shown here:

```
Contents of IntStack.java
1 class IntStack {
2     private:
3         int *stkArray;
4         int capacity;
5         int top;
6     public:
7         IntStack (int capacity); // constructor
8         ~IntStack (); // destructor
9         void push (int value); // stackoverflow
10        int pop (int value);
11        bool isEmpty (void);
12        bool isFull (void);
13
14    // Stack Exceptions
15        class OverflowException { };
16        class UnderflowException { };
17 };
```

In addition to the members of the stack described in Table 10-2, the IntStack class defines two inner classes named Overflow and Underflow to be used as stack exceptions. We will explain in Chapter 17 why it may be beneficial to briefly explain these classes for the benefit of those who may have skipped that chapter. A section of code is said to cause an exception condition when it detects that some exceptional conditions that make it impossible to perform the task the code was designed to do. In the case of the push function, an exception condition occurs during a call to push if there is no more room on the stack. Likewise, if there is no more room on the stack for pop to retrieve, an exception condition occurs.

Code that detects the occurrence of an exception can notify the rest of the program by creating a value that describes the exception and throwing that value. For example, the push function announces the occurrence of an overflow exception by executing the statement

```
throw IntStack::Overflow();
```

and the pop function executes the statement

```
throw IntStack::Underflow();
```

to notify the program that the underflow exception has occurred. By default, a program terminates with an error message when any part of it throws an exception. This default behavior can be changed. You can learn more about exceptions in Chapter 14.

The IntStack constructor allocates an array of a specified capacity and sets the member variable top to 0. All stack functions push and pop values from the stack. push adds to the next available slot in the stack's array. When top equals capacity, there are no more slots available, so push throws an exception. Likewise, when top is zero, the stack is empty, and a call to pop throws an exception. The IntStack class has provisions in the program to catch either exception, the occurrence of either one will terminate the program. Notice that push increments top after adding a value to the stack, and pop decrements top before returning the value stored at stackArray[top].

```cpp
#include "IntStack.cpp"
//************************************************************
// Implementation file for the IntStack class.
//************************************************************
#include <iostream>   // For cin and cout
#include "IntStack.h" // Required
using namespace std;

//************************************************************
// Constructor
//************************************************************
IntStack::IntStack(int capacity)
{
   this->capacity = capacity;
   stackArray = new int[capacity];
   top = -1;
}

//************************************************************
// Adds a value to the stack.
//************************************************************
void IntStack::push(int value)
{
   if (isFull())
      throw IntStack::Overflow();
   stackArray[++top] = value;
}

//************************************************************
// Indicates whether the stack is empty.
//************************************************************
bool IntStack::isEmpty() const
{
   if (top == -1)
      return true;
   else
      return false;
}

//************************************************************
// Removes a value from the stack and returns it.
//************************************************************
int IntStack::pop()
{
   if (isEmpty())
      throw IntStack::Underflow();
   return stackArray[top--];
}
```

Program 18-1 illustrates the stack class and its member functions. Notice that the values pushed onto the stack come off in reverse order when they are popped.

Program 18-1

```
// This program illustrates the stack class.
#include <iostream>
#include "IntStack.h"
using namespace std;

int main()
{
   IntStack stack(5);

   // Push values onto the stack.
   cout << "Pushing...\n";
   for (int x = 0; x < 5; x++)
      stack.push(x);

   // Pop values off the stack.
   cout << "Popping...\n";
   while (!stack.isEmpty())
   {
      int value; // Variable to receive the value
      stack.pop(value);
      cout << value << " ";
   }
   cout << endl;
   return 0;
}
```

Program Output:
10 20 30 40 50
Popping...
50 40 30 20 10

In Figure 18-4, the constructor is called with the argument 5. This sets up the member variables, as shown in Figure 18-4. Since top is set to 0, the stack is empty.

## Figure 18-4

![](img/c9f24889fd2f47832bbfd58a740f2229_1639_0.png)

Figure 18-5 shows the state of the member variables after the push function is called the first time (with 5 as its argument). The value of top is now 1.

## Figure 18-5

![](img/c9f24889fd2f47832bbfd58a740f2229_1640_0.png)

Figure 18-6 shows the state of the member variables after all five calls to the push function. Now top has value 5, and the stack is full.

## Figure 18-6

![](img/c9f24889fd2f47832bbfd58a740f2229_1640_1.png)

Notice that the pop function uses a reference parameter to copy the value that is removed off stack. The variable into which so it can be used later in the program. Figure 18-7 depicts the state of the class members and the value popped off stack. Just after the first value is popped off the stack.

## Figure 18-7

![](img/c9f24889fd2f47832bbfd58a740f2229_1640_2.png)

The program continues to call the pop function until all the values have been removed from the stack.

## Handling Stack Exceptions
