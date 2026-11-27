

```cpp
116       else
117          status = false;
118
119          return status;
120       }
```

该类包含两个构造函数：一个接受堆栈大小参数（IntStack.cpp 第 12 至 17 行），另一个是拷贝构造函数（第 23 至 40 行）。第一个构造函数在第 14 行动态分配堆栈数组，在第 15 行初始化 stackSize 成员变量，在第 16 行初始化 top 成员变量。请记住，元素是从堆栈顶部存储和检索的。在这个类中，堆栈顶部实际上是数组的末尾。变量 top 用于保存最后一个元素的下标，从而标记堆栈顶部。当 top 为 -1 时，表示堆栈为空。（参见 isEmpty 函数，若 top 为 -1 则返回 true，否则返回 false。）当 top 位于最大下标（即 stackSize - 1）时，堆栈已满。isFull 函数检测的正是这个值。若堆栈已满则返回 true，否则返回 false。

### 程序 18-1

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

### 程序输出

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

在程序 18-1 中，构造函数使用参数 5 被调用。这会如图 18-4 所示设置成员变量。因为 top 被设置为 -1，所以堆栈为空。

### 图 18-4

![](img/cb50af9c16179642c9b2f83307a76847_1077_0.png)

图 18-5 显示了 push 函数第一次被调用后（参数为 5）的成员变量状态。此时堆栈顶部位于元素 0。

### 图 18-5

![](img/cb50af9c16179642c9b2f83307a76847_1077_1.png)

图 18-6 显示了 push 函数被调用五次后的成员变量状态。此时堆栈顶部位于元素 4，且堆栈已满。

### 图 18-6

![](img/cb50af9c16179642c9b2f83307a76847_1078_0.png)

请注意，pop 函数使用引用参数 num。从堆栈弹出的值会被复制到 num 中，以便程序稍后使用。图 18-7 描绘了第一个值弹出堆栈后，类成员和 num 参数的状态。

### 图 18-7

![](img/cb50af9c16179642c9b2f83307a76847_1078_1.png)

程序将继续调用 pop 函数，直到从堆栈中检索出所有值。

## 实现其他堆栈操作

可以在先前展示的基本堆栈类基础上构建更复杂的操作。在本节中，我们将讨论一个派生自 IntStack 的类 MathStack。MathStack 类包含两个成员函数：add() 和 sub()。add() 函数从堆栈弹出前两个值，将它们相加，然后将和压入堆栈。sub() 函数从堆栈弹出前两个值，用第一个值减去第二个值，然后将差值压入堆栈。类声明如下。

### MathStack.h 的内容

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

成员函数的定义如下：

### MathStack.cpp 的内容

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

该类在程序 18-2（一个简单的驱动程序）中得到演示。

### 程序 18-2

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

### 程序输出

```
Pushing 3
Pushing 6
The sum is 9

Pushing 7
Pushing 10
The difference is 3
```

实现 mult()、div() 和 mod() 函数以完成 MathStack 类的任务将作为编程挑战留给读者。

## 静态堆栈模板

本章前面展示的堆栈类仅适用于整数。可以轻松设计一个适用于任何数据类型的堆栈模板，如以下示例所示：

### Stack.h 的内容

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

