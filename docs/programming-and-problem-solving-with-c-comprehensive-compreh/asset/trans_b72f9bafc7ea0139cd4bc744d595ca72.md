

```cpp
List();
// Constructor
// Post: Empty list has been created

// Action responsibilities
void Insert(ItemType item);
// Pre: List is not full and item is not in the list
// Post: Item is in the list and length has been incremented
void Delete(ItemType item);
// Post: Item is not in the list
void ResetList();
// Post: The current position is reset to the first item in the list
ItemType GetNextItem();
// Assumptions: No transformers are called during the iteration.
// There is an item to be returned; that is, HasNext is true when
// this method is invoked.
// Pre: ResetList has been called if this is not the first iteration.
// Post: Returns item at the current position.

// Knowledge responsibilities
int GetLength() const;
// Post: Returns the length of the list
bool IsEmpty() const;
// Post: Returns true if list is empty; false otherwise
bool IsFull() const;
// Post: Returns true if list is full; false otherwise
bool IsThere(ItemType item) const;
// Post: Returns true if item is in the list; false otherwise
bool HasNext() const;
// Post: Returns true if there is another item to be returned; false
// otherwise
```

在类声明中，请注意成员函数的前置条件和后置条件都未提及链表。抽象的是列表，而非链表。该类的用户只关心操作项目列表，并不关心我们如何实现列表。如果我们决定采用不同的实现，相同的公共接口仍然有效。

第13章中基于数组的实现的私有数据由一个 **data** 数组、一个 **length** 字段和一个 **currentPos** 字段组成，后者用于保存列表遍历的当前位置。在链式实现中，其等价物是什么？数组和当前位置将被指针替换。

```cpp
class List
{
public:
...
private:
NodeType* dataPtr; // External pointer to the first node in the list
int length;
NodeType* currentPos; // Pointer to current position in a traversal
}
```

为我们的新实现，是否需要对规格说明文件做其他更改？是的，我们必须为 NodeType 包含一个前置声明，以便可以指定私有变量 dataPtr。本着信息隐藏的精神，我们将 NodeType 的完整声明放入实现文件 List.cpp 中。现在让我们来看看该类的链式实现，从构造函数和操作职责开始。

## 创建空链表

要创建一个没有节点的链表，只需将外部指针赋值为 NULL 即可。对于 List 类，做此操作的合适位置是类构造函数中。currentPos 和 length 也必须设置。length 应设置为 0——但 currentPos 呢？此数据字段应初始化为指向列表中的第一个项目：dataPtr。

```cpp
List::List()
// Post: dataPtr == NULL
{
    dataPtr = NULL;
    currentPos = dataPtr;
    length = 0;
}
```

如第13章所讨论，实现文档（出现在实现文件中的前置条件和后置条件）的表述通常与抽象文档（位于规格说明文件中）不同。规格说明文档使用对抽象数据类型(ADT)用户有意义的术语编写；不应提及实现细节。相比之下，实现文档可以通过直接引用实现代码中的变量和算法来表述得更精确。以 List 类构造函数为例，抽象后置条件仅说明已创建一个空列表（而非链表）。相比之下，实现后置条件 // Post: dataPtr == NULL

是以此操作的方式来表述的。

## 向链表中插入

向链表中插入一个组件的函数必须有一个参数：要插入的项目。“向链表中插入”这一短语可能意味着将组件作为第一个节点插入、将组件作为最后一个节点插入，或根据某种顺序（字母顺序或数字顺序）将组件插入到其适当位置。然而，列表规格说明中未提及顺序，因此前两种含义均可接受。对于基于数组的列表，我们假设了第一种含义，因为在列表开头插入项目效率极低。对于链式实现，插入项目的合理位置是列表开头，因为该位置可通过外部指针直接访问。如果我们想在链表末尾插入项目，则必须保留一个指向列表中最后一个节点的额外指针，或者在每次插入时搜索列表末尾。

由于我们现在为现有类提供替代实现，我们希望两种实现的遍历保持一致。因此我们实现第二种含义：新项目放在列表末尾。将组件插入到其适当位置这一选项呢？这就是无序列表和有序列表之间的区别。我们稍后将探讨有序列表。

