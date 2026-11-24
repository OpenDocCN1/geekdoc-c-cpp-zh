

## 理论基础 搜索与排序的复杂性，续

现在让我们转向排序。函数 `Sort` 包含嵌套的 For 循环。总迭代次数是两个循环执行的迭代次数的乘积。外层循环执行 N - 1 次。内层循环也开始执行 N - 1 次，但稳步减少，直到只执行一次迭代：内层循环执行 N/2 次迭代。因此总迭代次数为

```
((N - 1) * N) / 2
```

忽略常数因子和低阶项，这为 N^2 次迭代，`Sort` 是一个 O(N^2) 算法。而 `BinarySearch` 只需 30 次迭代即可搜索包含 10 亿个值的排序数组，而将数组排序则需要 `Sort` 约 10 亿乘以 10 亿次迭代！

我们提到过，`SortedList::Insert` 算法构成插入排序的基础，在该排序中，值在输入时被插入到排序列表中。平均而言，`SortedList::Insert` 必须将列表中一半的值（N/2）向下移动；因此它是一个 O(N) 算法。如果对每个输入值都调用 `SortedList::Insert`，我们就执行 N 次 O(N) 算法，因此插入排序是一个 O(N^2) 算法。

每个排序算法都是 O(N^2) 吗？大多数简单的算法都是，但存在 O(N x log N) 排序算法。O(N x log N) 算法的性能比 O(N^2) 算法更接近 O(N) 算法。例如，如果 N 为 100 万，则 O(N^2) 算法需要 100 万乘以 100 万（1 万亿）次迭代，但 O(N x log N) 算法只需 2000 万次迭代——也就是说，它比 O(N) 算法慢 20 倍，但比 O(N^2) 算法快 50,000 倍。

- 13.4.1 排序列表 ADT 与包含排序操作的列表 ADT 有何不同？(pp. 681–682)
- 13.4.2 向排序列表插入时，插入点之前的组件和插入点之后的组件会发生什么变化？(pp. 683–685)
- 13.4.3 二分查找算法的名称来源于何处？(p. 686)
- 13.4.4 排序列表中的哪些操作与未排序列表中的操作不同，它们有何不同？(p. 682)
- 13.4.5 什么条件结束二分查找？(p. 686)
- 13.4.6 二分查找在现实世界中类比于什么？(p. 686)

### 13.5 类的排序列表

在第 12 章中，我们创建了一个 Entry 类，为预约日历做准备。现在让我们创建一个 Entry 对象的排序列表。按什么排序？姓名还是时间？因为我们正在着眼于创建预约日历，所以让我们按时间保持列表排序。

我们可以直接使用 SortedList 类，还是必须做一些更改？如果列表中的项目可以使用关系运算符进行比较，那么唯一必要的更改是 ItemType 的类型。如果列表中的项目是无法通过关系运算符比较的类型，则类必须提供一个比较运算符。我们的 Entry 类没有比较函数，但我们的 TimeOfDay 类有：ComparedTo。我们必须用一个 ComparedTo 函数增强 Entry 类，该函数仅调用 TimeOfDay 的 ComparedTo 函数。

哪些 SortedList 函数需要更改，因为它们比较对象？IsThere、Insert 和 Delete 比较两个对象。首先，我们向 Entry 类添加 ComparedTo 函数。

```
/*
// SPECIFICATION FILE (Entry.h)
// This file contains the specification of the Entry ADT, which has
// two contained classes, Name and Time.
// A ComparedTo function has been added to this class.
//**********************************************************************

#include "TimeOfDay.h"
#include "Name.h"
#include <iostream>
#include <string>
#include "RelationType.h"

class Entry
{
public:
  string GetNameStr() const;
  // Post: Returns the first and last name of Name object
  //       with a blank in between
  string GetTimeStr() const;
  // Post: Returns the hours and minutes from TimeOfDay object
  //       with a colon in between

  Entry();
  // Default constructor
  // Post: Entry object has been constructed
  //       Name and TimeOfDay objects have been constructed using
  //       their default constructors
  Entry(string firstName, string middleName, string lastName,
        int initHours, int initMinutes, int initSeconds );
  // Parameterized constructor
// Post: Entry object has been constructed
// Name and TimeOfDay objects have been constructed using
// their parameterized constructors
RelationType ComparedTo(Entry otherEntry) const;
// Post: Returns
// BEFORE if instance's time object is earlier than otherEntry's
// SAME if they are identical
// AFTER if instance's time object is later than otherEntry's
private:
Name name;
TimeOfDay time;
};
RelationType Entry::ComparedTo(Entry otherEntry) const
{
return time.ComparedTo(otherEntry.time);
}
```

