
16 list->display();
17 list = list->next;
18 }
19 return 0;

## 程序输出

2 5 7 9 10.5 12.6

如同程序 17-3，程序 17-4 开始时会构建一个包含值 2.5、7.9 和 12.6 的列表。然而，由于添加到列表中的顺序，这些值并非按升序排列。假设在 SortedNumberList.cpp 的第 11–15 行中。随后以参数 10.5 调用 add 函数。这一次，将执行第 14–26 行的 add 部分。执行以下语句：

```
previousNodePtr = head;
nodePtr = head->next;
```

执行后，链表状态如图 17-9 所示。

### 图 17-9

![](img/c9f24889fd2f47832bbfd58a740f2229_1587_0.png)

while 循环随后执行一次，链表状态如图 17-10 所示。

### 图 17-10

![](img/c9f24889fd2f47832bbfd58a740f2229_1588_0.png)

此时，nodePtr->value 大于或等于 number，因此循环终止。循环后的语句被执行：previousNodePtr->next = new Node(number, nodePtr); 列表的最终状态如图 17-11 所示。

### 图 17-11

![](img/c9f24889fd2f47832bbfd58a740f2229_1588_1.png)

这使列表保持在最终状态。如果你从头指针一直跟随链接直到 NULL，你会发现节点是按其 value 成员的顺序存储的。

## 检查点

- 17.5 将节点追加到列表中与将节点插入列表中有什么区别？

- 17.6 追加和插入哪个更容易编码？

## 17.7 本节所示的 insertNode 函数为何使用 previousNodePtr 指针？

## 移除元素

从链表中移除元素需要多个步骤：

![](img/c9f24889fd2f47832bbfd58a740f2229_1589_0.png)

### 从链表中移除元素

- 1. 定位包含要移除元素的节点。
- 2. 将节点从列表中解链。
- 3. 删除分配给节点的内存。

remove 成员函数使用指针 nodePtr 查找包含作为参数传递给函数的值的节点。在此过程中，第二个指针 previousNodePtr 紧随 nodePtr 之后，始终指向列表中 nodePtr 前面的节点。当 nodePtr 指向要删除的节点时，previousNodePtr->next 被设置为 nodePtr->next，以绕过包含要移除值的节点。这允许将节点从列表中解链，从而可以使用 delete 释放其内存。完整的函数如下所示：

```
25 // Removes a number from a list. The function *
26 // does not assume that the list is sorted. *
27 // **********************************************************
28 void Numberlist::remove(double number)
29 {
30 ListNode *nodePtr, *previousNodePtr;
31
32 // If the list is empty, do nothing.
33 if (!head)
34 return;
35
36 // Determine if the first node is the one to delete.
37 if (head->value == number)
38 {
39 nodePtr = head->next;
40 delete head;
41 head = nodePtr;
42 }
43 else
44 {
45 // Initialize nodePtr to the head of the list.
46 previousNodePtr = head;
47 nodePtr = head->next;
48
49 // Skip all nodes whose value member is not equal
50 // to number.
51 while (nodePtr != NULL && nodePtr->value != number)
52 {
53 previousNodePtr = nodePtr;
54 nodePtr = nodePtr->next;
55 }
56
57 // Link the previous node to the node after
58 // nodePtr, then delete nodePtr.
59 if (nodePtr)
60 {
61 previousNodePtr->next = nodePtr->next;
62 delete nodePtr;
63 }
64 }
```

请注意，remove() 函数是 NumberList 类的成员。该函数适用于已排序和未排序的列表，因此无需重写。源文件 NumberList.cpp 包含 NumberList 类的完整类规范。它只是修改了 remove() 的实现。图 17.5 演示了此新函数，先移除一些值，然后逐个移除这些值。

## 程序 17-5

