

{
    double value;
    ListNode *next;
    ListNode(double value1, ListNode *next1 = NULL)
    {
        value = value1;
        next = next1;
    }
};
ListNode *head;    // List head pointer
public:
    NumberList() { head = NULL; }    // Constructor
    ~NumberList();    // Destructor
    void add(double number);
    void remove(double number);
    void displayList() const;
};

因为 ListNode 不需要被 NumberList 之外的任何代码访问，我们将其声明在 NumberList 类内部。我们还将 ListNode 声明在受保护部分，以便以后可能从 NumberList 派生的类可以访问它。

请注意，构造函数将 head 指针初始化为 NULL，从而指示列表初始为空。该类具有一个 add 函数，用于接受一个值并将其添加到列表末尾，还具有一个 displayList 函数，用于在屏幕上打印列表中存储的所有值。析构函数通过删除所有节点来销毁列表。除 remove() 之外，所有这些函数都在 NumberList.cpp 中定义。remove() 函数将稍后添加。

## NumberList.cpp 的内容

```
#include "NumberList.h"
using namespace std;

//******************************************************************
// add adds a new element to the end of the list.   *
//******************************************************************
void NumberList::add(double number)
{
    if (head == NULL)
        head = new ListNode(number);
    else
    {
        // The list is not empty
        // Use nodePtr to traverse the list
        ListNode *nodePtr = head;
        while (nodePtr->next != NULL)
            nodePtr = nodePtr->next;

        // nodePtr->next is NULL so nodePtr points to the last node
        // Create a new node and put it after the last node
        nodePtr->next = new ListNode(number);
    }
}
```

```
//********************************************************************
// displayList outputs a sequence of all values  *
// currently stored in the list.  *
//********************************************************************
void NumberList::displayList() const
{
   ListNode *nodePtr = head;  // Start at head of list
   while (nodePtr)
   {
      // Print the value in the current node
      cout << nodePtr->value << "  ";
      // Move on to the next node
      nodePtr = nodePtr->next;
   }
}
```

```
//********************************************************************
// Destructor deallocates the memory used by the list.  *
//********************************************************************
NumberList::~NumberList()
{
   ListNode *nodePtr = head;  // Start at head of list
   while (nodePtr != NULL)
   {
      // garbage keeps track of node to be deleted
      ListNode *garbage = nodePtr;
      // Move on to the next node, if any
      nodePtr = nodePtr->next;
      // Delete the "garbage" node
      delete garbage;
   }
}
```

由于 NumberList 类包含指向动态分配内存的指针，因此在安全地用于需要复制列表的场景之前，它需要同时具备拷贝构造函数和重载的赋值运算符。

## 向列表添加元素

![](img/34e6087a6b084e502c9233c5b61bc3ee_1055_0.png)

add 成员函数接受一个 double 类型的数字作为参数，创建一个包含该数字的节点，并将其添加到列表末尾。基本思路如下。如果列表为空，则新创建的节点将成为列表中唯一的节点：

```
head = new ListNode(number);
```

另一方面，如果列表不为空，我们获取一个名为 nodePtr 的指针，将其设置为列表开头，并沿列表遍历，直到它指向最后一个节点。当 nodePtr->next 等于 NULL 时，我们就知道它指向了最后一个节点。将指针置于列表开头并遍历到末尾的代码如下：

```
ListNode *nodePtr = head;
while (nodePtr->next != NULL)
   nodePtr = nodePtr->next;
```

一旦 nodePtr 指向最后一个节点，我们就可以使用以下代码在其后添加新节点：

```
nodePtr->next = new ListNode(number);
```

将所有这些结合起来，我们得到了 NumberList.cpp 第 7–23 行中所示的 add 函数。

## 显示列表

displayList 成员函数的代码（位于第 29–39 行）基于上一节中介绍的列表遍历算法。

## 销毁列表

类的析构函数释放列表使用的所有内存非常重要。它通过逐个遍历列表并一次删除一个节点来实现这一点。相关代码位于 NumberList.cpp 文件的第 44–56 行。指针 nodePtr 从列表开头（head）开始，一次一个节点地遍历列表。第二个指针 garbage 紧随 nodePtr 之后，并在 nodePtr 移动到节点的后继节点后立即用于删除每个节点。

## 程序 17-3

```
1 // This program demonstrates the add and
2 // display linked list operations.
3
4 #include "NumberList.h"
5 using namespace std;
6
7 int main()
8 {
9     NumberList list;
10    list.add(2.5);
11    list.add(7.9);
12    list.add(12.6);
13    list.displayList();
14    cout << endl;
15    return 0;
16 }
```

## 程序输出

2.5   7.9   12.6

让我们逐步分析程序 17-3，观察 add 函数如何构建链表以存储使用的三个参数值。

head 指针是 NumberList 类的一个成员变量，在创建列表时由构造函数自动初始化为 NULL。这表明列表初始为空。

第一次调用 add 传递 2.5 作为参数。由于此时列表为空，将执行以下代码：

```
head = new ListNode(number);
```

执行后，将出现图 17-3 所示的情况：

### 图 17-3

![](img/34e6087a6b084e502c9233c5b61bc3ee_1057_0.png)

没有更多语句可执行，因此控制权返回到 main 函数。在第二次调用 add 时，7.9 被传递为参数。if 语句的 else 子句将被执行，将 nodePtr 设置为指向列表的第一个节点，如图 17-4 所示。

### 图 17-4

![](img/34e6087a6b084e502c9233c5b61bc3ee_1057_1.png)

此时，指针 nodePtr->next 的值为 NULL，while 循环终止。循环后的以下语句将被执行：

```
nodePtr->next = new ListNode(number);
```

执行后，将出现图 17-5 所示的情况。然后函数返回。

### 图 17-5

![](img/34e6087a6b084e502c9233c5b61bc3ee_1057_2.png)

第三次调用 add 时传递的值为 12.6。同样，由于列表非空，控制流将进入 if 语句的 else 子句。指针 nodePtr 将被设置为列表开头，如图 17-6 所示。

### 图 17-6

![](img/34e6087a6b084e502c9233c5b61bc3ee_1058_0.png)

由于 nodePtr->next 不为 NULL，while 循环将执行，导致图 17-7 所示的情况。

### 图 17-7

![](img/34e6087a6b084e502c9233c5b61bc3ee_1058_1.png)

此时，while 循环终止，while 循环后的以下语句将被执行：

```
nodePtr->next = new ListNode(number);
```

执行后，将出现图 17-8 所示的情况。

### 图 17-8

![](img/34e6087a6b084e502c9233c5b61bc3ee_1058_2.png)

## 有序链表

有时，将添加到链表中的元素保持有序是很有用的。例如，列表可以按升序维护其元素，这意味着列表中的每个元素都小于或等于其后继元素。在这些情况下，我们不能像 NumberList 类的 add 函数那样通过将元素放在列表末尾来添加元素，因为这样做会违反列表中元素的顺序。需要一种不同的方法。

考虑一个名为 SortedNumberList 的类，它按升序维护其元素。它与 NumberList 类类似，只是 add 函数经过修改，以便在放置新元素时保持列表的有序性。由于有序列表仍然是一个列表，因此使用继承并从 NumberList 派生它是合理的。

