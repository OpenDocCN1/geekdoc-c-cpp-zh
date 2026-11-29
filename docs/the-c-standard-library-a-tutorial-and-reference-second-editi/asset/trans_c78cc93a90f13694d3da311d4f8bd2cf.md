

- 调用者必须确保目标范围足够大，或使用插入迭代器。
- 从 C++11 开始，`generate_n()` 返回最后一个被修改元素之后的位置（`beg+num`），如果 `num` 为负数则返回 `beg`（在 C++11 之前，`generate_n()` 的返回类型为 void）。
- 复杂度：线性（`numElems`、`num` 或 0 次 `op()` 调用）和赋值）。

以下程序演示了如何使用 `generate()` 和 `generate_n()` 插入或赋值一些随机数：

```
// algo/generate1.cpp
#include <cstdlib>
#include "algostuff.hpp"
using namespace std;

int main()
{
    list<int> coll;

    // insert five random numbers
    generate_n (back_inserter(coll),    // beginning of destination range
                5,                      // count
                rand);                  // new value generator
    PRINT_ELEMENTS(coll);

    // overwrite with five new random numbers
    generate (coll.begin(), coll.end(), // destination range
              rand);                    // new value generator
    PRINT_ELEMENTS(coll);
}
```

`rand()` 函数在第 17.3 节（第 942 页）中有描述。该程序可能有以下输出：

```
1481765933 1085377743 1270216266 1191391529 812669700
553475508 445349752 1344887256 730417256 1812158119
```

输出取决于平台，因为 `rand()` 生成的随机数序列未标准化。

有关如何使用 `generate()` 配合函数对象生成数字序列的示例，请参见第 10.1.2 节（第 478 页）。

## 赋值递增序列

```
void
iota (ForwardIterator beg, ForwardIterator end,
      T startValue)
```

- 赋值 startValue、startValue+1、startValue+2，依此类推。
- 从 C++11 开始提供。
- 复杂度：线性（numElems 次赋值和递增）。

以下程序演示了如何使用 iota()：

```
// algo/total1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    array<int,10> coll;

    iota (coll.begin(), coll.end(), // destination range
          42);                    // start value

    PRINT_ELEMENTS(coll,"coll: ");
}
```

该程序有以下输出：

coll: 42 43 44 45 46 47 48 49 50 51

### 11.6.6 替换元素

### 替换序列中的值

```
void
replace (ForwardIterator beg, ForwardIterator end,
         const T& oldValue, const T& newValue)
```

```
void
replace_if (ForwardIterator beg, ForwardIterator end,
             UnaryPredicate op, const T& newValue)
```

- replace() 将范围 [beg,end) 中等于 oldValue 的每个元素替换为 newValue。
- replace_if() 将范围 [beg,end) 中使一元谓词 op(elem) 为 true 的每个元素替换为 newValue。
- 注意 op 在函数调用期间不应更改其状态。有关详细信息，请参见第 10.1.4 节（第 483 页）。
- 复杂度：线性（分别为 numElems 次比较或 op() 调用）。

以下程序演示了 replace() 和 replace_if() 的一些用法示例：

```
// algo/replace1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    list<int> coll;

    INSERT_ELEMENTS(coll,2,7);
    INSERT_ELEMENTS(coll,4,9);
    PRINT_ELEMENTS(coll,"coll: ");

    // replace all elements with value 6 with 42
    replace (coll.begin(), coll.end(), // range
             6, // old value
             42); // new value
    PRINT_ELEMENTS(coll,"coll: ");

    // replace all elements with value less than 5 with 0
    replace_if (coll.begin(), coll.end(), // range
                [](int elem){ // criterion for replacement
                    return elem<5;
                },
                0); // new value
    PRINT_ELEMENTS(coll,"coll: ");
}
```

该程序有以下输出：

```
coll: 2 3 4 5 6 7 4 5 6 7 8 9
coll: 2 3 4 5 42 7 4 5 42 7 8 9
coll: 0 0 0 5 42 7 0 5 42 7 8 9
```

## 复制并替换元素

```
OutputIterator
replace_copy (InputIterator sourceBeg, InputIterator sourceEnd,
              OutputIterator destBeg,
              const T& oldValue, const T& newValue)
```

```
OutputIterator
replace_copy_if (InputIterator sourceBeg, InputIterator sourceEnd,
                 OutputIterator destBeg,
                 UnaryPredicate op, const T& newValue)
```

