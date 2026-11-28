

对于输入迭代器，运算符 `==` 和 `!=` 仅用于检查迭代器是否等于尾后迭代器。之所以需要这样做，是因为处理输入迭代器的操作通常执行以下操作：

```
InputIterator pos, end;

while (pos != end) {
    ... // read-only access using *pos
    ++pos;
}
```

不能保证两个都不是 *尾后* 迭代器的不同迭代器在指向不同位置时比较不相等。（此要求是与前向迭代器一起引入的。）还要注意，对于输入迭代器，后自增运算符 `iter++` 不需要返回任何内容。但是，通常它会返回旧位置。你应始终优先使用前自增运算符而非后自增运算符，因为前者性能可能更好。这是因为前自增运算符不必返回必须存储在临时对象中的旧值。因此，对于任何迭代器 `pos`（以及任何抽象数据类型），你应优先使用 `++pos` // 可以且快速 而非 `pos++` // 可以，但不够快。同样的规则也适用于自减运算符，只要它们已定义（对于输入迭代器则未定义）。

### 9.2.3 前向迭代器

前向迭代器是提供前向读取额外保证的输入迭代器。*表 9.4* 总结了前向迭代器的操作。

| 表达式 | 效果 |
| :--- | :--- |
| `*iter` | 提供对实际元素的访问 |
| `iter->member` | 提供对实际元素成员的访问 |
| `++iter` | 向前移动（返回新位置） |
| `iter++` | 向前移动（返回旧位置） |
| `iter1 == iter2` | 返回两个迭代器是否相等 |
| `iter1 != iter2` | 返回两个迭代器是否不相等 |
| `TYPE()` | 创建迭代器（默认构造函数） |
| `TYPE(iter)` | 复制迭代器（拷贝构造函数） |
| `iter1 = iter2` | 赋值迭代器 |

*表 9.4. 前向迭代器的操作*

与输入迭代器不同，可以保证对于引用同一元素的两个前向迭代器，运算符 == 返回 true，并且在两者都递增后它们将引用相同的值。例如：

```
ForwardIterator pos1, pos2;
pos1 = pos2 = begin; // both iterators refer to the same element
if (pos1 == end) {
    ++pos1; // pos1 is one element ahead
    while (pos1 != end) { // pos1 refer to the same element
        if (*pos1 == *pos2) {
            ... // process adjacent duplicates
            ++pos1;
            ++pos2;
        }
    }
}
```

前向迭代器由以下对象和类型提供：

- 类 <forward_list>
- 无序容器

但是，对于无序容器，库可以提供双向迭代器代替（参见第 7.9.1 节，第 357 页）。

满足输出迭代器要求的前向迭代器是可变前向迭代器，可用于读取和写入。

### 9.2.4 双向迭代器

双向迭代器是前向迭代器，提供额外的向后遍历元素的能力。因此，它们提供自减运算符以向后移动（表 9.5）。

| 表达式 | 效果 |
|---|---|
| `--iter` | 向后移动（返回新位置） |
| `iter--` | 向后移动（返回旧位置） |

表 9.5. 双向迭代器的附加操作

双向迭代器由以下对象和类型提供：

- 类 list<>
- 关联容器

满足输出迭代器要求的双向迭代器是可变双向迭代器，可用于读取和写入。

### 9.2.5 随机访问迭代器

随机访问迭代器提供双向迭代器的所有能力，加上随机访问能力。因此，它们提供用于*迭代器算术*（符合普通指针的*指针算术*）的运算符。也就是说，它们可以加减偏移量、处理差值，并使用关系运算符（如 < 和 >）比较迭代器。*表 9.6* 列出了随机访问迭代器的附加操作。

| 表达式 | 效果 |
| :--- | :--- |
| `iter[n]` | 提供对索引为 `n` 的元素的访问 |
| `iter += n` | 向前移动 `n` 个元素（如果 `n` 为负，则向后移动） |
| `iter -= n` | 向后移动 `n` 个元素（如果 `n` 为负，则向前移动） |
| `iter + n` | 返回第 `n` 个下一个元素的迭代器 |
| `n + iter` | 返回第 `n` 个下一个元素的迭代器 |
| `iter - n` | 返回第 `n` 个前一个元素的迭代器 |
| `iter1 - iter2` | 返回 `iter1` 和 `iter2` 之间的距离 |
| `iter1 < iter2` | 返回 `iter1` 是否在 `iter2` 之前 |
| `iter1 > iter2` | 返回 `iter1` 是否在 `iter2` 之后 |
| `iter1 <= iter2` | 返回 `iter1` 是否不在 `iter2` 之后 |
| `iter1 >= iter2` | 返回 `iter1` 是否不在 `iter2` 之前 |

