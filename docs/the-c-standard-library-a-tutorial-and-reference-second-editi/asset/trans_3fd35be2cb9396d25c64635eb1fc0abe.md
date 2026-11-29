

int main()
{
    vector<int> coll;
    vector<int>::iterator pos;

    INSERT_ELEMENTS(coll,1,9);
    PRINT_ELEMENTS(coll,"coll: ");

    // find first element greater than 3
    pos = find_if (coll.begin(), coll.end(),        // range
                   bind(greater<int>(),_1,3));      // criterion

    // print its position

    cout << "the "
         << distance(coll.begin(), pos) + 1
         << " element is the first greater than 3" << endl;

    // find first element divisible by 3
    pos = find_if (coll.begin(), coll.end(),
                   [](int elem){
                       return elem%3==0;
                   });

    // print its position

    cout << "the "
         << distance(coll.begin(), pos) + 1
         << " element is the first divisible by 3" << endl;

    // find first element not <5
    pos = find_if_not (coll.begin(), coll.end(),
                       bind(less<int>(),_1,5));

    cout << "first value >5: " << *pos << endl;
}

find_if() 的第一次调用使用一个简单的函数对象结合 bind 适配器（参见第 10.2.2 节，第 487 页）来查找第一个大于 3 的元素。第二次调用使用 lambda 表达式来查找第一个能被 3 整除的元素。

程序的输出如下：

```
coll: 1 2 3 4 5 6 7 8 9
the 4th element is the first greater than 3
the 3rd element is the first divisible by 3
first value >5: 5
```

有关使用 find_if() 查找第一个素数的示例，请参见第 6.8.2 节，第 226 页。

## 查找前 n 个匹配的连续元素

ForwardIterator
search_n (ForwardIterator beg, ForwardIterator end,
          Size count, const T& value)

ForwardIterator
search_n (ForwardIterator beg, ForwardIterator end,
          Size count, const T& value, BinaryPredicate op)

- 第一种形式返回范围 [beg,end) 中前 count 个连续元素（所有元素值均等于 value）的第一个位置。
- 第二种形式返回范围 [beg,end) 中前 count 个连续元素（使二元谓词 op(elem, value) 为 true）的第一个位置（value 是传入的第四个参数）。
- 两种形式在未找到匹配元素时均返回 end。
- 注意：op 在函数调用期间不应更改其状态。详情请参见第 10.1.4 节，第 483 页。
- op 不应修改传入的参数。
- 这些算法并非原始 STL 的一部分，且引入时并不够谨慎。第二种形式使用二元谓词而非一元谓词这一事实，打破了原始 STL 的一致性。有关说明请参见第 532 页。
- 复杂度：线性（最多 numElems*count 次比较或 op() 调用，分别）。

以下示例查找值等于 7 或为奇数的连续元素：

```
// algo/searchn1.cpp
#include "algostuff.hpp"
using namespace std;
int main()
{
    deque<int> coll;
    coll = { 1, 2, 7, 7, 6, 3, 9, 5, 7, 7, 7, 3, 6 };
    PRINT_ELEMENTS(coll);
    // find three consecutive elements with value 7
    deque<int>::iterator pos;
    pos = search_n (coll.begin(), coll.end(),
                    3,              // count
                    7);             // value

// print result
if (pos != coll.end()) {
    cout << "three consecutive elements with value 7 "
         << "start with " << distance(coll.begin(), pos) + 1
         << "th element" << endl;
}
else {
    cout << "no three consecutive elements with value 7 found"
         << endl;
}

// find four consecutive odd elements
pos = search_n (coll.begin(), coll.end(),        // range
                4,                               // count
                0,                               // value
                [](int elem, int value){         // criterion
                    return elem%2==1;
                });

// print result
if (pos != coll.end()) {
    cout << "first four consecutive odd elements are: ";
    for (int i=0; i<4; ++i, ++pos) {
        cout << *pos << ' ';
    }
}
else {
    cout << "no four consecutive odd elements found";
}
cout << endl;
```

程序的输出如下：

```
1 2 7 7 6 3 9 5 7 7 7 3 6
three consecutive elements with value 7 start with 9th element
first four consecutive odd elements are: 3 9 5 7
```

search_n() 第二种形式存在一个棘手的问题。请考虑 search_n() 的第二次调用：