- replace_copy() 是 copy() 和 replace() 的组合。它在将元素复制到从 destBeg 开始的目标范围的同时，将源范围 [sourceBeg,sourceEnd) 中等于 oldValue 的每个元素替换为 newValue。
- replace_copy_if() 是 copy() 和 replace_if() 的组合。它在将元素复制到从 destBeg 开始的目标范围的同时，将源范围 [sourceBeg,sourceEnd) 中使一元谓词 op(elem) 为 true 的每个元素替换为 newValue。
- 两种算法都返回目标范围中最后一个复制元素之后的位置（即第一个未被覆盖的元素）。
- 注意 op 在函数调用期间不应更改其状态。有关详细信息，请参见第 10.1.4 节（第 483 页）。
- 调用者必须确保目标范围足够大，或使用插入迭代器。
- 复杂度：线性（分别为 numElems 次比较或 op() 调用以及赋值）。

以下程序演示了如何使用 replace_copy() 和 replace_copy_if()：

```
// algo/replace2.cpp

#include "algostuff.hpp"
using namespace std;
using namespace std::placeholders;

int main()
{
    list<int> coll;

    INSERT_ELEMENTS(coll,2,6);
    INSERT_ELEMENTS(coll,4,9);
    PRINT_ELEMENTS(coll);

    // print all elements with value 5 replaced with 55
    replace_copy(coll.cbegin(), coll.end(),             // source
                 ostream_iterator<int>(cout, " "), // destination
                 5,             // old value
                 55);           // new value
    cout << endl;

    // print all elements with a value less than 5 replaced with 42
    replace_copy_if(coll.cbegin(), coll.end(),             // source
                    ostream_iterator<int>(cout, " "), // destination
                    bind(less<int>(), _1, 5), // replacement criterion
                    42);             // new value
    cout << endl;

    // print each element while each odd element is replaced with 0
    replace_copy_if(coll.cbegin(), coll.end(),             // source
                    ostream_iterator<int>(cout, " "), // destination
                    [](int elem){ // replacement criterion
                        return elem%2==1;
                    },
                    0);             // new value
    cout << endl;
}
```

该程序有以下输出：

```
2 3 4 5 6 4 5 6 7 8 9
2 3 4 55 6 4 55 6 7 8 9
42 42 42 5 6 42 5 6 7 8 9
2 0 4 0 6 4 0 6 0 8 0
```

## 11.7 删除算法

以下算法根据元素的值或某个标准从范围中删除元素。然而，这些算法无法更改元素的数量。这些算法仅通过用未被删除的后续元素覆盖“已删除”元素来逻辑上移动元素。它们返回范围的新逻辑末尾（即最后一个未被删除元素之后的位置）。有关详细信息，请参见第 6.7.1 节（第 218 页）。

### 11.7.1 删除特定值

### 删除序列中的元素

```
ForwardIterator
remove (ForwardIterator beg, ForwardIterator end,
       const T& value)
```

```
ForwardIterator
remove_if (ForwardIterator beg, ForwardIterator end,
           UnaryPredicate op)
```

- remove() 删除范围 [beg,end) 中等于 value 的每个元素。
- remove_if() 删除范围 [beg,end) 中使一元谓词 op(elem) 为 true 的每个元素。
- 两种算法都返回修改后序列的新逻辑末尾（即最后一个未被删除元素之后的位置）。
- 这些算法用未被删除的后续元素覆盖“已删除”元素。
- 未被删除元素的顺序保持稳定。
- 调用者在调用此算法后，应使用返回的新逻辑末尾而非原始末尾（有关更多详细信息，请参见第 6.7.1 节，第 218 页）。
- 注意 op 在函数调用期间不应更改其状态。有关详细信息，请参见第 10.1.4 节（第 483 页）。
- 注意 remove_if() 通常在算法内部复制一元谓词并使用它两次。如果谓词因函数调用而更改其状态，这可能会导致问题。有关详细信息，请参见第 10.1.4 节（第 483 页）。
- 由于修改，您无法将这些算法用于关联容器或无序容器（请参见第 6.7.2 节，第 221 页）。但是，这些容器提供类似的成员函数 erase()（请参见第 8.7.3 节，第 417 页）。
- 列表提供等效的成员函数 remove()，它性能更好，因为它重新链接指针而不是赋值元素值（请参见第 8.8.1 节，第 420 页）。
- 复杂度：线性（分别为 numElems 次比较或 op() 调用）。

