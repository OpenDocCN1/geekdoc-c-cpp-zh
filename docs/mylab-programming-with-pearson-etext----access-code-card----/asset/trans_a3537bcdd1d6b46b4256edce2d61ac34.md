

```cpp
#include "List.h" // List class definition

template< typename STACKTYPE >
class Stack
{
public:
   // no constructor; List constructor does initialization

   // push calls stacklist object's insertAtFront member function
   void push( const STACKTYPE &data )
   {
      stackList.insertAtFront( data );
   } // end function push

   // pop calls stacklist object's removeFromFront member function
   bool pop( STACKTYPE &data )
   {
      return stackList.removeFromFront( data );
   } // end function pop

   // isStackEmpty calls stackList object's isEmpty member function
   bool isStackEmpty() const
   {
      return stackList.isEmpty();
   } // end function isStackEmpty

   // printStack calls stackList object's print member function
   void printStack() const
   {
      stackList.print();
   } // end function printStack

private:
   List< STACKTYPE > stackList; // composed List object
}; // end class Stack

#endif
```

图 19.15 | 带有组合 List 对象的 Stack 类模板。（第 2 部分，共 2 部分。）

## 19.5 队列

请记住，队列节点只能从队列的 *头部* 移除，并且只能插入到队列的 *尾部*。因此，队列被称为先进先出（*FIFO*）数据结构。插入和移除操作分别称为 **入队** 和 **出队**。

### 队列的应用

队列在计算机系统中有许多应用。

- 拥有 *单一* 处理器的计算机一次只能为一个用户提供服务。其他用户的条目被放入队列。随着用户获得服务，每个条目逐渐向队列前面移动。队列前面的条目是下一个获得服务的。

- 队列也用于支持打印假脱机。例如，一台打印机可能由网络的所有用户共享。许多用户可以向打印机发送打印作业，即使打印机已经忙碌。这些打印作业被放入队列，直到打印机可用。一个名为假脱机程序的程序管理队列，以确保在每个打印作业完成后，下一个打印作业被发送到打印机。

- 信息数据包也在计算机网络的队列中等待。每当数据包到达网络节点时，它必须沿着通往数据包最终目的地的路径被路由到网络上的下一个节点。路由节点一次只路由一个数据包，因此其他数据包被入队，直到路由器可以路由它们。

- 计算机网络中的文件服务器处理网络中许多客户端的文件访问请求。服务器处理客户端请求的能力有限。当该能力被超过时，客户端请求在队列中等待。

## 通过从 List 继承实现基于类模板的 Queue 类

图 19.16–19.17 的程序通过私有继承（第 9 行）图 19.5 中的 List 类模板来创建一个队列类模板（图 19.16）。Queue 具有成员函数 enqueue（图 19.16，第 13–16 行）、dequeue（第 19–22 行）、isQueueEmpty（第 25–28 行）和 printQueue（第 31–34 行）。这些本质上是 List 类模板的 insertAtBack、removeFromFront、isEmpty 和 print 函数。当然，List 类模板包含其他我们不希望通过 Queue 类的公共接口公开的成员函数。因此，当我们指示 Queue 类模板继承 List 类模板时，我们指定私有继承。这使得 List 类模板的所有成员函数在 Queue 类模板中都是私有的。当我们实现 Queue 的成员函数时，我们让每个函数调用 List 类的相应成员函数——enqueue 调用 insertAtBack（第 15 行），dequeue 调用 removeFromFront（第 21 行），isQueueEmpty 调用 isEmpty（第 27 行），printQueue 调用 print（第 33 行）。与图 19.13 中的 Stack 示例一样，这种委托需要在 isQueueEmpty 和 printQueue 中显式使用 this 指针以避免编译错误。

```cpp
// Fig. 19.16: Queue.h
// Queue class-template definition.
#ifndef QUEUE_H
#define QUEUE_H

#include "List.h" // List class definition

template< typename QUEUETYPE >
class Queue : private List< QUEUETYPE > {
public:
   // enqueue calls List member function insertAtBack
   void enqueue( const QUEUETYPE &data ) {
      insertAtBack( data ); // insertAtBack(data );
   } // end function enqueue
```

图 19.16 | 队列类模板定义。（第 1 部分，共 2 部分。）

