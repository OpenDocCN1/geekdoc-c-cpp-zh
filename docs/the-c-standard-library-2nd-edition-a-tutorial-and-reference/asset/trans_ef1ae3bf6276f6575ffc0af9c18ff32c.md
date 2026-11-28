
如下：与其在整个源范围中搜索两个值，不如在搜索过程中找出哪个值先出现。例如：

```
pos25 = find (coll.begin(), coll.end(), // range
              25);                      // value
pos35 = find (coll.begin(), pos25,      // range
              35);                      // value

if (pos25 != coll.end() && pos35 != pos25) {
    // pos35 is in front of pos25
    // so, only [pos35,pos25) is valid
    ...
}
else {
    pos35 = find (pos25, coll.end(),    // range
                  35);                  // value
    if (pos35 != coll.end()) {
        // pos25 is in front of pos35
        // so, only [pos25,pos35) is valid
        ...
    }
    else { // 25 and/or 35 not found
        ...
    }
}
```

与之前的版本不同，你不再在coll的所有元素的完整范围中搜索35。相反，你先从开头搜索到pos25。然后，如果未找到，就在pos25之后包含剩余元素的部分中搜索它。结果，你就知道哪个迭代器位置先出现，哪个子范围是有效的。

此实现效率不高。查找值为25或35的第一个元素的更高效方法是直接搜索该条件。你可以使用find_if()并传递一个lambda（参见第3.1.10节，第28页），定义对coll中每个元素求值的标准：

```
pos = find_if (coll.begin(), coll.end(), // range
               [](int i) {               // criterion
                   return i == 25 || i == 35;
               });

if (pos == coll.end()) {
    // no element with value 25 or 35 found
    ...
}
else if (*pos == 25) {
// element with value 25 comes first
pos25 = pos;
pos35 = find (++pos, coll.end(),    // range
              35);                  // value
...
}
else {
  // element with value 35 comes first
  pos35 = pos;
  pos25 = find (++pos, coll.end(),    // range
              25);                  // value
  ...
}
```

这里，特殊的lambda表达式

```
[](int i) {
  return i == 25 || i == 35;
}
```

被用作标准，允许搜索值为25或35的第一个元素。STL中lambda的用法在第6.9节（第229页）介绍，在第10.3节（第499页）详细讨论。

## 6.4.2 处理多个范围

多个算法处理多个范围。在这种情况下，你通常只需为第一个范围定义起始和结束位置。对于所有其他范围，只需传递它们的起始位置。其他范围的结束位置由第一个范围中的元素数量决定。例如，以下equal()调用将集合coll1的所有元素与coll2的元素逐个比较，从coll2的第一个元素开始：

```
if (equal (coll1.begin(), coll1.end(), // first range
           coll2.begin())) {            // second range
  ...
}
```

因此，与coll1元素比较的coll2元素数量由coll1中的元素数量间接指定（参见图6.9）。

这导致一个重要的后果：当你为多个范围调用算法时，请确保第二个及后续范围至少包含与第一个范围一样多的元素。特别是，请确保目标范围足够大，以供写入集合的算法使用。

![](img/8a9501e41ef5a1a81950dd243b7e272b_236_0.png)

图6.9. 遍历两个范围的算法

考虑以下程序：

```
// stl/copybug.cpp

#include <algorithm>
#include <list>
#include <vector>
using namespace std;

int main()
{
    list<int> coll1 = { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
    vector<int> coll2;

    // RUNTIME ERROR:
    // - overwrites nonexisting elements in the destination
    copy (coll1.begin(), coll1.end(), // source
          coll2.begin()); // destination
    ...
}
```

这里调用了copy()算法。它只是将第一个范围的所有元素复制到目标范围。通常，第一个范围定义起始和结束位置，而第二个范围只指定起始位置。但是，该算法是覆盖而不是插入。因此，该算法要求目标有足够的元素可被覆盖。如果空间不足，如本例所示，结果是未定义行为。在实践中，这通常意味着你会覆盖coll1.end()之后的所有内容。如果你运气好，会发生崩溃，至少你知道自己做错了什么。然而，你可以通过使用STL的安全版本来“碰运气”，该版本将未定义行为定义为导致某个错误处理过程（参见第6.12.1节，第247页）。

为避免这些错误，你可以（1）确保进入时目标有足够的元素，或（2）使用插入迭代器。插入迭代器在第6.5.1节（第210页）介绍。我将首先解释如何修改目标，使其在进入时足够大。

为使目标足够大，你必须要么以正确的大小创建它，要么显式更改其大小。这两种替代方案仅适用于某些序列容器（vector、deque、list和forward_list）。然而，对于其他容器这并非真正的问题，因为关联容器和无序容器不能用作覆盖算法的目标（第6.7.2节，第221页解释了原因）。以下程序展示了如何增加容器的大小：

```cpp
// stl/copy1.cpp

#include <algorithm>
#include <list>
#include <vector>
#include <deque>
using namespace std;

int main()
{
    list<int> coll1 = { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
    vector<int> coll2;

    // resize destination to have enough room for the overwriting algorithm
    coll2.resize (coll1.size());

    // copy elements from first into second collection
    // overwrites existing elements in destination
    copy (coll1.cbegin(), coll1.cend(),     // source
          coll2.begin());                     // destination

    // create third collection with enough room
    // initial size is passed as parameter
    deque<int> coll3(coll1.size());

    // copy elements from first into third collection
    copy (coll1.cbegin(), coll1.cend(),     // source
          coll3.begin());                    // destination
}
```

这里，resize()用于更改现有容器coll2中的元素数量：coll2.resize (coll1.size());

随后，coll3使用特殊的初始大小进行初始化，以便有足够的空间容纳coll1的所有元素：
```cpp
deque<int> coll3(coll1.size());
```

请注意，调整大小和初始化大小都会创建新元素。这些元素由其默认构造函数初始化，因为未向它们传递参数。你可以为构造函数和resize()都传递一个额外参数来初始化新元素。

## 6.5 迭代器适配器

迭代器是纯粹的抽象：任何表现得像迭代器的东西都是迭代器。因此，你可以编写具有迭代器接口但做完全不同事情的类。C++标准库提供了几个预定义的特殊迭代器：迭代器适配器。它们不仅仅是辅助类；它们为整个概念提供了更多的能力。

以下小节介绍了以下迭代器适配器：

- 1. 插入迭代器
- 2. 流迭代器
- 3. 反向迭代器
- 4. 移动迭代器（自C++11起）

第9.4节（第448页）详细介绍了它们。

### 6.5.1 插入迭代器

插入迭代器（或称插入器）用于让算法以插入模式而非覆盖模式运行。特别是，插入器解决了算法向空间不足的目标写入的问题：它们会让目标相应地增长。

插入迭代器在内部重新定义其接口如下：

- 如果向其元素赋值，它们会将该值插入到所属的集合中。三种不同的插入迭代器在元素插入位置方面具有不同的能力——在前面、在末尾或在给定位置。
- 调用前进一步是空操作。

有了这个接口，它们属于输出迭代器类别，该类别只能在向前迭代时写入/赋值（有关迭代器类别的详细信息，请参见第9.2节，第433页）。

考虑以下示例：

```cpp
// stl/copy2.cpp
#include <algorithm>
#include <iterator>
#include <list>
#include <vector>
#include <deque>
```
