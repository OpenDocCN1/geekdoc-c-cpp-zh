

```
// copy elements of coll1 into coll12
// - use back inserter to insert instead of overwrite
copy (coll1.begin(), coll1.end(),
      back_inserter(coll12)); // source range
                              // destination range

// copy elements of coll12
// - copy elements to cout using an ostream iterator
copy (coll12.begin(), coll12.end(), // source range
      ostream_iterator<string>(cout, "")); // destination range
cout << endl;

// copy elements of coll1 into coll12 in reverse order
// - now overwriting
copy (coll1.rbegin(), coll1.crend(), // source range
      coll12.begin()); // destination range

// print elements of coll12 again
copy (coll12.begin(), coll12.end(), // source range
      ostream_iterator<string>(cout, "")); // destination range
cout << endl;
}
```

在此示例中，后插入器（参见第 9.4.2 节，第 455 页）用于将元素插入到目标范围。如果不使用插入器，copy() 会覆盖空集合 coll12，从而导致未定义行为。同样，该示例使用 ostream 迭代器（参见第 9.4.3 节，第 460 页）将标准输出用作目标。程序的输出如下：

```
Hello this is an example
example an is this Hello
```

以下示例演示了 copy() 和 copy_backward() 之间的区别：

```
// algo/copy2.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
  // initialize source collection with ".....abcdef........."
  vector<char> source(10, '.');
  for (int c='a'; c<='f'; ++c) {
    source.push_back(c);
  } source.insert(source.end(), 10, '.');
  PRINT_ELEMENTS(source, "source: ");

// copy all letters three elements in front of the 'a'
vector<char> c1(source.cbegin(), source.cend());
copy (c1.begin()+10, c1.begin()+16,        // source range
      c1.begin()+7);                       // destination range
PRINT_ELEMENTS(c1, "c1: ");

// copy all letters three elements behind the 'f'
vector<char> c2(source.cbegin(), source.cend());
copy_backward (c2.begin()+10, c2.begin()+16, // source range
               c2.begin()+19);               // destination range
PRINT_ELEMENTS(c2, "c2: ");
}
```

请注意，在 copy() 和 copy_backward() 的两次调用中，第三个参数都不属于源范围。程序的输出如下：

```
source: . . . . . . a b c d e f . . . . . . . . .
c1:     . . . . . . a b c d e f d e f . . . . . .
c2:     . . . . . . a b c a b c d e f . . . . . .
```

第三个示例演示了如何在标准输入和标准输出之间使用 copy() 作为数据过滤器。程序读取字符串并将其打印出来，每个字符串占一行：

```
// algo/copy3.cpp

#include <iostream>
#include <algorithm>
#include <iterator>
#include <string>
using namespace std;

int main()
{
    copy (istream_iterator<string>(cin),        // beginning of source
          istream_iterator<string>(),           // end of source
          ostream_iterator<string>(cout, "\n")); // destination
}
```

## 11.6.2 移动元素

```
OutputIterator
move (InputIterator sourceBeg, InputIterator sourceEnd,
      OutputIterator destBeg)
```

```
BidirectionalIterator2
move_backward (BidirectionalIterator1 sourceBeg,
               BidirectionalIterator1 sourceEnd,
               BidirectionalIterator2 destEnd)
```

- 这两个算法将源范围 `[sourceBeg,sourceEnd)` 中的所有元素移动到分别以 `destBeg` 开头或以 `destEnd` 结尾的目标范围中。
- 对每个元素调用：
  `*destElem++ = std::move(*sourceElem);`

因此，如果元素类型提供移动语义，则源元素的值将变为未定义，因此除了重新初始化或为其赋予新值外，不应再使用源元素。否则，元素将像使用 `copy()` 或 `copy_backward()` 一样被复制（参见第 11.6.1 节，第 557 页）。

- 它们返回目标范围中最后一个复制元素之后的位置（即第一个未被覆盖的元素）。
- 对于 `move()`，`destBeg` 不应属于 `[sourceBeg,sourceEnd)`。对于 `move_backward()`，`destEnd` 不应属于 `[sourceBeg,sourceEnd)`。