*表 9.6. 随机访问迭代器的附加操作*

随机访问迭代器由以下对象和类型提供：

- 支持随机访问的容器（`array`、`vector`、`deque`）
- 字符串（`string`、`wstring`）
- 普通 C 风格数组（指针）

以下程序展示了随机访问迭代器的特殊能力：

## 9.2 迭代器类别

```cpp
// iter/itercategory1.cpp
#include <vector>
#include <iostream>
using namespace std;

int main()
{
    vector<int> coll;

    // insert elements from -3 to 9
    for (int i=-3; i<=9; ++i) {
        coll.push_back (i);
    }

    // print number of elements by processing the distance between beginning and end
    // - NOTE: uses operator - for iterators
    cout << "number/distance: " << coll.end()-coll.begin() << endl;

    // print all elements
    // - NOTE: uses operator < instead of operator !=
    vector<int>::iterator pos;
    for (pos=coll.begin(); pos<coll.end(); ++pos) {
        cout << *pos << ' ';
    }
    cout << endl;

    // print all elements
    // - NOTE: uses operator [] instead of operator *
    for (int i=0; i<coll.size(); ++i) {
        cout << coll.begin()[i] << ' ';
    }
    cout << endl;

    // print every second element
    // - NOTE: uses operator +=
    for (pos = coll.begin(); pos < coll.end()-1; pos += 2) {
        cout << *pos << ' ';
    }
    cout << endl;
}
```

程序的输出如下：

```
number/distance: 13
-3 -2 -1 0 1 2 3 4 5 6 7 8 9
-3 -2 -1 0 1 2 3 4 5 6 7 8 9
-3 -1 1 3 5 7
```

此示例不适用于（前向）列表、（无序）集合和（无序）映射，因为所有标记为 "NOTE:" 的操作仅适用于随机访问迭代器。特别是，请记住，仅可在随机访问迭代器的循环中使用运算符 < 作为结束条件。

请注意，在最后一个循环中，以下表达式要求 coll 至少包含一个元素：

```
pos < coll.end()-1
```

如果集合为空，coll.end()-1 将是 coll.begin() 之前的位置。比较可能仍然有效，但严格来说，将迭代器移动到开头之前会导致未定义行为。同样，如果表达式 pos += 2 将迭代器移动到集合 end() 之外，也可能导致未定义行为。因此，将最终循环更改为以下内容非常危险，因为如果集合包含奇数个元素，这会导致未定义行为（图 9.2）：

```
for (pos = coll.begin(); pos < coll.end(); pos += 2) {
    cout << *pos << ' ';
}
```

![](img/8a9501e41ef5a1a81950dd243b7e272b_468_0.png)

图 9.2. 将迭代器递增多个元素

满足输出迭代器要求的随机访问迭代器是*可变*随机访问迭代器，可用于读取和写入。

### 9.2.6 向量迭代器的自增和自减问题

使用迭代器的自增和自减运算符包含一个奇怪的问题。通常，你可以对临时迭代器进行自增和自减。但是，对于数组、向量和字符串，在某些平台上这可能不符合规范。请考虑以下示例：

```
std::vector<int> coll;
...
// sort, starting with the second element
// NONPORTABLE version
if (coll.size() > 1) {
    std::sort(++coll.begin(), coll.end());
}
```

取决于平台，++coll.begin() 的编译可能会失败。但是，例如，如果使用 deque 而不是 vector，编译总是会成功。

这个奇怪问题的原因在于，向量、数组和字符串的迭代器可能被实现为普通指针。对于所有基本数据类型（例如指针），不允许修改临时值。但是，对于结构体和类，则允许这样做。因此，如果迭代器被实现为普通指针，编译会失败；如果被实现为类，则会成功。

