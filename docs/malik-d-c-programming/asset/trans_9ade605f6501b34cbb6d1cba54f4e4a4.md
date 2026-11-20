

## 表 18-10 长度为 n 的列表快速排序算法分析

| | 比较次数 | 交换次数 |
|---|---|---|
| 平均情况 | (1.39)nlog2 n + O(n) = O(nlog2 n) | (0.69)nlog2 n + O(n) = O(nlog2 n) |
| 最坏情况 | n^2 / 2 - n / 2 = O(n^2) | n^2 / 2 + 3n / 2 - 2 = O(n^2) |

## 归并排序：基于链表的列表

在上一节中，我们描述了快速排序算法，并指出快速排序的平均情况行为是 O(nlog2n)。然而，快速排序的最坏情况行为是 O(n^2)。本节描述的排序算法的行为始终是 O(nlog2n)。

与快速排序算法类似，归并排序算法也使用分治技术对列表进行排序。归并排序算法也将列表分区为两个子列表，对子列表进行排序，然后将排序后的子列表合并为一个排序列表。本节描述了基于链表的列表的归并排序算法。我们留给你开发基于数组的列表的归并排序算法，这可以通过使用为链表描述的技术来完成。

归并排序和快速排序算法在分区列表的方式上有所不同。如前所述，快速排序首先选择列表中的一个元素，称为基准值（pivot），然后分区列表，使得一个子列表中的元素小于基准值，另一个子列表中的元素大于或等于基准值。相比之下，归并排序将列表分为两个大小几乎相等的子列表。例如，考虑如下列表：

```
list: 35 28 18 45 62 48 30 38
```

归并排序算法将此列表分区为两个子列表，如下所示：

```
first sublist: 35 28 18 45
second sublist: 62 48 30 38
```

两个子列表使用与原始列表相同的算法（即归并排序）进行排序。假设我们已对两个子列表进行排序。也就是说，假设列表现在如下所示：

```
first sublist: 18 28 35 45
second sublist: 30 38 48 62
```

接下来，归并排序算法合并，即合并，两个排序后的子列表为一个排序列表。

## 图 18-30 归并排序算法

![](img/aa84ba351d82a9d82a66bc1df372151c_1357_0.png)

从图 18-30 可以清楚地看出，在归并排序算法中，大部分排序工作是在合并排序后的子列表时完成的。

归并排序的一般算法如下：

```
if the list is of a size greater than 1
{
    a. Divide the list into two sublists.
    b. Merge sort the first sublist.
    c. Merge sort the second sublist.
    d. Merge the first sublist and the second sublist.
}
```

如前所述，在将列表分为两个子列表（第一个子列表和第二个子列表）后，两个子列表使用归并排序算法进行排序。换句话说，我们使用递归来实现归并排序算法。

接下来，我们描述必要的算法以：

- 将列表分为两个大小几乎相等的子列表。
- 对两个子列表进行归并排序。
- 合并排序后的子列表。

### 分区

因为数据存储在链表中，所以我们不知道列表的长度。此外，链表不是随机访问数据结构。因此，要将列表分为两个子列表，我们需要找到列表的中间节点。

考虑图 18-31 中的列表。

![](img/aa84ba351d82a9d82a66bc1df372151c_1358_0.png)

## 图 18-31 未排序的链表

要找到列表的中间，我们使用两个指针（例如 middle 和 current）遍历列表。指针 middle 初始化为列表的第一个节点。因为此列表有两个以上的节点，我们将 current 初始化为第三个节点。（请记住，只有当列表有一个以上的元素时才对其进行排序，因为大小为 1 的列表已经排序。另外，如果列表只有两个节点，我们将 current 设置为 nullptr。）考虑图 18-32 所示的列表。

![](img/aa84ba351d82a9d82a66bc1df372151c_1358_1.png)

## 图 18-32 遍历列表之前的 middle 和 current

每次将 middle 前进一个节点，我们就将 current 前进一个节点。在将 current 前进一个节点后，如果 current 不是 nullptr，我们再次将 current 前进一个节点。也就是说，在大多数情况下，每次 middle 前进一个节点，current 就前进两个节点。最终，current 变为 nullptr，middle 指向第一个子列表的最后一个节点。例如，对于图 18-32 中的列表，当 current 变为 nullptr 时，middle 指向 info 为 25 的节点（参见图 18-33）。

