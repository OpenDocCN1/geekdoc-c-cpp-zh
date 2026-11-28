

## 程序 17-7

```
// This program illustrates recursion on linked lists.
#include <iostream>
#include <fstream>
using namespace std;

struct ListNode
{
   double value;
   ListNode *next;     // Constructor
   ListNode(double value1, ListNode *next1 = NULL)
   {
      value = value1;
      next = next1;
   }
};

// Function prototypes
int size(ListNode *);
void displayList(ListNode *);

int main()
{
   ListNode *numberList = NULL;  // List of numbers
   double number;     // Used to read the file

   // Open the file
   ifstream numberFile("numberFile.dat");
   if (!numberFile)
   {
      cout << "Error in opening the file of numbers.";
      exit(1);
   }

   // Read the file into a linked list
   while (numberFile >> number)
   {
      // Create a node to hold this number
      numberList = new ListNode(number, numberList);
   }

   // Print the list
   cout << endl << "The contents of the list are: " << endl;
   displayList(numberList);

   // Print the size of the list
   cout << endl << "The number of items in the list is: "
        << size(numberList);

   return 0;
}
```

## 程序 17-7（续）

```
//***************************************************************
// length computes the number of nodes in *
// a linked list *
//***************************************************************
int size(ListNode *ptr)
{
if (ptr == NULL)
return 0;
else
return 1 + size(ptr->next);
}

//***************************************************************
// displayList prints all the values stored *
// in the list *
//***************************************************************
void displayList(ListNode *ptr)
{
if (ptr != NULL)
{
cout << ptr->value << " ";
displayList(ptr->next);
}
}
```

## 程序输出：

```
The contents of the list are:
40 30 20 10
The number of items in the list is: 4
```

## 递归成员函数

让我们编写 NumberList 类的一个新版本，其中添加元素、删除元素和显示列表的成员函数具有递归实现。该类还将有一个 size() 函数。以下是类声明：

## NumberList2.h 的内容

```
1 #include <iostream>
2 using namespace std;
3
4 class NumberList2
5 {
6 protected:
7 // Declare a class for the list node
8 struct ListNode
9 {
10 double value;
11 ListNode *next;
12 ListNode(double value1, ListNode *next1 = NULL)
13 {
14     value = value1;
15     next = next1;
16     }
17   }
18   ListNode *head;          // List head pointer
19   public:
20   NumberList2() { head = NULL; } // Constructor
21   ~NumberList2() {}        // Destructor
22   void add(double value) { head = add(head, value);}
23   void remove(double value) { head = remove(head, value);}
24   void displayList() const { displayList(head);}
25   int size() const { return size(head);}
26   private:
27   // Recursive implementations
28   ListNode *add(ListNode *aList, double value);
29   ListNode *remove(ListNode *aList, double value);
30   void displayList(ListNode *aList) const;
31   int size(ListNode *aList) const;
32 };
```

如果你查看该类，你会注意到第 20–24 行中的每个公共成员函数在第 27–30 行中都有对应的私有成员函数。私有成员函数为其公共对应项提供递归实现。请注意，每个私有成员函数都有一个 ListNode* 类型的参数。此参数是递归工作所必需的。

你可能会问，为什么我们不将递归函数设为公共。原因是 ListNode* 类型的参数是实现细节，因此不应向类的用户暴露。类公共接口的用户不需要知道列表在内部是使用名为 head 的 ListNode 指针实现的。

## 递归 add 成员函数

请注意递归的 add 成员函数

```
ListNode *add(ListNode *aList, double value);
```

它以输入列表和一个值作为参数，并返回将该值添加到输入列表后得到的列表。从技术上讲，该函数的第一个参数是指向链表头节点的指针，并返回指向结果列表头节点的指针。NumberList2.h 代码清单的第 21 行展示了如何调用递归函数向列表添加值。

让我们看看 add 函数的工作原理。如果输入列表为空（基本情况），函数会创建一个包含该值的新节点，并返回指向该节点的指针：

```
return new ListNode(value);
```

如果列表不为空，函数按以下方式进行。首先，它将输入列表拆分为组成的头节点和尾部。

```
ListNode *tail = aList->next; // Fix the tail
aList->next = NULL;           // aList now points to the head
```

尾部比原始输入列表短，因此更接近基本情况。使用递归，函数将值添加到列表的尾部，从而得到一个“更大”的尾部：

```
ListNode *biggerTail = add(tail, value);
```

最后，由 aList 指向的原始头节点被重新连接到更大的尾部，并返回指向原始头节点的指针：

```
aList->next = biggerTail; // Reattach the head
return aList; // Return pointer to augmented list
```

将所有这些结合起来，我们得到 add 函数的以下代码：

```
42 NumberList2::ListNode *NumberList2::add(ListNode *aList, double value)
43 {
44 if (aList == NULL)
45 return new ListNode(value);
46 else
47 {
48 // Split into constituent head and tail
49 ListNode *tail = aList->next; // tail
50 aList->next = NULL; // Detached head
51 // Recursively add value to tail
52 ListNode *biggerTail = add(tail, value);
53 // Reattach the head
54 aList->next = biggerTail;
55 // Return pointer to head of bigger list
56 return aList;
57 }
58 }
```

此函数中的代码可以缩短。首先，请注意第 50 行不是必需的。在对尾部进行递归调用（第 52 行）之前，不需要分离头节点，只要在第 54 行将其“重新连接”即可。然后，我们可以消除 tail 变量，直接在第 52 行使用 aList->next。else 子句中的代码随后缩短为：

```
ListNode *biggerTail = add(aList->next, value);
aList->next = biggerTail;
return aList;
```

这可以进一步缩短为：

```
aList->next = add(aList->next, value);
return aList;
```

因此，add 函数可以写成如下形式：

```
28 NumberList2::ListNode *NumberList2::add(ListNode *aList, double value)
29 {
30 if (aList == NULL)
31 return new ListNode(value);
32 else
33 {
34 // Add the value to the end of the tail
35 aList->next = add(aList->next, value);
36 return aList;
37 }
38 }
```

## 递归 remove 成员函数

remove 函数

```
ListNode *remove(ListNode *aList, double value)
```

它以输入列表和一个值作为参数，从输入列表中删除该值，并返回结果列表。如果要删除的值不在列表中，函数将原样返回输入列表。

函数的工作原理如下。如果列表为空，函数返回 NULL。

```
if (aList == NULL) return NULL;
```

否则，函数将该值与列表中第一个（头）节点存储的内容进行比较。如果在那里找到该值，则删除头节点（由 aList 指向），函数返回尾部：

```
if (aList->value == value)
{
    ListNode *tail = aList->next;
    delete aList;
    return tail;
}
```

最后一种情况是列表不为空且列表头不包含要删除的值。在这种情况下，函数递归地从列表尾部删除该值，将原始头节点重新连接到修改后的尾部，并返回指向（可能）修改后的列表头节点的指针。使用与 add() 函数相同的推理，我们可以将此情况写为

```
aList->next = remove(aList->next, value);
return aList;
```

再次将所有内容结合起来，我们得到 NumberList2.cpp 实现文件第 10–60 行中找到的完整函数。

## NumberList2.cpp 的内容

```
1 #include "NumberList2.h"
2
3 //********************************************************************
4 // Returns the number of elements in a list *
5 //********************************************************************
6 int NumberList2::size(ListNode *aList) const
7 {
8     if (aList == NULL)
9         return 0;
10    else
11        return 1 + size(aList->next);
12 }
13
14 //********************************************************************
15 // Prints all elements stored in a list *
16 //********************************************************************
17 void NumberList2::displayList(ListNode *aList) const
```

