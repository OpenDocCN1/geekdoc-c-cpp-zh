

此算法可以直接编码为以下函数：

```
void RevPrint(NodePtr listPtr)
// Pre:  listPtr points to a list node or is NULL
// Post: If listPtr is not NULL, all nodes after listPtr have
//       been printed followed by the contents of listPtr;
//       else no action has been taken.
{
   if (listPtr != NULL)
   {
      RevPrint(listPtr->link);   // Recursive call
      cout << listPtr->component << endl;
   } // Empty else-clause is the base case
}
```

此算法似乎足够复杂，值得进行代码走查。我们使用以下列表：

![](img/072322c3be4443731901ac3fb2a79d1a_1005_0.png)

- 调用 1：listPtr 指向包含 45 的节点且不为 NULL。此调用的执行将暂停，直到参数为 listPtr->link 的递归调用完成。
- 调用 2：listPtr 指向包含 78 的节点且不为 NULL。此调用的执行将暂停，直到参数为 listPtr->link 的递归调用完成。
- 调用 3：listPtr 指向包含 1066 的节点且不为 NULL。此调用的执行将暂停，直到参数为 listPtr->link 的递归调用完成。
- 调用 4：listPtr 指向包含 1492 的节点且不为 NULL。此调用的执行将暂停，直到参数为 listPtr->link 的递归调用完成。
- 调用 5：listPtr 为 NULL。此调用执行完毕。控制返回到前一个调用。
- 调用 4：打印 listPtr->component（即 1492）。此调用执行完毕。控制返回到前一个调用。
- 调用 3：打印 listPtr->component（即 1066）。此调用执行完毕。控制返回到前一个调用。
- 调用 2：打印 listPtr->component（即 78）。此调用执行完毕。控制返回到前一个调用。
- 调用 1：打印 listPtr->component（即 45）。此调用执行完毕。因为这是非递归调用，执行继续于 RevPrint(listPtr) 后面的语句。

图 18.5 展示了 RevPrint 函数的执行过程。参数是指针（内存地址），因此我们使用 --> 45 表示指向 component 为 45 的节点的指针。

![](img/072322c3be4443731901ac3fb2a79d1a_1006_0.png)

### 图 18.5 RevPrint 的执行

## 复制动态链表

使用链表时，我们有时需要创建链表的副本（有时称为 *克隆*）。例如，在第 14 章中，我们为 `List` 类编写了一个拷贝构造函数。这个拷贝构造函数创建一个新的类对象，它是另一个类对象的副本，包括其动态链表。

假设我们想要编写一个带返回值的函数，它接收指向链表的外部指针（`ListPtr`），对链表进行克隆，并将新链表的外部指针作为函数值返回。对该函数的典型调用如下：

```
NodePtr listPtr;
NodePtr newListPtr;
.
.
.
newListPtr = PtrToCopy(listPtr);
```

使用迭代复制链表相当复杂。以下算法基本上与 `List` 拷贝构造函数中使用的算法相同。

```
PtrToCopy (in: listPtr) // Iterative algorithm
Out: Function value

If listPtr is NULL
    Return NULL

// Copy first node
Set fromPtr = listPtr
Set copyPtr = new NodeType
Set copyPtr->component = fromPtr->component

// Copy remaining nodes
Set toPtr = copyPtr
Set fromPtr = fromPtr->link
WHILE fromPtr is not NULL
    Set toPtr->link = new NodeType
    Set toPtr = toPtr->link
    Set toPtr->component = fromPtr->component
    Set fromPtr = fromPtr->link

Set toPtr->link = NULL
Return copyPtr
```

递归解决这个问题的方法简单得多，但它要求我们以递归的方式思考。要复制原始列表的第一个节点，我们可以分配一个新的动态节点，并将原始列表中的 component 值复制到新节点。但是，我们暂时无法填充新节点的 link 成员：我们必须等到复制完第二个节点，才能将其地址存储到第一个节点的 link 成员中。同样，第二个节点的复制也要等到第三个节点复制完成后才能结束。最终，我们复制原始列表的最后一个节点，并将复制节点的 link 成员设置为 NULL。此时，最后一个节点将其自身地址返回给倒数第二个节点，倒数第二个节点将该地址存储到其 link 成员中。倒数第二个节点将其自身地址返回给前一个节点，依此类推。当第一个节点将其地址返回给第一个（非递归）调用时，过程完成，从而得到指向新链表的外部指针。

