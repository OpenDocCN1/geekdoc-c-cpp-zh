

for (const auto& r : personnel)
{
  std::cout << std::setw(10) << std::get<ID>(r)
            << std::setw(10) << std::get<firstname>(r)
            << std::setw(10) << std::get<secondname>(r)
            << std::setw(10) << std::get<age>(r) << std::endl;
}

让我们将一些片段组合在一起，做成可以编译和运行的东西。

## 试一试 在数组中存储元组

示例代码如下：

```
// Ex10_11.cpp Using an array storing tuple objects
#include <array>
#include <tuple>
#include <string>
#include <iostream>
#include <iomanip>
#include <cstring>

const size_t maxRecords{ 100 };
using Record = std::tuple<int, std::string, std::string, int>;
using Records = std::array<Record, maxRecords>;

// Lists the contents of a Records array
void listRecords(const Records& people)
{
  const size_t ID{}, firstname{ 1 }, secondname{ 2 }, age{ 3 };
  std::cout << std::setiosflags(std::ios::left);
  Record empty;
  for (const auto& record : people)
  {
    if (record == empty) break; // In case array is not full
    std::cout << "ID: " << std::setw(6) << std::get<ID>(record)
              << "Name: " << std::setw(25)
              << (std::get<firstname>(record) + " " + std::get<secondname>(record))
              << "Age: " << std::setw(5) << std::get<age>(record) << std::endl;
  }
}

int main()
{
  Records personnel { Record {1001, "Arthur", "Dent", 35},
                      Record {1002, "Mary", "Poppins", 55},
                      Record {1003, "David", "Copperfield", 34},
                      Record {1004, "James", "Bond", 44} };
  personnel[4] = std::make_tuple(1005, "Harry", "Potter", 15);
  personnel.at(5) = Record {1006, "Bertie", "Wooster", 28};

  listRecords(personnel);
}
```

该程序产生以下输出：

```
ID: 1001 Name: Arthur Dent Age: 35
ID: 1002 Name: Mary Poppins Age: 55
ID: 1003 Name: David Copperfield Age: 34
ID: 1004 Name: James Bond Age: 44
ID: 1005 Name: Harry Potter Age: 15
ID: 1006 Name: Bertie Wooster Age: 28
```

## 工作原理

为了使代码更易读，定义了两个别名：

```
using Record = std::tuple<int, std::string, std::string, int>;
using Records = std::array<Record, maxRecords>;
```

第一个将 Record 定义为等价于存储四个字段（类型分别为 int、string、string、int）的 tuple<> 类型。第二个将 Records 定义为 array<> 类型，存储 maxRecords 个 Record 类型的元素。maxRecords 被定义为 size_t 类型的 const。别名在简化使用 STL 的代码方面非常有帮助。

listRecords() 函数输出 Records 数组中的元素。函数体中的第一条语句定义用于访问 Record 元组中字段的常量。这样可以使用有意义的名称，而不是含义不明显的数字索引值。下一条语句确保随后对输出流的输出将左对齐。基于范围的 for 循环遍历传递给函数的 Records 数组中的元素，直到找到一个等效于零的元素为止。未显式初始化的元素将使用元素类型 Record 的无参构造函数进行初始化。每个数组元素所包含的元组中的字段，是使用为此目的定义的常量通过 get<>() 函数访问的。setw() 操纵器设置写入 cout 的下一项的输出字段宽度。

在 main() 中，你创建类型为 Records 的 personnel 数组，并用 Record 对象初始化前四个元素：

```
Records personnel { Record {1001, "Arthur", "Dent", 35},
                      Record {1002, "Mary", "Poppins", 55},
                      Record {1003, "David", "Copperfield", 34},
                      Record {1004, "James", "Bond", 44} };
```

由于有了 Records 和 Record 的别名，这条语句显然可读性要好得多。

下一条语句向数组中添加另一个 Record：

```
personnel[4] = std::make_tuple(1005, "Harry", "Potter", 15);
```

这使用了 personnel 数组的 operator [] 函数重载来访问元素，并使用 make_tuple() 函数创建一个与要存储在数组中的 record 类型元组相似的元组。

奇怪的是，下一条语句使用了一种不同的技术来设置数组元素的值：

```
personnel.at(5) = Record {1006, "Bertie", "Wooster", 28};
```

这使用了数组的 at() 函数，参数值 5 选择数组中的第六个元素。在这里，元组是使用 Record 类型名称创建的。最后，你调用 listRecords() 来列出 personnel 的内容。输出显示一切按预期工作。

## 关联容器

