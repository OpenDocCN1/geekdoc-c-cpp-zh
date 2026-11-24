

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1003_0.png)

## 从链表中删除节点

要从链表中删除现有节点，我们需要遍历节点，直到找到要删除的节点。事实上，为无序列表编写的函数在这里同样适用。但是，当我们传递的值大于要删除的值时，可以确定该项不存在。因此 While 表达式需要一个额外的测试（我们将其显示为阴影）。

```
while (currPtr != NULL && currPtr->component != item
&& currPtr->component < item)
```

现在有两个条件表明该项不存在：currPtr 是 NULL 或 currPtr->component < item。带有 void SortedList::Delete(ItemType item) 的代码函数如下

```
{
   NodePtr prevPtr = NULL;       // Trailing pointer
   NodePtr currPtr = dataPtr;    // Loop control pointer
   while (currPtr != NULL && currPtr->component != item
      && currPtr->component < item)
   {
      prevPtr = currPtr;
      currPtr = currPtr->link;
   }
   if (currPtr != NULL && currPtr->component == item)
   { // item is found
      if (currPtr == dataPtr)
         dataPtr = currPtr->link;   // item is in first node
      else
         prevPtr->link = currPtr->link;
      if (currPtr == lastPtr)
         lastPtr = prevPtr;         // item is in last node
      delete currPtr;
      length--;
   }
}
```

让我们看看当我们删除 component 为 30 的节点时会发生什么。下面显示了结构，节点标记了到达 While 语句时的状态。由于 While 和 If 表达式很长，我们只显示负责结果的表达式部分。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1004_0.png)

### Delete(30)

```
while (currPtr->component != item)    The item is found so the loop is not entered.
if (currPtr->component == item)
    if (currPtr == dataPtr)        The node is the first one.
    dataPtr = currPtr;                The external pointer points to the second node.
if (currPtr == lastPtr)               The node is not the last.
delete currPtr;                       **currPtr is returned to the heap.
length--;                             The length of the list is decremented.
```

### Delete(50)

图片相同，只是 item 包含 50。

```
while (...)
    prevPtr = currPtr;
    currPtr = currPtr->link;          All of the expressions are true so the loop is entered.
                                    Pointers are moved forward.
while (currPtr->component != item)    The node does contain the item to be deleted, so the loop is not entered again.
if (currPtr->component == item)       The item is found.
    if (currPtr == dataPtr)        The node is not the first one.
    else                              The node with 30 is linked to the node with 90.
    prevPtr->link = currPtr->link;    The node is not the last.
                                    **currPtr is returned to the heap.
if (currPtr == lastPtr) The length of the list is decremented.
delete currPtr;
length--;
```

我们将其他情况的演练留作练习。我们可以使用相同的技术来提高 IsThere 的效率。我们将其重新实现留作练习。

## 快速检查

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1005_0.png)

- 14.6.1 向有序链表中插入节点的特殊情况有哪些？（第 751 页）

## 问题解决案例研究

### 创建 Entry 对象的有序列表

**问题：** 创建按时间排序的时间/名称对的有序列表。

**讨论：** 我们已经有 Name 类、TimeOfDay 类，以及由 Name 和 TimeOfDay 对象组成的 Entry 类。（参见第 12 章。）我们有两个 List 类，一个是无序的，一个是有序的。因为列表需要按时间顺序返回，所以我们必须使用有序列表。这个问题的解决方案看起来只是简单地将构建块组合在一起，而构建块就是类。我们可以直接使用这些类中的每一个，除了 List 类。

List 类是 ItemType 对象的列表，其中 ItemType 由 Typedef 语句设置。在第 13 章的案例研究中，我们使用 List 类来保存整数列表。在这里，我们有一个 Entry 对象列表，应该按时间排序。这没关系；我们有一个可以使用的 SortedList 类。哎呀，再想想，这真的不行：SortedList 操作使用关系运算符来比较项，但我们的 TimeOfDay 类只支持一个返回 RelationType 值的 ComparedTo 函数。如果我们要有一个 Entry 类对象的有序列表，就必须向该类添加一个比较 TimeOfDay 对象的 ComparedTo 函数。然后，我们需要修改 SortedList 的实现，以使用 ComparedTo 操作而不是关系运算符。

