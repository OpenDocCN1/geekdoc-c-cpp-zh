

```cpp
#include <iostream>
#define TRUE 1
#define FALSE 0
class DynIntQueue
{
private:
    struct QueueNode
    {
        int value;
        QueueNode *next;
    };
    QueueNode *front;
    QueueNode *rear;
public:
    // Constructor and Destructor.
    DynIntQueue();
    ~DynIntQueue();
    // Member functions.
    void enqueue(int);
    void dequeue(int &);
    bool isEmpty() const;
    void clear();
};
```

```cpp
Contents of SyntaxQueue.cpp
#include <iostream>

using namespace std;
#include "SyntaxQueue.h"
// *****************************
// Constructors ****************
// *****************************
SyntaxQueue::SyntaxQueue()
{
    front = NULL;
    rear = NULL;
}
// *****************************
// Destructors *****************
// *****************************
SyntaxQueue::~SyntaxQueue()
{
    clear();
}
// *****************************
// Function enqueue inserts the value in num
// at the rear of the queue. *****************
void SyntaxQueue::enqueue(int num)
{
    if (isEmpty())
    {
        front = new QueueNode(num);
        rear = front;
    }
    else
    {
        rear->next = new QueueNode(num);
        rear = rear->next;
    }
}
```

```cpp
// Function dequeue removes the value at the
// front of the queue and copies it into num. *
void DynIntQueue::dequeue(int &num)
{
   QueueNode *temp;
   if (isEmpty())
   {
      cout << "The queue is empty.\n";
      exit(1);
   }
   else
   {
      num = front->value;
      temp = front;
      front = front->next;
      delete temp;
   }
}
// Function isEmpty returns true if the queue *
// is empty, and false otherwise. *
bool DynIntQueue::isEmpty() const
{
   bool status;
   if (front == NULL)
      status = true;
   else
      status = false;
   return status;
}
// Function clear dequeues all the elements *
// in the queue. *
void DynIntQueue::clear()
{
   int value;   // Dummy variable for dequeue
   while(!isEmpty())
      dequeue(value);
}
```

程序 18-5 是一个演示 DynIntQueue 类的驱动程序。

### 程序 18-6

```cpp
// Fig. 18.12: fig18_12.cpp
// Demonstrating the Queue class.
#include <iostream>
using std::cout;
using std::endl;

#include <queue> // Queue class definition

int main()
{
   queue< int > intQueue; // create Queue of ints

   cout << "Pushing 5 elements: "; // push 5 ints

   // use push to insert elements into the queue
   for ( int x = 0; x <= 50; x += 25 )
      intQueue.push( x );

   // display and remove all items in the queue
   cout << "\nPopping 'em in this order:";

   while ( !intQueue.empty() ) // while Queue is not empty
   {
      int value = intQueue.front(); // get front value
      cout << ' ' << value << ' '; // display value
      intQueue.pop(); // remove front value
   } // end while

   cout << endl;

   return 0; // indicates success
} // end main
```

![](img/c9f24889fd2f47832bbfd58a740f2229_1666_0.png)

## 18.6 STL 的 deque 和 queue 容器

### 容器

概念：标准模板库提供了两个容器，deque 和 queue，用于实现类似队列的数据结构。

在本节中，我们将考察标准模板库定义的两个抽象数据类型：deque 和 queue。deque（发音为“deck”或“deek”）是一个双端队列。它类似于向量，但允许高效访问前端和后端的值。queue 抽象数据类型类似于栈抽象数据类型；它本质上是一个容器适配器。

### deque 容器：

可以将 deque 容器视为一个向量，它能快速访问其前端和后端的元素。（与向量类似，deque 也可以使用 [] 访问其元素。）

使用 deque 抽象数据类型的程序必须包含 deque 头文件。由于我们专注于其类似队列的特性，我们将重点关注 push_back、pop_front 等成员函数。表 18-4 对它们进行了描述。

### 表 18-4 deque 成员函数

| 成员函数 | 示例和描述 |
|---|---|
| push_back | deque.push_back(val) 在 deque 后端插入 val 的副本。 |
| pop_back | deque.pop_back() 删除最后一个元素（推入 deque 后端的元素）。 |
| push_front | deque.push_front(val) 在 deque 前端插入 val 的副本。 |
| pop_front | deque.pop_front() 删除第一个元素（推入 deque 后端的元素）。 |
| front | const <deque_reference> front() const 返回 deque 第一个元素的引用。 |

