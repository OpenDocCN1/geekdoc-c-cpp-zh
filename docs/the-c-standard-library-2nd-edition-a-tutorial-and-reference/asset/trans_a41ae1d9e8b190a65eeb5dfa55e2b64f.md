

```cpp
// algo/randomshuffle1.cpp

#include <cstdlib>
#include "algostuff.hpp"
using namespace std;

class MyRandom {
public:
    ptrdiff_t operator() (ptrdiff_t max) {
        double tmp = static_cast<double>(rand())
            / static_cast<double>(RAND_MAX);
        return static_cast<ptrdiff_t>(tmp * max);
    }
};

int main()
{
    vector<int> coll;

    INSERT_ELEMENTS(coll,1,9);
    PRINT_ELEMENTS(coll,"coll: ");

    // shuffle elements with self-written random-number generator
    MyRandom rd;
    random_shuffle (coll.begin(), coll.end(), // range
                    rd); // random-number generator
    PRINT_ELEMENTS(coll,"shuffled: ");
}
```

random() 的调用使用自定义的随机数生成器 rd()，它是辅助函数对象类 MyRandom 的一个对象，该类使用一种通常比直接调用 rand() 更好的随机数算法。4 注意，在 C++11 之前，你不能将临时对象作为随机数生成器传递：

```cpp
random_shuffle (coll.begin(), coll.end(),
                MyRandom()); // ERROR before C++11
```

程序的另一种可能但不可移植的输出如下：

- coll: 1 2 3 4 5 6 7 8 9
- shuffled: 1 8 6 2 4 9 3 7 5

有关 rand() 使用的一般性评论，请参见第 17.1.1 节，第 912 页。

4 MyRandom 生成随机数的方式在 [Stroustrup:C++] 中介绍和描述。

### 11.8.5 将元素移至前部

```cpp
ForwardIterator
partition (ForwardIterator beg, ForwardIterator end,
UnaryPredicate op)
```

```cpp
BidirectionalIterator
stable_partition (BidirectionalIterator beg, BidirectionalIterator end,
UnaryPredicate op)
```

- 这两种算法都将范围 [beg,end) 中使一元谓词为 true 的所有元素移至前部。
- 这两种算法都返回 op() 为 false 的第一个位置。
- partition() 和 stable_partition() 之间的区别在于，算法 stable_partition() 保留符合标准和不符合标准的元素的相对顺序。
- 你可以使用此算法根据排序标准将元素分成两部分。nth_element() 算法具有类似的功能。有关这些算法与 nth_element() 之间差异的讨论，请参见第 11.2.2 节，第 514 页。
- 注意，op 在函数调用期间不应更改其状态。有关详细信息，请参见第 10.1.4 节，第 483 页。
- 在 C++11 之前，partition() 要求双向迭代器而不是前向迭代器，并保证最多进行 numElems/2 次交换。
- 使用 partition_copy()（请参见第 11.8.6 节，第 594 页）将元素复制到一个目标范围中，用于满足和不满足谓词的情况（自 C++11 起可用）。
- 复杂度：
  - 对于 partition()：如果使用双向迭代器或随机访问迭代器，则为线性（最多 numElems/2 次交换和 numElems 次 op 调用）；如果迭代器仅为前向迭代器，则最多 numElems 次交换)。
  - 对于 stable_partition()：如果有足够的额外内存，则为线性（numElems 次交换和 op() 调用）；否则，为 n·log n（numElems 次 op 调用）但 numElems*log(numElems) 次交换。

以下程序演示了 partition() 和 stable_partition() 的用法及其区别：

```cpp
// algo/partition1.cpp
#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll1;
    vector<int> coll12;

    INSERT_ELEMENTS(coll1,1,9);
    INSERT_ELEMENTS(coll12,1,9);
    PRINT_ELEMENTS(coll1,"coll1: ");
    PRINT_ELEMENTS(coll12,"coll12: ");
    cout << endl;

    // move all even elements to the front
    vector<int>::iterator pos1, pos2;
    pos1 = partition(coll1.begin(), coll1.end(), // range
                     [](int elem){
                         return elem%2==0;      // criterion
                     });

    pos2 = stable_partition(coll12.begin(), coll12.end(), // range
                            [](int elem){
                                return elem%2==0;         // criterion
                            });

    // print collections and first odd element
    PRINT_ELEMENTS(coll1,"coll1: ");
    cout << "first odd element: " << *pos1 << endl;
    PRINT_ELEMENTS(coll12,"coll12: ");
    cout << "first odd element: " << *pos2 << endl;
}
```

程序的输出如下：

