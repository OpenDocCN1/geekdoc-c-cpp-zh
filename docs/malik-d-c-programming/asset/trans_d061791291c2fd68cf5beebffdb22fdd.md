

## 队列

第 17 章详细讨论了数据结构队列。因为队列是一种重要的数据结构，STL 提供了一个类来在程序中实现队列。定义队列的类名为 `queue`，包含 `class queue` 定义的头文件名为 `queue`。表 21-20 定义了队列容器类支持的各种操作。

### 表 21-20 队列对象上的各种操作

| 操作 | 描述 |
| :--- | :--- |
| size | 返回队列中元素的实际数量。 |
| empty | 如果队列为空，则返回 `true`；否则返回 `false`。 |
| push(item) | 将 `item` 的副本插入队列。 |
| front | 返回队列中的下一个（即第一个）元素，但不从队列中删除该元素。此操作实现为值返回函数。 |
| back | 返回队列中的最后一个元素，但不从队列中删除该元素。此操作实现为值返回函数。 |
| pop | 删除队列中的下一个元素。 |

除了 size、empty、push、front、back 和 pop 操作之外，队列容器类还提供关系运算符来比较两个队列。例如，可以使用关系运算符 == 来确定两个队列是否相同。

示例 21-11 中的程序说明了如何使用队列容器类。

```cpp
#include <iostream>
#include <queue>
using namespace std;
int main()
{
    queue<int> intQueue; //Line 1
    intQueue.push(26); //Line 2
    intQueue.push(18); //Line 3
    intQueue.push(50);       //Line 4
    intQueue.push(33);       //Line 5
    cout << "Line 6: The front element of intQueue: "
         << intQueue.front() << endl;   //Line 6
    cout << "Line 7: The last element of intQueue: "
         << intQueue.back() << endl;    //Line 7
    intQueue.pop();          //Line 8
    cout << "Line 9: After the pop operation, "
         << "the front element of intQueue: "
         << intQueue.front() << endl;   //Line 9
    cout << "Line 10: intQueue elements: "; //Line 10
    while (!intQueue.empty())
    {
        cout << intQueue.front() << " "; //Line 12
        intQueue.pop();                  //Line 13
    }
    cout << endl;            //Line 14
    return 0;
}
```

### 示例运行：

Line 6: intQueue 的队首元素: 26
Line 7: intQueue 的最后一个元素: 33
Line 9: pop 操作之后，intQueue 的队首元素: 18
Line 10: intQueue 元素: 18 50 33

前面的输出不言自明。详细内容留作练习。

## 容器、关联头文件和迭代器支持

前面的各节讨论了各种类型的容器。请回顾，每个容器都是一个类。实现特定容器的类的定义包含在头文件中。表 21-21 描述了容器、其关联头文件以及容器支持的迭代器类型。

### 表 21-21 容器、其关联头文件以及每个容器支持的迭代器类型

| 序列式容器 | 关联头文件 | 迭代器支持类型 |
|---|---|---|
| vector | <vector> | 随机访问 |
| deque | <deque> | 随机访问 |
| list | <list> | 双向 |
| 关联式容器 | 关联头文件 | 迭代器支持类型 |
| map | <map> | 双向 |
| multimap | <map> | 双向 |
| set | <set> | 双向 |
| multiset | <set> | 双向 |
| 适配器 | 关联头文件 | 迭代器支持类型 |
| stack | <stack> | 无迭代器支持 |
| queue | <queue> | 无迭代器支持 |
| priority queue | <queue> | 无迭代器支持 |

## 算法

可以为容器定义多种操作。有些操作非常特定于某个容器，因此作为容器定义的一部分提供（即作为实现该容器的类的成员函数）。然而，几种操作——例如 find、sort 和 merge——对所有容器都是通用的。这些操作作为泛型算法提供，可以应用于所有容器，也可以应用于内置数组类型。这些算法通过迭代器对绑定到特定容器。

泛型算法包含在头文件 `algorithm` 中。本节描述了其中几种算法，并展示了如何在程序中使用它们。因为算法是借助函数实现的，在本节中，函数和算法这两个术语意思相同。

## STL 算法分类

