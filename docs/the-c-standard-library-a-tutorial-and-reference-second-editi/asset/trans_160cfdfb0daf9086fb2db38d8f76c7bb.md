

现在，如果我们打印所有元素，顺序可能会不同，因为顺序是未定义的。唯一的保证是，重复项（由于使用了 `multiset` 而有可能出现）会按插入顺序分组在一起。因此，可能的输出如下：

```
Paris Toronto Chicago New York Frankfurt Frankfurt Hanover Braunschweig
```

任何插入都可能改变这个顺序。事实上，任何导致重新哈希的操作都可能改变这个顺序。因此，在再插入几个值后，输出可能如下：

```
London Hanover Braunschweig Frankfurt New York Chicago Munich Braunschweig Toronto Paris
```

具体会发生什么取决于重新哈希策略，程序员在一定程度上可以影响该策略。例如，你可以预留足够的空间，使得在达到特定元素数量之前不会发生重新哈希。此外，为了确保在处理所有元素时可以删除元素，标准保证删除元素不会导致重新哈希。但是，删除后的插入可能会导致重新哈希。有关详细信息，请参见第 7.9 节，第 355 页。

一般来说，关联容器和无序容器提供相同的接口。只有声明可能不同，而无序容器提供特殊的成员函数来影响内部行为或检查当前状态。因此，在本文中展示的示例中，只有头文件和类型与使用普通 multiset 的相应示例不同，该示例在第 6.2.2 节，第 177 页中介绍过。

同样，在 C++11 之前，你需要使用迭代器来访问元素。有关示例，请参见第 6.3.1 节，第 193 页。

## 使用无序映射和多重映射的示例

第 179 页介绍的多重映射示例也适用于无序多重映射，只需在包含指令中将 `map` 替换为 `unordered_map`，并在容器声明中将 `multimap` 替换为 `unordered_multimap` 即可：

```
#include <unordered_map>
...
unordered_multimap<int,string> coll;
...
```

唯一的区别是元素的顺序是未定义的。但是，在大多数平台上，元素仍然会被排序，因为默认哈希函数使用的是取模运算符。因此，排序后的顺序也是一种有效的未定义顺序。但是，这不保证，如果你添加更多元素，顺序将会不同。

下面是使用无序映射的另一个示例。在此示例中，我们使用一个键为字符串、值为双精度浮点数的无序映射：

```
// stl/unorderedmap1.cpp

#include <unordered_map>
#include <string>
#include <iostream>
using namespace std;

int main()
{
    unordered_map<string,double> coll { { "tim", 9.9 },
                                         { "struppi", 11.77 }
                                       };

    // square the value of each element:
    for (pair<const string,double>& elem : coll) {
        elem.second *= elem.second;
    }

    // print each element (key and value):
    for (const auto& elem : coll) {
        cout << elem.first << ": " << elem.second << endl;
    }
}
```

在通常的映射、字符串和流包含之后，声明并初始化了一个由两个元素组成的无序映射。在这里，我们使用了嵌套初始化列表，因此

```
{ "tim", 9.9 }
```

和

```
{ "struppi", 11.77 }
```

是用于初始化映射的两个元素。

接下来，我们对每个元素的值进行平方运算：

```
for (pair<const string,double>& elem : coll) {
    elem.second *= elem.second;
}
```

这里你又可以看到元素的内部类型，它是常量字符串和双精度浮点数的 pair<>（参见第 5.1.1 节，第 60 页）。因此，我们无法修改元素中的键成员 first：

```
for (pair<const string,double>& elem : coll) {
    elem.first = ...; //ERROR: keys of a map are constant
}
```

与 C++11 以来的惯例一样，我们不必显式指定元素的类型，因为在基于范围的 for 循环中，类型是从容器推导出来的。因此，输出所有元素的第二个循环使用 auto。事实上，通过将 elem 声明为 const auto&，我们避免了创建副本：

```
for (const auto& elem : coll) {
    cout << elem.first << " : " << elem.second << endl;
}
```

因此，程序的一个可能输出如下：

```
struppi: 138.533
tim: 98.01
```

这个顺序不保证，因为实际顺序是未定义的。如果我们改用普通映射，则元素的顺序将保证先打印键为 "struppi" 的元素，再打印键为 "tim" 的元素，因为映射按键对元素进行排序，而字符串 "struppi" 小于 "tim"。有关使用映射以及使用算法和 lambda 表达式而非基于范围的 for 循环的相应示例，请参见第 7.8.5 节，第 345 页。

## 无序容器的其他示例

无序容器的类提供了一些额外的可选模板参数，例如哈希函数和等价比较。基本类型和字符串提供了默认哈希函数，但对于其他类型，我们需要声明自己的哈希函数。这在第 7.9.2 节，第 363 页中讨论。

下一节给出了使用映射作为所谓关联数组的示例。第 7.9 节详细讨论了无序容器，并提供了其他示例。无序多重映射也可以用作字典（有关示例，请参见第 7.9.7 节，第 383 页）。

## 6.2.4 关联数组

映射和无序映射都是具有唯一键的键/值对集合。这样的集合也可以被视为关联数组，即索引不是整数值的数组。因此，两个容器都提供下标运算符 []。

请考虑以下示例：

```
// stl/assarray1.cpp

#include <unordered_map>
#include <string>
#include <iostream>
using namespace std;

int main()
{
    // type of the container:
    // - unordered_map: elements are key/value pairs
    // - string: keys have type string
    // - float: values have type float
    unordered_map<string,float> coll;

// insert some elements into the collection
// - using the syntax of an associative array
coll["VAT1"] = 0.16;
coll["VAT2"] = 0.07;
coll["Pi"] = 3.1415;
coll["an arbitrary number"] = 4983.223;
coll["Null"] = 0;

// change value
coll["VAT1"] += 0.03;

// print difference of VAT values
cout << "VAT difference: " << coll["VAT1"] - coll["VAT2"] << endl;
}
```

容器类型的声明必须同时指定键的类型和值的类型：
`unordered_map<string,float> coll;`
这意味着键是字符串，关联的值是浮点值。

根据关联数组的概念，你可以使用下标运算符 `[]` 访问元素。但是，请注意，下标运算符的行为与数组的常规下标运算符不同：对于某个索引没有元素并不是错误。新索引（或键）被视为创建并插入新映射元素的理由，该新元素将索引作为键。因此，你不能拥有无效索引。

因此，在此示例中，语句
`coll["VAT1"] = 0.16;`
创建一个新元素，该元素的键为 "VAT1"，值为 `0.16`。
事实上，以下表达式创建一个新元素，该元素的键为 "VAT1"，并使用其默认值进行初始化（对于基本数据类型，使用默认构造函数或 0）：
`coll["VAT1"]`
整个表达式提供对该新元素值的访问，因此赋值运算符随后赋值 `0.16`。

自 C++11 起，你也可以使用 `at()` 来访问元素值，同时传递键。在这种情况下，如果找不到键，会导致 `out_of_range` 异常：
`coll.at("VAT1") = 0.16;` `// out_of_range exception if no element found`

使用诸如
`coll["VAT1"] += 0.03;`
或
`coll["VAT1"] - coll["VAT2"]`
之类的表达式，你可以对这些元素的值进行读写访问。因此，程序的输出如下：
`VAT difference: 0.12`

