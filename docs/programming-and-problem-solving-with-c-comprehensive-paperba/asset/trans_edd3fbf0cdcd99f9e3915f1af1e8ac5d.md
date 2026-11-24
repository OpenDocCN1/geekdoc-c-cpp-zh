

总之，当对象指向自由存储上的动态数据时，赋值和初始化的默认操作可能很危险。¹ 逐成员赋值和初始化只会复制指针，而不会复制被指向的数据。如果一个类分配和释放动态数据，它几乎肯定需要以下成员函数组合，以确保动态数据的深拷贝：

```
class SomeClass
{
public:
   .
   .
   .
   SomeClass( . . . );
   // Constructor

   SomeClass(const SomeClass& anotherObject);
   // Copy constructor, for deep copying in initializations

   ~SomeClass();
   // Destructor, to clean up the free store

private:
   .
   .
   .
};
```

- 14.5.1 如果要复制结构体或类中所有被指向的数据，应该使用深拷贝还是浅拷贝？（第 746 页）
- 14.5.2 C++ 定义初始化的两种方式是变量声明中的初始化和按值传递参数。C++ 定义初始化的第三种方式是什么？（第 748–749 页）
- 14.5.3 每个操作动态数据的类都应该有构造函数、析构函数以及哪个其他成员函数？（第 746 页）
- 14.5.4 什么是拷贝构造函数？（第 748 页）

## 14.6 排序链表

正如我们在基于数组的列表实现中所见，未排序列表和排序列表之间仅有的不同操作是插入操作和删除操作。链式实现也是如此。

要将一个组件插入排序列表中的正确位置，我们必须遍历节点，直到找到组件所属的位置。因为 `SortedList` 类按升序保存组件，我们可以通过找到包含大于待插入值的节点来识别组件所属的位置。我们的新节点应直接插入到该值所在节点之前；因此，我们必须跟踪当前节点的前一个节点，以便插入新节点。我们使用指针 prevPtr 指向这个前一个节点，就像在删除操作中所做的那样。

特殊情况有哪些？当列表为空时，待插入值小于第一个值；当待插入值大于最后一个值时也是如此。在进入循环之前，让我们先检查列表是否为空。循环退出时，有两种情况：如果当前指针为 NULL，则节点插入到末尾；否则，节点插入到尾随指针和当前指针之间。这种方法导致了以下算法：

### 插入 (in: item)

```
Set newNodePtr to new NodeType
Set newNodePtr->component to item

IF dataPtr is NULL    // Empty list
    Set newNodePtr->link to NULL
    Set dataPtr to newNodePtr
    Set lastPtr to newNodePtr
ELSE
    Set currPtr to dataPtr
    Set prevPtr to NULL
    WHILE currPtr != NULL AND currPtr->component < item
        Set prevPtr to currPtr
        Set currPtr to currPtr->link
    Set newNodePtr->link to currPtr

    IF prevPtr == NULL    // Insert as first node
        dataPtr = newNodePtr
    ELSE
        Set prevPtr->link to newNodePtr
    IF currPtr == NULL    // Insert as last node
        Set lastPtr to newNodePtr
```

以下函数实现了我们的算法，并包含了这些更改：

```
void SortedList::Insert( ItemType item )
// Post: New node containing item is in its proper place and
//   component members of list nodes are in ascending order
//
{
NodePtr currPtr;    // Moving pointer
NodePtr prevPtr;    // Trailing pointer
NodePtr newNodePtr; // Pointer to new node

newNodePtr = new NodeType;
newNodePtr->component = item;

if (dataPtr == NULL) // Empty list
{
    newNodePtr->link = NULL;
    dataPtr = newNodePtr;
    lastPtr = newNodePtr;
}
else
{ // Find previous insertion point
  currPtr = dataPtr;
  prevPtr = NULL;
  while (currPtr != NULL && currPtr->component < item)
  {
    prevPtr = currPtr;
    currPtr = currPtr->link;
  }

  // Insert new node
  newNodePtr->link = currPtr;
  if (prevPtr == NULL) // Insert as first?
    dataPtr = newNodePtr;
  else
  {
    prevPtr->link = newNodePtr;
    if (currPtr == NULL) // Insert as last?
      lastPtr = newNodePtr;
  }
  length++;
}
```