程序 18-7 演示了 deque 容器。

```cpp
// This program demonstrates the STL queue
// container.
#include <iostream>
#include <queue>
using namespace std;

int main()
{
   queue<int> iQueue;

   cout << "Pushing\n";
   cout << "Pushing 5\n";
   iQueue.push(5);
   cout << "Pushing 10\n";
   iQueue.push(10);
   cout << "Pushing 15\n";
   iQueue.push(15);
   cout << "Pushing 20\n";
   iQueue.push(20);

   cout << "\nNow popping...\n";
   cout << "Popping " << iQueue.front() << endl;
   iQueue.pop();
   cout << "Popping " << iQueue.front() << endl;
   iQueue.pop();
   cout << "Popping " << iQueue.front() << endl;
   iQueue.pop();
   cout << "Popping " << iQueue.front() << endl;
   iQueue.pop();

   return 0;
}
```

> 程序输出
> 我现在将推入项目...
> 推入 5
> 推入 10
> 推入 15
> 推入 20
> 
> 现在弹出...
> 弹出 5
> 弹出 10
> 弹出 15
> 弹出 20

### queue 容器适配器

queue 容器适配器可以构建在任何支持 front、back、push_back 和 pop_front 操作的序列容器之上。默认情况下，它使用 deque 作为其基础。

queue 支持的插入和删除操作与栈抽象数据类型支持的操作相似：push、pop 和 front。front 和 back 有两个版本。一个版本返回引用，因此 push 始终在队列后端插入元素。queue 版本的 pop 始终从队列前端删除元素。queue 版本的 front 返回对队列前端元素的引用。

### 在 STL 队列中存储对象

### 程序 18-8

```cpp
// This program demonstrates the STL queue.
#include <iostream>
#include <queue> // Container adapter.
#include <string> // For string objects.
using namespace std;

int main()
{
   queue<string> inventory;

   // Enqueue inventory items.
   cout << "I will now enqueue items...\n";
   for (int x = 1; x <= 5; x += 2)
   {
      cout << "Pushing " << x << endl;
      inventory.push(to_string(x));
   }

   // Dequeue all items in the queue.
   cout << "I will now dequeue items...\n";
   while (!inventory.empty())
   {
      cout << "Popping " << inventory.front() << endl;
      inventory.pop();
   }

   return 0;
}
```

> 程序输出
> 我现在将入队项目...
> 推入 1
> 推入 3
> 推入 5
> 我现在将出队项目...
> 弹出 1
> 弹出 3
> 弹出 5

## 18.7 侧重于问题求解和程序设计：消除递归

虽然递归是一种非常有用的编程技术，但它带有多次方法调用的开销。在解决问题的过程中会出现递归调用。通过将递归解转换为等效的消除递归的算法，通常可以大大提高递归解的效率。在本节中，我们将探讨如何使用栈来消除 Quicksort 算法中的递归。

Quicksort 的主要问题是将数组或数组段在两个索引 start 和 end 之间划分为两个子数组。当然，只有在 start 小于 end 时才需要这样做。Quicksort 的主要方法是通过调用名为 partition 的过程来完成，该过程确定一个整数 pivot，使得 pivot 左侧段中的所有数组元素都小于 pivot 处的元素；即，

- 
```
arr[k] < arr[pivot] for all k in the range start ... pivot-1.
```
- pivot 右侧段中的所有数组元素都大于或等于 pivot 处的元素：即，
  ```
  arr[k] >= arr[pivot] for all k in the range pivot+1 ... end
  ```

一旦完成此操作，pivot 处的数组元素就位于其排序位置。因此，partition 过程的一个重要效果是它将数组划分为三部分：左子数组、pivot 元素本身和右子数组。通过在调用 partition 时跟踪左子数组和右子数组，然后对左子数组和右子数组进行分区，我们可以在不使用递归的情况下对整个数组进行排序。我们需要跟踪仍需排序的左子数组和右子数组，其顺序与 Quicksort 递归调用所执行的顺序相同。由于 Quicksort 的递归调用以 LIFO（后进先出）顺序调用和返回，我们

