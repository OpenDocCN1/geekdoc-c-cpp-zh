

```
while (currPtr != NULL && currPtr->component != item
    && currPtr->component < item)
```

现在有两个条件表明该项不存在：currPtr 为 NULL
或 currPtr->component < item。以下是带有更改阴影的代码函数：

```
void SortedList::Delete(ItemType item)
{
    NodePtr prevPtr = NULL;    // Trailing pointer
    NodePtr currPtr = dataPtr; // Loop control pointer
    while (currPtr != NULL && currPtr->component != item
        && currPtr->component < item)
    {
        prevPtr = currPtr;
        currPtr = currPtr->link;
    }
    if (currPtr != NULL && currPtr->component == item)
    // item is found
    {
        if (currPtr == dataPtr)    // item is in first node
            dataPtr = currPtr->link; // item is in first node
        else
        {
            prevPtr->link = currPtr->link;
            if (currPtr == lastPtr)    // item is in last node
                lastPtr = prevPtr;    // item is in last node
            delete currPtr;
            length--;
        }
    }
}
```

让我们看看当删除 component 为 30 的节点时会发生什么。下图显示了结构，节点标记了到达 While 语句时的状态。由于 While 和 If 表达式很长，我们只显示负责结果的表达式部分。

![](img/072322c3be4443731901ac3fb2a79d1a_783_0.png)

### 删除(30)

```
while (currPtr->component != item)       The item is found so the loop is not entered.
if (currPtr->component == item)          The item is found.
    if (currPtr == dataPtr)              The node is the first one.
    dataPtr = currPtr->link;                   The external pointer points to the second node.
```

if (currPtr == lastPtr)
delete currPtr;
length--;

该节点不是最后一个。
*currPtr 被返回到堆中。
列表的长度递减。

删除(50)

图片相同，只是 item 包含 50。

while (...)
prevPtr = currPtr;
currPtr = currPtr->link;
while (currPtr->component != item)

所有表达式均为真，因此进入循环。
指针向前移动。
该节点确实包含要删除的项，因此不会再次进入循环。

if (currPtr->component == item)
if (currPtr == dataPtr)
else
prevPtr->link = currPtr->link;

找到该项。
该节点不是第一个节点。
带有 30 的节点链接到带有 90 的节点。

if (currPtr == lastPtr)
delete currPtr;
length--;

该节点不是最后一个。
*currPtr 被返回到堆中。
列表的长度递减。

我们将其他情况的演练留作练习。我们可以使用相同的技术来提高 IsThere 的效率。我们将其重新实现留作练习。

### 14.6.1 向排序链表中插入节点的特殊情况有哪些？（第 751 页）

## 问题解决案例研究

### 创建 Entry 对象的排序列表

问题：创建按时间排序的时间/名称对的排序列表。

讨论：我们已经有 Name 类、TimeOfDay 类，以及由 Name 和 TimeOfDay 对象组成的 Entry 类。（参见第 12 章。）我们有两个 List 类，一个无序，一个有序。因为列表需要按时间顺序返回，所以必须使用有序列表。这个问题的解决方案看起来只是简单地将构建块组合在一起，而构建块就是类。我们可以直接使用这些类中的每一个，除了 List 类。

List 类是 ItemType 对象的列表，其中 ItemType 由 Typedef 语句设置。在第 13 章的案例研究中，我们使用 List 类来保存整数列表。这里我们有一个 Entry 对象列表，应该按时间排序。这没问题；我们有一个 `SortedList` 类可以使用。哎呀，再想想，这真的不行。`SortedList` 操作使用关系运算符来比较项，但我们的 `TimeOfDay` 类只支持一个返回 `RelationType` 值的 `ComparedTo` 函数。如果我们要有一个 `Entry` 类对象的排序列表，就必须向该类添加一个比较 `TimeOfDay` 对象的 `ComparedTo` 函数。然后我们需要修改 `SortedList` 实现，以使用 `ComparedTo` 操作而不是关系运算符。

目前，类 `Entry` 只有一个带参数的构造函数，它接受表示名称和时间各个部分的参数，以便在内部构建 `Name` 和 `TimeOfDay` 对象。让我们添加第二个带参数的构造函数，接受已实例化的对象作为参数。以下是新函数的原型：

```
Entry(Name newName, TimeOfDay newTime);
// Creates an Entry object with newName as the name attribute and
// newTime as the time attribute
//
name = newName;
time = newTime;
}
RelationType ComparedTo(Entry otherEntry);
// Compares time with entry.time
// Post: Return value is
// BEFORE if time comes before entry.time;
// SAME if time is the same as entry.time;
// AFTER if time comes after entry.time.
//
return (time.ComparedTo(otherEntry.time));
}
```

排序列表：我们当前的 `SortedList` 类没用吗？不是；我们必须重写需要比较的函数：`Insert`、`Delete` 和 `IsThere`。我们用 `Entry` 类中的 `ComparedTo` 函数替换关系运算符，从而对列表进行特化。但我们可以直接使用不需要比较的操作。

有没有什么方法可以避免这种特化，并拥有一个适用于多种不同类型的链表？是的——C++ 的几个高级特性将允许我们通过创建通用列表来解决这个问题。我们将在第 16 章中介绍其中之一。

我们真的需要修改 `Delete` 吗？我们的问题并未表明需要删除预约，但我们应该预料到未来会有这样的操作。请注意，“item”是 `Entry` 类，我们的比较基于时间，因此 `Entry` 类中的 `ComparedTo` 只是调用 `TimeOfDay` 类中的 `ComparedTo`。`IsThere` 也应该更改，因为客户端需要确保在插入前该项不在列表中。

```
Insert(In item)
...
WHILE currPtr != NULL AND
currPtr->component.ComparedTo(item) == BEFORE
...
```

```
Delete(in: item)

WHILE currPtr != NULL AND
   currPtr->component.ComparedTo(item) == SAME AND
   currPtr->component.ComparedTo(item) == BEFORE
...
IF currPtr != NULL && currPtr->component.ComparedTo(item) == SAME
...
```

我们必须记住在规格说明文件中添加将 itemtype 等同于 Entry 的 Typedef 语句。

驱动程序：实现任务的 SortedList 函数调用目前放入驱动程序中。当我们将此处完成的工作纳入更大的任务时，驱动程序将成为操作一天事件的类的一部分。我们需要创建 Entry 对象并将其插入排序列表。每次插入前必须进行测试，以确保该项不已经存在于列表中。我们应该尝试插入一份副本，以确保 IsThere 工作正确。以下是驱动程序：

```
// DRIVER for class sorted list of class Entry
// This program tests the constructors and return functions
//**********************************************************************
#include <iostream>
#include "SortedList.h"
#include <string>
using namespace std;
int main ()
{
   SortedList list;
   Entry entry1("Sally", "Jane", "Smith", 12, 20, 0); // Create 1st entry
   if (list.IsThere(entry1))
      list.Insert(entry1);
   Entry entry2("Mary", "Beth", "Jones", 10, 30, 0); // Create 2nd entry
   if (list.IsThere(entry2))
      list.Insert(entry2);
   if (list.IsThere(entry2))
      list.Insert(entry2); // Try Insert again
   Name name("Sue", "Nell", "Baxter"); // Create name
   TimeOfDay time(8, 30, 0); // Create time
   Entry entry3(name, time); // Test constructor
   if (list.IsThere(entry3))
      list.Insert(entry3); // Insert 3rd entry
   list.ResetList(); // Reset position
}
```

