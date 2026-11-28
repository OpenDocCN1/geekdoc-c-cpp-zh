

## 11.6.5 赋予新值

### 赋予相同的值

```cpp
void
fill (ForwardIterator beg, ForwardIterator end,
     const T& newValue)
```

```cpp
void
fill_n (OutputIterator beg, Size num,
        const T& newValue)
```

- `fill()` 将 `newValue` 赋给范围 `[beg,end)` 中的每个元素。
- `fill_n()` 将 `newValue` 赋给从 `beg` 开始的范围中的前 `num` 个元素。如果 `num` 为负数，`fill_n()` 不执行任何操作（仅自 C++11 起指定）。
- 调用者必须确保目标范围足够大或使用插入迭代器。
- 自 C++11 起，`fill_n()` 返回最后修改元素之后的位置（`beg+num`），如果 `num` 为负数则返回 `beg`（在 C++11 之前，`fill_n()` 的返回类型为 `void`）。
- 复杂度：线性（`numElems`、`num` 或 0 次赋值）。

以下程序演示了 fill() 和 fill_n() 的用法：

```cpp
// algo/fill1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    // print ten times 7.7
    fill_n(ostream_iterator<float>(cout, " "), // beginning of destination
           10,                                 // count
           7.7);                               // new value
    cout << endl;

    list<string> coll;

    // insert "hello" nine times
    fill_n(inserter(coll, coll.begin()), // beginning of destination
           9,                            // count
           "hello");                     // new value
    PRINT_ELEMENTS(coll,"coll: ");

    // overwrite all elements with "again"
    fill(coll.begin(), coll.end(),      // destination
         "again");                      // new value
    PRINT_ELEMENTS(coll,"coll : ");

    // replace all but two elements with "hi"
    fill_n(coll.begin(),
        coll.size()-2,
        "hi"); // count
        // new value
    PRINT_ELEMENTS(coll,"coll : ");

    // replace the second and up to the last element but one with "hmmm"
    list<string>::iterator pos1, pos2;
    pos1 = coll.begin();
    pos2 = coll.begin();
    fill (++pos1, --pos2,
        "hmmm"); // destination
        // new value
    PRINT_ELEMENTS(coll,"coll : ");
}
```

第一次调用展示了如何使用 fill_n() 打印一定数量的值。fill() 和 fill_n() 的其他调用在字符串列表中插入和替换值。该程序的输出如下：

```
7 7 7 7 7 7 7 7 7 7 7 7 7 7 7 7 7 7
coll: hello hello hello hello hello hello hello hello hello
coll: again again again again again again again again again again
coll: hi hi hi hi hi hi hi hi again again
coll: hi hmmm hmmm hmmm hmmm hmmm hmmm hmmm hmmm again
```

### 赋予生成的值

```cpp
void
generate (ForwardIterator beg, ForwardIterator end,
    Func op)

void
generate_n (OutputIterator beg, Size num,
    Func op)
```

- `generate()` 将通过调用 op() 生成的值赋给范围 [beg,end) 中的每个元素。
- `generate_n()` 将通过调用 op() 生成的值赋给从 beg 开始的范围中的前 num 个元素。如果 num 为负数，generate_n() 不执行任何操作（仅自 C++11 起指定）。
- 调用者必须确保目标范围足够大或使用插入迭代器。
- 自 C++11 起，`generate_n()` 返回最后修改元素之后的位置（`beg+num`），如果 `num` 为负数则返回 `beg`（在 C++11 之前，`generate_n()` 的返回类型为 `void`）。
- 复杂度：线性（`numElems`、`num` 或 0 次 `op()` 调用）和赋值。

以下程序演示了如何使用 `generate()` 和 `generate_n()` 插入或赋予一些随机数：

```cpp
// algo/generate1.cpp

#include <cstdlib>
#include "algostuff.hpp"
using namespace std;

int main()
{
    list<int> coll;

    // insert five random numbers
    generate_n (back_inserter(coll),        // beginning of destination range
                5,                          // count
                rand);                      // new value generator
    PRINT_ELEMENTS(coll);

    // overwrite with five new random numbers
    generate (coll.begin(), coll.end(),     // destination range
              rand);                        // new value generator
    PRINT_ELEMENTS(coll);
}
```