如前所述，管理链表末尾插入有两种方法。我们选择保留一个指向列表中最后一个项目的指针的方法，因为这比搜索列表末尾更快。因此，我们向类私有数据中添加了数据字段 lastPtr。我们的列表现在具有以下一般：

![](img/bd41361c8cd4e736eeb035c1237fbe0f_980_0.png)

lastPtr 应初始化为什么？我们将 lastPtr 初始化为 NULL：列表为空，因此没有最后一个节点。我们在末尾插入新节点，并将 lastPtr 重置为指向该节点。此算法与我们刚才用来构建四个数字列表的算法非常相似。

```
Insert (In: Item)
Set newNodePtr to new NodeType
Set newNodePtr->component to item
Set newNodePtr->link to NULL

Set lastPtr->link to newNodePtr
Set lastPtr to newNodePtr
```

在对该算法进行编码之前，我们需要查看边界条件。如果列表为空，此算法有效吗？没有，无效。当 lastPtr 为 NULL 时尝试访问 lastPtr->link 会导致程序崩溃。我们需要将向空列表插入作为一种特殊情况。如果 lastPtr 为 NULL，我们需要将 dataPtr 和 lastPtr 都设置为新节点。以下是修订后的算法：

```
Insert (In: Item) Revised
Set newNodePtr to new NodeType
Set newNodePtr->component to item
Set newNodePtr->link to NULL

IF lastPtr is NULL
   Set dataPtr to newNodePtr
ELSE
   Set lastPtr->link to newNodePtr
Set lastPtr to newNodePtr
```

我们还遗漏了什么吗？是的——插入项目时必须递增 length。此算法在以下函数中编码：

```cpp
void List::Insert(ItemType item)
// Post: New node containing item is at the end of the linked list
//       and lastPtr points to the new node
{
   NodePtr newNodePtr = new NodeType; // Get a new empty node
   newNodePtr->component = item;      // Give the node a component value
   newNodePtr->link = NULL;           // Set its link to NULL
   if (lastPtr == NULL)               // If the list was empty
      dataPtr = newNodePtr;           // Point external pointer to node
   else                               // Otherwise
      lastPtr->link = newNodePtr;     // Point last node to new node
   lastPtr = newNodePtr;              // New node becomes last node
   length++;                          // Increment length
}
```

## 链表的遍历

以下许多列表算法都需要遍历——即逐个节点地遍历列表。在考虑其余函数之前，让我们先看一下我们在第14.3节的示例程序中使用的四元素列表的简单遍历。

```cpp
currPtr = head;
for (int count = 0; count <= 3; count++)
{
    cout << currPtr->component << endl;
    currPtr = currPtr->link;
}
```

在此代码段中，遍历指针 **currPtr** 初始化为 **head**，即列表中的第一个节点。此代码段遍历各个节点，打印每个节点的组件部分。当 **count == 3** 时，**currPtr** 等于 **NULL**，且每个元素均已被检查。

不要将此内部遍历与客户端使用 **ResetList**、**HasNext** 和 **GetNextItem** 进行的外部遍历混淆。前面的代码段说明了成员函数执行遍历列表部分或全部内容时所采用的风格。然而，由于我们的链表大小不固定，我们将使用 While 循环而不是 For 循环。

## 从链表中删除

要从链表中删除现有节点，必须遍历各个节点，直到找到要删除的节点。后置条件仅说明该项目不在列表中；没有前置条件。因此，该项目可能在列表中，也可能不在。然而，我们确实知道（根据 **Insert** 的前置条件）列表中最多只包含该项目的一份副本。因此，我们的搜索需要两个结束条件：找到该项目或到达列表末尾。以下是算法的循环：

```
Delete(in: Item)
Set currPtr to dataPtr
WHILE currPtr != NULL AND currPtr->component != item
    Set currPtr to currPtr->link
IF currPtr != NULL
    Delete currPtr
```

如果 **item** 在列表中，此时 **currPtr->component** 等于 **item**。要删除该节点，必须将其前一个节点的 **link** 部分设置为其 **link** 字段。