```cpp
coll1: 1 2 3 4 5 6 7 8 9
coll12: 1 2 3 4 5 6 7 8 9

coll1: 8 2 6 4 5 3 7 1 9
first odd element: 5
coll12: 2 4 6 8 1 3 5 7 9
first odd element: 1
```

正如本示例所示，与 partition() 不同，stable_partition() 保留偶数和奇数元素的相对顺序。

### 11.8.6 划分为两个子范围

```cpp
pair<OutputIterator1,OutputIterator2>
partition_copy (InputIterator sourceBeg, InputIterator sourceEnd, OutputIterator1 destTrueBeg, OutputIterator2 destFalseBeg, UnaryPredicate op)
```

- 根据谓词 op() 将范围 [beg,end) 中的所有元素拆分为两个子范围。
- 使一元谓词 op(elem) 为 true 的所有元素都复制到从 destTrueBeg 开始的范围中。使谓词为 false 的所有元素都复制到从 destFalseBeg 开始的范围中。
- 该算法返回目标范围中最后一个复制元素之后的位置的一对（第一个未被覆盖的元素）。
- 注意，op 在函数调用期间不应更改其状态。有关详细信息，请参见第 10.1.4 节，第 483 页。
- 此算法自 C++11 起可用。
- 如果只需要满足或不满足谓词的元素，请使用 copy_if()（请参见第 11.6.1 节，第 557 页）或 remove_copy_if()（请参见第 11.7.1 节，第 577 页）。
- 复杂度：线性（最多 numElems 次 op() 应用）。

以下程序演示了 partition_copy() 的用法：

```cpp
// algo/partitioncopy1.cpp
#include "algostuff.hpp"
using namespace std;
int main()
{
vector<int> coll = { 1, 6, 33, 7, 22, 4, 11, 33, 2, 7, 0, 42, 5 };
PRINT_ELEMENTS(coll,"coll: ");
// destination collections:
vector<int> evenColl;
vector<int> oddColl;
// copy all elements partitioned accordingly into even and odd elements
partition_copy (coll.cbegin(), coll.cend(), // source range
back_inserter(evenColl), // destination for even elements
back_inserter(oddColl), // destination for odd elements
[](int elem){
return elem%2==0; // predicate: check for even elements
});
PRINT_ELEMENTS(evenColl, "evenColl: ");
PRINT_ELEMENTS(oddColl, "oddColl: ");
}
```

程序的输出如下：

```cpp
coll: 1 6 33 7 22 4 11 33 2 7 0 42 5
evenColl: 6 22 4 2 0 42
oddColl: 1 33 7 11 33 7 5
```

## 11.9 排序算法

STL 提供了多种对范围内元素进行排序的算法。除了完全排序外，STL 还提供部分排序的变体。如果它们的结果足够，你应该优先使用它们，因为它们通常性能更好。

因为（前向）列表以及关联容器和无序容器不提供随机访问迭代器，所以你不能将这些容器（作为目标）用于排序算法。相反，你可以使用关联容器使元素自动排序。但是请注意，一次性排序所有元素通常比始终保持排序状态更快（有关详细信息，请参见第 7.12 节，第 394 页）。

### 11.9.1 排序所有元素

```cpp
void
sort (RandomAccessIterator beg, RandomAccessIterator end)

void
sort (RandomAccessIterator beg, RandomAccessIterator end, BinaryPredicate op)

void
stable_sort (RandomAccessIterator beg, RandomAccessIterator end)

void
stable_sort (RandomAccessIterator beg, RandomAccessIterator end,
             BinaryPredicate op)
```

- sort() 和 stable_sort() 的第一种形式使用 operator < 对范围 [beg,end) 中的所有元素进行排序。
- sort() 和 stable_sort() 的第二种形式使用二元谓词 op(elem1, elem2) 作为排序标准对所有元素进行排序。如果 elem1 “小于” elem2，则应返回 true。
- 注意，op 必须为值定义严格弱序（有关详细信息，请参见第 7.7 节，第 314 页）。
- 注意，op 在函数调用期间不应更改其状态。有关详细信息，请参见第 10.1.4 节，第 483 页。
- sort() 和 stable_sort() 之间的区别在于，stable_sort() 保证相等元素的顺序保持稳定。
- 你不能对列表或前向列表调用这些算法，因为两者都不提供随机访问迭代器。但是，它们提供一个特殊的成员函数来对元素进行排序：sort()（请参见第 8.8.1 节，第 422 页）。
- sort() 平均保证良好的性能（n-log-n）。但是，如果避免最坏情况性能很重要，你应该使用 partial_sort() 或 stable_sort()。有关排序算法的讨论，请参见第 11.2.2 节，第 511 页。

