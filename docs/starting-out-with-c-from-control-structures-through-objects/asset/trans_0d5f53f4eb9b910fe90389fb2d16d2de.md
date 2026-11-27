

```
private:
// Declare a structure for the list
struct ListNode
{
   double value; // The value in this node
   struct ListNode *next; // To point to the next node
};
ListNode *head; // List head pointer
public:
// Constructor
NumberList()
{ head = NULL; }
// Destructor
~NumberList();
// Linked list operations
void appendNode(double);
void insertNode(double);
void deleteNode(double);
void displayList() const;
};
#endif
```

请注意，构造函数将头指针初始化为 NULL。这建立了一个空链表。该类具有用于追加、插入和删除节点的成员函数，以及一个 displayList 函数，用于显示列表中存储的所有值。析构函数通过删除所有节点来销毁列表。这些函数在 NumberList.cpp 中定义。我们将逐个检查成员函数。

## 向列表追加节点

向链表追加节点意味着将节点添加到列表末尾。appendNode 成员函数接受一个 double 参数 num。该函数将分配一个新的 ListNode 结构，将 num 中的值存储在节点的 value 成员中，并将节点追加到列表末尾。以下是通用算法的伪代码表示：

```
Create a new node.
Store data in the new node.
If there are no nodes in the list
   Make the new node the first node.
Else
   Traverse the list to find the last node.
   Add the new node to the end of the list.
End If.
```

以下是该函数的实际 C++ 代码：

```
void NumberList::appendNode(double num)
{
   ListNode *newNode; // To point to a new node
   ListNode *nodePtr; // To move through the list

   // Allocate a new node and store num there.
   newNode = new ListNode;
   newNode->value = num;
   newNode->next = NULL;

   // If there are no nodes in the list
   // make newNode the first node.
   if (!head)
       head = newNode;
   else // Otherwise, insert newNode at end.
   {
       // Initialize nodePtr to head of list.
       nodePtr = head;

       // Find the last node in the list.
       while (nodePtr->next)
           nodePtr = nodePtr->next;

       // Insert newNode as the last node.
       nodePtr->next = newNode;
   }
}
```

让我们详细检查这些语句。在第 13 行和第 14 行，函数定义了以下局部变量：

```
ListNode *newNode; // To point to a new node
ListNode *nodePtr; // To move through the list
```

newNode 指针将用于分配并指向新节点。nodePtr 指针将用于遍历链表，查找最后一个节点。

以下语句（第 17 行至第 19 行）创建一个新节点并将 num 存储在其 value 成员中：

```
newNode = new ListNode;
newNode->value = num;
newNode->next = NULL;
```

第 19 行的语句很重要。因为该节点将成为列表中的最后一个节点，其 next 指针必须指向 NULL。

在第 23 行，我们测试 head 指针以确定列表中是否已有节点。如果 head 指向 NULL，我们将新节点设为列表中的第一个节点。使 head 指向新节点即可实现此目的。代码如下：

```
if (!head)
    head = newNode;
```

但是，如果 head 不指向 NULL，则列表中有节点。语句的 else 部分必须包含查找列表末尾并插入新节点的代码。第 25 行至第 36 行的代码如下：

```
else
{
    // Initialize nodePtr to head of list.
    nodePtr = head;

    // Find the last node in the list.
    while (nodePtr->next)
        nodePtr = nodePtr->next;

    // Insert newNode as the last node.
    nodePtr->next = newNode;
}
```

该代码使用 nodePtr 遍历列表。它首先在第 28 行将 nodePtr 赋值为 head：

```
nodePtr = head;
```

然后在第 31 行和第 32 行使用 while 循环遍历（或穿过）列表以查找最后一个节点。最后一个节点是其 next 成员指向 NULL 的节点：

```
while (nodePtr->next)
    nodePtr = nodePtr->next;
```

当 nodePtr 指向列表中的最后一个节点时，我们在第 35 行使用以下语句使其 next 成员指向 newNode。

```
nodePtr->next = newNode;
```

这将 newNode 插入列表末尾。（请记住，newNode->next 已经指向 NULL。）