`rand()` 函数在第 17.3 节（第 942 页）中描述。该程序可能有以下输出：

```
1481765933 1085377743 1270216262 1191391529 812669700
553475508 445349752 1344887256 730417256 1812158119
```

输出取决于平台，因为 `rand()` 生成的随机数序列未标准化。

有关如何将 `generate()` 与函数对象一起使用以生成数字序列的示例，请参见第 10.1.2 节（第 478 页）。

### 赋予递增值序列

```cpp
void iota(ForwardIterator beg, ForwardIterator end,
T startValue)
```

- 赋予 startValue、startValue+1、startValue+2，依此类推。
- 自 C++11 起提供。
- 复杂度：线性（numElems 次赋值和递增）。

以下程序演示了如何使用 iota()：

```cpp
// algo/iota1.cpp
#include "algostuff.hpp"
using namespace std;

int main()
{
    array<int,10> coll;

    iota (coll.begin(), coll.end(), // destination range
          42); // start value
    PRINT_ELEMENTS(coll,"coll: ");
}
```

该程序的输出如下：

```
coll: 42 43 44 45 46 47 48 49 50 51
```

## 11.6.6 替换元素

### 替换序列中的值

```cpp
void replace(ForwardIterator beg, ForwardIterator end,
const T& oldValue, const T& newValue)
```

```cpp
void replace_if(ForwardIterator beg, ForwardIterator end,
UnaryPredicate op, const T& newValue)
```

- `replace()` 将范围 [beg,end) 中等于 oldValue 的每个元素替换为 newValue。
- `replace_if()` 将范围 [beg,end) 中使一元谓词 op(elem) 为真的每个元素替换为 newValue。

- 请注意，op 在函数调用期间不应更改其状态。有关详细信息，请参见第 10.1.4 节（第 483 页）。

- 复杂度：线性（分别为 numElems 次比较或 op() 调用）。

以下程序演示了 replace() 和 replace_if() 的一些用法示例：

```cpp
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
                    return elem<=5;
                },
                0); // new value
    PRINT_ELEMENTS(coll,"coll: ");
}
```

该程序的输出如下：

```
coll: 2 3 4 5 6 7 4 5 6 7 8 9
coll: 2 3 4 5 42 7 4 5 42 7 8 9
coll: 0 0 0 5 42 7 0 5 42 7 8 9
```

### 复制并替换元素

```cpp
OutputIterator
replace_copy (InputIterator sourceBeg, InputIterator sourceEnd,
              OutputIterator destBeg,
              const T& oldValue, const T& newValue)
```

```cpp
OutputIterator
replace_copy_if (InputIterator sourceBeg, InputIterator sourceEnd,
                 OutputIterator destBeg,
                 UnaryPredicate op, const T& newValue)
```

- `replace_copy()` 是 copy() 和 replace() 的组合。它在将元素复制到从 destBeg 开始的目标范围的同时，将源范围 [sourceBeg,sourceEnd) 中等于 oldValue 的每个元素替换为 newValue。

- `replace_copy_if()` 是 copy() 和 replace_if() 的组合。它在将元素复制到从 destBeg 开始的目标范围的同时，将源范围 [sourceBeg,sourceEnd) 中使一元谓词 op(elem) 为真的每个元素替换为 newValue。

- 两种算法都返回目标范围中最后复制元素之后的位置（即第一个未被覆盖的元素）。

- 请注意，op 在函数调用期间不应更改其状态。有关详细信息，请参见第 10.1.4 节（第 483 页）。

- 调用者必须确保目标范围足够大或使用插入迭代器。

- 复杂度：线性（分别为 numElems 次比较或 op() 调用）和赋值。

以下程序演示了如何使用 replace_copy() 和 replace_copy_if()：

```cpp
// algo/replace2.cpp

#include "algostuff.hpp"
using namespace std;
using namespace std::placeholders;

int main()
{
    list<int> coll;

    INSERT_ELEMENTS(coll,2,6);
    INSERT_ELEMENTS(coll,4,9);
    PRINT_ELEMENTS(coll,);

    // print all elements with value 5 replaced with 55
```

