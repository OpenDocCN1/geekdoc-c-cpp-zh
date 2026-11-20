

```
{
public:
    void insertAt(int location, const elemType& insertItem);
    void insertEnd(const elemType& insertItem);
    void replaceAt(int location, const elemType& repItem);
    int seqSearch(const elemType& searchItem) const;
    void remove(const elemType& removeItem);

    void sort();
    int binSearch(const elemType& item) const;

    unorderedArrayListType(int size = 100);
    //Constructor
}
```

成员函数 binSearch 和 sort 的定义如下：

```
template <class elemType>
int unorderedArrayListType<elemType>::binSearch(const elemType& item) const
{
    return binarySearch(list, length, item);
}
```

```
template <class elemType>
void unorderedArrayListType<elemType>::sort()
{
    selectionSort(list, length);
}
```

我们留给你一个练习：编写一个程序来测试成员函数 sort 和 binSearch。

## 选择排序：基于数组的列表

第8章描述了基于数组列表的选择排序算法。然而，第8章中给出的选择排序算法仅适用于int类型的数组。在本节中，使用模板我们给出一个通用的选择排序算法。请注意，此处给出的算法与第8章中给出的略有不同。

假设list是要排序的数组，length表示长度，即list中的元素个数。如第9章所述，选择排序涉及以下步骤：

- a. 找到最小元素的位置。
- b. 将最小元素移动到未排序列表的开头。

给定列表的起始索引first和结束索引last，以下C++函数返回list[first]...list[last]中最小元素的索引：

```
template <class elemType>
int minLocation(elemType list[], int first, int last)
{
    int loc, minIndex;

    minIndex = first;
    for (loc = first + 1; loc <= last; loc++)
        if (list[loc] < list[minIndex])
            minIndex = loc;

    return minIndex;
} //end minLocation
```

给定列表中要交换的元素的位置，以下C++函数swap交换这些元素：

```
template <class elemType>
void swap(elemType list[], int first, int second)
{
    elemType temp;

    temp = list[first];
    list[first] = list[second];
    list[second] = temp;
} //end swap
```

我们现在可以完成函数selectionSort的定义：

```
template <class elemType>
void selectionSort(elemType list[], int length)
{
    int loc, minIndex;

    for (loc = 0; loc < length; loc++)
    {
        minIndex = minLocation(list, loc, length - 1);
        swap(list, loc, minIndex);
    }
} //end selectionSort
```

我们留给你一个练习：编写一个程序来测试选择排序算法。（参见本章末尾的编程练习6。）

- 1. 选择排序也可以通过选择未排序部分中最大的元素并将其移动到列表底部来实现。你可以通过修改函数`minLocation`中的`if`语句，并将适当参数传递给相应的函数和函数`swap`（当这些函数在函数`selectionSort`中被调用时），轻松实现这种形式的选择排序。

- 2. 选择排序也可以应用于链表。一般算法相同，细节留给你作为练习。参见本章末尾的编程练习7。

## 分析：选择排序

假设要使用选择排序算法对长度为n的列表L进行排序。函数swap执行三个元素赋值，并被执行n - 1次。因此，元素赋值的数量为3(n - 1) = O(n)。

关键比较由函数minLocation进行。对于长度为k的列表，函数minLocation进行k - 1次关键比较。此外，函数minLocation被执行n - 1次（由函数selectionSort）。第一次，函数minLocation找到整个列表中最小关键项的索引，因此进行n - 1次比较。第二次，函数minLocation找到长度为n - 1的子列表中最小元素的索引，因此进行n - 2次比较，依此类推。因此，关键比较的数量如下：

```
(n - 1) + (n - 2) + \cdots + 2 + 1 = \frac{(n - 1)n}{2}
= \frac{1}{2}n^2 - \frac{1}{2}n
= \frac{1}{2}n^2 + O(n)
= O(n^2).
```

因此，如果n = 1000，选择排序算法进行的关键比较次数为：

```
\frac{1}{2}(1000)^2 - \frac{1}{2}(1000) = 499500 \approx 500000.
```

请注意，选择排序算法不依赖于数据的初始排列。比较次数始终为O(n^2)，赋值次数为O(n)。一般来说，此算法仅适用于小列表，因为O(n^2)随着n的增长而迅速增加。但是，如果数据移动代价高昂而比较次数不高，那么此算法可能比其他算法更好。

## 插入排序：基于数组的列表

上一节描述并分析了选择排序算法。已显示，如果n = 1000，关键比较次数约为500,000，这相当高。本节描述了一种称为**插入排序**的排序算法，它试图改进——即减少——关键比较的次数。

插入排序算法通过将每个元素移动到列表已排序部分中的适当位置来对列表进行排序。考虑图18-11中给出的列表。

![](img/aa84ba351d82a9d82a66bc1df372151c_1343_0.png)

### 图18-11 列表

列表的长度为8。在此列表中，元素list[0]、list[1]、list[2]和list[3]按顺序排列。也就是说，list[0]...list[3]已排序（参见图18-12）。

![](img/aa84ba351d82a9d82a66bc1df372151c_1343_1.png)

### 图18-12 列表的已排序和未排序部分

接下来，我们考虑元素list[4]，即未排序列表的第一个元素。因为list[4] < list[3]，我们需要将元素list[4]移动到其适当位置。因此，元素list[4]应移动到list[2]（参见图18-13）。

![](img/aa84ba351d82a9d82a66bc1df372151c_1343_2.png)

### 图18-13 将list[4]移动到list[2]

要将list[4]移动到list[2]，首先我们将list[4]复制到temp，一个临时内存空间（参见图18-14）。

![](img/aa84ba351d82a9d82a66bc1df372151c_1344_0.png)

### 图18-14 将list[4]复制到temp

接下来，我们将list[3]复制到list[4]，然后将list[2]复制到list[3]（参见图18-15）。

![](img/aa84ba351d82a9d82a66bc1df372151c_1344_1.png)

### 图18-15 将list[3]复制到list[4]然后将list[2]复制到list[3]之前的列表

将list[3]复制到list[4]和list[2]复制到list[3]后，列表如图18-16所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_1344_2.png)

### 图18-16 将list[3]复制到list[4]然后将list[2]复制到list[3]后的列表

我们现在将temp复制到list[2]。图18-17显示了结果列表。

![](img/aa84ba351d82a9d82a66bc1df372151c_1345_0.png)

### 图18-17 将temp复制到list[2]后的列表

现在list[0]...list[4]已排序，list[5]...list[7]未排序。我们通过将未排序列表的第一个元素移动到已排序列表的适当位置，在结果列表上重复此过程。

从这次讨论中，我们看到在排序阶段，包含列表的数组被分为两个子列表：已排序和未排序。已排序子列表中的元素按顺序排列；未排序子列表中的元素将一次一个地移动到已排序子列表中的适当位置。我们使用一个索引——比如说，firstOutOfOrder——来指向未排序子列表中的第一个元素；也就是说，firstOutOfOrder给出数组未排序部分中第一个元素的索引。最初，firstOutOfOrder被初始化为1。

此讨论转化为以下伪代码算法：

```
for (firstOutOfOrder = 1; firstOutOfOrder < length; firstOutOfOrder++)
    if (list[firstOutOfOrder] is less than list[firstOutOfOrder - 1])
    {
        copy list[firstOutOfOrder] into temp
        initialize location to firstOutOfOrder
        do
        {
            a. copy list[location - 1] into list[location]
            b. decrement location by 1 to consider the next element
            of the sorted portion of the array
        } while (location > 0 && the list element at location - 1 is
        greater than temp)
    }
copy temp into list[location]

