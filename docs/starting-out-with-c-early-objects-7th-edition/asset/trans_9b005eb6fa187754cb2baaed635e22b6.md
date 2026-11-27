

struct ListNode
{
    double value;
    struct ListNode *next; // constructor
    ListNode(double value1, ListNode *ptr1 = NULL)
    {
        value = value1;
        next = ptr1;
    }
};

有了这个声明，可以用两种不同的方式创建一个节点：
- 只指定其值部分，并让后继指针默认为 NULL。
- 同时指定值部分和一个指向列表中将跟在此节点之后的节点的指针。

当我们要在链表末尾创建一个节点时，第一种方法很有用；而当新创建的节点要插入到列表中将有后继节点的位置时，第二种方法很有用。

使用这个新的节点声明，我们可以用更短的代码创建一个包含 12.5 后跟 13.5 的链表。

```
ListNode *headPtr = new ListNode(13.5);
ListNode *head = new ListNode(12.5, headPtr);
```

实际上我们可以省略第二个指针，并将上述代码写为：

```
ListNode *head = new ListNode(13.5);
head = new ListNode(12.5, head);
```

这段代码与其前面的代码等价，因为赋值语句

```
head = new ListNode(12.5, head);
```

是从右到左求值的：首先在构造函数中使用 head 的旧值，然后将 new 运算符返回的地址赋给 head，使其成为新值。

## 构建列表

使用 ListNode 的构造函数版本，可以通过从文件读取值并将每个新读取的值添加到已读取值列表的开头，非常轻松地创建一个列表。例如，让我们使用列表 `numbers` 的 `readlist` 函数来读取输入文件 `number.txt`，以下代码将读取文本文件中存储的数字并将它们存储在列表中：

```
intlist numbers = NULL;
double number;
while (scanf("%lf", &number)) {
    // create a node to hold this number;
    numbers = new_intlist_node(number, numbers);
}
```

## 遍历列表

从列表头部开始，遍历整个列表并在每个节点上进行一些处理的过程称为遍历列表。例如，假设我们需要打印列表 `numbers`。如果我们需要打印列表中每个节点的内容。要遍历一个列表，假设其列表头指针为 `ptr`，我们需要另一个指针 `ptr` 并将其指向列表的开头：

```
Intlist ptr = numbers;
```

然后我们可以通过使用表达式 `*ptr` 或使用结构指针运算符 `->` 来处理 `ptr` 指向的节点。例如，如果我们需要打印节点处的值，可以编写如下代码：

```
printf("%g", ptr->value);
```

在节点处理完成后，如果存在下一个节点，我们通过编写以下内容将指针移动到下一个节点：

```
ptr = ptr->next;
```

这样就用节点后继的指针替换了指向节点的指针。因此，要打印整个列表，可以使用如下代码：

```
Intlist ptr = numbers;
while (ptr != NULL) {
    code to process node at *ptr; // process node
    ptr = ptr->next; // move to next node
}
```

示例 17-2 通过读取一个数字文件、将数字排列在链表中，然后遍历列表以在屏幕上打印数字，来说明这些技术。

## 程序 17-2

```
// 1 // This program illustrates the building
// 2 // and traversal of a linked list.
// 3 //
#include <iostream>
#include <fstream>
using namespace std;
// 7 //
struct ListNode
{
    double value;
    ListNode *next;
// Constructor
ListNode(double value1, ListNode *next1 = NULL)
{
    value = value1;
    next = next1;
}
};
// 19 //
int main()
{
22 // Open the file.
23 ListNode *numberList = NULL; // List of numbers
24
25 ifstream numberFile("numberFile.dat");
26 if (!numberFile)
27 {
28 cout << "Error in opening the file of numbers.";
29 exit(1);
30 }
31
32 // Read the file into a linked list.
33 double number;
34 numberFile >> number; // Read the file
35 while (numberFile >> number)
36 {
37 cout << number << " ";
38 // Create a node to hold this number.
39 numberList = new ListNode(number, numberList);
40 }
41
42 // Traverse the list while printing.
43 cout << "\nThe contents of the list are: \n" << endl;
44 ListNode *ptr = numberList;
45 while (ptr != NULL)
46 {
47 cout << ptr->value << " "; // Process node
48 ptr = ptr->next; // Move to next node
49 }
50 return 0;
51 }
```