我将只讨论其中一些，让你了解它们的工作原理。像 map<K,T> 这样的关联容器最重要的特点是，你可以在不搜索的情况下检索特定对象。类型 T 的对象的位置是由你在将对象添加到容器时提供的类型 K 的键确定的。你只需提供键就可以快速检索任何对象。

对于 set<T> 和 multiset<T> 容器，对象充当它们自己的键。你可能会想，如果在检索对象之前必须先拥有该对象，容器还有什么用？毕竟，如果你已经有了对象，为什么还需要检索它呢？set 和 multiset 容器的重点不在于存储对象以供以后检索，而是创建一个对象集合，以便你可以测试给定对象是否已经是成员。

我将重点介绍 map 容器。set 和 multiset 容器使用频率稍低，且其操作非常相似，因此在学习如何使用 map 容器后，你应该不难使用这些容器。

## 使用 Map 容器

当你创建 map<K, T> 容器时，K 是用于存储类型 T 对象的键的类型。键/对象对作为定义在 utility 头文件中的 pair<K,T> 类型对象存储。utility 头文件被包含在 map 头文件中，因此此类型定义自动可用。下面是创建 map 的示例：

```
std::map<Person, std::string> phonebook;
```

这定义了一个空的 map 容器，存储键/对象对形式的条目，键的类型为 Person，对象的类型为 string。

> 注意 尽管你在这里对 map 中的键和对象都使用了类对象，但键和对象也可以是 int、double 或 char 等基本类型。

你还可以创建一个由另一个容器中的 pair<K,T> 对象序列初始化的 map：

```
std::map<Person, std::string> phonebook {iter1, iter2};
```

iter1 和 iter2 是一对迭代器，以通常方式定义来自另一个容器的一系列键/对象对，其中 iter2 指定序列中要包含的最后一对之后的一个位置。这些迭代器可以是输入迭代器，尽管你从 map 获得的迭代器是双向迭代器。你使用 begin() 和 end() 函数获取迭代器来访问 map 的内容，就像对待序列容器一样。

map 中的条目默认基于类型为 less<key> 的函数对象进行排序，因此它们将按升序键序列存储。你可以通过提供第三个模板类型参数来更改用于排序条目的函数对象类型。例如：

```
std::map<Person, std::string, std::greater<>> phonebook;
```

此 map 存储 Person/string 对形式的条目，其中 Person 是带有关联 string 对象的键。条目的排序将由类型为 greater<> 的函数对象确定，因此条目将按降序键序列排列。

## 存储对象

你可以像这样定义 pair 对象：

```
auto entry = std::pair<Person, std::string>
{Person ("Mel", "Gibson"), "213 345 5678"};
```

这创建了类型为 pair<Person, string> 的变量 entry，并将其初始化为由一个 Person 对象和一个 string 对象创建的对象。我以非常简单的方式表示电话号码，仅作为一个 string，但当然它也可以是一个标识号码组成部分（如国家代码和区号）的类对象。Person 类是前一个示例中的类。

pair<K, T> 类模板定义了两个构造函数：一个默认构造函数，它从类型 K 和 T 的默认构造函数创建对象；另一个构造函数，它从键及其关联对象定义对象。还有用于拷贝构造函数和从右值引用创建对象的构造函数模板。

你可以通过 first 和 second 成员访问 pair 中的元素；因此，在示例中，entry.first 引用 Person 对象，entry.second 引用 string 对象。

utility 头文件中定义了一个名为 make_pair() 的辅助模板函数，用于创建 pair 对象：

```
auto entry = std::make_pair(Person("Nell", "Gwynne"), "213 345 5678");
```

make_pair() 函数会根据参数类型自动推断 pair 的类型。请注意，在这种情况下它将是一个 pair<Person, const char*> 对象，但当你将其插入 phonebook map 时，它会被转换为 pair<Person, string>。

pair 对象重载了所有比较运算符，因此你可以使用 <、<=、==、!=、>= 和 > 等任何运算符来比较它们。

定义一个别名来缩写你正在使用的 pair<K, T> 类型通常很方便。例如：

```
using Entry = std::pair<Person, std::string>;
```

这将 Entry 定义为键/对象对类型的别名。定义 Entry 后，你可以使用它来创建对象。例如：

```
Entry entry1{ Person ("Jack", "Jones"), "213 567 1234"};
```

这条语句定义了一个 pair<Person, string> 类型的 pair，使用 Person ("Jack", "Jones") 作为 Person 参数，"213 567 1234" 作为 string 参数。

你可以使用 insert() 函数向 map 中插入一个或多个 pair。例如，下面是插入单个对象的方法：

```
phonebook.insert(entry1);
```

这将 entry1 pair 插入 phonebook 容器，前提是 map 中没有其他条目使用相同的键。insert() 函数的这个版本返回的值也是一个 pair，

