

### InputIterator

find_first_of ( InputIterator beg, InputIterator end,
ForwardIterator searchBeg, ForwardIterator searchEnd,
BinaryPredicate op )

- 第一个形式返回范围 [beg,end) 中第一个也在范围 [searchBeg,searchEnd) 中的元素的位置。
- 第二个形式返回范围 [beg,end) 中第一个元素的位置，该元素使得对 [searchBeg,searchEnd) 中的所有元素调用 op(elem,searchElem) 均返回 true。
- 两种形式在未找到匹配元素时均返回 end。
- 注意 op 在函数调用期间不应更改其状态。有关详细信息，请参见第 10.1.4 节，第 483 页。
- op 不应修改传递的参数。
- 通过使用反向迭代器，可以找到几个可能值中的最后一个。
- 这些算法不是原始 STL 的一部分。
- 在 C++11 之前，这些算法对于范围 [beg,end) 需要前向迭代器而不是输入迭代器。
- 复杂度：线性（最多 numElems*numSearchElems 次比较或 op() 调用），分别如此。

The following example demonstrates the use of find_first_of():

```
// algo/findof1.cpp
#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll;
    list<int> searchcoll;

    INSERT_ELEMENTS(coll,1,11);
    INSERT_ELEMENTS(searchcoll,3,5);

    PRINT_ELEMENTS(coll, "coll: ");
    PRINT_ELEMENTS(searchcoll,"searchcoll: ");

    // search first occurrence of an element of searchcoll in coll
    vector<int>::iterator pos;
    pos = find_first_of (coll.begin(), coll.end(), // range
                         searchcoll.begin(), // beginning of search set
                         searchcoll.end()); // end of search set
    cout << "first element of searchcoll in coll is element "
         << distance(coll.begin(),pos) + 1
         << endl;
    // search last occurrence of an element of searchcoll in coll
    vector<int>::reverse_iterator rpos;
    rpos = find_first_of (coll.rbegin(), coll.rend(), // range
                          searchcoll.begin(), // beginning of search set
                          searchcoll.end()); // end of search set
    cout << "last element of searchcoll in coll is element "
         << distance(coll.begin(),rpos.base())
         << endl;
}
```

第二次调用使用反向迭代器来查找值等于 searchcoll 中某个元素的最后一个元素。要打印元素的位置，会调用 base() 将反向迭代器转换为迭代器。因此，你可以处理从开头开始的距离。通常，你需要将 distance() 的结果加 1，因为第一个元素的距离为 0 但实际上是第 1 个元素。但是，因为 base() 会移动其所引用值的位置，所以你会得到相同的效果（有关 base() 的描述，请参见第 9.4.1 节，第 452 页）。

The program has the following output:

```
coll: 1 2 3 4 5 6 7 8 9 10 11
searchcoll: 3 4 5
first element of searchcoll in coll is element 3
last element of searchcoll in coll is element 5
```

### 查找两个相邻的相等元素

```
ForwardIterator
adjacent_find (ForwardIterator beg, ForwardIterator end)
```

```
ForwardIterator
adjacent_find (ForwardIterator beg, ForwardIterator end,
                 BinaryPredicate op)
```

- 第一个形式返回范围 [beg,end) 中第一个值与其后一个元素值相等的元素。
- 第二个形式返回范围 [beg,end) 中第一个元素的位置，该元素使得二元谓词 op(elem,nextElem) 返回 true。
- 两种形式在未找到匹配元素时均返回 end。
- 注意 op 在函数调用期间不应更改其状态。有关详细信息，请参见第 10.1.4 节，第 483 页。
- op 不应修改传递的参数。
- 复杂度：线性（最多 numElems 次比较或 op() 调用），分别如此。

The following program demonstrates both forms of adjacent_find():

```
// algo/adjacent_find1.cpp

#include "algostuff.hpp"
using namespace std;

// return whether the second object has double the value of the first
bool doubled (int elem1, int elem2)
{
    return elem1 * 2 == elem2;
}

int main()
{
    vector<int> coll;

    coll.push_back(1);
    coll.push_back(3);
    coll.push_back(2);
    coll.push_back(4);
    coll.push_back(5);
    coll.push_back(5);
    coll.push_back(0);

    PRINT_ELEMENTS(coll,"coll: ");

    // search first two elements with equal value
    vector<int>::iterator pos;
    pos = adjacent_find (coll.begin(), coll.end());

    if (pos != coll.end()) {
        cout << "first two elements with equal value have position "
             << distance(coll.begin(), pos) + 1
             << endl;
    }

    // search first two elements for which the second has double the value of the first
    pos = adjacent_find (coll.begin(), coll.end(),
                         // range
                         doubled); // criterion

    if (pos != coll.end()) {
        cout << "first two elements with second value twice the "
             << "first have pos. "
             << distance(coll.begin(),pos) + 1
             << endl;
    }
}
```

