

只要 pos 未到达容器元素的末尾，循环就会继续：

```cpp
pos != coll.end()
```

这里，pos 与所谓的“尾后迭代器”进行比较，该迭代器表示最后一个元素之后的位置。在循环运行期间，递增运算符 ++pos 将迭代器 pos 导航到下一个元素。

总的来说，pos 从第一个元素开始，逐个元素进行迭代，直到到达末尾（图 6.5）。如果容器没有元素，循环不会运行，因为 coll.begin() 将等于 coll.end()。

![](img/12dcf0d57e9ed461434b4913ccb9487f_205_0.png)

图 6.5. 迭代器 pos 遍历列表中的元素

在循环体中，表达式 *pos 表示当前元素。在本示例中，它被写入标准输出 cout，后跟一个空格字符。你不能修改元素，因为使用了 const_iterator。因此，从迭代器的角度来看，元素是常量。但是，如果你使用非 const 迭代器且元素类型也是非 const 的，则可以更改值。例如：

```cpp
//make all characters in the list uppercase
list<char>::iterator pos;
for (pos = coll.begin(); pos != coll.end(); ++pos) {
    *pos = toupper(*pos);
}
```

如果使用迭代器遍历（无序）映射和多重映射的元素，pos 同样会引用键/值对。因此，表达式

```cpp
pos->second
```

将返回键/值对的第二部分，即元素的值，而

```cpp
pos->first
```

将返回其（常量）键。

## ++pos 与 pos++

请注意，这里使用前递增运算符（前缀 ++）将迭代器移动到下一个元素。其原因是，它的性能可能优于后递增运算符。后者在内部涉及一个临时对象，因为它必须返回迭代器的旧位置。出于这个原因，通常更倾向于使用 `++pos` 而不是 `pos++`。因此，你应该避免以下版本：

```cpp
for ( pos = coll.begin(); pos != coll.end(); pos++ ) {
    ...                            // OK, but slightly slower
}
```

这类性能改进几乎总是无关紧要。因此，不要将此建议理解为你应该不惜一切代价避免即使是微小的性能损失。可读性和可维护性远比优化后的性能重要。这里的关键点是，在这种情况下，你偏好前递增而非后递增版本并不会付出代价。出于这个原因，一般来说，偏好使用前递增和前递减运算符是一个很好的建议。

## `cbegin()` 和 `cend()`

自 C++11 起，我们可以使用关键字 `auto`（参见第 3.1.2 节，第 14 页）来指定迭代器的确切类型（前提是你在声明迭代器时对其进行初始化，以便其类型可以从初始值推导出来）。因此，通过直接用 `begin()` 初始化迭代器，你可以使用 `auto` 来声明其类型：

```cpp
for ( auto pos = coll.begin(); pos != coll.end(); ++pos ) {
    cout << *pos << ' ';
}
```

如你所见，使用 `auto` 的一个优点是代码更加简洁。如果不使用 `auto`，在循环内声明迭代器如下所示：

```cpp
for ( list<char>::const_iterator pos = coll.begin();
       pos != coll.end();
      ++pos ) {
    cout << *pos << ' ';
}
```

另一个优点是，循环对于诸如更改容器类型等代码修改具有鲁棒性。然而，缺点是迭代器失去了 const 属性，这可能会增加意外赋值的风险。使用

```cpp
auto pos = coll.begin()
```

`pos` 变成了一个非 const 迭代器，因为 `begin()` 返回类型为 `cont::iterator` 的对象。为了确保仍然使用常量迭代器，自 C++11 起，`cbegin()` 和 `cend()` 作为容器函数提供。它们返回类型为 `cont::const_iterator` 的对象。

总结这些改进，自 C++11 起，一个不使用基于范围的 for 循环而允许遍历容器中所有元素的循环可能如下所示：

```cpp
for ( auto pos = coll.cbegin(); pos != coll.cend(); ++pos ) {
    ...
}
```

## 基于范围的 for 循环与迭代器

