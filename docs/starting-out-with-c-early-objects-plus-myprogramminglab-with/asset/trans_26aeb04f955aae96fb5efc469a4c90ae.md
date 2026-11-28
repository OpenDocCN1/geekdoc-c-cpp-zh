

另一种方法是使用模运算：

```
rear = (rear + 1) % queueSize;
```

该语句使用 % 运算符将 rear 中的值调整到正确位置。虽然这种方法看起来更优雅，但使用哪段代码由你决定。

## 使用循环数组检测队列的满和空

在使用循环数组实现队列时，我们采用了这样的约定：front 和 rear 索引都引用队列中仍然存在的元素，并且 front 和 rear 索引都会被设置为 –1 以表示空队列。为保持此约定，出队操作在从只有一个元素的队列中移除元素后，必须将 front 和 rear 都设置为 –1。出队操作可以通过测试 front 是否等于 rear 来判断队列是否只有一个元素。为避免队列溢出，入队操作必须先检查队列是否已满，然后再添加另一个元素。我们可以通过测试表达式

```
(rear + 1) % queueSize == front
```

来判断其是否为真。

检测队列满和空的另一种方法是：可以使用一个计数器变量来记录当前队列中存储的元素数量。按照此约定，每次入队操作时计数器加 1，每次出队操作时计数器减 1。当计数器为零时队列为空，当计数器等于为队列分配的大小时队列已满。

由于无论如何记录队列中的元素数量可能都有帮助，我们将在实现中采用第二种方法。因此，我们引入以下变量：

```
int *queueArray;
int queueSize;
int front;
int rear;
int numItems;
```

其中 numItems 是计数器变量，queueArray 是指向大小为 queueSize 的动态分配数组的指针。我们采用以下两个约定：

- rear 指向队列中存放最后添加元素的位置。
- front 指向队列中曾存放最后移除元素的位置。

由于 rear 索引指向位置的约定，入队操作必须先（循环地）将 rear 向右移动一位，然后再添加新元素 num：

```
rear = (rear + 1) % queueSize;
queueArray[rear] = num;
numItems++;
```

同样，由于 front 处的内容已经被移除，出队操作必须先移动 front，然后再获取队列元素。

## 静态队列类

IntQueue 类的声明如下：

```
Contents of IntQueue.h
1 #ifndef INTQUEUE_H
2 #define INTQUEUE_H
3
4 class IntQueue
5 {
6 private:
7 int *queueArray;
8 int queueSize;
9 int front;
10 int rear;
11 int numItems;
12 public:
13 IntQueue(int);
14 ~IntQueue();
15 void enqueue(int);
16 void dequeue(int &);
17 bool isEmpty() const;
18 bool isFull() const;
19 void clear();
20 };
21 #endif
```

请注意，除了本节讨论的操作之外，该类还声明了一个名为 clear 的成员函数。该函数通过重置 front 和 rear 索引并将 numItems 成员设置为 0 来清空队列。成员函数定义如下：

```
Contents of IntQueue.cpp
1 #include <iostream>
2 #include "IntQueue.h"
3 using namespace std;
4
5 /*****************************************
6 * Constructor. *
7 *****************************************/
8 IntQueue::IntQueue(int s)
9 {
10 queueArray = new int[s];
11 queueSize = s;
12 front = -1;
13 rear = -1;
14 numItems = 0;
15 }
16
17 /*****************************************
18 * Destructor. *
19 *****************************************/
20 IntQueue::~IntQueue()
21 {
22 delete [] queueArray;
23 }
24
25 //******************************************************************
26 // Function enqueue inserts the value in num *
27 // at the rear of the queue. *
28 //******************************************************************
29 void IntQueue::enqueue(int num)
30 {
31 if (isFull())
32 {
33 cout << "The queue is full.\n";
34 exit(1);
35 }
36 else
37 {
38 // Calculate the new rear position
39 rear = (rear + 1) % queueSize;
40 // Insert new item
41 queueArray[rear] = num;
42 // Update item count
43 numItems++;
44 }
45 }
46
47 //******************************************************************
48 // Function dequeue removes the value at the *
49 // front of the queue, and copies it into num. *
50 //******************************************************************
51 void IntQueue::dequeue(int &num)
52 {
53 if (isEmpty())
54 {
55 cout << "The queue is empty.\n";
56 exit(1);
57 }
58 else
59 {
60 // Move front
61 front = (front + 1) % queueSize;
62 // Retrieve the front item
63 num = queueArray[front];
64 // Update item count
65 numItems--;
66 }
67 }
68
69 //******************************************************************
70 // Function isEmpty returns true if the queue *
71 // is empty, and false otherwise. *
72 //******************************************************************
73 bool IntQueue::isEmpty() const
74 {
75 if (numItems > 0)
   return false;
else
   return true;
}
//***********************************************************
// Function isFull returns true if the queue *
// is full, and false otherwise. *
//***********************************************************
bool IntQueue::isFull() const
{
   if (numItems < queueSize)
      return false;
   else
      return true;
}
//***********************************************************
// Function clear resets the front and rear *
// indices, and sets numItems to 0. *
//***********************************************************
void IntQueue::clear()
{
   front = -1;
   rear = -1;
   numItems = 0;
}
```

程序 18-5 是一个演示 IntQueue 类的驱动程序。

```
Program 18-5
// This program demonstrates the IntQueue class.
#include <iostream>
#include "IntQueue.h"
using namespace std;
int main()
{
   IntQueue iQueue(5);
   cout << "Enqueuing 5 items...\n";
   // Enqueue 5 items
   for (int k = 1; k <= 5; k++)
      iQueue.enqueue(k * k);
   // Dequeue and retrieve all items in the queue
   cout << "The values in the queue were: ";
   while (!iQueue.isEmpty())
   {
      int value;
21 iQueue.dequeue(value);
22 cout << value << " ";
23 }
24 cout << endl;
25 return 0;
26 }
```

程序输出

正在入队 5 个元素...
队列中的值为：1 4 9 16 25

## 静态队列中的溢出和下溢异常

当我们的队列类中的 enqueue 和 dequeue 函数无法执行其被调用的任务时，会终止调用程序。但终止调用者并不总是正确的做法。更好的做法是抛出异常，并允许准备好处理此类异常的调用者采取适当措施。捕获此类异常后，一些调用者可能确实会决定终止程序。然而，其他调用者可能能够恢复并继续执行。例如，捕获队列溢出异常的程序可能能够创建一个更大的队列并切换到新队列。

静态队列的更好设计是让 enqueue 和 dequeue 抛出溢出和下溢异常。让 enqueue 抛出溢出异常消除了对公共 isFull 函数的需求，因为调用者可以使用 try/catch 块在溢出发生时（如果发生）进行处理。通过将所有 enqueue 调用放在 try 块中，调用者可以将处理这些调用中任何一个抛出的异常的代码放在一个地方：catch 块中。如果没有异常处理，每次 enqueue 调用之前都必须先调用 isFull，并附加代码以便在 isFull 返回 true 时进行恢复。本章末尾的一个编程挑战要求你修改队列类以使用异常。

## 18.5 动态队列

### 概念：队列可以实现为链表，并随每次入队或出队操作而扩展或收缩。

动态队列是围绕链表构建的，比静态队列更容易理解。动态队列最初是一个空链表。第一次入队操作时，会添加一个节点，该节点由 front 和 rear 指针指向。每次向队列添加新元素时，会在列表尾部添加一个新节点，并更新 rear 指针以指向新节点。每次出队元素时，front 会指向列表中的下一个节点，然后删除之前位于列表前部的节点。图 18-14 显示了动态队列的结构。

