

### Figure 17-12

![](img/34e6087a6b084e502c9233c5b61bc3ee_1065_0.png)

接下来，执行以下语句。

```
previousNodePtr->next = nodePtr->next;
```

该语句会使列表中的链接绕过 nodePtr 指向的节点。虽然该节点仍然存在于内存中，但这会将其从列表中移除，如图 17-13 所示。

### Figure 17-13

![](img/34e6087a6b084e502c9233c5b61bc3ee_1065_1.png)

最后一条语句使用 delete 运算符释放被删除节点所占用的内存。

## Checkpoint

- 17.8 从链表中删除节点涉及哪两个步骤？
- 17.9 删除节点时，为什么不能只使用 delete 运算符将其从内存中移除？为什么必须采用你在回答第 17.8 题时列出的步骤？
- 17.10 在一个使用多个链表的程序中，如果类析构函数没有销毁其链表，最终可能会发生什么？

## 17.3 链表模板*

NumberList 类的一个主要局限是它只能保存 double 类型的值。当列表类可以用于保存不同类型的值时，它最为有用。接下来我们将介绍的 LinkedList 类使用模板来实现类型灵活性。它使用与 NumberList 类相同的逻辑。

* 注意：如果尚未学习第 16 章，则应跳过本节。

### LinkedList.h 的内容

```
1 #include <iostream>
2 using namespace std;
3 template <class T>
4 class LinkedList
5 {
6 protected:
7 // Declare a class for the list node
8 struct ListNode
9 {
10 T value;
11 ListNode *next;
12 ListNode(T value1, ListNode *next1 = NULL)
13 {
14 value = value1;
15 next = next1;
16 }
17 };
18 ListNode *head; // List head pointer
19 public:
20 LinkedList() { head = NULL; } // Constructor
21 ~LinkedList(); // Destructor
22 void add(T value);
23 void remove(T value);
24 void displayList() const;
25 };
26
27 //******************************************************************
28 // Adds a new element to the end of the list. *
29 //******************************************************************
30 template <class T>
31 void LinkedList<T>::add(T value)
32 {
33 if (head == NULL)
34 head = new ListNode(value);
35 else
36 {
37 // The list is not empty
38 // Use nodePtr to traverse the list
39 ListNode *nodePtr = head;
40 while (nodePtr->next != NULL)
41 nodePtr = nodePtr->next;
42
43 // nodePtr->next is NULL so nodePtr points to the last node
44 // Create a new node and put it after the last node
45 nodePtr->next = new ListNode(value);
46 }
47 }
48
49 //******************************************************************
50 // Removes a number from a list. The function *
51 // does not assume that the list is sorted. *
52 //******************************************************************
53 template <class T>
54 void LinkedList<T>::remove(T value)
55 {
56 ListNode *nodePtr, *previousNodePtr;
57
58 // If the list is empty, do nothing
59 if (!head) return;
60
61 // Determine if the first node is the one to delete
62 if (head->value == value)
63 {
64 nodePtr = head;
65 head = head->next;
66 delete nodePtr;
67 }
68 else
69 {
70 // Initialize nodePtr to the head of the list
71 nodePtr = head;
72
73 // Skip nodes whose value member is not num
74 while (nodePtr != NULL && nodePtr->value != value)
75 {
76 previousNodePtr = nodePtr;
77 nodePtr = nodePtr->next;
78 }
79 // Link the previous node to the node after
80 // nodePtr, then delete nodePtr
81 if (nodePtr)
82 {
83 previousNodePtr->next = nodePtr->next;
84 delete nodePtr;
85 }
86 }
87 }
88
89 //******************************************************************
90 // displayList outputs a sequence of all values *
91 // currently stored in the list. *
92 //******************************************************************
93 template <class T>
94 void LinkedList<T>::displayList() const
95 {
96 ListNode *nodePtr = head; // Start at head of list
97 while (nodePtr)
98 {
99 // Print the value in the current node
100 cout << nodePtr->value << " ";
101 // Move on to the next node
102 nodePtr = nodePtr->next;
103 }
104 }
105
106 //******************************************************************
107 // Destructor deallocates the memory used by the list. *
108 //******************************************************************
template <class T>
LinkedList<T>::~LinkedList()
{
    ListNode *nodePtr = head; // Start at head of list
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

请注意，类成员函数的实现之前位于单独的 .cpp 文件中，现在已被合并到头文件中。这样做是为了避免编译和链接使用模板的多文件程序所带来的极大复杂性。

模板类适用于任何支持 == 和 <= 等比较运算符的数据类型。特别是，它适用于所有数值类型和 string。程序 17-6 展示了将模板用作字符串列表的示例。

### Program 17-6

```
// This program demonstrates the linked list template
// being used to create a linked list of strings.
#include <string>
#include "LinkedList.h"
using namespace std;

int main()
{
    LinkedList<string> list;

    // Build the list
    list.add("Alice");
    list.add("Chuck");
    list.add("Elaine");
    list.add("Fran");

    cout << "Here are the initial names:\n";
    list.displayList();
    cout << "\n\n";

    cout << "Now removing Elaine.\n\n";
    list.remove("Elaine");
    cout << "Here are the remaining elements.\n";
    list.displayList();
    cout << endl;

    return 0;
}
```

### Program 17-6 (continued)

```
Program Output
Here are the initial names:
Alice Chuck Elaine Fran

Now removing Elaine.

Here are the remaining elements.
Alice Chuck Fran
```

## 17.4 递归链表操作

### 概念：递归是处理链表的有用技术

递归是解决可以分解为同类型更小问题的问题的有用方法。某些数据结构，例如数组和链表，在某种程度上反映了递归的这一特性：大数组可以分割为较小的数组；同样，非空链表可以通过移除其第一个节点来缩减为较小的链表。正因如此，数组和链表操作通常非常适合采用递归解决方案。在本节中，我们将探讨链表操作的递归实现。

让我们来看一些递归链表操作的示例。我们将首先探讨递归独立函数的实现，然后在本节后面探讨如何将类的成员函数设为递归。我们将以基于以下节点类型的数字链表为例：

```
struct ListNode
{
    double value;
    ListNode *next;
    ListNode(double value1, ListNode *next1 = NULL)
    {
        value = value1;
        next = next1;
    }
};
```

我们在此使用结构来表示节点，仅为了便于展示；通常，节点会是一个类类型，以限制对其私有成员的访问。

请回顾，非空列表的头是列表中的第一个项目。非空列表的尾是移除头部后剩余的列表。例如，只有一个项目的列表，其尾为空列表。数字列表 2.5、7.9、12.6 的尾为列表 7.9、12.6。使用类似 ListNode 的声明，如果非空列表由指针 ptr 表示，则尾由 ptr->next 表示。

最后，请记住，良好的递归解决方案必须仔细识别并处理问题的基础情况，即分解过程中可以直接求解的子问题。在链表的情况下，该过程通常涉及分解

