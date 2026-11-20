

如果将键传递给 erase() 函数，代码会简单得多。

listEntries() 函数列出电话簿的内容。在对空映射进行初始检查后，条目会在基于范围的 for 循环中列出。输出由 setiosflags 操作符左对齐，以产生整齐的输出。这将一直有效，直到使用 resetiosflags 操作符恢复右对齐。

## 使用多重映射容器

多重映射的工作方式与 map 容器非常相似，因为它支持同样的函数范围——除了下标运算符，你不能在 multimap 中使用它。map 与 multimap 之间的主要区别在于，在 multimap 中可以拥有多个具有相同键的条目，这会影响某些函数的行为。显然，由于存在多个键具有相同值的可能性，重载 operator[] 将没有多大意义。

multimap 的 insert() 函数变体与 map 的略有不同。最简单的版本接受一个 pair<K, T> 对象作为参数，并返回指向已插入条目的迭代器。map 的等效函数返回一个 pair 对象，因为这可以指示键是否已存在于 map 中且插入不可能；当然，这种情况在 multimap 中不会发生。multimap 还有一个带有两个参数的 insert() 版本：第二个参数是要插入的 pair 对象，第一个参数是指向开始查找插入点的位置的迭代器。当同一键已存在时，这使你可以对 pair 的插入位置有一定控制。此版本的 insert() 也返回指向已插入元素的迭代器。第三个 insert() 版本接受两个迭代器参数，指定要从另一个源插入的元素范围，该版本不返回任何内容。

当你将键传递给 multimap 的 erase() 时，它会擦除所有具有相同键的条目，返回值指示删除了多少个。现在应该明白接受迭代器作为参数的 erase() 版本的意义了——它允许你删除单个元素。你还有一个接受两个迭代器的 erase() 版本，用于删除一系列条目。

find() 成员函数只能查找具有给定键的第一个元素。你确实需要一种方法来查找具有相同键的多个元素，lower_bound()、upper_bound() 和 equal_range() 函数为你提供了这种方法。例如，给定一个类型为 multimap<Person, string> 的 phonebook 对象，你可以这样列出与给定键对应的电话号码：

```
Person person("Jack", "Jones");
auto iter = phonebook.lower_bound(person);
if (iter == phonebook.end())
    std::cout << "There are no entries for " << person.getName() << std::endl;
else
{
    std::cout << "The following numbers are listed for " << person.getName()
              << ": " << std::endl;
    auto upper = phonebook.upper_bound(person);
    for (; iter != upper; ++iter)
        std::cout << iter->second << std::endl;
}
```

检查 lower_bound() 返回的迭代器很重要。如果不检查，你可能会引用最后一个条目之后的一个条目。

## 关于迭代器的更多内容

iterator 头文件定义了流迭代器模板，用于将数据从源传输到目标。这些迭代器充当输入或输出流的指针，并使你能够在流与任何使用迭代器的源或目标（例如算法）之间传输数据。插入迭代器可以将数据传输到基本序列容器中。有两个流迭代器模板：用于输入流的 istream_iterator<T> 和用于输出流的 ostream_iterator<T>，其中 T 是要从流中提取或写入流的对象类型。该头文件还定义了三个插入模板：insert_iterator<T>、back_insert_iterator<T> 和 front_insert_iterator<T>，其中 T 是要插入数据的序列容器类型。

让我们更深入地探讨其中一些迭代器。

## 使用输入流迭代器

下面是创建输入流迭代器的示例：

```
std::istream_iterator<int> numbersInput (std::cin);
```

这将创建类型为 istream_iterator<int> 的迭代器 numbersInput，它可以指向流中类型为 int 的对象。构造函数的参数指定迭代器关联的流，因此这是一个可以从 cin（标准输入流）读取整数的迭代器。

默认的 istream_iterator<T> 构造函数创建一个流结束迭代器，它将等同于你通过调用 end() 函数为容器获得的结束迭代器。下面是如何创建一个流结束迭代器，以补充 numbersInput 迭代器。

```
std::istream_iterator<int> numbersEnd;
```

现在你有一对迭代器，定义了从 cin 获取的 int 类型值序列。你可以使用它们将值从 cin 加载到 vector<int> 容器中：

```
std::vector<int> numbers;
std::cout << "Enter integers separated by spaces then a letter to end."
          << std::endl;
std::istream_iterator<int> numbersInput (std::cin), numbersEnd;
while(numbersInput != numbersEnd)
   numbers.push_back(*numbersInput++);
```

在定义用于保存 int 类型值的 vector 容器后，你创建两个输入流迭代器：numbersInput 是一个从 cin 读取 int 类型值的输入流迭代器，而 numbersEnd 是一个流结束迭代器。只要 numbersInput 不等于流结束迭代器 numbersEnd，while 循环就会继续。当你执行此片段时，输入将持续进行，直到 cin 识别出流结束。但是，是什么产生了该条件呢？如果你输入 Ctrl+Z 关闭输入流，或者输入无效字符（例如字母），就会出现流结束条件。

当然，你不仅限于将输入流迭代器用作循环控制变量。你可以使用它们将数据传递给算法，例如在 numeric 头文件中定义的 accumulate()：

```
std::cout << "Enter integers separated by spaces then a letter to end."
               << std::endl;
std::istream_iterator<int> numbersInput (std::cin), numbersEnd;
std::cout << "The sum of the input values that you entered is "
          << std::accumulate(numbersInput, numbersEnd, 0) << std::endl;
```

此片段输出你输入的任意数量整数的总和。你会回想，accumulate() 的参数是指向序列中第一个值的迭代器、指向最后一个值之后一个位置的迭代器，以及求和的初始值。在这里，你直接将数据从 cin 传输到算法。

stream 头文件定义了 basic_istringstream<T> 模板，该模板定义了一个可以从流缓冲区（例如字符串对象）访问数据的对象类型。该头文件还将 istringstream 类型定义为 basic_istringstream<char>，它将是 char 类型的字符流。你可以从字符串对象构造 istringstream 对象，这意味着你可以从字符串对象读取数据，就像从 cin 读取一样。由于 istringstream 对象是一个流，你可以将其传递给输入迭代器构造函数，并使用迭代器访问底层字符串缓冲区中的数据。下面是一个示例：

```
std::string data ("# 2.4 2.5 3.6 2.2 1.6 7.6 8 94 95 1.1 1.4 32*");
std::istringstream input (data);
std::istream_iterator<double> begin(input), end;
std::cout << "The sum of the values from the data string is "
          << std::accumulate(begin, end, 0.0) << std::endl;
```

你从字符串对象 data 创建 istringstream 对象 input，以便可以将 data 作为流来读取。你创建两个可以访问输入流中 double 值的流迭代器，并使用它们将输入流的内容传递给 accumulate() 算法。请注意，accumulate() 函数第三个参数的类型决定了结果的类型，因此你必须将其指定为 double 类型的值，以便正确生成总和。让我们尝试一个示例。

## 试一试：使用输入流迭代器

此示例使用流迭代器从标准输入流读取文本并将其传输到 map 容器，以生成文本的单词计数。下面是代码：

```
// Ex10_13.cpp
// A simple word collocation
#include <iostream>
#include <iomanip>
#include <string>
#include <map>
#include <iterator>

int main()
{
   std::map<std::string, int> words;      // Map to store words and word counts
   std::cout << "Enter some text, press Enter followed by Ctrl+Z"
             << " to end:\n"
             << std::endl;

   std::istream_iterator<std::string> stream_begin {std::cin}; // Stream iterator
```

