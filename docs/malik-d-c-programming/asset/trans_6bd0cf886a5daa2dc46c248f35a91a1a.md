

![](img/aa84ba351d82a9d82a66bc1df372151c_1245_0.png)

### FIGURE 17-15 弹出操作前的栈

Figure 17-16 显示弹出操作。

![](img/aa84ba351d82a9d82a66bc1df372151c_1245_1.png)

### FIGURE 17-16 弹出操作

语句：

```
temp = stackTop;
```

使 temp 指向栈顶。参见 Figure 17-16(a)。接下来，语句：

```
stackTop = stackTop->link;
```

使栈的第二个元素成为栈顶元素。参见 Figure 17-16(b)。

最后，语句：

```
delete temp;
```

释放 temp 指向的内存。参见 Figure 17-16(c)。

函数 pop 的定义是：

```
template <class Type>
void linkedStackType<Type>::pop()
{
    nodeType<Type> *temp; //pointer to deallocate memory

    if (stackTop != nullptr)
    {
        temp = stackTop; //set temp to point to the top node
        stackTop = stackTop->link; //advance stackTop to the
                                   //next node
        delete temp; //delete the top node
    }
    else
        cout << "Cannot remove from an empty stack." << endl;
}//end pop
```

## 复制栈

函数 copyStack 创建栈的一个相同副本。其定义类似于第 16 章中给出的链表 copyList 的定义。函数 copyStack 的定义是：

```
template <class Type>
void linkedStackType<Type>::copyStack
                       (const linkedStackType<Type>& otherStack)
{
    nodeType<Type> *newNode, *current, *last;

    if (stackTop != nullptr) //if stack is nonempty, make it empty
        initializeStack();

    if (otherStack.stackTop == nullptr)
        stackTop = nullptr;
    else
    {
        current = otherStack.stackTop; //set current to point
                                       //to the stack to be copied

        //copy the stackTop element of the stack
        stackTop = new nodeType<Type>; //create the node

        stackTop->info = current->info; //copy the info
        stackTop->link = nullptr; //set the link field of the
//node to nullptr
        last = stackTop; //set last to point to the node
        current = current->link; //set current to point to
//the next node

        //copy the remaining stack
        while (current != nullptr)
        {
            newNode = new nodeType<Type>;
            newNode->info = current->info;
            newNode->link = nullptr;
            last->link = newNode;
            last = newNode;
            current = current->link;
        } //end while
    } //end else
} //end copyStack
```

## 构造函数和析构函数

我们已经讨论过默认构造函数。为了完成栈操作的实现，接下来我们给出实现拷贝构造函数和析构函数以及重载赋值运算符的函数定义。（这些函数与第 16 章中讨论的链表函数类似。）

```
//copy constructor
template <class Type>
linkedStackType<Type>::linkedStackType (
const linkedStackType<Type>& otherStack)
{
stackTop = nullptr;
copyStack(otherStack);
} //end copy constructor
```

```
//destructor
template <class Type>
linkedStackType<Type>::~linkedStackType ()
{
initializeStack();
} //end destructor
```

## 重载赋值运算符 (=)

类 linkedStackType 重载赋值运算符的函数定义是：

```
template <class Type>
const linkedStackType<Type>& linkedStackType<Type>::operator=
(const linkedStackType<Type>& otherStack)
{
    if (this != &otherStack) //avoid self-copy
        copyStack(otherStack);

    return *this;
} //end operator=
```

之前讨论过的栈的定义以及实现栈操作的函数都是泛型的。同样，如同栈的数组表示一样，在栈的链式表示中，我们必须将栈的定义和实现栈操作的函数放在同一个（头）文件中。客户程序可以通过包含语句包含此头文件。

示例 17-3 说明了如何在程序中使用 linkedStack 对象。

## 示例 17-3

我们假设类 linkedStackType 的定义和实现栈操作的函数包含在头文件“linkedStack.h”中。

