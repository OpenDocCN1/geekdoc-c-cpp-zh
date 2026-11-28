

相同的类型。假设每个节点将存储一个double类型的单个数据项，我们可以声明以下类型来保存节点：

```
struct ListNode
{
    double value;
    ListNode *next;
};
```

这里ListNode是要存储在列表中的节点的类型，结构成员value是节点的数据部分，结构成员next被声明为指向ListNode的指针，是指向下一个节点的后继指针。

ListNode结构具有一个有趣的属性：它包含指向同一类型数据结构的指针，因此可以说它是包含对自身引用的类型。此类类型称为自引用数据类型，或自引用数据结构。

在声明了表示节点的数据类型后，我们可以通过定义一个用作列表头的指针并将其值初始化为nullptr来定义一个初始为空的链表：

```
ListNode *head = nullptr;
```

我们现在可以按照以下方式创建一个仅存储12.5的单节点链表：

```
head = new ListNode; // allocate new node
head->value = 12.5; // store the value
head->next = nullptr; // signify end of list
```

现在让我们看看如何创建一个新节点，在其中存储13.5，并使其成为列表中的第二个节点。我们可以使用第二个指针指向新分配的节点，13.5将存储在其中：

```
ListNode *secondPtr = new ListNode;
secondPtr->value = 13.5;
secondPtr->next = nullptr; // second node is end of list
head->next = secondPtr; // first node points to second
```

请注意，我们现在通过将其后继指针secondPtr->next设置为nullptr，使第二个节点成为列表的末尾，并且已更改列表头的后继指针以指向第二个节点。程序17-1说明了简单链表的创建。

### 程序 17-1

```
// This program illustrates the creation
// of linked lists.
#include <iostream>
using namespace std;

struct ListNode
{
    double value;
    ListNode *next;
};

int main()
{
    ListNode *head = nullptr;
    // Create first node with 12.5
    head = new ListNode; // Allocate new node
    head->value = 12.5; // Store the value
    head->next = nullptr; // Signify end of list
    // Create second node with 13.5
    ListNode *secondPtr = new ListNode;
    secondPtr->value = 13.5;
    secondPtr->next = nullptr; // Second node is end of list
    head->next = secondPtr; // First node points to second
    // Print the list
    cout << "First item is " << head->value << endl;
    cout << "Second item is " << head->next->value << endl;
    return 0;
}
```

### 程序输出

```
First item is 12.5
Second item is 13.5
```

### 使用构造函数初始化节点

回想一下，C++结构可以有构造函数。为定义列表节点类型的结构提供一个或多个构造函数通常很方便，以便节点在创建时即可初始化。还要回想一下，就像常规函数一样，构造函数可以定义带有默认参数。为节点的后继指针提供nullptr的默认参数非常常见。以下是ListNode结构的另一种定义：

```
struct ListNode
{
    double value;
    ListNode *next;
    // Constructor
    ListNode(double value1, ListNode *next1 = nullptr)
    {
        value = value1;
        next = next1;
    }
};
```

有了此声明，节点可以以两种不同的方式创建：

- 1. 仅指定其值部分，并让后继指针默认为nullptr，或
- 2. 同时指定值部分和列表中紧随其后的节点的指针

当我们要创建放在链表末尾的节点时，第一种方法很有用；而当新创建的节点要插入到列表中将有后继的位置时，第二种方法很有用。

使用节点的此新声明，我们可以用更短的代码创建之前的12.5后跟13.5的列表：

```
ListNode *secondPtr = new ListNode(13.5);
ListNode *head = new ListNode(12.5, secondPtr);
```

我们实际上可以省略第二个指针，并将上述代码写为：

```
ListNode *head = new ListNode(13.5);
head = new ListNode(12.5, head);
```

这段代码与前面的代码等效，因为赋值语句

```
head = new ListNode(12.5, head);
```

是从右到左求值的：首先在构造函数中使用head的旧值，然后将new运算符返回的地址赋给head，使其成为新值。

### 构建列表

使用ListNode的构造函数版本，通过从文件读取值并将每个新读取的值添加到已累积的值列表的开头来创建列表非常容易。例如，使用numberList作为列表头，使用numberFile作为输入文件对象，以下代码将读取文本文件中存储的数字并将它们排列在列表中：

```
ListNode *numberList = nullptr;
double number;
while (numberFile >> number)
{
   // Create a node to hold this number
   numberList = new ListNode(number, numberList);
}
```

### 遍历列表

从列表头开始并遍历整个列表，同时在每个节点上进行一些处理的过程称为遍历列表。例如，如果我们需要打印列表中每个节点的内容，就必须遍历列表。要遍历一个列表，假设其列表头指针为numberList，我们取另一个指针ptr并将其指向列表的开头：

```
ListNode *ptr = numberList;
```

然后我们可以通过使用表达式*ptr或使用结构指针运算符->来处理ptr指向的节点。例如，如果我们需要打印节点中的值，可以编写如下代码：

```
cout << ptr->value;
```

在节点处理完成后，如果存在下一个节点，我们通过编写以下内容将指针移动到下一个节点：

```
ptr = ptr->next;
```

从而用指向节点后继的指针替换指向节点的指针。因此，要打印整个列表，可以使用如下代码：

```
ListNode *ptr = numberList;
while (ptr != nullptr)
{
    cout << ptr->value << " "; // Process node
    ptr = ptr->next; // Move to next node
}
```

### 程序 17-2

```
1 // This program illustrates the building
2 // and traversal of a linked list.
3
4 #include <iostream>
5 #include <fstream>
6 using namespace std;
7
8 struct ListNode
9 {
10   double value;
11   ListNode *next;
12   // Constructor
13   ListNode(double value1, ListNode *next1 = nullptr)
14   {
15     value = value1;
16     next = next1;
17   }
18 };
19
20 int main()
21 {
22   double number; // Used to read the file
23   ListNode *numberList = nullptr; // List of numbers.
24
25   // Open the file
26   ifstream numberFile("numberFile.dat");
27   if (!numberFile)
28   {
29     cout << "Error in opening the file of numbers.";
30     exit(1);
31   }
32
33   // Read the file into a linked list
34   cout << "The contents of the file are: " << endl;
35   while (numberFile >> number)
35 {
36 cout << number << " ";
37 // Create a node to hold this number
38 numberList = new ListNode(number, numberList);
39 }
40 // Traverse the list while printing
41 cout << endl << "The contents of the list are: " << endl;
42 ListNode *ptr = numberList;
43 while (ptr != nullptr)
44 {
45 cout << ptr->value << " "; // Process node
46 ptr = ptr->next; // Move to next node
47 }
48 return 0;
49 }
```

### 程序输出

文件的内容是：
10 20 30 40
列表的内容是：
40 30 20 10

### 检查点

- 17.1 描述节点的两个部分。
- 17.2 什么是列表头？
- 17.3 什么标志着链表的末尾？
- 17.4 什么是自引用数据结构？

## 17.2 链表操作

概念：基本链表操作包括向列表添加元素、从列表中删除元素、遍历列表和销毁列表。

在本节中，我们将开发一些简单的列表类。其中第一个，我们称之为NumberList，将存储double类型的值。它基于前一节中定义的ListNode结构，如下所示。

### NumberList.h的内容

```
1 #include <iostream>
2 using namespace std;
3 class NumberList
4 {
5 protected:
6 // Declare a class for the list node
7 struct ListNode
```

