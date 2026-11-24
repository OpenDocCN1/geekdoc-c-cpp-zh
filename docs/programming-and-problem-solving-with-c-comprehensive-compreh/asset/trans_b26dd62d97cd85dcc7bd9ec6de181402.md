

```cpp
void List::Delete(ItemType item)
{
    NodePtr prevPtr = NULL;    // Trailing pointer
    NodePtr currPtr = dataPtr; // Loop control pointer
    while (currPtr != NULL && currPtr->component != item)
    {
        prevPtr = currPtr;
        currPtr = currPtr->link;
    }
    if (currPtr != NULL)
    {
        // Item is found
        if (currPtr == dataPtr)
            dataPtr = currPtr->link; // Item is in first node
        else
        {
            prevPtr->link = currPtr->link;
            if (currPtr == lastPtr)
                lastPtr = prevPtr;   // Item is in last node
            delete currPtr;
            length--;
        }
    }
}
```

```cpp
void List::ResetList()
{
    currentPos = dataPtr;
}
```

```cpp
ItemType List::GetNextItem()
{
    ItemType item;
    item = currentPos->component;
    currentPos = currentPos->link;
    return item;
}
```

```cpp
int List::GetLength() const
{
    return length;
}
```

```cpp
bool List::IsEmpty() const
{
    return (dataPtr == NULL);
}
```

```cpp
bool List::HasNext() const
{
    return (currentPos != NULL);
}
```

```cpp
//****************************************************
bool List::IsFull() const
{ return false; }
//****************************************************

bool List::IsThere(ItemType item) const
{
    NodePtr currPtr = dataPtr;   // loop control pointer

    while (currPtr != NULL && currPtr->component != item)
        currPtr = currPtr->link;
    if (currPtr != NULL)
        return true;
    else
        return false;
}
```

与此实现一起使用了相同的驱动程序，输出如下。如果你回顾上一章，你会看到输出是相同的。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_990_0.png)

## 快速检查

- 14.4.1 将新节点插入到链表中特定节点之后所需的一般步骤是什么？（第 736–737 页）
- 14.4.2 从链表中删除特定节点之后的节点所需的一般步骤是什么？（第 738–739 页）
- 14.4.3 编写 C++ 代码，从头到尾遍历由变量 head 指向其第一个元素的链表，并打印每个节点的值。假设每个节点包含一个名为 value 的变量用于存储值，以及一个名为 link 的变量用于指向下一个节点。（第 737–738 页）
- 14.4.4 链表的 IsFull 方法返回什么，为什么？（第 741 页）

## 14.5 析构函数和拷贝构造函数

操作自由存储上动态数据的对象的类应提供三种特殊操作：构造函数、析构函数和拷贝构造函数。你已经熟悉构造函数；现在我们来看另外两种操作。

### 析构函数

析构函数的目的是在销毁 List 类对象时释放动态链表中的节点。如果没有析构函数，链表将留在自由存储上，仍然已分配但无法访问。析构函数的代码很容易编写。我们只需遍历列表，边走边删除节点。请注意，析构函数的定义与构造函数完全相同，只是在类名前有一个波浪号（~）。

```cpp
List::~List()
// Destructor
// Post: All linked list nodes have been deallocated
{
    NodePtr tempPtr;
    NodePtr currPtr = dataPtr;
    while (currPtr != NULL)
    {
        tempPtr = currPtr;
        currPtr = currPtr->link;
        delete tempPtr;
    }
}
```

### 浅拷贝与深拷贝

当我们介绍数组时，曾说过可以将一个数组赋值给另一个数组，但你不会得到你期望的结果。这是因为你只是将一个数组的*地址*复制到另一个数组中，而不是复制数组的*内容*。链表也是如此。执行以下操作后

```cpp
List listOne;
List listTwo;
...
listOne = listTwo;
```

**listOne** 仅指向 **listTwo** 的第一个节点。使用内置赋值运算符（=），将一个类对象赋值给另一个类对象时，只会复制类成员；它不会复制类成员所指向的任何数据。参见图 14.6。

此操作称为**浅拷贝**：指针被复制，但被指向的数据未被复制。如果没有任何类成员是指针，则浅拷贝完全没问题。在前面的示例中，**length**、**currentPos** 和 **lastPtr** 会按预期复制。但如果有一个或多个成员是指向动态数据的指针，则浅拷贝可能不会给你带来预期的结果。只有指向列表的外部指针（**dataPtr**）被复制到 **listOne**，而非它所指向的列表。因此，只有一个链表的副本，而不是你在将一个实例复制到另一个实例时所期望的两个副本。此外，最初由 **listOne** 对象指向的动态数据已变得无法访问。参见图 14.6。

浅拷贝 将一个类对象复制到另一个类对象的操作，不复制任何被指向的数据。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_993_0.png)

图 14.6 浅拷贝（初始状态）

![](img/bd41361c8cd4e736eeb035c1237fbe0f_993_1.png)

图 14.6 执行 listOne = listTwo 后的浅拷贝

我们真正想要的是**深拷贝**操作——它不仅复制类成员，还复制被指向的数据。

深拷贝 不仅将一个类对象复制到另一个类对象，还复制任何被指向的数据的操作。

### 拷贝构造函数

正如我们刚才讨论的，当类数据成员指向动态数据时，内置赋值运算符（=）会导致浅拷贝。深拷贝与浅拷贝的问题也可能在另一种情况下出现：用另一个类对象初始化一个类对象。C++ 将初始化定义为以下含义：

- 1. 变量声明中的初始化：

```cpp
Name name1("Kenneth", "Charles", "Smith"); Name name2 = name1;
```

- 2. 将实参的副本传递给形参（即按值传递）

- 3. 将对象作为函数的返回值：

```cpp
return someObject;
```

默认情况下，C++ 使用浅拷贝语义执行此类初始化。换句话说，新创建的类对象是通过旧对象的逐成员复制来初始化的，而不考虑类成员可能指向的任何数据。name1 和 name2 都指向同三个字符串；它们各自并不指向字符串的独立副本。

为处理这种情况，C++ 支持一种称为拷贝构造函数的特殊构造函数。在类声明中，其原型采用以下形式：

```cpp
class SomeClass
{
public:
...
...
SomeClass(const SomeClass& someObject); // Copy-constructor
...
...
};
```

请注意，函数原型没有使用任何特殊词汇来暗示这是一个拷贝构造函数。你只需识别符号模式：类名后跟参数列表，其中包含一个自身类型的 const 引用参数：
const SomeClass&

编写拷贝构造函数比编写析构函数更具挑战性。在探讨此任务之前，我们必须强调：每当提供析构函数时，也必须提供拷贝构造函数的重要性。假设 List 没有拷贝构造函数，并且假设客户端使用按值传递的方式将一个类对象传递给函数。（请记住，按值传递实参会将实参值的副本发送给函数。）在函数内部，形参被初始化为调用者类对象的副本，包括调用者指向列表的私有外部指针的值。此时，实参和形参都指向同一个动态链表。当客户端函数返回时，类析构函数会为形参调用，销毁链表的唯一副本。从函数返回后，调用者的链表就消失了！

通过提供拷贝构造函数，我们确保在发生按值传递时，实参到形参会进行深拷贝。接下来展示的拷贝构造函数实现，采用了一种常用算法来创建另一个链表的副本：我们设置新列表的外部指针并复制第一个节点。然后我们使用 While 循环遍历原始列表，复制每个节点并将副本链接到新列表中。

