

- 这两种形式将范围 [beg,end) 中的元素转换为堆。
- op 是可选的二元谓词，用作排序准则：
  op(elem1, elem2)
- 仅当需要处理多于一个元素的堆时才需要这些函数（一个元素自动就是一个堆）。
- 复杂度：线性（最多 3*numElems 次比较）。

```cpp
void push_heap (RandomAccessIterator beg, RandomAccessIterator end)
void push_heap (RandomAccessIterator beg, RandomAccessIterator end,
                 BinaryPredicate op)
```

- 这两种形式将 end 前面的最后一个元素添加到范围 [beg,end-1) 中现有的堆，使得整个范围 [beg,end) 成为一个堆。
- op 是可选的二元谓词，用作排序准则：
  op(elem1, elem2)
- 调用者必须确保在进入时，范围 [beg,end-1) 中的元素是一个堆（根据相同的排序准则），并且新元素紧随这些元素之后。
- 复杂度：对数（最多 log(numElems) 次比较）。

```cpp
void pop_heap (RandomAccessIterator beg, RandomAccessIterator end)
void pop_heap (RandomAccessIterator beg, RandomAccessIterator end,
               BinaryPredicate op)
```

- 这两种形式将堆 [beg,end) 中的最大元素（即第一个元素）移动到最后位置，并从范围 [beg,end-1) 中的剩余元素创建一个新堆。
- op 是可选的二元谓词，用作排序准则：
  op(elem1, elem2)
- 调用者必须确保在进入时，范围 (beg,end) 中的元素是一个堆（根据相同的排序准则）。
- 复杂度：对数（最多 2*log(numElems) 次比较）。

```cpp
void sort_heap (RandomAccessIterator beg, RandomAccessIterator end)
void sort_heap (RandomAccessIterator beg, RandomAccessIterator end,
                BinaryPredicate op)
```

- 这两种形式将堆 [beg,end) 转换为有序序列。
- op 是可选的二元谓词，用作排序准则：op(elem1,elem2)
- 注意，此调用后，范围不再是堆。
- 调用者必须确保在进入时，范围 [beg,end) 中的元素是一个堆（根据相同的排序准则）。
- 复杂度：n·log·n（最多 numElems*log(numElems) 次比较）。

## 使用堆的示例

以下程序演示如何使用不同的堆算法：

```cpp
// algo/heap1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll;

    INSERT_ELEMENTS(coll,3,7);
    INSERT_ELEMENTS(coll,5,9);
    INSERT_ELEMENTS(coll,1,4);

    PRINT_ELEMENTS (coll, "on entry:     ");

    // convert collection into a heap
    make_heap (coll.begin(), coll.end());

    PRINT_ELEMENTS (coll, "after make_heap(): ");

    // pop next element out of the heap
    pop_heap (coll.begin(), coll.end());
    coll.pop_back();

    PRINT_ELEMENTS (coll, "after pop_heap(): ");

    // push new element into the heap
    coll.push_back (17);
    push_heap (coll.begin(), coll.end());

    PRINT_ELEMENTS (coll, "after push_heap(): ");
}
```

```cpp
// convert heap into a sorted collection
// NOTE: after the call it is no longer a heap
sort_heap (coll.begin(), coll.end());

PRINT_ELEMENTS (coll, "after sort_heap(): ");
}
```

程序的输出如下：

```
on entry:   3 4 5 6 7 5 6 7 8 9 1 2 3 4
after make_heap(): 9 8 6 7 7 5 5 3 6 4 1 2 3 4
after pop_heap():  8 7 6 7 4 5 5 3 6 4 1 2 3
after push_heap(): 17 7 8 7 4 5 5 6 3 6 4 1 2 3 5
after sort_heap():  1 2 3 3 4 4 5 5 6 6 7 7 8 17
```

make_heap() 之后，元素按堆排序：

将元素转换为二叉树，你会发现每个节点的值小于或等于其父节点（图 11.1）。push_heap() 和 pop_heap() 都会更改元素，使得此二叉树结构的不变量——每个节点不大于其父节点——保持稳定。

![](img/12dcf0d57e9ed461434b4913ccb9487f_619_0.png)

## 图 11.1. 作为二叉树的堆元素

## 11.10 有序范围算法