```
pos = search_n (coll.begin(), coll.end(),        // range
                4,                               // count
                0,                               // value
                [](int elem, int value){ // criterion
                    return elem%2==1;
                });
```

这种查找匹配特定条件元素的方式不符合 STL 的其余部分。遵循 STL 的常规概念，调用应如下所示：

```
pos = search_n_if (coll.begin(), coll.end(), // range
                   4, // count
                   [](int elem){
                       return elem%2==1; // criterion
                   });
```

然而，该算法要求一个一元谓词，该谓词将作为第四个参数传递给 `search_n()` 作为其第二个参数。

不幸的是，当这些新算法被引入 C++98 标准时（它们并非原始 STL 的一部分），没有人注意到这一不一致性。起初，四参数版本似乎更方便，因为你可以实现类似：

```
// find four consecutive elements with value greater than 3
pos = search_n (coll.begin(), coll.end(), // range
                4, // count
                3, // value
                greater<int>()); // criterion
```

然而，正如我们的示例所示，即使你只需要一元谓词，它也需要二元谓词。

其后果是，如果你有一个普通的一元谓词，例如

```
bool isPrime (int elem);
```

你要么更改函数的签名，要么编写一个简单的包装器：

```
bool binaryIsPrime (int elem1, int) {
    return isPrime(elem1);
}
```

...

```
pos = search_n (coll.begin(), coll.end(), // range
                4, // count
                0, // required dummy value
                binaryIsPrime); // binary criterion
```

## 查找第一个子范围

ForwardIterator1
search (ForwardIterator1 beg, ForwardIterator1 end,
        ForwardIterator2 searchBeg, ForwardIterator2 searchEnd)

ForwardIterator1
search (ForwardIterator1 beg, ForwardIterator1 end,
        ForwardIterator2 searchBeg, ForwardIterator2 searchEnd,
        BinaryPredicate op)

- 两种形式都返回范围 [beg,end) 中与范围 [searchBeg,searchEnd) 匹配的第一个子范围的第一个元素的位置。
- 第一种形式中，子范围的元素必须等于整个范围的元素。
- 第二种形式中，每次元素比较时，二元谓词 op(elem,searchElem) 的调用必须返回 true。
- 两种形式在未找到匹配元素时均返回 end。
- 注意：op 在函数调用期间不应更改其状态。详情请参见第 10.1.4 节，第 483 页。
- op 不应修改传入的参数。
- 有关如何查找仅知道首尾元素的子范围的讨论，请参见第 6.4.1 节，第 203 页。
- 复杂度：线性（最多 numElems*numSearchElems 次比较或 op() 调用，分别）。

以下示例演示如何将一个序列作为另一个序列的第一个子范围来查找（与第 537 页的 find_end() 示例相比）：

```
// algosearch1.cpp
#include "algostuff.h"
using namespace std;
int main()
{
    deque<int> coll;
    list<int> subcoll;
    INSERT_ELEMENTS(coll,1,7);
    INSERT_ELEMENTS(coll,1,7);
    INSERT_ELEMENTS(subcoll,3,6);
    PRINT_ELEMENTS(coll, "coll: ");
    PRINT_ELEMENTS(subcoll,"subcoll: ");

// search first occurrence of subcoll in coll

deque<int>::iterator pos;
pos = search (coll.begin(), coll.end(),    // range
              subcoll.begin(), subcoll.end()); // subrange

// loop while subcoll found as subrange of coll
while (pos != coll.end()) {
    // print position of first element
    cout << "subcoll found starting with element "
         << distance(coll.begin(), pos) + 1
         << endl;

    // search next occurrence of subcoll
    ++pos;
    pos = search (pos, coll.end(),          // range
                  subcoll.begin(), subcoll.end()); // subrange
}
}
```

程序的输出如下：

```
coll:      1 2 3 4 5 6 7 1 2 3 4 5 6 7
subcoll:   3 4 5 6
subcoll found starting with element 3
subcoll found starting with element 10
```

下一个示例演示如何使用 search() 算法的第二种形式来查找匹配更复杂条件的子序列。这里，查找的子序列为 偶数、奇数、偶数 值：

```
// algo/search2.cpp

#include "algostuff.hpp"
using namespace std;

// checks whether an element is even or odd
bool checkEven (int elem, bool even)
{
    if (even) {
        return elem % 2 == 0;
    }
    else {
        return elem % 2 == 1;
    }
}