`move()` 正向遍历序列，而 `move_backward()` 反向遍历序列。这一差异仅在源范围和目标范围重叠时才重要。

- 要将子范围移动到前面，请使用 `move()`。因此，对于 `move()`，`destBeg` 应位于 `sourceBeg` 之前。
- 要将子范围移动到后面，请使用 `move_backward()`。因此，对于 `move_backward()`，`destEnd` 应位于 `sourceEnd` 之后。

因此，每当第三个参数是由前两个参数指定的源范围中的一个元素时，请使用另一个参数。请注意，切换到另一个算法意味着从传递目标范围的开头切换到传递目标范围的结尾。有关演示相应复制算法差异的示例，请参见第 11.6.1 节，第 559 页。

- 调用者必须确保目标范围足够大，或者使用插入迭代器。
- 这些算法自 C++11 起可用。
- 复杂度：线性（`numElems` 次移动赋值）。

以下文档演示了 `move()` 的一些简单调用。它是 `algo/copy1.cpp`（参见第 11.6.1 节，第 558 页）的改进示例，在可能的地方使用 `move()` 代替 `copy()`：

```
// algo/move1.cpp
#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<string> coll1 = { "Hello", "this", "is", "an", "example" };
    list<string> coll12;

    // copy elements of coll1 into coll12
    // - use back inserter to insert instead of overwrite
    // - use copy() because the elements in coll1 are used again
    copy (coll1.begin(), coll1.end(),        // source range
          back_inserter(coll12));            // destination range

    // print elements of coll12
    // - copy elements to cout using an ostream iterator
    // - use move() because these elements in coll12 are not used again
    copy (coll12.begin(), coll12.end(),      // source range
          ostream_iterator<string>(cout, " ")); // destination range
    cout << endl;

    // copy elements of coll1 into coll12 in reverse order
    // - now overwriting (coll12.size() still fits)
    // - use move() because the elements in coll1 are not used again
    move (coll1.rbegin(), coll1.crend(),     // source range
          coll12.begin());                   // destination range

    // print elements of coll12 again
    // - use move() because the elements in coll12 are not used again
    move (coll12.cbegin(), coll12.cend(),    // source range
          ostream_iterator<string>(cout, " ")); // destination range
    cout << endl;
}
```

请注意，由于使用了 move()，coll12 中的元素在第一次输出后处于未定义状态。但是，coll12 仍然有 5 个元素的大小，因此我们可以用第二次 move() 调用覆盖这些元素。程序的输出如下：

```
Hello this is an example
example an is this Hello
```

## 11.6.3 转换和组合元素

transform() 算法提供两种功能：

- 1. 第一种形式有四个参数。它将元素从源范围转换到目标范围。因此，这种形式在一步中完成复制和修改。
- 2. 第二种形式有五个参数。它将两个源序列中的元素组合起来，并将结果写入目标范围。

### 转换元素

```
OutputIterator
transform (InputIterator sourceBeg, InputIterator sourceEnd,
           OutputIterator destBeg,
           UnaryFunc op)
```

- 对源范围 [sourceBeg,sourceEnd) 中的每个元素调用 op(elem)，并将 op 的每个结果写入从 destBeg 开始的目标范围：
- 返回目标范围中最后一个转换元素之后的位置（即第一个未被结果覆盖的元素）。
- 调用者必须确保目标范围足够大，或者使用插入迭代器。
- sourceBeg 和 destBeg 可以相同。因此，如同 for_each() 一样，你可以使用此算法来修改序列中的元素。有关此类用法，请参见与 for_each() 算法的比较（第 11.2.2 节，第 509 页）。
- 要将匹配特定条件的元素替换为特定值，请使用 replace() 算法（参见第 11.6.6 节，第 571 页）。
- 复杂度：线性（numElems 次 op() 调用）。

以下程序演示了如何使用这种 transform()：

```
// algo/transform1.cpp
#include "algostuff.hpp"
using namespace std;
using namespace std::placeholders;

int main()
{
    vector<int> coll1;
    list<int> coll2;
```