```cpp
// dequeue calls List member function removeFromFront
bool dequeue( QUEUETYPE &data )
{
   return removeFromFront( data );
} // end function dequeue

// isQueueEmpty calls List member function isEmpty
bool isQueueEmpty() const
{
   return this->isEmpty();
} // end function isQueueEmpty

// printQueue calls List member function print
void printQueue() const
{
   this->print();
} // end function printQueue
}; // end class Queue
#endif
```

图 19.16 | 队列类模板定义。（第 2 部分，共 2 部分。）

## 测试 Queue 类模板

图 19.17 使用 Queue 类模板实例化类型为 Queue<int> 的整数队列 intQueue（第 9 行）。整数 0 到 2 被入队到 intQueue（第 14–18 行），然后按先进先出顺序从 intQueue 出队（第 23–28 行）。接下来，程序实例化类型为 Queue<double> 的队列 doubleQueue（第 30 行）。值 1.1、2.2 和 3.3 被入队到 doubleQueue（第 36–41 行），然后按先进先出顺序从 doubleQueue 出队（第 46–51 行）。

```cpp
// Fig. 19.17: Fig19_17.cpp
// Queue-processing program.
#include <iostream>
#include "Queue.h" // Queue class definition
using namespace std;

int main()
{
   Queue< int > intQueue; // create Queue of integers

   cout << "processing an integer Queue" << endl;

   // enqueue integers onto intQueue
   for ( int i = 0; i < 3; ++i )
   {
      intQueue.enqueue( i );
      intQueue.printQueue();
   } // end for
```

图 19.17 | 队列处理程序。（第 1 部分，共 3 部分。）

```cpp
int dequeueInteger; // store dequeued integer

// dequeue integers from intQueue
while ( !intQueue.isEmpty() )
{
   intQueue.dequeue( dequeueInteger );
   cout << dequeueInteger << " dequeued" << endl;
   intQueue.printQueue();
} // end while

// enqueue doubles onto doubleQueue
Queue<double> doubleQueue; // create Queue of doubles
double value = 1.1;

cout << "processing a double Queue" << endl;

// enqueue floating-point values onto doubleQueue
for ( int j = 0; j < 3; ++j )
{
   doubleQueue.enqueue( value );
   doubleQueue.printQueue();
   value += 1.1;
} // end for

double dequeueDouble; // store dequeued double
// dequeue floating-point values from doubleQueue
while ( !doubleQueue.isEmpty() )
{
   doubleQueue.dequeue( dequeueDouble );
   cout << dequeueDouble << " dequeued" << endl;
   doubleQueue.printQueue();
} // end while
} // end main
```

```
processing an integer Queue
The list is: 0
The list is: 0 1
The list is: 0 1 2
0 dequeued
The list is: 1 2
1 dequeued
The list is: 2
2 dequeued
The list is empty
processing a double Queue
The list is: 1.1
The list is: 1.1 2.2
The list is: 1.1 2.2 3.3
1.1 dequeued
The list is: 2.2 3.3
2.2 dequeued
The list is: 3.3
3.3 dequeued
The list is empty
All nodes destroyed
All nodes destroyed
```

图 19.17 | 队列处理程序。（第 3 部分，共 3 部分。）

## 19.6 树

链表、栈和队列是线性数据结构。树是一种非线性的二维数据结构。树节点包含两个或更多链接。本节讨论二叉树（图 19.18）——其节点都包含两个链接的树（这些链接中没有、一个或两个可能具有值 nullptr）。

### 基本术语

为进行此讨论，请参阅图 19.18 中的节点 A、B、C 和 D。根节点（节点 B）是树中的第一个节点。根节点中的每个链接都指向一个子节点（节点 A 和 D）。左子节点（节点 A）是左子树的根节点（该子树仅包含节点 A），右子节点（节点 D）是右子树的根节点（该子树包含节点 D 和 C）。给定节点的子节点称为兄弟节点（例如，节点 A 和 D 是兄弟节点）。没有子节点的节点称为叶节点（例如，节点 A 和 C 是叶节点）。计算机科学家通常从根节点向下绘制树——这与树在自然界中生长的方式相反。

![](img/0310f3cd20c160f0738f75124d000f05_838_0.png)

图 19.18 | 二叉树的图形表示。

### 二叉搜索树

二叉搜索树（没有重复节点值）的特征是，任何左子树中的值都小于其父节点的值，而任何右子树中的值