**程序输出**
文件的内容是：
40 30 20 10
列表的内容是：
40 30 20 10

## 检查点

- 17.1 描述节点的两个部分。
- 17.2 什么是列表头？
- 17.3 什么标志着链表的结束？
- 17.4 什么是自引用数据结构？

## 17.2 链表操作

内容：基本链表操作包括向列表添加元素、从列表中删除元素、遍历列表以及销毁列表。

在本节中，我们将开发一些简单的列表类。第一个类，我们称之为 NumberList，将存储 double 类型的值。它基于前一节中定义的链表结构，如下所示。

```
Counts of Numbers.h
// This file contains the NumberList class declaration.
#ifndef NUMBERLIST_H
#define NUMBERLIST_H
#include <iostream>
using namespace std;

class NumberList
{
// declare a class for the list node,
protected:
struct ListNode
{
 double value; // Node value
 ListNode *next; // Pointer to next node
 ListNode(double value1, ListNode *next1 = NULL)
 {
 value = value1;
 next = next1;
 }
 };

 ListNode *head; // List head pointer

public:
 NumberList() // Constructor
 { head = NULL; }
 ~NumberList(); // Destructor
 void add(double);
 void remove(double);
 void displayList();
};
#endif
```

由于 ListNode 不需要被 NumberList 外部的任何代码访问，我们将其设为 NumberList 类的私有成员。我们还在 protected 部分声明了 ListNode，以便将来可能从 NumberList 派生的类可以访问它。

请注意，构造函数将头指针初始化为 NULL，从而指示列表初始为空。该类有一个 add 函数，接受一个值并将其添加到列表末尾，还有一个 displayList 函数，用于在屏幕上打印列表中存储的所有值。析构函数通过删除所有节点来销毁列表。除 remove() 外，所有这些函数都在 NumberList.cpp 中定义。remove() 函数将稍后添加。

## NumberList.cpp 的内容

```
#include "NumberList.h"
using namespace std;

//***********************************************************
// appendNode appends a node containing the value passed *
// into num, to the end of the list. *
//***********************************************************

void NumberList::appendNode(double number)
{
    ListNode *newNode; // To point to a new node
    ListNode *nodePtr; // To move through the list

    // Allocate a new node and store num there.
    newNode = new ListNode;
    newNode->value = number;
    newNode->next = nullptr;

    // If there are no nodes in the list
    // make newNode the first node.
    if (!head)
        head = newNode;
    else  // Otherwise, insert newNode at end.
    {
        // Initialize nodePtr to head of list.
        nodePtr = head;

        // Find the last node in the list.
        while (nodePtr->next != nullptr)
            nodePtr = nodePtr->next;

        // Insert newNode as the last node.
        nodePtr->next = newNode;
    }
}
```

```
// displayList displays a sequence
// of all values currently stored in the list.
/***********************************************/
void NumberList::displayList()
{
    ListNode *nodePtr; // To move through the list

    // Start at the head of list
    nodePtr = head;

    while (nodePtr)
    {
        // Print the value in the current node
        cout << nodePtr->value << endl;

        // Move to the next node
        nodePtr = nodePtr->next;
    }
}
```

```
// Destructor deallocates the memory used by the list.
/***************************************************/
NumberList::~NumberList()
{
    ListNode *nodePtr; // To traverse the list
    ListNode *nextNode; // To point to the next node

    // Start at the head of list
    nodePtr = head;

    while (nodePtr != NULL)
    {
        // Save a pointer to the next node.
        nextNode = nodePtr->next;

        // Delete the current node.
        delete nodePtr;

        // Move to the next node.
        nodePtr = nextNode;
    }
}
```

请注意，NumberList 类包含指向动态分配内存的指针。在需要制作列表副本的情况下安全使用之前，它需要配备拷贝构造函数和重载的赋值运算符。

## 向列表添加元素

add 成员函数接受一个 double 类型的数字作为参数，创建一个包含该值的节点对象，并将其添加到列表中。基本思路如下。如果列表为空，新创建的节点将成为列表中唯一的节点：