程序 17-1 演示了该函数。

```
Program 17-1

1 // This program demonstrates a simple append
2 // operation on a linked list.
3 #include <iostream>
4 #include "NumberList.h"
5 using namespace std;
6
7 int main()
8 {
9     // Define a NumberList object.
10    NumberList list;
11
12    // Append some values to the list.
13    list.appendNode(2.5);
14    list.appendNode(7.9);
15    list.appendNode(12.6);
16    return 0;
17 }
(This program displays no output.)
```

让我们逐步执行该程序，观察 appendNode 函数如何构建链表以存储使用的三个参数值。

head 指针被声明为 NumberList 类的私有成员变量。head 由 NumberList 构造函数初始化为 0（NULL），这表示列表为空。

第 13 行对 appendNode 的第一次调用将 2.5 作为参数传递。在以下语句中，在内存中分配一个新节点，将 2.5 复制到其 value 成员中，并将 NULL 分配给节点的 next 指针：

```
newNode = new ListNode;
newNode->value = num;
newNode->next = NULL;
```

图 17-3 说明了 head 指针和新节点的状态。

# 图 17-3

![](img/cb50af9c16179642c9b2f83307a76847_1036_0.png)

接下来要执行的语句是以下 if 语句：

```
if (!head)
    head = newNode;
```

因为 head 指向 NULL，条件 ! head 为真。语句 head = newNode; 被执行，使 newNode 成为列表中的第一个节点。图 17-4 对此进行了说明。

# 图 17-4

![](img/cb50af9c16179642c9b2f83307a76847_1036_1.png)

没有更多语句要执行，因此控制权返回到 main 函数。在第 14 行对 appendNode 的第二次调用中，7.9 作为参数传递。再次，函数中的前三条语句创建一个新节点，将参数存储在节点的 value 成员中，并将其 next 指针分配为 NULL。图 17-5 说明了列表和新节点的当前状态。

# 图 17-5

![](img/cb50af9c16179642c9b2f83307a76847_1036_2.png)

因为 head 不再指向 NULL，所以 if 语句的 else 部分执行：

```
else // Otherwise, insert newNode at end.
{
   // Initialize nodePtr to head of list.
   nodePtr = head;

   // Find the last node in the list.
   while (nodePtr->next)
      nodePtr = nodePtr->next;

   // Insert newNode as the last node.
   nodePtr->next = newNode;
}
```

else 块中的第一条语句将 head 中的值赋给 nodePtr。这导致 nodePtr 指向 head 指向的同一节点。图 17-6 对此进行了说明。

![](img/cb50af9c16179642c9b2f83307a76847_1037_0.png)

查看 nodePtr 指向的节点的 next 成员。其值为 NULL，这意味着 nodePtr->next 也指向 NULL。nodePtr 已经位于列表末尾，因此 while 循环立即终止。最后一条语句 nodePtr->next = newNode; 导致 nodePtr->next 指向新节点。这将 newNode 插入列表末尾，如图 17-7 所示。

![](img/cb50af9c16179642c9b2f83307a76847_1037_1.png)

第三次调用 appendNode 时，在第 15 行将 12.6 作为参数传递。再次，前三条语句创建一个节点，将参数存储在 value 成员中。图 17-8 对此进行了说明。

# 图 17-8

![](img/cb50af9c16179642c9b2f83307a76847_1038_0.png)

接下来，if 语句的 else 部分执行。与之前一样，nodePtr 被指向与 head 相同的节点，如图 17-9 所示。

# 图 17-9

![](img/cb50af9c16179642c9b2f83307a76847_1038_1.png)

因为 nodePtr->next 不为 NULL，所以 while 循环将执行。第一次迭代后，nodePtr 将指向列表中的第二个节点。图 17-10 对此进行了说明。

# 图 17-10

![](img/cb50af9c16179642c9b2f83307a76847_1038_2.png)

第一次迭代后，while 循环的条件测试将失败，因为 nodePtr->next 现在指向 NULL。最后一条语句 nodePtr->next = newNode; 导致 nodePtr->next 指向新节点。这将 newNode 插入列表末尾，如图 17-11 所示。

