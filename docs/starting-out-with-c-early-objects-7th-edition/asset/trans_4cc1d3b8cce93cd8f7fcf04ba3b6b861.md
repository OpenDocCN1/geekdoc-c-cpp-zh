
### 图 18-13

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| 队尾 | 4 | | | | | | | | | |
| 队首 | | | | | | | | | | |

当队尾索引到达数组的另一端时，用于对其进行环绕的代码是什么？一种直接的方法是使用诸如下面的 if 语句：

```
if (rear == QUEUESIZE - 1)
    rear = 0;
else
    rear++;
```

另一种方法是使用模运算：

```
rear = (rear + 1) % QUEUESIZE;
```

这条语句会让 % 运算符将 rear 中的值调整到正确的位置。尽管这种方法看起来更优雅，但使用哪段代码由你决定。

## 使用循环数组检测队列的满和空

在我们使用循环数组实现队列时，已采用如下约定：空队列是 front 和 rear 索引均设置为 -1 的队列。front 和 rear 索引均设置为 -1 以指示队列为空。要测试队列是否已满，我们必须确定：在从只包含一个元素的队列中移除一个元素后，是否需要将 front 和 rear 都设置为 -1，方法是测试 front 是否等于 rear。为避免混淆空队列的条件，入队操作必须在添加另一个元素之前先检查队列是否已满。我们可以通过测试以下表达式来检查队列是否已满：

(rear + 1) % queuesize == front

以查看它是否为真。

检测队列满和空还有另一种方法：可以使用计数器变量来跟踪当前队列中存储的项目数量。按照此约定，每次入队操作时计数器加 1，每次出队操作时计数器减 1。当计数器等于零时，队列为空；当计数器等于为队列分配的大小时，队列已满。

由于无论如何记录队列中的项目数量可能都有帮助，因此我们将在实现中采用第二种方法。相应地，我们引入以下变量：

```
int *queueArray;
int queueSize;
int rear;
int front;
int numItems;
```

其中 numItems 是计数器变量，queueArray 是指向大小为 queueSize 的动态分配数组的指针。我们采用以下两项约定：rear 指向队列中存放最后添加元素的位置。front 指向队列中曾存放最后移除元素的位置。

由于 rear 索引指向位置的约定，入队操作必须先（循环地）将 rear 右移一位，然后再添加新元素 num。

```
rear = (rear + 1) % queueSize;
queueArray[rear] = num;
numItems++;
```

同样，由于 front 处的内容已被移除，出队操作必须先移动 front，然后再检索队列项目。

## 静态队列类

IntQueue 类的声明如下：

```
1: class IntQueue
2: {
3: private:
4:    int *queueArray;
5:    int queueSize;
6:    int front;
7:    int rear;
8:    int numItems;
9: public:
10:    IntQueue(int);
11:    ~IntQueue();
12:    void enqueue(int);
13:    void dequeue(int &);
14:    bool isFull() const;
15:    bool isEmpty() const;
16:    void clear();
17: };
```

请注意，除了本节声明的操作之外，该类还声明了一个名为 clear 的成员函数。该函数通过重置 front 和 rear 索引，并将队列中的元素数量设置为零来清空队列。成员函数定义如下。