```
// This program demonstrates the remove number function.

#include "NumberList.h"
#include <iostream>
using namespace std;

int main()
{
   NumberList list;

   // Build the list.
   list.append(2.5);
   list.add(7.9);
   list.add(12.6);

   // Display the list.
   cout << "Here are the initial values.\n";
   list.displayList();
   cout << "\n\n";

   // Demonstrate the remove function.
   cout << "Now removing the value in the middle.\n";
   list.remove(7.9);
   cout << "Here are the values left.\n";
   list.displayList();
   cout << "\n\n";

   cout << "Now removing the last value.\n";
   list.remove(12.6);
   cout << "Here are the values left.\n";
   list.displayList();
   cout << "\n\n";

   cout << "Now removing the only remaining value.\n";
   list.remove(2.5);
   cout << "Here are the values left.\n";
   list.displayList();
   cout << endl;

   return 0;
}
```

```
Program Output
Here are the initial values:
2.5 7.9 12.6
Now removing the value in the middle.
Here are the values left.
2.5 12.6
Now removing the last value.
Here are the values left.
2.5
Now removing the only remaining value.
Here are the values left.
```

为了说明 remove 的工作原理，我们将逐步执行第一次调用，即从列表中移除 7.9 的那次调用。这是一个位于列表中间的值。

查看第 43–63 行中第二个 if 语句的第一部分。函数将在此处执行其操作，因为列表不为空且第一个节点不包含该值。函数使用 nodePtr 和 previousNodePtr 遍历列表。当循环结束时，nodePtr 指向 7.9。此时，列表头和其他指针将处于图 17-12 所示的状态。

### 图 17-12

![](img/c9f24889fd2f47832bbfd58a740f2229_1592_0.png)

接下来，执行以下语句。

previousNodePtr -> next = nodePtr -> next;

此语句导致列表中的链接绕过 nodePtr 指向的节点。尽管该节点仍存在于内存中，但这将其从列表中移除，如图 17-13 所示。

![](img/c9f24889fd2f47832bbfd58a740f2229_1593_0.png)

最后一条语句使用 delete 运算符释放被删除节点所占用的内存。

## 检查点

- 17.8 从链表中删除节点涉及哪两个步骤？

- 17.9 删除节点时，为什么不能简单地删除节点指针？必须从内存中释放什么？为什么必须采用你在问题 17.8 中列出的步骤？

- 17.10 在使用多个链表的程序中，如果程序员忘记销毁其链表，最终可能会发生什么？

## 17.3 链表模板

NumberList 类的一个主要局限是它只能存储 double 类型的值。只有当列表可以用于保存不同类型的值时，它才有用。接下来我们将介绍的 LinkedList 类使用模板类来提供这种灵活性。它使用与 NumberList 类相同的逻辑。

```
#include <iostream>
using namespace std;

template <class T>
class LinkedList
{
protected:
// Declare a class for the list node.
struct ListNode
{
T value;
struct ListNode *next; // LinkedList *next = NULL;

ListNode(T value1, ListNode *next1 = NULL)
{
value = value1;
next = next1;
}
};

ListNode *head; // List head pointer

public:
LinkedList() { head = NULL; } // Constructor
~LinkedList(); // Destructor
void appendNode(T);
void insertNode(T);
void deleteNode(T);
void displayList() const;
};

//**************************************************
// Append a new node to the end of the list. *
//**************************************************
template <class T>
void LinkedList<T>::appendNode(T value)
{
ListNode *newNode; // To point to a new node
ListNode *nodePtr; // To move through the list

// Allocate a new node and store the value there.
newNode = new ListNode(value);

// If there are no nodes in the list
// make newNode the first node.
if (!head)
head = newNode;
else // Otherwise, insert newNode at end.
{
// Initialize nodePtr to head of list.
nodePtr = head;

// Find the last node in the list.
while (nodePtr->next != NULL)
nodePtr = nodePtr->next;

// Insert newNode after the last node.
nodePtr->next = newNode;
}
}
```

