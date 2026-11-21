

读取一个用简单而强大的高级语言编写的语句文件，该语言类似于早期版本的BASIC。你的编译器将把这些语句翻译成Simpletron机器语言（SML）指令文件——SML是你在第8章特别节：构建你自己的计算机中学习的语言。你的Simpletron模拟器程序将执行你的编译器生成的SML程序！该特别节讨论了高级语言以及你需要将每种高级语言语句转换为机器代码的算法。我们提供编译器理论练习，并在特别节中建议对编译器和Simpletron模拟器进行增强。

## 19.2 自引用类

自引用类包含一个指向同一类类型类对象的成员。例如，定义

```
class Node
{
public:
   explicit Node( int ); // constructor
   void setData( int ); // set data member
   int getData() const; // get data member
   void setNextPtr( Node * ); // set pointer to next Node
   Node *getNextPtr() const; // get pointer to next Node
private:
   int data; // data stored in this Node
   Node *nextPtr; // pointer to another object of same type
}; // end class Node
```

这定义了一种名为Node的类型。Node类型有两个私有数据成员——整数成员data和指针成员nextPtr。成员nextPtr指向Node类型的对象——即与这里声明的对象类型相同的对象，因此称为自引用类。成员nextPtr被称为链接——即，nextPtr可以将Node类型的对象“绑定”到同一类型的另一个对象。Node类型还有五个成员函数——一个构造函数，接收一个整数以初始化成员data；一个setData函数，用于设置成员data的值；一个getData函数，用于返回成员data的值；一个setNextPtr函数，用于设置成员nextPtr的值；以及一个getNextPtr函数，用于返回成员nextPtr的值。

自引用类对象可以链接在一起，形成列表、队列、栈和树等有用的数据结构。图19.1说明了两个链接在一起形成列表的自引用类对象。请注意，一个斜杠——表示空指针（nullptr）——被放置在第二个自引用类对象的链接成员中，以指示该链接不指向另一个对象。斜杠仅用于说明目的；它不对应C++中的反斜杠字符。空指针通常表示数据结构的末尾。

### 常见编程错误 19.1

未将链接数据结构中最后一个节点的链接设置为nullptr是一个（可能致命的）逻辑错误。

![](img/0310f3cd20c160f0738f75124d000f05_815_0.png)

图19.1 | 两个链接在一起的自引用类对象。

以下各节将讨论列表、栈、队列和树。本章介绍的数据结构是通过**动态内存分配**（第10.9节）、**自引用类**、**类模板**（第18章）和**函数模板**（第6.19节）创建和维护的。

## 19.3 链表

链表是由**指针链接**连接的自引用类对象（称为**节点**）的线性集合——因此称为“链表”。链表通过指向列表第一个节点的指针来访问。每个后续节点通过前一个节点中存储的**链接指针成员**来访问。按照惯例，列表中最后一个节点的链接指针设置为**nullptr**以标记列表的末尾。数据在链表中**动态**存储——每个节点根据需要创建和销毁。节点可以包含任何类型的数据，包括其他类的对象。如果节点包含指向通过继承相关的基类和派生类对象的基类指针，我们可以拥有此类节点的链表，并使用**虚函数**调用以**多态**方式处理它们。栈和队列也是**线性数据结构**，正如我们将看到的，可以被视为链表的受限版本。树是**非线性数据结构**。

与数组对象和内置数组相比，链表提供了多种优势。当一次要表示的数据元素数量**不可预测**时，链表很合适。链表是动态的，因此列表长度可以根据需要增加或减少。然而，数组对象或内置数组的大小无法更改，因为数组大小在编译时固定。数组对象或内置数组可能会填满。只有当系统内存不足以满足额外的动态存储分配请求时，链表才会填满。

### 性能提示 19.1

数组对象或内置数组可以声明为包含比预期项目数量更多的元素，但这可能会浪费内存。在这些情况下，链表可以提供更好的内存利用率。链表允许程序在运行时进行适应。类模板**vector**（第7.10节）实现了一个动态可调整大小的基于数组的数据结构。

链表可以通过在列表中适当位置插入每个新元素来保持**有序**。现有列表元素**不需要移动**。只需更新指针以指向正确的节点。

### 性能提示 19.2

在有序数组对象或内置数组中进行插入和删除可能很耗时——插入或删除元素后的所有元素都必须适当移动。链表允许在列表中的任何位置进行高效的插入操作。

### 性能提示 19.3

数组对象或内置数组的元素在内存中连续存储。这允许立即访问任何元素，因为元素的地址可以根据其相对于数组对象或内置数组开头的位置直接计算。链表不提供这种对其元素的即时直接访问，因此访问单个元素可能要昂贵得多。数据结构的选择通常基于程序使用的特定操作的性能以及数据项在数据结构中维护的顺序。例如，如果你有一个指向插入位置的指针，那么在有序链表中插入项目通常比在有序数组对象或内置数组中插入更高效。

链表节点通常不在内存中连续存储，但在逻辑上看起来是连续的。图19.2说明了一个包含多个节点的链表。

![](img/0310f3cd20c160f0738f75124d000f05_816_0.png)

图19.2 | 列表的图形表示。

### 性能提示 19.4

对在执行时增长和缩小的数据结构使用动态内存分配可以节省内存。

## 测试我们的链表实现

图19.3–19.5的程序使用List类模板来操作整数值列表和浮点值列表。驱动程序（图19.3）有五个选项：

- 在List开头插入一个值
- 在List末尾插入一个值
- 从List开头删除一个值
- 从List末尾删除一个值
- 结束List处理

我们在此介绍的链表实现不允许在链表中的任何位置进行插入和删除。我们要求你在练习19.26中实现这些操作。练习19.20要求你实现一个递归函数，以逆序打印链表，练习19.21要求你实现一个递归函数，在链表中搜索特定数据项。

在图19.3中，第69行和第73行分别为int和double类型创建List对象。第70行和第74行调用testList函数模板来操作对象。

```
// Fig. 19.3: fig19_03.cpp
// Manipulating a linked list.
#include <iostream>
#include <string>
#include "list.h" // List class definition
using namespace std;

// display program instructions to user
void instructions()
{
   cout << "Enter one of the following:\n"
      << " 1 to insert at beginning of list\n"
      << " 2 to insert at end of list\n"
      << " 3 to delete from beginning of list\n"
      << " 4 to delete from end of list\n"
      << " 5 to end list processing\n";
} // end function instructions

// function to test a List
template < typename T >
void testList( List< T > &listObject, const string &typeName )
{
   cout << "Testing a List of " << typeName << " values\n";
   instructions(); // display instructions

   int choice; // store user choice
   T value; // store input value

   do // perform user-selected actions
   {
      cout << "? ";
      cin >> choice;

      switch ( choice )
      {
         case 1: // insert at beginning
            cout << "Enter " << typeName << ": ";
            cin >> value;
            listObject.insertAtFront( value );
            listObject.print();
            break;
         case 2: // insert at end
            cout << "Enter " << typeName << ": ";
            cin >> value;
            listObject.insertAtBack( value );
            listObject.print();
            break;
         case 3: // remove from beginning
            if ( listObject.removeFromFront( value ) )
               cout << value << " removed from list\n";

            listObject.print();
            break;

```
