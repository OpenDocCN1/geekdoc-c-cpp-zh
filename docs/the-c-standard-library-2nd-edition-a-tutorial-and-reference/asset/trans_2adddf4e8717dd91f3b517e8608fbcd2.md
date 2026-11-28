

## 7.10 其他 STL 容器

STL 是一个框架。除了标准容器类之外，STL 还允许你使用其他数据结构作为容器。你可以使用 `strings` 或普通数组作为 STL 容器，也可以编写并使用满足特殊需求的特殊容器。这样做的好处是，你可以利用自己的类型受益于算法，例如排序或合并。这样的框架是 *开闭原则* 的一个很好的例子：对扩展开放；对修改关闭。

使容器“具备 STL 兼容性”有三种不同的方法：

- 1. **侵入式方法。**<sup>18</sup> 你只需提供 STL 容器所需的接口。特别是，你需要容器的常规成员函数，例如 `begin()` 和 `end()`。这种方法是侵入式的，因为它要求容器以特定方式编写。

- 2. **非侵入式方法。**<sup>18</sup> 你编写或提供特殊迭代器，这些迭代器用作算法与特殊容器之间的接口。这种方法是非侵入式的。它只需要能够遍历容器的所有元素，这是任何容器以某种方式都提供的能力。

- 3. **包装器方法。** 结合前两种方法，你编写一个包装器类，用 STL 容器类似的接口封装任何数据结构。

本小节首先讨论作为标准容器的字符串，这是侵入式方法的一个示例。然后介绍一种使用非侵入式方法的重要标准容器：普通 C 风格数组。不过，你也可以使用包装器方法来访问普通数组的数据。

任何想要编写 STL 容器的人可能还希望支持基于不同分配器进行参数化的能力。C++ 标准库提供了一些特殊函数和类，用于与分配器和未初始化内存进行编程。详情请参见第 19.3 节，第 1026 页。

### 7.10.1 作为 STL 容器的字符串

C++ 标准库的字符串类（在第 13 章中介绍和讨论）是编写 STL 容器的侵入式方法的一个示例。字符串可以被视为字符容器。字符串内部的字符构成一个序列，你可以遍历该序列来处理单个字符。因此，标准字符串类提供了 STL 的容器接口。它们提供 `begin()` 和 `end()` 成员函数，返回随机访问迭代器以遍历字符串。字符串类还为迭代器和迭代器适配器提供了一些操作。例如，提供了 `push_back()` 以启用后插入器的使用。

请注意，从 STL 的角度来看，字符串处理有些不同寻常。通常你将字符串作为整个对象来处理（传递、复制或赋值字符串）。但是，当关注单个字符处理时，使用 STL 算法的能力可能会有所帮助。例如，你可以使用 istream 迭代器读取字符，或者通过将字符转换为大写或小写来转换字符串字符。此外，通过使用 STL 算法，你可以为字符串使用特殊的比较准则。标准字符串接口不提供该能力。第 13.2.14 节，第 684 页，更详细地讨论了字符串的 STL 方面并给出了示例。

> <sup>17</sup> 我最初是从罗伯特·C·马丁那里听说 *开闭原则* 的，而他本人是从伯特兰·梅耶那里听说的。
> <sup>18</sup> 有时会使用 *侵入式* 和 *非侵入式* 这两个术语，而不是 *侵入性* 和 *非侵入性*。

### 7.10.2 作为 STL 容器的普通 C 风格数组

你可以使用普通 C 风格数组作为 STL 容器。但是，普通 C 风格数组不是类，因此它们不提供 begin() 和 end() 等成员函数，而且你无法为它们定义成员函数。在这里，必须使用非侵入式方法或包装器方法。

使用非侵入式方法很简单。你只需要能够使用 STL 迭代器接口遍历数组元素的对象。这样的迭代器已经存在：普通指针。STL 的一个设计决定是为迭代器使用指针接口，以便你可以将普通指针用作迭代器。这再次体现了纯抽象的通用概念：任何表现得像迭代器的东西都是迭代器。事实上，指针是随机访问迭代器（参见第 9.2.5 节，第 438 页）。以下示例演示了如何自 C++11 起使用 C 风格数组作为 STL 容器：

```cpp
// cont/cstylearray1.cpp

#include <iterator>
#include <vector>
#include <iostream>

int main()
{
    int vals[] = { 33, 67, -4, 13, 5, 2 };

    //use begin() and end() for ordinary C arrays
    std::vector<int> v(std::begin(vals), std::end(vals));

    //use global begin() and end() for containers:
    std::copy (std::begin(v), std::end(v),
               std::ostream_iterator<int>(std::cout, " "));
    std::cout << std::endl;
}
```

在这里，我们使用在 <iterator> 和每个容器头文件中定义的辅助函数，它允许为普通 C 风格数组使用全局 begin() 和 end()。如你所见，对于任何普通 C 风格数组，vals std::begin() 和 std::end() 会产生相应的 begin 和 end，以便在 STL 框架中使用：

```
int vals[] = { 33, 67, -4, 13, 5, 2 };
```

```
std::begin(vals) // yields vals
std::end(vals) // yields vals+NumOfElementsIn(vals)
```

这些函数也被重载，因此你可以使用 STL 容器或所有提供 begin() 和 end() 作为成员函数的类：

```
std::vector<int> v;
```

```
std::begin(v) // yields v.begin()
std::end(v) // yields v.end()
```

程序的输出如下：

33 67 -4 13 5 2

在 C++11 之前，你必须将原始指针传递给算法，因为未全局提供 begin() 和 end()。例如：

```cpp
// cont/cstylearrayold.cpp
#include <iostream>
#include <algorithm>
#include <functional>
#include <iterator>
using namespace std;

int main()
{
    int coll[] = { 5, 6, 2, 4, 1, 3 };

    // square all elements
    transform (coll, coll+6, // first source
               coll, // second source
               coll, // destination
               multiplies<int>()); // operation

    // sort beginning with the second element
    sort (coll+1, coll+6);

    // print all elements
    copy (coll, coll+6,
          ostream_iterator<int>(cout, " "));
    cout << endl;
}
```

你必须小心传递数组的正确结束位置，这里通过使用 coll+6 来完成。和往常一样，你必须确保范围的结束位置是最后一个元素之后的位置。

程序的输出如下：

25 1 4 9 16 36

关于使用普通 C 风格数组的更多示例，请参见第 11.7.2 节，第 579 页，以及第 11.10.2 节，第 620 页。

## 7.11 实现引用语义

一般来说，STL 容器类提供值语义而不是引用语义。因此，容器会创建其包含元素的内部副本，并返回这些元素的副本。第 6.11.2 节，第 245 页，讨论了这种方法的优缺点并涉及其后果。总结一下，如果你希望在 STL 容器中使用引用语义——无论是因为复制元素代价高昂，还是因为相同元素将由不同集合共享——你应该使用一个避免可能错误的智能指针类。此外，还可以使用引用包装器。

### 使用共享指针

如在第 5.2 节，第 76 页中介绍，C++ 标准库提供了不同的智能指针类。为了在不同容器之间共享对象，类 shared_ptr<> 是合适的智能指针类。为此使用它的方式如下：

```cpp
// cont/refsem1.cpp

#include <iostream>
#include <string>
#include <set>
#include <deque>
#include <algorithm>
#include <memory>

class Item {
private:
    std::string name;
    float price;
public:
    Item (const std::string& n, float p = 0) : name(n), price(p) {
    }
    std::string getName () const {
        return name;
    }
}

