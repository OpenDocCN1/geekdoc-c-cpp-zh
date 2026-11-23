

## DISPLAY 13.11 双向链表

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_773_0.png)

双向链表的节点类可以如下所示：

```cpp
struct Node
{
   int data;
   Node *forward_link;
   Node *back_link;
};
```

与只指向头节点的单个指针不同，双向链表通常拥有指向两个末端节点各自的指针。你可以将这些指针称为 front 和 back，尽管哪个是 front 哪个是 back 是任意的。双向链表类中构造函数和某些函数的定义需要进行更改（相对于单向链表），以容纳额外的链接。

树是一种如 Display 13.12 所示结构的数据结构。特别是，在树中，你可以从顶部（根）节点出发，沿着链接所形成的某条路径到达任意节点。请注意，树中没有环路。如果你沿着链接走，最终会到达一个“末端”。请注意，每个节点都有两个指向其他节点（或 NULL 值）的链接。这种树被称为二叉树，因为每个节点恰好有两个链接。还有其他节点中链接数量不同的树，但二叉树是最常见的情况。

树不是链表的一种形式，但确实以与链表中类似的方式使用链接（指针）。二叉树的节点类型定义与双向链表的基本相同，但这两个链接通常使用 *左* 和 *右* 等词的某种形式来命名。

## DISPLAY 13.12 二叉树

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_774_0.png)

以下是可用于构建二叉树的节点类型：

```cpp
struct TreeNode
{
    int data;
    TreeNode *left_link;
    TreeNode *right_link;
};
```

在 Display 13.12 中，名为 root 的指针指向 **根节点** (“顶部节点”)。根节点的作用类似于普通链表（Display 13.10）中的头节点。树中的任何节点都可以通过从根节点出发沿着链接来到达。

“树”这个术语可能看起来像是个误称。根位于树的顶部，分支结构看起来更像根的分支结构而非树的分支结构。术语的秘诀在于将图片（Display 13.12）倒置。这样，图片就确实类似于树的分支结构，而根节点就是树根开始的地方。分支末端且两个链接实例变量均设置为 NULL 的节点称为 **叶节点**，这个术语现在可能有些意义了。

尽管本书没有篇幅深入探讨此主题，但二叉树可以用于高效地存储和检索数据。

## 基于类的链表

在前面的示例中，我们通过使用 struct 来保存列表中节点的内容来创建链表。可以使用 class 而不是 struct 来创建相同的数据结构。逻辑是相同的，只是使用和定义类的语法应替代结构体的语法。

Display 13.13 和 13.14 说明了如何定义 Node 类。数据变量使用信息隐藏原则声明为私有，并已创建公共方法来访问数据值和链中的下一个节点。Display 13.15 通过将新节点插入列表前端来创建一个包含五个节点的短列表。head_insert 函数在逻辑上与 Display 13.4 中定义的相同函数相同，只是使用为 Node 类定义的构造函数来设置数据。

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_775_0.png)

## DISPLAY 13.13 Node 类的接口文件

```cpp
//This is the header file for Node.h. This is the interface for
//a node class that behaves similarly to the struct defined
//in Display 13.4.
namespace LinkedListOfClasses
{
class Node
{
public:
Node( );
Node(int value, Node *next);
//Constructors to initialize a node

int getData( ) const;
//Retrieve value for this node

Node *getLink( ) const;
//Retrieve next Node in the list

void setData(int value);
//Use to modify the value stored in the list

void setLink(Node *next);
//Use to change the reference to the next node

private:
int data;
Node *link;
};
typedef Node* NodePtr;
} //LinkedListOfClasses
//Node.h
```

## DISPLAY 13.14 Node 类的实现文件

```cpp
//This is the implementation file Node.cpp.
//It implements logic for the Node class. The interface
//file is in the header file Node.h
#include <iostream>
#include "Node.h"
using namespace std;
namespace LinkedListOfClasses
{
    Node::Node() : data(0), link(NULL)
    {
        //deliberately empty
    }
    Node::Node(int value, Node *next) : data(value), link(next)
    {
        //deliberately empty
    }
    //Accessor and Mutator methods follow
    int Node::getData( ) const
    {
        return data;
    }
    Node* Node::getLink( ) const
    {
        return link;
    }
    void Node::setData(int value)
    {
        data = value;
    }
    void Node::setLink(Node *next)
    {
        link = next;
    }
} //LinkedListOfClasses
//Node.cpp
```

