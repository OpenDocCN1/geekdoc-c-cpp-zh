

程序 18-6 是一个演示 DynIntQueue 类的驱动程序。

### 程序 18-6

```cpp
// This program demonstrates the DynIntQueue class.
#include <iostream>
#include "DynIntQueue.h"
using namespace std;

int main()
{
   DynIntQueue iQueue;

   cout << "Enqueuing 5 items...\n";

   // Enqueue 5 items
   for (int k = 1; k <= 5; k++)
      iQueue.enqueue(k*k);

   // Dequeue and retrieve all items in the queue
   cout << "The values in the queue were:\n";
   while (!iQueue.isEmpty())
   {
      int value;
      iQueue.dequeue(value);
      cout << value << " ";
   }
   return 0;
}
```

### 程序输出

Enqueuing 5 items...
The values in the queue were:
1 4 9 16 25

## 18.6 STL 的 deque 和 queue 容器*

**概念：** 标准模板库提供了两个容器，deque 和 queue，用于实现类队列的数据结构。

在本节中，我们将考察标准模板库提供的两个抽象数据类型：deque 和 queue。deque（发音为“deck”或“deek”）是一个双端队列。它类似于 vector，但允许高效访问前端和后端的值。queue 抽象数据类型类似于 stack 抽象数据类型；它实际上是一个容器适配器。

* 注意：如果尚未学习第 16 章，则应跳过本节。

### deque 容器

可以将 deque 容器视为一个 vector，它能快速访问其前端和后端的元素。（与 vector 类似，deque 也通过 [] 运算符提供对其元素的访问。）

使用 deque 抽象数据类型的程序必须包含 deque 头文件。由于我们专注于其类队列的特性，我们将重点关注 push_back、pop_front 和 front 成员函数。表 18-4 对它们进行了描述。

### 表 18-4 deque 成员函数

| 成员函数 | 示例和描述 |
| :--- | :--- |
| push_back | iDeque.push_back(7); 接受一个作为参数的值，该值将被插入到 deque 中。该参数插入到最后一个元素之后（被推入 deque 的后部）。 |
| pop_front | iDeque.pop_front(); 删除 deque 的第一个元素并丢弃它。 |
| front | cout << iDeque.front() << endl; front 返回 deque 第一个元素的引用。 |

程序 18-7 演示了 deque 容器。

### 程序 18-7

```cpp
// This program demonstrates the STL deque
// container.
#include <iostream>
#include <deque>
using namespace std;

int main()
{
   deque<int> iDeque;

   cout << "I will now enqueue items...\n";
   for (int x = 2; x < 8; x += 2)
   {
      cout << "Pushing " << x << endl;
      iDeque.push_back(x);
   }

   cout << "I will now dequeue items...\n";
   while (!iDeque.empty())
   {
      cout << "Popping " << iDeque.front() << endl;
      iDeque.pop_front();
   }
   return 0;
}
```

### 程序输出

```
I will now enqueue items...
Pushing 2
Pushing 4
Pushing 6
I will now dequeue items...
Popping 2
Popping 4
Popping 6
```

### queue 容器适配器

queue 容器适配器可以构建在 vectors、lists 或 deques 之上。默认情况下，它使用 deque 作为其基础。

![](img/b0fd593dc94af7459b788a558d2ae110_1145_0.png)

queue 支持的插入和删除操作与 stack 抽象数据类型支持的操作相似：push、pop 和 front。然而，它们的行为存在差异。queue 版本的 push 始终在队列的后部插入一个元素。queue 版本的 pop 始终从结构的前部删除一个元素。front 函数返回队列前部元素的值。

程序 18-8 演示了一个 queue。由于 queue 的声明未指定正在适配哪种类型的容器，该 queue 将构建在 deque 上。

### 程序 18-8

```cpp
// This program demonstrates the STL queue
// container adapter.
#include <iostream>
#include <queue>
using namespace std;

int main()
{
   queue<int> iQueue;

   cout << "I will now enqueue items...\n";
   for (int x = 2; x < 8; x += 2)
   {
      cout << "Pushing " << x << endl;
      iQueue.push(x);
   }
   cout << "I will now dequeue items...\n";
   while (!iQueue.empty())
   {
      cout << "Popping " << iQueue.front() << endl;
      iQueue.pop();
   }
   return 0;
}
```