在前面的章节中，你对序列式容器应用了各种操作，例如 `clear`、`sort`、`merge` 等等。但是，那些算法在特定类的成员方面与特定容器绑定。所有这些以及其他一些算法也以更通用的形式提供，称为**泛型算法**，可以在各种情况下应用。本节讨论了其中一些泛型算法。

STL 包含仅查看容器元素并移动容器元素的算法。它还具有可以执行特定计算的算法，例如查找数值容器中元素的总和。此外，STL 还包含用于基本集合论操作的算法，例如集合并集和交集。你已经遇到过一些泛型算法，例如 copy 算法。该算法将给定元素范围中的元素复制到另一个位置，例如另一个容器或屏幕。STL 中的算法可分为以下几类：

- 不修改算法
- 修改算法
- 数值算法
- 堆算法

接下来的四个部分描述了这些算法。大多数泛型算法包含在头文件 `algorithm` 中。某些算法，例如数值算法，包含在头文件 `numeric` 中。

### 非修改算法

非修改算法不修改容器的元素；它们只是检查元素。表 21-22 列出了非修改算法。

### 表 21-22 非修改算法

| adjacent_find | find_end | max |
|---|---|---|
| binary_search | find_first_of | max_element |
| count | find_if | min |
| count_if | for_each | min_element |
| equal | includes | search |
| equal_range | lower_bound | search_n |
| find | mismatch | upper_bound |

### 修改算法

顾名思义，修改算法通过重新排列、删除或更改元素的值来修改容器的元素。表 21-23 列出了修改算法。

### 表 21-23 修改算法

| copy | prev_permutation | rotate_copy |
| :--- | :--- | :--- |
| copy_backward | random_shuffle | set_difference |
| fill | remove | set_intersection |
| fill_n | remove_copy | set_symmetric_difference |
| generate | remove_copy_if | set_union |
| generate_n | remove_if | sort |
| inplace_merge | replace | stable_partition |
| iter_swap | replace_copy | stable_sort |
| merge | replace_copy_if | swap |
| next_permutation | replace_if | swap_ranges |
| nth_element | reverse | transform |
| partial_sort | reverse_copy | unique |
| partial_sort_copy | rotate | unique_copy |
| partition | | |

改变元素顺序而非其值的修改算法也称为变异算法。例如，next_permutation、partition、prev_permutation、random_shuffle、reverse、reverse_copy、rotate、rotate_copy 和 stable_partition 是变异算法。

### 数值算法

数值算法旨在对容器元素执行数值计算。表 21-24 列出了这些算法。

### 表 21-24 数值算法

| accumulate | inner_product |
| :--- | :--- |
| adjacent_difference | partial_sum |

### 堆算法

一种特殊的排序算法，称为堆排序算法，用于对存储在数组中的数据进行排序。在堆排序算法中，包含数据的数组被视为二叉树。因此，堆是一种表示为数组的二叉树。在堆中，第一个元素是最大元素，第 i 个位置的元素（如果存在）大于位置 2i 和 2i + 1 处的元素（如果存在）。在堆排序算法中，首先将包含数据的数组转换为堆，然后使用一种特殊的排序算法对数组进行排序。表 21-25 列出了堆排序算法所需的基本算法。

### 表 21-25 堆算法

| make_heap | push_heap |
| :--- | :--- |
| pop_heap | sort_heap |

本章后面将解释大多数 STL 算法。在大多数情况下，会给出这些算法的函数原型，并简要说明每个算法的作用。然后，你将学习如何借助 C++ 程序使用这些算法。STL 算法非常强大，能够实现惊人的结果。此外，它们被设计得通用，也就是说，除了使用自然操作来操作容器外，它们还允许用户指定操作条件。例如，自然排序顺序是升序，但用户可以指定条件以将容器按降序排序。因此，每个算法通常借助重载函数来实现。在开始描述这些算法之前，我们先讨论函数对象，它们允许用户指定操作条件。

### 函数对象

为了使泛型算法灵活，STL 通常使用函数重载机制提供两种形式的算法。算法的第一种形式使用自然操作来实现此目标。在第二种形式中，用户可以指定算法处理元素的条件。例如，算法 adjacent_find 搜索容器并返回前两个相等元素的位置。在此算法的第二种形式中，我们可以指定条件（例如，小于）来查找前两个元素，使得第二个元素小于第一个元素。

