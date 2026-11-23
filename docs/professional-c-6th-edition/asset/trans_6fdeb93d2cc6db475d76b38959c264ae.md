

## 输入流迭代器：istream_iterator

你可以使用输入流迭代器，istream_iterator，通过迭代器抽象从输入流中读取值。它是一个类模板，以元素类型作为模板类型参数。其构造函数以输入流作为参数。元素使用 operator>> 读取。你可以将 istream_iterator 用作算法和容器成员函数的源。

假设你有以下 sum() 函数模板，用于计算给定普通范围中所有元素的和：

```
template <input_iterator InputIter>
auto sum(InputIter begin, InputIter end)
{
    auto sum { *begin };
    for (auto i = { begin }; i != end; ++i) { sum += *i; }
    return sum;
}
```

现在，istream_iterator 可用于从控制台读取整数，直到达到流的末尾。在 Windows 上，这发生在你按下 Ctrl+Z 后按 Enter 时，而在 Linux 上，你按 Enter 后按 Ctrl+D。sum() 函数用于计算所有整数的和。默认构造的 istream_iterator 表示尾迭代器。

```
println("Enter numbers separated by whitespace.");
println("Press Ctrl+Z followed by Enter to stop.");
istream_iterator<int> numberIter { cin };
istream_iterator<int> enditer;
int result { sum(numberIter, enditer) };
println("Sum: {}", result);
```

## 输入流迭代器：istreambuf_iterator

istreambuf_iterator 输入流迭代器的一个用例是用单条语句轻松读取整个文件的内容。默认构造的 istreambuf_iterator 表示尾迭代器。这是一个示例：

```
ifstream inputFile { "some_data.txt" };
if (inputFile.fail()) {
    println(cerr, "Unable to open file for reading.");
    return 1;
}
string fileContents {
    istreambuf_iterator<char>{ inputFile },
    istreambuf_iterator<char>{ }
};
println("{}", fileContents);
```

## 迭代器适配器

标准库提供了许多迭代器适配器，它们是特殊的迭代器，全部定义在 <iterator> 中。它们分为两组。第一组适配器是从容器创建的，通常用作输出迭代器：

- back_insert_iterator: 使用 push_back() 将元素插入容器
- front_insert_iterator: 使用 push_front() 将元素插入容器
- insert_iterator: 使用 insert() 将元素插入容器

其他适配器是从另一个迭代器（而非容器）创建的，通常用作输入迭代器。两个常见的适配器是：

- reverse_iterator: 反转另一个迭代器的迭代顺序。
- move_iterator: move_iterator 的解引用运算符会自动将值转换为右值引用，因此可以将其移动到新目标。

你也可以编写自己的迭代器适配器，但本书不涉及此内容。有关详细信息，请参阅附录 B“注释书目”中列出的标准库参考之一。

## 插入迭代器

本章前面实现的 myCopy() 函数模板不会将元素插入容器；它只是用范围中的新元素替换旧元素。为了使此类算法更有用，标准库提供了三个插入迭代器适配器，它们确实将元素插入容器：insert_iterator、back_insert_iterator 和 front_insert_iterator。它们都参数化于容器类型，并在构造函数中接受实际容器引用。因为它们提供了必要的迭代器接口，这些适配器可以用作 myCopy() 等算法的目标迭代器。但是，它们不是替换容器中的元素，而是调用容器来实际插入新元素。

基本的 insert_iterator 在容器上调用 insert(position, element)，back_insert_iterator 调用 push_back(element)，front_insert_iterator 调用 push_front(element)。

以下示例将 back_insert_iterator 与 myCopy() 一起使用，以用 vectorOne 中所有元素的副本填充 vectorTwo。请注意，vectorTwo 并未首先调整大小以容纳足够元素，插入迭代器负责正确插入新元素。

```
vector vectorOne { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
vector<int> vectorTwo;

back_insert_iterator<vector<int>> inserter { vectorTwo };
myCopy(cbegin(vectorOne), cend(vectorOne), inserter);

printLn("\n", vectorTwo);
```

如你所见，当使用插入迭代器时，你不需要事先调整目标容器的大小。

你也可以使用 std::back_inserter() 实用函数创建 back_insert_iterator。在前面的示例中，你可以删除定义 inserter 变量的行，并将 myCopy() 调用重写为如下所示。结果保持不变。

```
myCopy(cbegin(vectorOne), cend(vectorOne), back_inserter(vectorTwo));
```

使用类模板参数推导（CTAD），也可以这样写：

```
myCopy(cbegin(vectorOne), cend(vectorOne), back_insert_iterator { vectorTwo });
```

