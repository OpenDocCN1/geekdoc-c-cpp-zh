

存储在文件中，如下所示：

```
3
Paul
1
Fred
1
David
1 Chicago Boston Memphis
1
0
2
0
```

文件中的第一个数字 n 表示列表中有多少人。如果 n 为 3，则文件中有 3 个人。在这种情况下，文件中的下一个数字会被分配一个 0...n-1 范围内的数字，用于标识他或她。对于每个人，文件列出该人的姓名，后跟该人想要参观的地点数量，再后跟这些地点的名称。例如，Boston 是 Fred 想要参观的第一个地点，而 David 不想参观任何地点。

编写一个程序，从文件中读取此类数据并将其存储在适当的 STL 数据结构中。例如，你可以使用结构体的向量，其中每个结构体用于表示此信息。该程序允许用户输入要打印其行程的人的姓名。如果该人不在数据库中，程序将打印一条错误消息。

## 11. 单词转换器修改

修改程序 16-18，使其在两次排序过程中保留中间单词的列表，而不是保留交换索引的列表。

## 第 17 章 链表

### 主题

- 17.1 链表 ADT 简介
- 17.2 链表操作
- 17.3 链表模板
- 17.4 递归链表操作
- 17.5 链表的变体
- 17.6 STL 列表容器
- 17.7 可靠软件系统公司案例研究
- 17.8 总结：图形与动画进阶

### 17.1 链表 ADT 简介

概念：动态分配的数据结构可以在内存中链接在一起形成一条链。

链表是一系列连接的节点，其中每个节点都是一个数据结构。链表的节点通常是动态分配、使用，然后被删除，从而允许链表根据其数据需求的变化而增长或缩小。

链表可根据需要通过向链表添加节点来增长或缩小，程序只需分配另一个节点并将其插入链表即可。要从链表中删除一个项目，程序会删除包含该信息的节点。

### 链表相对于数组和向量的优势

虽然链表的编码和管理比数组更复杂，但它们有一些明显的优势。首先，链表可以轻松地增长或缩小。事实上，程序员不需要知道列表中会有多少个节点。它们只需在需要时在内存中创建即可。

有人可能会争辩说，链表并不优于向量（位于标准模板库中），因为向量允许随机访问且向量不会缩小。然而，链表相对于向量的优势在于将节点插入列表或从列表中删除节点的速度。

要将一个值插入向量的中间，需要将插入点之后的所有元素向向量末尾移动一个位置，以便为新值腾出空间。同样，从向量中删除一个值需要将删除点之后的所有元素向向量开头移动一个位置。使用链表时，节点被插入链表或从链表中删除，大多数其他节点不需要移动。

### 链表的结构

链表中的每个节点包含一个或多个用于存储数据的成员。（例如，节点中存储的数据可能是库存记录；客户信息，如姓名、地址、城市、州、邮政编码、电话号码。）除了数据之外，每个节点还包含一个称为指针的成员，该指针指向列表中的下一个节点。单个节点的结构如图 17-1 所示。

### 图 17-1

![](img/c9f24889fd2f47832bbfd58a740f2229_1569_0.png)

单链表的第一个节点称为列表的头节点。要访问链表中的节点，你需要有一个指向列表头的指针。从头节点开始，你可以通过跟随每个节点中存储的后继指针来访问列表中的每个节点。最后一个节点的后继指针设置为 NULL 以指示列表的结束。

由于指向列表头的指针通常存储在单独的指针变量中，我们可以将其视为表示列表头。同一个指针也可以用于通过从头开始并跟随下一个成员直到其为 NULL 来定位列表中的第一个节点。将其视为表示整个列表也是很自然的。图 17-2 使用指向头的指针、列表的三个节点以及表示列表结束的 NULL 指针，说明了图 17-1 中的链表。

### 图 17-2

![](img/c9f24889fd2f47832bbfd58a740f2229_1570_0.png)

注意：图 17-2 将链表中的节点描绘得彼此非常接近，整齐地排成一行。实际上，节点可能散布在内存的各个部分。

### C++ 中的链表表示

要在 C++ 中表示链表，我们需要一个表示列表中单个节点的数据类型。观察图 17-2，我们可以看出，将此数据类型设为结构是很自然的，因为每个节点都包含数据，以及指向同类型另一个节点的指针。假设每个节点将存储一个 double 类型的数据项，我们可以声明以下类型来保存该节点。

```
struct ListNode
{
    double value;
    ListNode *next;
};
```

节点 ListNode 是要存储在列表中的节点的类型，结构成员 value 是节点的数据部分，而结构成员 next（声明为指向 ListNode 的指针）是后继指针，指向列表中的下一个节点。

ListNode 结构具有一个有趣的属性：它包含一个指向同类型数据结构的指针，因此可以说它是一种可以自引用的类型。此类类型称为自引用数据类型。

在声明了表示链表节点的数据类型后，我们可以通过定义一个指针变量（例如列表头）并将其初始化为 NULL 来最初创建一个空链表：

```
ListNode *head = NULL;
```

我们现在可以按如下方式创建一个仅存储 12.5 的单节点链表：

```
head = new ListNode; // allocate new node
head->value = 12.5; // store the value
head->next = NULL; // successor is NULL
```

现在让我们看看如何创建一个新节点，在其中存储 13.5，并将其设为列表中的第二个节点。我们可以使用第二个指针指向新分配的节点，13.5 将存储在其中：

```
secondNode = new ListNode; // second node is end of list
secondNode->value = 13.5; // first node points to
secondNode->next = NULL; // second node
```

请注意，我们现在已通过将其后继指针设置为 NULL 使第二个节点成为列表的末尾。接下来，我们可以更改列表头的后继指针以指向第二个节点。程序 17-1 说明了简单链表的创建。

```
// This program illustrates the creation
// of linked lists.
#include <iostream>
using namespace std;

// Structure declaration
struct ListNode
{
   double value;          // The value in this node
   struct ListNode *next; // Pointer to the next node
};

int main()
{
   ListNode *head;        // List head pointer

   // Create first node with 12.5
   head = new ListNode;   // Allocate new node
   head->value = 12.5;    // Store the value
   head->next = NULL;     // Signify end of list

   // Create second node with 13.5
   ListNode *newNode = new ListNode;
   newNode->value = 13.5; // Store the value
   newNode->next = NULL;  // Second node is end of list
   head->next = newNode;  // First node points to second

   // Print the list.
   cout << "First item is " << head->value << endl;
   cout << "Second item is " << head->next->value << endl;
   return 0;
}
```

```
Program Output
First Item is 12.5
Second Item is 13.5
```

### 使用构造函数初始化节点

请回顾，C++ 结构可以具有构造函数。为定义列表节点类型的结构提供一个或多个构造函数通常很方便，以便在创建时对其进行初始化。还请回顾，就像常规函数一样，构造函数可以定义带有默认参数。这使得可以为节点的后继指针提供默认参数 NULL。以下是 ListNode 结构的另一种定义