## DISPLAY 13.15 使用 Node 类的程序（第 1 部分，共 3 部分）

```cpp
//This program demonstrates the creation of a linked list
//using the Node class. Five nodes are created, output, then
//destroyed.
(continued)
```

## DISPLAY 13.15 使用 Node 类的程序（第 2 部分，共 3 部分）

```cpp
#include <iostream>
#include "Node.h"

using namespace std;
using namespace LinkedListOfClasses;

//This function inserts a new node onto the head of the list
//and is a class-based version of the same function defined
//in Display 13.4.
void head_insert(NodePtr& head, int the_number)
{
NodePtr temp_ptr;
//The constructor sets temp_ptr->link to head and
//sets the data value to the_number
temp_ptr = new Node(the_number, head);
head = temp_ptr;
}

int main()
{
NodePtr head, tmp;

//Create a list of nodes 4 -> 3 -> 2 -> 1 -> 0
head = new Node(0, NULL);
for (int i = 1; i < 5; i++)
{
head_insert(head, i);
}

//Iterate through the list and display each value
tmp = head;
while (tmp != NULL)
{
cout << tmp->getData() << endl;
tmp = tmp->getLink();
}
//Delete all nodes in the list before exiting
//the program.
tmp = head;
while (tmp != NULL)
{
NodePtr nodeToDelete = tmp;
tmp = tmp->getLink();
delete nodeToDelete;
}
return 0;
}
```

```
Sample Dialogue
4
3
2
1
0
```

## 13.2 栈和队列

> 但如今在前的，将要在后；在后的，将要在前。
> 马太福音 19:30

链表有许多应用。在本节中，我们给出了它们可用于什么的两个示例。我们使用链表来实现两种称为栈和队列的数据结构。在本节中，我们始终使用普通链表，而不是双向链表。

### 栈

栈是一种按照与数据存储顺序相反的顺序检索数据的数据结构。假设你将字母 “A”、“B” 和 “C” 放入栈中。当你从栈中取出这些字母时，它们将按照 “C”、“B” 然后 “A” 的顺序被移除。栈的这种用法在 Display 13.16 中有图示。如图所示，你可以将栈视为地上的一个洞。为了从栈中取出某物，你必须先移除想要的那项上面的物品。因此，栈通常被称为后进先出（LIFO）数据结构。

## DISPLAY 13.16 栈

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_778_0.png)

栈用于许多语言处理任务。在第 14 章中，我们将讨论计算机系统如何使用栈来跟踪 C++ 函数调用。然而，在这里我们只做一个非常简单的应用。本示例的目标是向你展示如何使用链表技术来实现特定数据结构；栈是链表使用的一个简单示例。你无需阅读第 14 章即可理解本示例。

## 编程示例 栈类

我们的 Stack 类的接口在 Display 13.17 中给出。这个特定的栈用于存储 char 类型的数据。你可以定义类似的栈来存储任何其他类型的数据。你可以对栈执行两个基本操作：向栈中添加一项和从栈中移除一项。添加一项称为将项压入栈，因此我们将执行此操作的成员函数命名为 push。从栈中移除一项称为将项弹出栈，因此我们将执行此操作的成员函数命名为 pop。

## DISPLAY 13.17 Stack 类的接口文件（第 1 部分，共 2 部分）

```cpp
//This is the header file stack.h. This is the interface for the class Stack,
//which is a class for a stack of symbols.
#ifndef STACK_H
#define STACK_H
namespace stacksavitch
{
struct StackFrame
{
char data;
StackFrame *link;
};
typedef StackFrame* StackFramePtr;
class Stack
{
public:
Stack( );
//Initializes the object to an empty stack.
Stack(const Stack& a_stack);
//Copy constructor.
~Stack( );
//Destroys the stack and returns all the memory to the freestore.
```

