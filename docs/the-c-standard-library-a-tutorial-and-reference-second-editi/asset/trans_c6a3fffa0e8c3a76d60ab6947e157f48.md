

```cpp
// stl/multiset1.cpp
#include <set>
#include <string>
#include <iostream>
using namespace std;

int main()
{
    multiset<string> cities {
        "Braunschweig", "Hanover", "Frankfurt", "New York",
        "Chicago", "Toronto", "Paris", "Frankfurt"
    };

    // print each element:
    for (const auto& elem : cities) {
        cout << elem << " ";
    }
    cout << endl;

    // insert additional values:
    cities.insert({"London", "Munich", "Hanover", "Braunschweig"});

    // print each element:
    for (const auto& elem : cities) {
        cout << elem << " ";
    }
    cout << endl;
}
```

在头文件 <set> 中声明集合类型后，我们可以将 cities 声明为字符串的 multiset：

```cpp
multiset<string> cities
```

声明后，几个元素被传递用于初始化，随后使用初始化列表进行插入（参见第 3.1.3 节，第 15 页）。要打印所有元素，我们使用基于范围的 for 循环（参见第 3.1.4 节，第 17 页）。请注意，我们将元素声明为 const auto&，这意味着我们从容器中推导元素类型（参见第 3.1.2 节，第 14 页），并避免为循环体调用的每个元素创建副本。

在内部，所有元素都已排序，因此第一个输出如下：

```
Braunschweig Chicago Frankfurt Frankfurt Hanover New York
Paris Toronto
```

第二个输出是：如您所见，因为我们使用 multiset 而不是 set，所以允许重复项。如果我们声明的是 set 而不是 multiset，每个值只会打印一次。如果我们使用 unordered multiset，元素的顺序将是未定义的（参见第 6.2.3 节，第 182 页）。

## 使用映射和多重映射的示例

以下示例演示了映射和多重映射的用法：

```cpp
// stl/multimap1.cpp

#include <map>
#include <string>
#include <iostream>
using namespace std;

int main()
{
    multimap<int,string> coll;      // container for int/string values

    // insert some elements in arbitrary order
    // - a value with key 1 gets inserted twice
    coll = { {5,"tagged"},
             {2,"a"},
             {1,"this"},
             {4,"of"},
             {6,"strings"},
             {1,"is"},
             {3,"multimap"} };

    // print all element values
    // - element member second is the value
    for (auto elem : coll) {
        cout << elem.second << ' ';
    }
    cout << endl;
}
```

在包含 <map> 后，声明了一个具有 int 作为键、string 作为值的映射：

```cpp
multimap<int,string> coll;
```

因为映射和多重映射的元素是键/值对，所以声明、插入和元素访问略有不同：

- 首先，要初始化（或赋值或插入）元素，必须传递键/值对，这里是通过赋值嵌套初始化列表来完成的。内部列表定义每个元素的键和值；外部列表将所有这些元素分组。因此，{5, "tagged"} 指定了插入的第一个元素。

- 处理元素时，您同样需要处理键/值对。实际上，元素的类型是 pair<const key, value>（pair 类型在第 5.1.1 节，第 60 页中介绍）。键是常量，因为对其值的任何修改都会破坏元素的顺序，这些元素由容器自动排序。因为 pair 没有输出运算符，所以您无法将其作为整体打印。相反，您必须访问 pair 结构的成员，它们分别称为 first 和 second。

因此，以下表达式产生键/值对的第二部分，即多重映射元素的值：

`elem.second`

同样，以下表达式产生键/值对的第一部分，即多重映射元素的键：

`elem.first`

结果，程序有以下输出：

`this is a multimap of tagged strings`

在 C++11 之前，对等价元素（具有相同键的元素）的顺序没有明确保证。因此，在 C++11 之前，"this" 和 "is" 的顺序可能相反。C++11 保证新插入的元素会插入到 multiset 和 multimap 已包含的等价元素之后。此外，如果调用 insert()、emplace() 或 erase()，等价元素的顺序保证保持稳定。

## 关联容器的其他示例

第 6.2.4 节，第 185 页，给出了使用映射的示例，该映射可用作所谓的关联数组。

第 7.7 节详细讨论了集合和多重集合，并附有其他示例。第 7.8 节详细讨论了映射和多重映射，并附有其他示例。

多重映射也可用作字典。有关示例，请参见第 7.8.5 节，第 348 页。

## 6.2.3 无序容器

在无序容器中，元素没有定义的顺序。因此，如果插入三个元素，遍历容器中所有元素时它们可能具有任何顺序。如果插入第四个元素，先前插入元素的顺序可能会改变。唯一重要的是特定元素在容器中的某个位置。即使两个容器内部具有相同的元素，顺序也可能不同。可以将其视为一个袋子。

无序容器通常实现为哈希表（图 6.3）。因此，在内部，容器是链表数组。使用哈希函数，处理数组中元素的位置。目标是每个元素都有自己的位置，以便您可以快速访问

![](img/12dcf0d57e9ed461434b4913ccb9487f_195_0.png)

图 6.3. 无序容器是哈希表

每个元素，前提是哈希函数足够快。但由于这种快速的完美哈希函数并不总是可能，或者可能要求数组消耗大量内存，多个元素可能具有相同的位置。出于这个原因，数组中的元素是链表，因此您可以在每个数组位置存储多个元素。

无序容器的主要优势是，查找具有特定值的元素比关联容器更快。事实上，使用无序容器提供摊销常数复杂度，前提是您有一个好的哈希函数。但是，提供一个好的哈希函数并不容易（参见第 7.9.2 节，第 363 页），并且您可能需要大量内存用于桶。

与关联容器类似，STL 中预定义了以下无序容器：

- 无序集合是无序元素的集合，其中每个元素只能出现一次。因此，不允许重复项。
- 无序多重集合与无序集合相同，只是允许重复项。因此，无序多重集合可能包含多个具有相同值的元素。
- 无序映射包含键/值对元素。每个键只能出现一次，因此不允许重复键。无序映射也可用作关联数组，即具有任意索引类型的数组（有关详细信息，请参见第 6.2.4 节，第 185 页）。
- 无序多重映射与无序映射相同，只是允许重复项。因此，无序多重映射可能包含多个具有相同键的元素。无序多重映射也可用作字典（有关示例，请参见第 7.9.7 节，第 383 页）。

所有这些无序容器类都有几个可选模板参数，用于指定哈希函数和等价准则。等价准则用于查找特定值和识别重复项。默认等价准则是运算符 ==

您可以将无序集合视为一种特殊的无序映射，其中值与键相同。事实上，所有这些无序容器类型通常都使用相同的基本哈希表实现。

## 使用无序集合和无序多重集合的示例

以下是第一个示例，使用字符串的无序多重集合：

```cpp
// stl/unorderedmultiset1.cpp
#include <unordered_set>
#include <string>
#include <iostream>
using namespace std;

int main()
{
    unordered_multiset<string> cities {
        "Braunschweig", "Hanover", "Frankfurt", "New York",
        "Chicago", "Toronto", "Paris", "Frankfurt"
    };

    // print each element:
    for (const auto& elem : cities) {
        cout << elem << " ";
    }
    cout << endl;

    // insert additional values:
    cities.insert({"London", "Munich", "Hanover", "Braunschweig"});

    // print each element:
    for (const auto& elem : cities) {
        cout << elem << " ";
    }
    cout << endl;
}
```

在包含所需头文件后

```cpp
#include <unordered_set>
```

我们可以声明并初始化一个字符串的无序集合：

```cpp
unordered_multiset<string> cities { ... };
```

