

函数的工作原理如下。如果列表为空，函数返回 nullptr。

```
if(aList == nullptr) return nullptr;
```

否则，函数将值与列表第一个（头）节点中存储的值进行比较。如果在那里找到了该值，则删除头节点（由 aList 指向），函数返回尾部：

```
if (aList->value == value)
{
   ListNode *tail = aList->next;
   delete aList;
   return tail;
}
```

考虑的最后一种情况是：列表不为空且列表头不包含要删除的值。在这种情况下，函数递归地从列表尾部删除该值，将原始头重新连接到修改后的尾部，并返回指向（可能）修改后的列表头的指针。使用与 add() 函数相同的推理，我们可以将此情况写为

```
aList->next = remove(aList->next, value);
return aList;
```

将所有内容整合在一起，我们得到的完整函数如实现文件 NumberList2.cpp 的第 10–60 行所示。

## NumberList2.cpp 的内容

```
1 #include "NumberList2.h"
2
3 //***************************************************************
4 // Returns the number of elements in a list *
5 //***************************************************************
6 int NumberList2::size(ListNode *aList) const
7 {
8    if (aList == nullptr)
9       return 0;
10    else
11       return 1 + size(aList->next);
12 }
13
14 //***************************************************************
15 // Prints all elements stored in a list *
16 //***************************************************************
17 void NumberList2::displayList(ListNode *aList) const
18 {
19    if (aList != nullptr)
20    {
21       cout << aList->value << " ";
22       displayList(aList->next);
23    }
24 }
25 //***************************************************************
26 // Adds a value at the end of a list *
27 //***************************************************************
28 NumberList2::ListNode *NumberList2::add(ListNode *aList, double value)
29 {
30    if (aList == nullptr)
   return new ListNode(value);
   else
   {
      // Add the value to the end of the tail
      aList->next = add(aList->next, value);
      return aList;
   }
}
```

```
NumberList2::ListNode *NumberList2::remove(ListNode *aList, double value)
{
   if (aList == nullptr) return nullptr;
   // The list is not empty
   // See if value is first on the list
   // If so, delete the value and return the tail
   if (aList->value == value)
   {
      ListNode *tail = aList->next;
      delete aList;
      return tail;
   }
   else
   {
      // value is not the first on the list
      // Return the list with the value removed
      // from the tail of the list
      aList->next = remove(aList->next, value);
      return aList;
   }
}
```

```
NumberList2::~NumberList2()
{
   ListNode *ptr = head;
   while (ptr != nullptr)
   {
      // Point to the node to be deleted
      ListNode *garbage = ptr;
      // Go on to the next node
      ptr = ptr->next;
      // Delete the current node
      delete garbage;
   }
}
```

程序 17-8 演示了这些成员函数的用法。

## 程序 17-8

```
// This program demonstrates the recursive member
// functions of the NumberList2 class.
#include "NumberList2.h"

int main()
{
    NumberList2 list;
    double number;
    list.add(23);
    list.add(17);
    list.add(59);
    cout << "The members of the list are: ";
    list.displayList();
    cout << "\n";
    cout << "Enter a number to add: ";
    cin >> number;
    list.add(number);
    cout << "The members of the list are: ";
    list.displayList();
    cout << "\n";
    cout << "Enter a number to remove: ";
    cin >> number;
    list.remove(number);
    cout << "The members of the list are: ";
    list.displayList();
    cout << "\n";
    return 0;
}
```

## 程序输出（示例输入以粗体显示）

列表中的成员为：23 17 59  
输入要添加的数字：89  
列表中的成员为：23 17 59 89  
输入要删除的数字：17  
列表中的成员为：23 59 89  

## 17.5 链表的变体

概念：有许多方法可以将动态分配的数据结构链接在一起。链表的两种变体是双向链表和循环链表。

我们讨论过的链表示例是单向链表：每个节点只链接到另一个节点。这种链表的一种变体是双向链表。在这种类型的列表中，每个节点不仅指向下一个节点，还指向前一个节点。图 17-14 对此进行了说明。

## 图 17-14

![](img/b0fd593dc94af7459b788a558d2ae110_1101_0.png)

在图 17-14 中，列表中的最后一个节点和第一个节点都有指向 nullptr 地址的指针。当程序遍历列表时，它知道何时到达了任一端。

另一种变体是循环链表。在这种类型的列表中，最后一个节点指向第一个节点，如图 17-15 所示。

## 图 17-15

![](img/b0fd593dc94af7459b788a558d2ae110_1102_0.png)

## 17.6 STL list 容器*

概念：标准模板库提供了一个链表容器。

标准模板库中的 list 容器是双向链表的模板版本。与向量相比，STL 列表可以更快地在列表中插入或添加元素，因为列表不需要移动其他元素。列表在尾部添加元素时也很高效，因为它们有一个指向列表中最后一个元素的内置指针（无需遍历）。

*如果尚未学习第 16 章，则应跳过本节。*

## 表 17-1 选定的列表成员函数

| 成员函数 | 示例和描述 |
|---|---|
| back | `cout << list.back() << endl;`<br>back 成员函数返回对列表中最后一个元素的引用。 |
| erase | `list.erase(iter);`<br>`list.erase(firstIter, lastIter)`<br>第一种形式会删除迭代器 iter 所指向的列表元素。<br>第二种形式会删除从 firstIter 到 lastIter 的所有列表元素。 |
| empty | `if (list.empty())`<br>如果列表为空，empty 成员函数返回 true；如果列表有元素，则返回 false。 |
| end | `iter = list.end();`<br>end 返回指向列表末尾的迭代器。 |
| front | `cout << list.front() << endl;`<br>front 返回对列表中第一个元素的引用。 |
| insert | `list.insert(iter, x)`<br>insert 成员函数将一个元素插入列表中。该示例在 iter 所指向的元素之前插入一个值为 x 的元素。 |
| merge | `list1.merge(list2);`<br>merge 成员函数期望 list1 和 list2 已经排序。<br>list2 的每个元素都将以这种方式插入 list1，即扩展后的 list1 仍然保持有序。 |
| pop_back | `list.pop_back();`<br>pop_back 删除列表的最后一个元素。 |
| pop_front | `list.pop_front();`<br>pop_front 删除列表的第一个元素。 |
| push_back | `list.push_back(x);`<br>push_back 在列表末尾插入一个值为 x 的元素。 |
| push_front | `list.push_front(x);`<br>push_front 在列表开头插入一个值为 x 的元素。 |
| reverse | `list.reverse();`<br>reverse 反转列表中元素出现的顺序。 |
| size() | 返回列表中的元素数量。 |
| swap | `list1.swap(list2)`<br>swap 成员函数交换两个列表中存储的元素。例如，假设 list1 和 list2 是列表，则所示语句将交换两个列表中的值。 |
| unique | `list.unique();`<br>unique 通过删除任何与前一个元素值相同的元素来消除重复值。 |

程序 17-9 演示了 STL 列表的一些简单操作。

## 程序 17-9

```
1 // This program demonstrates the STL list container.
2 #include <iostream>
3 #include <list> // Include the list header
4 using namespace std;
5
6 int main()
7 {
8   list<int> myList;
9   list<int>::iterator iter;
10
11   // Add values to the list
12   for (int x = 0; x < 100; x += 10)
13      myList.push_back(x);
14
15   // Display the values
```