![](img/aa84ba351d82a9d82a66bc1df372151c_1359_0.png)

## 图 18-33 遍历列表后的 middle

现在很容易将列表分为两个子列表。首先，使用 middle 的链接，我们将指针分配给 middle 之后的节点。然后，我们将 middle 的链接设置为 nullptr。图 18-34 显示了生成的子列表。

![](img/aa84ba351d82a9d82a66bc1df372151c_1359_1.png)

## 图 18-34 将列表分为两个列表后的列表

此讨论转化为以下 C++ 函数 divideList：

```
template <class Type>
void unorderedLinkedList<Type>::divideList(nodeType<Type>* first1,
    nodeType<Type>* &first2)
{
    nodeType<Type>* middle;
    nodeType<Type>* current;

    if (first1 == nullptr) //list is empty
        first2 = nullptr;
    else if (first1->link == nullptr) //list has only one node
        first2 = nullptr;
    else
    {
        middle = first1;
        current = first1->link;

        if (current != nullptr) //list has more than two nodes
            current = current->link;
        while (current != nullptr)
        {
          middle = middle->link;
          current = current->link;
          if (current != nullptr)
            current = current->link;
        } //end while
        first2 = middle->link; //first2 points to the first
        //node of the second sublist
        middle->link = nullptr; //set the link of the last node
        //of the first sublist to nullptr
    } //end else
} //end divideList
```

既然我们知道如何将列表分为两个大小几乎相等的子列表，接下来我们专注于合并排序后的子列表。请记住，在归并排序中，大部分排序工作是在合并排序后的子列表时完成的。

### 合并

一旦子列表排序完成，归并排序算法的下一步就是合并排序后的子列表。通过比较子列表的元素，然后调整较小 info 节点的指针，将排序后的子列表合并为一个排序列表。让我们在图 18-35 所示的子列表上说明此过程。假设 first1 指向第一个子列表的第一个节点，first2 指向第二个子列表的第一个节点。

![](img/aa84ba351d82a9d82a66bc1df372151c_1360_0.png)

## 图 18-35 合并前的子列表

我们首先比较每个子列表第一个节点的 info，以确定合并列表的第一个节点。我们将 newHead 设置为指向合并列表的第一个节点。我们还使用指针 lastMerged 来跟踪合并列表的最后一个节点。较小节点的子列表的第一个节点的指针随后前进到该子列表的下一个节点。图 18-36 显示了在设置 newHead 和 lastMerged 并前进 first1 后图 18-35 的子列表。

![](img/aa84ba351d82a9d82a66bc1df372151c_1361_0.png)

## 图 18-36 设置 newHead 和 lastMerged 并前进 first1 后的子列表

在图 18-36 中，first1 指向第一个子列表中尚未与第二个子列表合并的第一个节点。因此，我们再次比较 first1 和 first2 所指向的节点，并调整较小节点和合并列表最后一个节点的链接，以将较小节点移动到合并列表的末尾。对于图 18-36 所示的子列表，在调整必要的链接后，我们得到图 18-37。

![](img/aa84ba351d82a9d82a66bc1df372151c_1361_1.png)

## 图 18-37 将 info 为 20 的节点放在合并列表末尾后的合并列表

我们继续此过程处理两个子列表的其余元素。每次将节点移动到合并列表时，我们将 first1 或 first2 前进到下一个节点。最终，first1 或 first2 变为 nullptr。如果 first1 变为 nullptr，则第一个子列表首先耗尽，因此我们将第二个子列表的剩余节点附加到部分合并列表的末尾。如果 first2 变为 nullptr，则第二个子列表首先耗尽，因此我们将第一个子列表的剩余节点附加到部分合并列表的末尾。

根据此讨论，我们现在可以编写 C++ 函数 mergeList 来合并两个排序后的子列表。子列表的第一个节点的指针作为参数传递给函数 mergeList。

```
template <class Type>
nodeType<Type>* unorderedLinkedList<Type>::
mergeList(nodeType<Type>* first1,
          nodeType<Type>* first2)
```