让我们针对三种情况逐一分析这段代码：在开头插入（item 为 20）、在中间插入（item 为 60）以及在末尾插入（item 为 100）。每次插入都从以下列表开始：

![](img/072322c3be4443731901ac3fb2a79d1a_779_0.png)

下一个图显示了初始化后的状态。唯一改变的是 newNodePtr 的 component 字段中的值。

![](img/072322c3be4443731901ac3fb2a79d1a_779_1.png)

### 插入(20)

```
newNodePtr = new NodeType;
newNodePtr->component = item;
if (dataPtr == NULL)
else
  currPtr = dataPtr;
  prevPtr = NULL;
while (currPtr != NULL &&
   currPtr->component < item)
  newNodePtr->link = currPtr;
if (prevPtr == NULL)
  dataPtr = newNodePtr;
```

这两条语句创建并初始化新节点。

列表不为空。

设置遍历。

因为 20 小于 30，表达式为假，不进入循环体。

*newNodePtr 的 link 成员现在指向 *currPtr。

因为 prevPtr 是 NULL，执行 then 子句，20 被插入到列表前面。

![](img/072322c3be4443731901ac3fb2a79d1a_780_0.png)

### 插入(60) (继续循环)

```
while (currPtr != NULL &&
   currPtr->component < item)
  prevPtr = currPtr;
  currPtr = currPtr->link;
```

因为 30 小于 60，该表达式为真，循环体重复执行。
指针变量前进。

![](img/072322c3be4443731901ac3fb2a79d1a_780_1.png)

```
while (currPtr != NULL &&
   currPtr->component < item)
   prevPtr = currPtr;
   currPtr = currPtr->link;
```

因为 50 小于 60，表达式为真，循环体重复执行。指针变量前进。

![](img/072322c3be4443731901ac3fb2a79d1a_781_0.png)

```
while (currPtr != NULL &&
   currPtr->component < item)
   prevPtr = currPtr;
   currPtr = currPtr->link;
```

因为 90 不小于 60，表达式为假，循环体不重复执行。

```
newNodePtr->link = currPtr;
```

*newNodePtr 的 link 成员现在指向 *currPtr。

![](img/072322c3be4443731901ac3fb2a79d1a_781_1.png)

```
if (prevPtr == NULL)
   prevPtr->link = newNodePtr;
if (currPtr == NULL)
```

因为节点不是作为第一个组件插入，所以执行 else 子句。因为节点不是作为最后一个组件插入，不再采取进一步操作。

![](img/072322c3be4443731901ac3fb2a79d1a_781_2.png)

### 插入(100)

我们不重复搜索的第一部分，而是从 prevPtr 指向 component 为 50 的节点、currPtr 指向 component 为 90 的节点处继续演练。

```
while (currPtr != NULL &&
currPtr->component < item)
prevPtr = currPtr;
currPtr = currPtr->link;
```

因为 90 小于 100，该表达式为真，循环体重复执行。指针变量前进。

![](img/072322c3be4443731901ac3fb2a79d1a_782_0.png)

```
while (currPtr != NULL &&
currPtr->component < item)
newNodePtr->link = currPtr;
```

因为 currPtr 等于 NULL，表达式为假，循环体不重复执行。NULL 被复制到 *newNodePtr 的 link 成员中。

```
if (prevPtr == NULL)
prevPtr->link = newNodePtr;
if (currPtr == NULL)
lastPtr = newNodePtr;
```

因为节点不是作为第一个组件插入，所以执行 else 子句。节点插入到末尾，因此更新 lastPtr。

![](img/072322c3be4443731901ac3fb2a79d1a_782_1.png)

## 从链表中删除

要从链表中删除现有节点，我们必须遍历节点，直到找到要删除的节点。事实上，为无序列表编写的函数在这里也完全适用。但是，当我们传递一个大于要删除的值的值时，可以确定该项不存在。因此，While 表达式需要一个额外的测试（我们将以阴影形式显示）。

