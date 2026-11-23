

return INT_MIN;

if (HeapSize(&heap->maxHeap) == HeapSize(&heap->minHeap))
    return (HeapTop(&heap->maxHeap) + HeapTop(&heap->minHeap)) / 2;
else if (HeapSize(&heap->maxHeap) > HeapSize(&heap->minHeap))
    return HeapTop(&heap->maxHeap);
else
    return HeapTop(&heap->minHeap);
}

int main()
{
    int arr[] = { 1, 9, 2, 8, 3, 7, 4, 6, 5, 1, 9, 2, 8, 3, 7, 4, 6, 5, 10, 10 };
    MedianHeap heap;
    MedianHeapInit(&heap);
    for (int i = 0; i < 20; i++)
    {
        MedianHeapInsert(&heap, arr[i]);
        printf("Median after insertion of %d is %d \n", arr[i],
        getMedian(&heap));
    }
    return 0;
}

## Is Min Heap

给定一个数组，判断它是否为最小二叉堆

## Example 11.8:

```
int IsMinHeap(int arr[], int size)
{
    for (int i = 0; i <= (size - 2) / 2; i++)
    {
        if (2 * i + 1 < size)
        {
            if (arr[i] > arr[2 * i + 1])
                return 0;
        }
        if (2 * i + 2 < size)
        {
            if (arr[i] > arr[2 * i + 2])
                return 0;
        }
    }
    return 1;
}
```

## Is Max Heap

给定一个数组，判断它是否为最大二叉堆

## Example 11.9:

```
int IsMaxHeap(int arr[], int size)
{
    for (int i = 0; i <= (size - 2) / 2; i++)
    {
        if (2 * i + 1 < size)
        {
            if (arr[i] < arr[2 * i + 1])
                return 0;
        }
        if (2 * i + 2 < size)
        {
            if (arr[i] < arr[2 * i + 2])
                return 0;
        }
    }
    return 1;
}
```

## Traversal in Heap

堆不是为遍历查找某个元素而设计的，它们是为了快速获取最小或最大元素而设计的。如果你想遍历堆，只需按顺序遍历数组即可。这种遍历是层序遍历。这种遍历的时间复杂度为线性。

## Deleting Arbitrary element from Min Heap

堆不是为删除任意元素而设计的，但如果你想这样做。在堆数组中通过线性查找找到该元素。用堆末尾存储的值替换它。将堆的大小减一。将新插入的值与其父节点比较。如果其值小于父节点值，则上浮。否则，如果其值大于其左右子节点，则下沉。时间复杂度为 O(logn)

## Deleting Kth element from Min Heap

堆不是为删除任意元素而设计的，但如果你想这样做。用堆末尾存储的值替换第 k 个值。将堆的大小减一。将新插入的值与其父节点比较。如果其值小于父节点值，则上浮。否则，如果其值大于其左右子节点，则下沉。时间复杂度为 O(logn)

## Print value in Range in Min Heap

线性遍历堆并打印给定范围内的值。

## Exercise

- 1. 在最小堆中查找最小项的最坏情况运行时间复杂度是多少？
- 2. 在最小堆中查找最大值。
  - 提示：在完整数组中进行常规搜索。还有一个优化，你可以从数组中间索引 N/2 开始搜索
- 3. 在最小堆中查找最大项的最坏情况时间复杂度是多少？
- 4. 在最小堆中 deleteMin 的最坏情况时间复杂度是多少？
- 5. 通过插入构建堆的最坏情况时间复杂度是多少？
- 6. 堆是满二叉树还是完全二叉树？
- 7. 使用堆排序对 N 个元素的数组进行排序的最坏情况运行时间复杂度是多少？
- 8. 给定一组数字：1, 2, 3, 4, 5, 6, 7, 8, 9
  - a. 通过逐个插入上述数字绘制一个二叉最小堆
  - b. 同时绘制在此堆上调用 Dequeue() 后形成的树
- 9. 给定一组数字：1, 2, 3, 4, 5, 6, 7, 8, 9
  - a. 通过逐个插入上述数字绘制一个二叉最大堆
  - b. 同时绘制在此堆上调用 Dequeue() 后形成的树