现在我们可以检查 SortedList 类中的更改了。

### IsThere

因为列表是排序的，我们应该首先转换 BinarySearch 算法。我们需要使用 ComparedTo 的结果，将级联 If 语句替换为 Switch 语句。初始化保持不变。

```
BinarySearch[In: Item, Out: found, position]
WHILE last >= first and !found
Set middle to (first + last) / 2
Switch (item.ComparedTo(data[middle]))
BEFORE: Set last to middle - 1
SAME: Set found to true
Set position to middle
AFTER: Set first to middle + 1
```

```
IsThere[In: (item)]
Return value: Boolean
BinarySearch(item, found, position)
return found
```

以下是函数 BinarySearch 的修订代码。IsThere 没有更改；它仅调用 BinarySearch。

```
void SortedList::BinarySearch(ItemType item, bool& found, int& position)
const
{
    int first = 0; // Lower bound on list
    int last = length - 1; // Upper bound on list
    int middle; // Middle index
    found = false;
    while (last >= first && !found)
    {
        middle = (first + last) / 2;
        switch (item.ComparedTo(data[middle]))
        {
            case BEFORE: last = middle - 1;
            case SAME: found = true;
                position = middle;
            case AFTER: first = middle + 1;
                break;
        }
    }
}
```

### Insert 和 Delete

函数 Delete 调用 BinarySearch 来查找要删除的项目，并且不再进行进一步比较。因此，我们不需要在 Delete 中做任何更改。Insert 反复将 item 与列表值进行比较，直到找到大于 item 的值或没有更多值可检查。因此，可以在不重写算法的情况下更改代码。更改在以下代码中突出显示：

```
void SortedList::Insert(ItemType item)
// Search for insertion point begins at the end. Items are compared
// and shifted until insertion place is found
{
    int index;
    index = length - 1;
    while (index >= 0 && item.ComparedTo(data[index]) == BEFORE)
    {
        data[index + 1] = data[index];
        index--;
    }
    data[index + 1] = item; // Insert item
    length++;
}
```

以下是一个客户端程序，它将条目插入排序列表，演示对重复项的测试，然后打印列表：

```
// *******************************************************
// DRIVER for class SortedList of Entry objects
// *******************************************************
#include <iostream>
#include "Entry.h"
#include "RelationType.h"
#include "SortedList.h"
#include <string>

using namespace std;

int main ()
{
  SortedList list;
  Entry entry1("Sally", "Jane", "Smith", 12, 20, 0);
  Entry entry2("Mary", "Beth", "Jones", 10, 30, 0);
  Entry entry3("Bill", "John", "Baker", 8, 25, 30);
  list.Insert(entry1);
  list.Insert(entry2);
  list.Insert(entry3);
  if (list.IsThere(entry2))
    cout << "Duplicate: " << entry2.GetNameStr() << " not inserted"
         << endl;
  list.ResetList();
  while (list.HasNext())
  {
    entry1 = list.GetNextItem();
    cout << entry1.GetNameStr() << " " << entry1.GetTimeStr() << endl;
  }
}
```

输出：

```
Duplicate: Mary Jones not inserted
Bill Baker 08:25:30
Mary Jones 10:30:00
Sally Smith 12:20:00
```

这里需要提醒一点：当你有包含其他类的类，而这些其他类又包含其他类时，你应该在较低级别的类周围使用预处理器命令

```
#ifndef SOMECLASS
#define SOMECLASS
...
#endif
```

以避免重复定义。