### 程序输出

```
I will now enqueue items...
Pushing 2
Pushing 4
Pushing 6
I will now dequeue items...
Popping 2
Popping 4
Popping 6
```

## 18.7 侧重于问题求解和程序设计：消除递归

虽然递归是一种非常有用的编程技术，但在求解问题过程中需要进行大量函数调用，这带来了额外的开销。通过重新制定递归算法以消除递归，通常可以大大提高递归解决方案的效率。在本节中，我们将探讨如何使用栈来消除 Quicksort 算法中的递归。

Quicksort 的主要问题是对数组 arr 在两个索引 start 和 end 之间的一个范围（或数组段）进行排序。当然，只有在 start 小于 end 时才需要这样做。如第 14 章所学，这是通过调用名为 partition 的过程来完成的，该过程确定一个整数 pivot，使得

- 1. pivot 左侧段中的所有数组项都小于 pivot 处的元素：即，
  arr[k] < arr[pivot] 对于范围 start .. pivot-1 中的所有 k 成立

- 2. pivot 右侧段中的所有数组项都大于或等于 pivot 处的元素：即，
  arr[k] >= arr[pivot] 对于范围 pivot+1..end 中的所有 k 成立

完成此操作后，pivot 处的数组项即处于其排序后的位置。因此，partition 过程的一个重要效果是将 pivot 元素放置在其最终排序位置。通过在调用 partition 时跟踪左右子范围，并随后在这些子范围上调用 partition，我们可以在不使用递归的情况下对整个数组进行排序。我们需要跟踪这些子范围，并最终按照 Quicksort 递归调用所做的顺序对它们进行分区。由于 Quicksort 的递归调用以 LIFO（后进先出）顺序调用和返回，我们使用栈来跟踪等待分区的范围。

我们解决方案的主要思想是定义一个类

```cpp
class Range
{
    int start;
    int end;
    public:
    Range(int s, int e)
    {
        start = s;
        end = e;
    }
};
```

以跟踪数组中仍待分区的范围。因此，我们使用 STL stack 类来定义这些范围的栈：

```cpp
stack<Range> qStack;
```

然后我们使用一个函数 qSort(int arr[], int size)，它通过最初将 0 到 size-1 的范围压入栈中，然后反复从栈中移除范围、对范围进行分区，并将左右子范围重新压入栈中来对数组 arr 进行排序。从栈中移除的空子范围将被丢弃。算法如下

- 将 Range(0, size-1) 压入栈中
- 当栈不为空时
- 从栈中弹出一个范围 r
- 如果 r 不为空
- 围绕 pivot 将范围 r 分区为两个较小的范围
- 将两个较小的范围压入栈中
- 结束 if
- 结束 While

完整的解决方案（重用了第 14 章中的 partition 函数）在程序 18-9 中给出。请注意，我们将 qSort 函数声明为 Range 的友元，以允许访问 Range 的私有成员。

![](img/b0fd593dc94af7459b788a558d2ae110_1147_0.png)

注意：语句 qStack.push(Range(0, size-1)); 通过调用构造函数创建一个 Range 对象。然后将 Range 对象压入栈中。

### 程序 18-9

```cpp
// This program illustrates the use of a stack to
// implement a nonrecursive quicksort.
#include <stack>
#include <iostream>
#include <fstream>
#include <algorithm> // Needed for swap
using namespace std;

// Function prototypes
void qSort(int a[], int size);
void outputArray(const int a[], int size);
int partition(int a[], int, int);

// Range is used to indicate a segment
// of an array that is still to be sorted
class Range
{
   // Make qSort a friend
   friend void qSort(int a[], int);
   int start;
   int end;
public:
   Range(int s, int e)
   {
      start = s;
      end = e;
   }
};

const int MAX = 100;
int main()
{
   ifstream inputFile;
   string filename = "sort.dat";
   int array[MAX];
   int size;
   inputFile.open(filename.data());
   if (!inputFile)
   {
      cout << "The file " << filename << " cannot be "
           << "opened.";
      exit(1);
   }

   // Read the file and count the number of items in the
   // file. Take care not to overrun the array
   size = 0;
   while (inputFile >> array[size])
   {
      size++;
      if (size == MAX)
         break;
   }
}
```