目前，类 Entry 只有一个带参数的构造函数，它接受表示名称和时间各个部分的参数，以便在内部构建 Name 和 TimeOfDay 对象。让我们添加第二个带参数的构造函数，接受已实例化的对象作为参数。新函数的原型如下：Entry(Name newName, TimeOfDay newTime)；

```
// Creates an Entry object with newName as the name attribute and
// newTime as the time attribute
{
name = newName;
time = newTime;
}
RelationType ComparedTo(Entry otherEntry);
// Compares time with entry.time
// Post: Return value is
// BEFORE if time comes before entry.time;
// SAME if time is the same as entry.time;
// AFTER if time comes after entry.time
{
return (time.ComparedTo(otherEntry.time));
}
```

有序列表：我们当前的 SortedList 类没用吗？不是；我们必须重写需要比较的函数：Insert、Delete 和 IsThere。我们用 Entry 类中的 ComparedTo 函数替换关系运算符，从而对列表进行专门化。但是，我们可以直接使用不需要比较的操作。

有没有什么方法可以避免这种专门化，并拥有一个适用于多种不同类型的链表？是的——C++ 的几个高级特性将允许我们通过创建通用列表来解决这个问题。我们将在第 16 章中查看其中之一。

我们真的需要修改 Delete 吗？我们的问题没有表明我们需要删除预约，但我们应该预料到未来会有这样的操作。请注意，“item”是 Entry 类，我们的比较基于时间，因此 Entry 类中的 ComparedTo 只是调用 TimeOfDay 类中的 ComparedTo。IsThere 也应该更改，因为客户端需要确保在插入之前该项不在列表中。

### Insert(In: item)

```
... WHILE currPtr != NULL AND currPtr->component.ComparedTo(item) == BEFORE ...
```

### Delete(In: item)

```
Delete(In: item)
...
WHILE currPtr != NULL AND
currPtr->component.ComparedTo(item) == SAME AND
currPtr->component.ComparedTo(item) == BEFORE
...
IF currPtr != NULL AND currPtr->component.ComparedTo(item) == SAME
...
```

我们必须记住在规格说明文件中添加将 ItemType 等同于 Entry 的 Typedef 语句。

驱动程序：实现任务的 SortedList 函数调用目前放入驱动程序中。当我们将此处完成的工作纳入更大的任务时，驱动程序将成为操作一天事件的类的一部分。我们需要创建 Entry 对象并将其插入有序列表。我们必须在每次插入之前进行测试，以确保该项不在列表中。我们应该尝试插入一份副本，以确保 IsThere 工作正确。以下是驱动程序

```cpp
// **********************************************************************
// DRIVER for class sorted list of class Entry
// This program tests the constructors and return functions
**********************************************************************
#include <iostream>
#include "SortedList.h"
#include "string"

using namespace std;

int main ()
{
   SortedList list;
   Entry entry1("Sally", "Smith", 12, 20, 0); // Create 1st entry
   if (list.Insert(entry1))
      list.Insert(entry1); // Insert 1st entry
   Entry entry2("Mary", "Beth", "Jones", 10, 30, 0); // Create 2nd entry
   if (list.Insert(entry2))
      list.Insert(entry2); // Insert 2nd entry
   if (list.IsThere(entry2))
      list.Insert(entry2);
   list.Insert(entry2); // Try insert again
   Name name("Susy", "Nell", "Baxter"); // Create name
   TimeOfDay time(8, 30, 0); // Create time
   Entry entry3(name, time); // Test constructor
   if (list.Insert(entry3))
      list.Insert(entry3); // Insert 3rd entry
   list.ResetList(); // Reset position
   while (list.HasNext()) // Output list items
   {
      entry1 = list.GetNextItem();
      cout << entry1.GetNameStr() << " - " << entry1.GetTimeStr() << endl;
   }
   return 0;
}
```

输出：
Susy Baxter 08:30:00
Mary Jones 10:30:00
Sally Smith 12:20:00

## 测试和调试

一个常见的错误——在自由存储区留下不可访问的对象——通常是由浅拷贝操作或对 new 运算符的不正确使用引起的。