有序范围算法要求源范围中的元素根据其排序准则已排序。这些算法可能比用于无序范围的类似算法具有显著更好的性能（通常是对数复杂度而非线性复杂度）。您可以将这些算法与非随机访问迭代器一起使用。但是，在这种情况下，算法具有线性复杂度，因为它们必须逐个元素地遍历序列。尽管如此，比较次数仍可能具有对数复杂度。

根据标准，对进入时未排序的序列调用这些算法会导致未定义行为。但是，对于大多数实现，对无序序列调用这些算法也有效。尽管如此，依赖此事实不可移植。

关联容器和无序容器为此处介绍的一些搜索算法提供了特殊成员函数。搜索特殊值或键时，应使用它们。

### 11.10.1 搜索元素

以下算法在有序范围中搜索特定值。

### 检查是否存在某个元素

```cpp
bool
binary_search (ForwardIterator beg, ForwardIterator end, const T& value)
bool
binary_search (ForwardIterator beg, ForwardIterator end, const T& value,
BinaryPredicate op)
```

- 这两种形式都返回有序范围 [beg,end) 是否包含等于 value 的元素。
- op 是可选的二元谓词，用作排序准则：op(elem1,elem2)
- 要获取您正在搜索的元素的位置：使用 lower_bound()、upper_bound() 或 equal_range()（参见第 611 和 613 页）。
- 调用者必须确保范围在进入时根据排序准则已排序。
- 复杂度：随机访问迭代器为对数，否则为线性（最多 log(numElems) + 2 次比较；但对于非随机访问迭代器，遍历元素的操作数为线性，使得总复杂度为线性）。

以下程序演示如何使用 binary_search()：

```cpp
// algo/binarysearch1.cpp
#include "algoStuff.hpp"
using namespace std;

int main()
{
  list<int> coll;

  INSERT_ELEMENTS(coll,1,9);
  PRINT_ELEMENTS(coll);

  // check existence of element with value 5
  if (binary_search(coll.cbegin(), coll.cend(), 5)) {
    cout << "5 is present" << endl;
  }
  else {
    cout << " 5 is not present" << endl;
  }

  // check existence of element with value 42
  if (binary_search(coll.cbegin(), coll.cend(), 42)) {
    cout << "42 is present" << endl;
  }
  else {
    cout << " 42 is not present" << endl;
  }
}
```

程序的输出如下：

```
1 2 3 4 5 6 7 8 9
5 is present
42 is not present
```

### 检查是否存在多个元素

```cpp
bool
includes (InputIterator1 beg, InputIterator1 end,
          InputIterator2 searchBeg, InputIterator2 searchEnd)
```

```cpp
bool
includes (InputIterator1 beg, InputIterator1 end,
          InputIterator2 searchBeg, InputIterator2 searchEnd,
          BinaryPredicate op)
```

- 这两种形式都返回有序范围 [beg,end) 是否包含有序范围 [searchBeg,searchEnd) 中的所有元素。也就是说，[searchBeg,searchEnd) 中的每个元素在 [beg,end) 中都必须有一个相等的元素。如果 [searchBeg,searchEnd) 中的元素相等，[beg,end) 必须包含相同数量的元素。因此，[searchBeg,searchEnd) 必须是 [beg,end) 的子集。
- op 是可选的二元谓词，用作排序准则：
  op(elem1, elem2)
- 调用者必须确保两个范围在进入时根据相同的排序准则已排序。
- 复杂度：线性（最多 2*(numElems+numSearchElems) - 1 次比较）。

以下程序演示 includes() 的用法：

```cpp
// algo/includes1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    list<int> coll;
    vector<int> search;

    INSERT_ELEMENTS(coll,1,9);
    PRINT_ELEMENTS(coll,"coll: ");

    search.push_back(3);
    search.push_back(4);
    search.push_back(7);
    PRINT_ELEMENTS(search,"search: ");

    // check whether all elements in search are also in coll
    if (includes (coll.cbegin(), coll.cend(),
                  search.cbegin(), search.cend())) {
        cout << "all elements of search are also in coll"
             << endl;
    }
    else {
        cout << "not all elements of search are also in coll"
             << endl;
    }
}
```

程序的输出如下：

coll: 1 2 3 4 5 6 7 8 9
search: 3 4 7
all elements of search are also in coll