在介绍了迭代器之后，我们可以解释基于范围的 for 循环的确切行为。实际上，对于容器来说，基于范围的 for 循环只不过是一个便利接口，它被定义用于遍历传递的范围/集合中的所有元素。在每个循环体中，实际元素由当前迭代器所引用的值进行初始化。

因此，

```cpp
for (type elem : coll) {
    ...
}
```

会被解释为

```cpp
for (auto pos=coll.begin(), end=coll.end(); pos!=end; ++pos) {
    type elem = *pos;
    ...
}
```

现在我们可以理解为什么应该将 elem 声明为常量引用，以避免不必要的副本。否则，elem 将作为 pos 的副本进行初始化。详情请参见第 3.1.4 节，第 17 页。

## 6.3.1 使用关联容器和无序容器的更多示例

在介绍了迭代器之后，我们可以展示一些使用关联容器的示例程序，而不使用 C++11 的某些语言特性，例如基于范围的 for 循环、auto 和初始化列表。此外，这里使用的特性在 C++11 中对于某些特殊需求也可能很有用。

### C++11 之前使用 Set

第一个示例展示了如何在不提供 C++11 特性的情况下，将元素插入 set 并使用迭代器打印它们：

```cpp
// stl/set1.cpp
#include <set>
#include <iostream>

int main()
{
        // type of the collection
        typedef std::set<int> IntSet;

        IntSet coll;              // set container for int values

// insert elements from 1 to 6 in arbitrary order
// - note that there are two calls of insert() with value 1
coll.insert(3);
coll.insert(1);
coll.insert(5);
coll.insert(4);
coll.insert(1);
coll.insert(6);
coll.insert(2);

// print all elements
// - iterate over all elements
for (IntSet::const_iterator pos = coll.begin(); pos != coll.end(); ++pos) {
    std::cout << *pos << ' ';
}
std::cout << std::endl;
}
```

与往常一样，包含指令定义了 set 的所有必要类型和操作：

```cpp
#include <set>
```

容器的类型在多个地方使用，因此首先定义了一个较短的类型名：

```cpp
typedef set<int> IntSet;
```

该语句将 IntSet 定义为 int 类型元素的 set。该类型使用默认排序标准，即使用 operator < 对元素进行排序，因此元素按升序排列。要按降序排序或使用完全不同的排序标准，可以将其作为第二个模板参数传递。例如，以下语句定义了一个按降序排序元素的 set 类型：

```cpp
typedef set<int, greater<int>> IntSet;
```

greater<> 是一个预定义的函数对象，在第 6.10.2 节（第 239 页）中讨论。对于仅使用对象部分数据（例如 ID）的排序标准，请参见第 10.1.1 节（第 476 页）。所有关联容器都提供 insert() 成员函数来插入新元素：

```cpp
coll.insert(3);
coll.insert(1);
...
```

自 C++11 起，我们可以简单地调用：

```cpp
coll.insert ({ 3, 1, 5, 4, 1, 6, 2 });
```

每个插入的元素都会根据排序标准自动获得正确的位置。你不能使用为序列容器提供的 push_back() 或 push_front() 函数。在这里它们没有意义，因为你无法指定新元素的位置。在以任意顺序插入所有值后，容器的状态如图 6.6 所示。元素被排序到容器的内部树结构中，因此相对于当前排序标准，元素的左子节点值始终较小，元素的右子节点值始终较大。set 中不允许重复项，因此容器中只包含一次值 1。

![](img/12dcf0d57e9ed461434b4913ccb9487f_209_0.png)

要打印容器中的元素，你使用与之前列表示例相同的循环。一个迭代器遍历所有元素并打印它们：

```cpp
IntSet::const_iterator pos;
for (pos = coll.begin(); pos != coll.end(); ++pos) {
    cout << *pos << ' ';
}
```

![](img/12dcf0d57e9ed461434b4913ccb9487f_209_1.png)

因为迭代器由容器定义，即使容器的内部结构更复杂，它也能做正确的事情。例如，如果迭代器引用第三个元素，运算符 ++ 会移动到顶部的第四个元素。在下一次调用运算符 ++ 后，迭代器引用底部的第五个元素（图 6.7）。程序的输出如下：

```cpp
1 2 3 4 5 6
```