- 10. 给定一组数字：3, 9, 5, 4, 8, 1, 5, 2, 7, 6。通过调用 CreateHeap 函数构建一个最小堆。
- 11. 显示在此堆上调用 deleteMin() 后的结果数组
- 12. 给定数组：[3, 9, 5, 4, 8, 1, 5, 2, 7, 6]。对此应用 heapify 以构建最小堆，并将元素按降序排序？
- 13. 在堆排序中，一旦根元素被放置在其最终位置，重新堆化结构以便进行下一次删除需要多长时间？换句话说，从大小为 N 的堆中删除单个元素的时间复杂度是多少？
- 14. 你认为堆排序的总体时间复杂度是多少？你有什么理由这样认为？

## CHAPTER 12: HASH-TABLE

## Introduction

在上一章中，我们探讨了各种搜索技术。考虑在数组中搜索一个值的问题。如果数组未排序，我们别无选择，只能逐个检查每个元素，因此搜索时间复杂度为 O(n)。如果数组已排序，我们可以使用二分查找在 O(logn) 对数时间内搜索我们要查找的值。

如果我们有一个函数可以告诉我们要查找的值在数组中的位置/索引，那会怎样？我们可以直接进入该位置，并在 O(1) 常数时间内判断我们要搜索的对象是否存在。这样的函数称为哈希函数。

在现实生活中，当一封信交给邮递员时，通过查看信上的地址，邮递员精确地知道这封信需要送到哪个房子。他不会挨家挨户地询问某个人。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_438_0.png)

使用哈希函数存储对象的过程如下：

- 1. 创建一个大小为 M 的数组来存储对象，该数组称为哈希表。
- 2. 通过将对象传递给哈希函数来查找对象的哈希码。
- 3. 对哈希码取哈希表大小的模，以获取对象将被存储的表索引。
- 4. 最后将这些对象存储在指定索引中。

使用哈希函数在哈希表中搜索对象的过程如下：

- 1. 通过将我们要搜索的对象传递给哈希函数来查找其哈希码。
- 2. 对哈希码取哈希表大小的模，以获取对象存储的表索引。
- 3. 最后，从指定索引中检索对象。

## Hash-Table

哈希表是一种将键映射到值的数据结构。哈希表的每个位置称为一个槽。哈希表使用哈希函数来计算槽数组的索引。当实际存储的键数相对于可能的键数较少时，我们使用哈希表。

## Hash-Table Abstract Data Type (ADT)

- 哈希表 ADT 包含以下函数：
  - 1. Insert(x)，将对象 x 添加到数据集中。
  - 2. Delete(x)，从数据集中删除对象 x。
  - 3. Search(x)，在数据集中搜索对象 x。

## Hash Function

哈希函数是一个函数，为给定对象生成表中的索引。

理想的哈希函数应该为每个对象生成唯一索引，这被称为完美哈希函数。

## Example 12.1: Most simple hash function

```
unsigned int Hash(int key, int tableSize)//division method
{
    unsigned int hashValue = 0;
    hashValue = key;
    return hashValue % tableSize;
}
```

有许多哈希函数，但这是它至少应该做的。将添加各种哈希生成逻辑到此函数中以生成更好的哈希。

## Properties of good hash function:

- 1. 它应该提供哈希值的均匀分布。非均匀分布会增加冲突数量和解决冲突的成本。
- 2. 选择一个可以快速计算并返回哈希表范围内值的哈希函数。
- 3. 选择一个具有良好冲突解决算法的哈希函数，可用于在发生冲突时计算替代索引。
- 4. 选择一个使用键中提供的必要信息的哈希函数。
- 5. 对于给定的一组键，它应该具有较高的负载因子。

## Load Factor

负载因子 = 哈希表中的元素数量 / 哈希表大小

基于上述定义，负载因子告诉哈希函数是否均匀分布键。因此，它有助于确定哈希函数的效率。当我们想要扩展或重新哈希现有哈希表条目时，它也充当决策参数。

## Collisions

当哈希函数为两个或多个不同对象生成相同索引时，该问题称为冲突。理想情况下，哈希函数应为每个键返回唯一地址，但实际上这是不可能的。

## Collision Resolution Techniques

在对大量对象进行哈希时，哈希冲突在实际上是不可避免的。用于在哈希表中查找替代位置的技术称为冲突解决。有许多冲突解决技术来处理哈希中的冲突。

最常见和广泛使用的技术是：

- Open addressing
- Separate chaining