```
Contents of IntQueue.cpp
1 #include <iostream>
2 #include "IntQueue.h"
3 using namespace std;
4
5
6 //****************************
7 // Constructor.
8 //****************************
9 IntQueue::IntQueue(int s)
10 {
11 queueArray = new int[s];
12 queueSize = s;
13 front = -1;
14 rear = -1;
15 numItems = 0;
16 }
17
18 //****************************
19 // Destructor.
20 //****************************
21 IntQueue::~IntQueue()
22 {
23 delete [] queueArray;
24 }
24 ////////////////////////////////////////////////////////////////
25 // Function enqueue inserts the value in num *
26 // at the rear of the queue. *
27 ////////////////////////////////////////////////////////////////
28 void IntQueue::enqueue(int num)
29 {
30 if (isFull())
31 {
32 cout << "The queue is full.\n";
33 exit(1);
34 }
35 else
36 {
37 // Calculate the new rear position.
38 rear = (rear + 1) % queueSize;
39 // Insert new item.
40 queueArray[rear] = num;
41 // Update item count.
42 numItems++;
43 }
44 }
45 
46 ////////////////////////////////////////////////////////////////
47 // Function dequeue removes the value at the *
48 // front of the queue, and copies it into num. *
49 ////////////////////////////////////////////////////////////////
50 void IntQueue::dequeue(int &num)
51 {
52 if (isEmpty())
53 {
    cout << "The queue is empty.\n";
    exit(1);
}
else
{
    // Move front.
    front = (front + 1) % queueSize;
    // Retrieve the front item.
    num = queueArray[front];
    // Update item count.
    numItems--;
}
}

//----------------------------------------------
// Function isEmpty returns true if the queue *
// is empty, and false otherwise. *
//----------------------------------------------
bool IntQueue::isEmpty() const
{
if (numItems > 0)
    return false;
else
    return true;
}

// Function isFull returns true if the queue *
// is full, and false otherwise.            *
******************************************************************
bool IntQueue::isFull() const
{
   if (numItems == queueSize)
      return false;
   else
      return true;
}

//******************************************************************
// Function clear resets the front and rear *
// indices, and sets numItems to 0.         *
//******************************************************************
void IntQueue::clear()
{
   front = -1;
   rear = -1;
   numItems = 0;
}
```

程序 18-5 是一个演示 IntQueue 类的驱动程序。

程序 18-5

```
// This program demonstrates the IntQueue class
#include <iostream>
#include "IntQueue.h"
using namespace std;

int main()
{
    IntQueue iQueue(5);

    cout << "Enqueuing 5 items...\n";
    // Enqueue 5 items.
    for (int x = 0; x < 5; x++)
        iQueue.enqueue(x);

    // Dequeue and retrieve all items in the queue.
    cout << "The values in the queue were: ";
    while (!iQueue.isEmpty())
    {
        int value;
        iQueue.dequeue(value);
        cout << value << " ";
    }
    cout << endl;
    return 0;
}
```

```
Program Output:
Enqueuing 5 items...
The values in the queue were: 1 2 3 4 5
```

## 静态队列中的溢出和下溢异常

我们的队列类中的 enqueue 和 dequeue 函数在遇到溢出或下溢时会终止调用程序。这并不总是最佳做法。但终止调用者也不总是正确的做法。更好的做法可能是让调用程序决定在发生异常时该怎么做。为处理此类异常，调用程序必须采取适当操作。在捕获此类异常后，调用程序可以决定是否终止程序。然而，其他调用者可能能够恢复并继续执行。例如，捕获队列溢出异常的程序可能会要求用户提供更大的队列，并切换到新队列。

静态队列的更好设计是让 enqueue 和 dequeue 抛出溢出和下溢异常。让 enqueue 抛出下溢异常消除了对公共 isFull 函数的需求，因为调用者可以使用 try/catch 块在异常发生时进行处理。通过将所有对 enqueue 的调用都放在 try 块中，调用者能够将处理异常的代码放在同一位置。这种方法的优点很简单：catch 块。如果没有异常处理，每次对 enqueue 的调用后面都必须跟一个 if 语句，以检查是否已附加到它，从而在 isFull 返回 true 时进行恢复。本章末尾的编程挑战之一要求你修改给定的类以使用异常。

## 18.5 动态队列

### 概念：队列可以实现为链表，并随每次入队和出队操作而扩展或收缩。

基于链表构建的动态队列比静态队列更易于理解。动态队列最初是一个空链表。根据需要，节点会被添加到空链表中，这些节点由 front 和 rear 指针指向。每当向队列中添加新元素时，就会创建一个新节点来存储该值。rear 指针会被更新以指向新节点。每当出队一个元素时，front 就会被指向之前位于列表前端的节点被删除后，列表中位于其后的下一个节点。图 18-14 显示了动态队列的结构。

![](img/c9f24889fd2f47832bbfd58a740f2229_1662_0.png)

动态整数队列类如下所示：