```
PtrToCopy (in: fromPtr) // Recursive algorithm
Out: Function value

If fromPtr is NULL
    Return NULL
ELSE
    Set toPtr = new NodeType
    Set toPtr->component = fromPtr->component
    Set toPtr->link = PtrToCopy(fromPtr->link)
    Return toPtr
```

与汉诺塔问题的解法类似，这个方案看起来过于简单——但它就是完整的算法。因为传递给每个递归调用的参数是 fromPtr->link，原始列表中剩余的节点数会随每次调用而减少。基础情况发生在指向原始列表的指针变为 NULL 时。以下是实现此算法的 C++ 函数。

```
NodePtr PtrToCopy(NodePtr fromPtr)
// Pre: fromPtr points to a list node or NULL
// Post: If fromPtr is not NULL, a copy of the entire sublist
//       starting with *fromPtr is on the free store and
//       function value is the pointer to front of this sublist
//       else
//       Return value is NULL

{
   NodePtr toPtr;      // Pointer to newly created node

   if (fromPtr == NULL)
      return NULL;     // Base case
   else
   {                   // Recursive case
      toPtr = new NodeType;
      toPtr->component = fromPtr->component;
      toPtr->link = PtrToCopy(fromPtr->link);
      return toPtr;
   }
}
```

让我们对以下函数调用进行代码走查：

```
newListPtr = PtrToCopy(listPtr);
```

使用以下列表：

![](img/072322c3be4443731901ac3fb2a79d1a_1008_0.png)

- 调用 1：fromPtr 指向包含 49 的节点且不为 NULL。分配一个新节点，并将其 component 值设置为 49。

![](img/072322c3be4443731901ac3fb2a79d1a_1008_1.png)

此调用的执行将暂停，直到参数为 fromPtr->link 的递归调用完成。

- 调用 2：fromPtr 指向包含 50 的节点且不为 NULL。分配一个新节点，并将其 component 值设置为 50。

![](img/072322c3be4443731901ac3fb2a79d1a_1009_0.png)

此调用的执行将暂停，直到参数为 fromPtr->link 的递归调用完成。

- 调用 3：fromPtr 指向包含 58 的节点且不为 NULL。分配一个新节点，并将其 component 值设置为 58。

![](img/072322c3be4443731901ac3fb2a79d1a_1009_1.png)

此调用的执行将暂停，直到参数为 fromPtr->link 的递归调用完成。

- 调用 4：fromPtr 为 NULL。列表保持不变。

![](img/072322c3be4443731901ac3fb2a79d1a_1009_2.png)

此调用执行完毕。NULL 作为函数值返回给前一个调用。

- 调用 3：此调用执行恢复，将返回的函数值（NULL）赋给 toPtr->link。

![](img/072322c3be4443731901ac3fb2a79d1a_1009_3.png)

此调用执行完毕。toPtr 的值返回给前一个调用。

- 调用 2：此调用执行恢复，将返回的函数值（第三个节点的地址）赋给 toPtr->link。

![](img/072322c3be4443731901ac3fb2a79d1a_1010_0.png)

此调用执行完毕。toPtr 的值返回给前一个调用。

- 调用 1：此调用执行恢复，将返回的函数值（第二个节点的地址）赋给 toPtr->link。

![](img/072322c3be4443731901ac3fb2a79d1a_1010_1.png)

此调用执行完毕。因为这是非递归调用，toPtr 的值返回给包含原始调用的赋值语句。变量 newListPtr 现在指向原始列表的副本。

快速检查 18.5.1 在编写一个以逆序输出链表中值的递归算法时，你会使用什么作为基础情况？一般情况是什么？（第 977–978 页）

## 18.6 递归还是迭代？

递归和迭代是程序中表达重复的两种替代方式。当使用迭代控制结构时，通过将代码嵌入 While、For 或 Do-While 等循环结构来使过程重复。在递归中，通过让函数调用自身来使过程重复；使用选择语句来控制重复调用。

哪种方法更好——递归还是迭代？这个问题没有简单的答案。选择通常取决于两个问题：效率和所求解问题的性质。

从历史上看，在执行速度和内存使用方面追求效率，使得迭代优于递归。每次进行递归调用时，系统都必须为所有参数和（自动）局部变量分配栈空间。任何函数调用所涉及的开销都很耗时。在早期运行缓慢、内存容量有限的计算机上，递归算法明显——有时甚至痛苦地——比迭代版本慢。相比之下，在现代快速计算机上，递归的开销通常非常小，以至于计算时间增加几乎让用户无法察觉。因此，除非在效率至关重要的情况下，否则递归与迭代之间的选择更多取决于第二个问题——即所求解问题的性质。