front_insert_iterator 和 insert_iterator 的工作方式类似，只是 insert_iterator 还在其构造函数中接受一个初始位置，并将其传递给第一个 insert(position, element) 调用。后续迭代器位置提示基于每个 insert() 调用的返回值生成。

使用 insert_iterator 的一个好处是，它允许你将关联容器用作修改算法的目标。第 20 章“掌握标准库算法”解释了关联容器的问题在于你不允许修改迭代的键。通过使用 insert_iterator，你插入元素而不是修改现有元素。关联容器有一个接受迭代器位置的 insert() 成员函数，并可以将位置用作“提示”，它们可以忽略该提示。当你在关联容器上使用 insert_iterator 时，可以将容器的 begin() 或 end() 迭代器作为提示传递。insert_iterator 在每次调用 insert() 后会修改其传递给 insert() 的迭代器提示，使得位置为刚插入元素之后的一个位置。

以下是前面示例的修改版本，目标容器是 set 而不是 vector：

```
vector vectorOne { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
set<int> setOne;
insert_iterator<set<int>> inserter { setOne, begin(setOne) };
myCopy(cbegin(vectorOne), cend(vectorOne), inserter);
printLn("\n", setOne);
```

与 back_insert_iterator 示例类似，你可以使用 std::inserter() 实用函数创建 insert_iterator：

```
myCopy(cbegin(vectorOne), cend(vectorOne), inserter(setOne, begin(setOne)));
```

或者，使用类模板参数推导：

```
myCopy(cbegin(vectorOne), cend(vectorOne),
       insert_iterator { setOne, begin(setOne) });
```

## 反向迭代器

标准库提供了 std::reverse_iterator 类模板，它以反向方向遍历双向迭代器或随机访问迭代器。标准库中每个可逆容器（恰好是标准库中除 forward_list 和无序关联容器外的每个容器）都提供 reverse_iterator 类型别名以及名为 rbegin() 和 rend() 的成员函数。这些 reverse_iterator 类型别名的类型为 std::reverse_iterator<T>，其中 ? 等于容器的迭代器类型别名。成员函数 rbegin() 返回指向容器最后一个元素的 reverse_iterator，rend() 返回指向容器第一个元素之前元素的 reverse_iterator。对 reverse_iterator 应用 operator++ 会对底层容器迭代器调用 operator--，反之亦然。例如，从开头到结尾遍历集合可以按如下方式完成：

```
for (auto iter { begin(collection) }; iter != end(collection); ++iter) {}
```

可以使用 reverse_iterator 通过调用 rbegin() 和 rend() 从结尾到开头遍历集合中的元素。请注意，你仍然调用 ++iter。

```
for (auto iter { rbegin(collection) }; iter != rend(collection); ++iter) {}
```

std::reverse_iterator 主要用于标准库中的算法或你自己的函数，这些函数没有按反向顺序工作的等价物。本章前面介绍的 myFind() 函数在序列中搜索第一个元素。如果你想查找序列中的最后一个元素，可以使用 reverse_iterator。请注意，当你使用 reverse_iterator 调用 myFind() 等算法时，它也会返回一个 reverse_iterator。你始终可以通过调用其 base() 成员函数从 reverse_iterator 获取底层迭代器。但是，由于 reverse_iterator 的实现方式，base() 返回的迭代器始终指向 reverse_iterator 所引用元素之后的一个元素。要到达同一元素，必须减一。

以下是带有 reverse_iterator 的 myFind() 示例：

```
vector myVector { 11, 22, 33, 22, 11 };
auto it1 { myFind(begin(myVector), end(myVector), 22) };
auto it2 { myFind(rbegin(myVector), rend(myVector), 22) };
if (it1 == end(myVector) && it2 == rend(myVector)) {
    println("Found at position {} going forward.",
            distance(begin(myVector), it1));
    println("Found at position {} going backward.",
            distance(begin(myVector), --it2.base()));
} else {
    println("Failed to find.");
}
```

该程序的输出如下：

```
Found at position 1 going forward.
Found at position 3 going backward.
```

## 移动迭代器

第 9 章“掌握类和对象”讨论了移动语义，可用于在知道源对象在赋值操作或复制构造后将被销毁，或在显式使用 std::move() 时防止不必要的复制。标准库提供了名为 std::move_iterator 的迭代器适配器。move_iterator 的解引用运算符会自动将值转换为右值引用，这意味着该值可以在没有复制开销的情况下移动到新目标。在使用移动语义之前，你需要确保你的对象支持它。以下 MoveableClass 支持移动语义。有关详细信息，请参见第 9 章。

```
class MoveableClass
{
    public:
```