```
//This program tests various operations of a linked stack

#include <iostream>
#include "linkedStack.h"

using namespace std;

void testCopy(linkedStackType<int>& OStack);

int main()
{
    linkedStackType<int> stack;
    linkedStackType<int> otherStack;
    linkedStackType<int> newStack;

    //Add elements into stack
    stack.push(34);
    stack.push(43);
    stack.push(27);

    //Use the assignment operator to copy the elements
    //of stack into newStack
    newStack = stack;

    cout << "After the assignment operator, newStack: "
         << endl;

    //Output the elements of newStack
    while (!newStack.isEmptyStack())
    {
        cout << newStack.top() << endl;
        newStack.pop();
    }

//Use the assignment operator to copy the elements
//of stack into otherStack
otherStack = stack;
cout << "Testing the copy constructor." << endl;
testCopy(otherStack);
cout << "After the copy constructor, otherStack: " << endl;
while (!otherStack.isEmptyStack())
{
   cout << otherStack.top() << endl;
   otherStack.pop();
}
return 0;
}
```

```
//Function to test the copy constructor
void testCopy(linkedStackType<int> OStack)
{
   cout << "Stack in the function testCopy:" << endl;
   while (!OStack.isEmptyStack())
   {
      cout << OStack.top() << endl;
      OStack.pop();
   }
}
```

示例运行：
After the assignment operator, newStack:
27
43
34
Testing the copy constructor.
Stack in the function testCopy:
27
43
34
After the copy constructor, otherStack:
27
43
34

## 派生自类 unorderedLinkedList 的栈

如果我们将栈的 push 函数与第 16 章中讨论的通用列表的 insertFirst 函数进行比较，我们会发现实现这些操作的算法是相似。比较其他函数——例如 initializeStack 和 initializeList、isEmptyList 和 isEmptyStack 等等——表明类 linkedStackType 可以派生自类 linkedListType。此外，函数 pop 和 isFullStack 可以像上一节中那样实现。请注意，类 linkedListType 是抽象类，不实现所有操作。然而，类 unorderedLinkedListType 派生自类 linkedListType 并提供了类 linkedListType 的抽象函数的定义。因此，我们可以将类 linkedStackType 派生自类 unorderedLinkedListType。

接下来，我们定义派生自类 unorderedLinkedList 的类 linkedStackType。实现栈操作的函数定义也给出。

```cpp
#include <iostream>
#include "unorderedLinkedList.h"

using namespace std;

template <class Type>
class linkedStackType: public unorderedLinkedList<Type>
{
public:
    void initializeStack();
    bool isEmptyStack() const;
    bool isFullStack() const;
    void push(const Type& newItem);
    Type top() const;
    void pop();
};
```

```cpp
template <class Type>
void linkedStackType<Type>::initializeStack()
{
    unorderedLinkedList<Type>::initializeList();
}
```

```cpp
template <class Type>
bool linkedStackType<Type>::isEmptyStack() const
{
    return unorderedLinkedList<Type>::isEmptyList();
}
```

```cpp
template <class Type>
bool linkedStackType<Type>::isFullStack() const
{
    return false;
}
```

```cpp
template <class Type>
void linkedStackType<Type>::push(const Type& newElement)
{
    unorderedLinkedList<Type>::insertFirst(newElement);
}
```

```cpp
template <class Type>
Type linkedStackType<Type>::top() const
{
    return unorderedLinkedList<Type>::front();
}
```

```cpp
template <class Type>
void linkedStackType<Type>::pop()
{
    nodeType<Type> *temp;
    temp = first;
    first = first->link;
    delete temp;
}
```

## 栈的应用：后缀表达式计算器

编写算术表达式的常用记法（我们在小学学过的记法）称为 **中缀** 记法，其中运算符写在操作数之间。例如，在表达式 $a + b$ 中，运算符 + 位于操作数 $a$ 和 $b$ 之间。在中缀记法中，运算符具有优先级。也就是说，我们必须从左到右计算表达式，乘法和除法的优先级高于加法和减法。如果我们想以不同的顺序计算表达式，就必须包含括号。例如，在表达式 $a + b * c$ 中，我们首先使用操作数 $b$ 和 $c$ 计算 *，然后使用操作数 $a$ 和 $b * c$ 的结果计算 +。

在 20 世纪初，波兰数学家 Jan Lukasiewicz 发现，如果运算符写在操作数之前（**前缀**或**波兰**记法；例如，+ $a$ $b$），则可以省略括号。在 20 世纪 50 年代末，澳大利亚哲学家和早期计算机科学家 Charles L. Hamblin 提出了一种方案，即运算符**跟随**操作数（后缀运算符），从而产生**逆波兰**记法。这有利于运算符按计算所需的顺序出现。

例如，表达式：

```
$a + b * c$
```

的后缀表达式是：

```
$a$ $b$ $c$ * +
```

以下示例显示了各种中缀表达式及其等效的后缀表达式。