adjacent_find() 的第一次调用搜索相等值。第二种形式使用 doubled() 来查找第一个元素，其后继元素的值是其两倍。The program has the following output:

```
coll: 1 2 3 4 5 5 0
first two elements with equal value have position 5
first two elements with second value twice the first have pos. 3
```

## 11.5.4 比较范围

### 测试相等性

```
bool
equal (InputIterator1 beg, InputIterator1 end,
       InputIterator2 cmpBeg)
```

```
bool
equal (InputIterator1 beg, InputIterator1 end,
       InputIterator2 cmpBeg,
       BinaryPredicate op)
```

- 第一个形式返回范围 [beg,end) 中的元素是否等于从 cmpBeg 开始的范围中的元素。
- 第二个形式返回每次对二元谓词 op(elem,cmpElem) 的调用是否对范围 [beg,end) 和从 cmpBeg 开始的范围中的对应元素都返回 true。
- 注意 op 在函数调用期间不应更改其状态。有关详细信息，请参见第 10.1.4 节，第 483 页。
- op 不应修改传递的参数。
- 调用者必须确保从 cmpBeg 开始的范围包含足够的元素。
- 要确定任何差异的详细信息，应使用 mismatch() 算法（参见第 546 页）。
- 要确定两个序列是否以不同顺序包含相同的元素，自 C++11 起提供了算法 is_permutation()（参见第 544 页）。
- 复杂度：线性（最多 numElems 次比较或 op() 调用），分别如此。

The following example demonstrates both forms of equal(). The first call checks whether the elements have values with equal elements. The second call uses an auxiliary predicate function to check whether the elements of both collections have corresponding even and odd elements:

```
// algo/equal1.cpp

#include "algostuff.hpp"
using namespace std;

bool bothEvenOrOdd(int elem1, int elem2)
{
    return elem1 % 2 == elem2 % 2;
}

int main()
{
    vector<int> coll1;
    list<int> coll2;

    INSERT_ELEMENTS(coll1,1,7);
    INSERT_ELEMENTS(coll2,3,9);

    PRINT_ELEMENTS(coll1,"coll1: ");
    PRINT_ELEMENTS(coll2,"coll2: ");

    // check whether both collections are equal
    if (equal (coll1.begin(), coll1.end(), // first range
               coll2.begin())) { // second range
        cout << "coll1 == coll2" << endl;
    }
    else {
        cout << "coll1 != coll2" << endl;
    }

    // check for corresponding even and odd elements
    if (equal (coll1.begin(), coll1.end(), // first range
               coll2.begin(), // second range
               bothEvenOrOdd)) { // comparison criterion
        cout << "even and odd elements correspond" << endl;
    }
    else {
        cout << "even and odd elements do not correspond" << endl;
    }
}
```

The program has the following output:

```
coll1: 1 2 3 4 5 6 7
coll2: 3 4 5 6 7 8 9
coll1 != coll2
even and odd elements correspond
```

### 测试无序相等性

```
bool is_permutation (ForwardIterator1 beg1, ForwardIterator1 end1, ForwardIterator2 beg2)
```

```
bool is_permutation (ForwardIterator1 beg1, ForwardIterator1 end1, ForwardIterator2 beg2, CompFunc op)
```

- 两种形式都返回范围 [beg1,end1) 中的元素是否是从 beg2 开始的范围中元素的排列；也就是说，无论顺序如何，它们是否返回相等的元素。
- 第一个形式使用 operator == 比较元素。
- 第二个形式使用二元谓词 op(elem1, elem2) 比较元素，当 elem1 等于 elem2 时应返回 true。
- 注意 op 在函数调用期间不应更改其状态。有关详细信息，请参见第 10.1.4 节，第 483 页。
- op 不应修改传递的参数。
- 所有迭代器必须具有相同的值类型。
- 这些算法自 C++11 起可用。
- 复杂度：最坏情况下为二次（如果所有元素都相等且顺序相同，则为 numElems1 次比较或 op() 调用）。

The following example demonstrates the use of an unordered comparison:

```
// algo/ispermutation1.cpp
#include "algostuff.hpp"
using namespace std;
bool bothEvenOrOdd (int elem1, int elem2)
{
    return elem1 % 2 == elem2 % 2;
}

