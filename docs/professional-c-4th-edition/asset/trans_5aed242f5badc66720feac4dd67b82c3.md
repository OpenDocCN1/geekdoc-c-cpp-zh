

```cpp
return (toRemove.count(name) > 0);
});
district.second.erase(it, end(district.second));
});
});
```

此实现使用 `for_each()` 算法来演示其用法。当然，你也可以使用基于范围的 for 循环来代替 `for_each()`，如下所示（同样使用 C++17 结构化绑定）：

```cpp
for (auto [district, voters] : votersByDistrict) {
    auto it = remove_if(begin(voters), end(voters),
        [toRemove](const string& name) {
            return (toRemove.count(name) > 0);
        });
    voters.erase(it, end(voters));
}
```

## getDuplicates 函数

getDuplicates() 函数必须找出出现在多个选民登记名单上的任何姓名。解决这个问题有多种不同的方法。为了演示 adjacent_find() 算法，此实现将每个选区的向量合并为一个大向量并对其进行排序。此时，不同向量之间的任何重复姓名都将在大向量中相邻排列。然后，可以在大的已排序向量上使用 adjacent_find() 算法来查找所有连续重复项，并将它们存储在名为 duplicates 的 set 中。以下是实现：

```cpp
// Returns a set of all names that appear in more than one vector in
// the map.
set<string> getDuplicates(const VotersMap& votersByDistrict)
{
    // Collect all the names from all the vectors into one big vector.
    vector<string> allNames;
    for (auto district : votersByDistrict) {
        allNames.insert(end(allNames), begin(district.second),
            end(district.second));
    }

    // Sort the vector.
    sort(begin(allNames), end(allNames));

    // Now it's sorted, all duplicate names will be next to each other.
    // Use adjacent_find() to find instances of two or more identical names
    // next to each other.
    // Loop until adjacent_find() returns the end iterator.
    set<string> duplicates;
    for (auto lit = cbegin(allNames); lit != cend(allNames); ++lit) {
        lit = adjacent_find(lit, end(allNames));
        if (lit == cend(allNames)) {
            break;
        }
        duplicates.insert(*lit);
    }
    return duplicates;
}
```

在此实现中，allNames 的类型为 vector<string>。这样，此示例可以向你展示如何使用 sort() 和 adjacent_find() 算法。

另一种解决方案是将 allNames 的类型更改为 set<string>，从而得到更紧凑的实现，因为 set 不允许重复项。这种新解决方案遍历所有向量，并尝试将每个名称插入 allNames。当插入失败时，意味着 allNames 中已存在同名元素，因此该名称会被添加到 duplicates。请注意，此代码使用了 C++17 结构化绑定。

```cpp
set<string> getDuplicates(const VotersMap& votersByDistrict)
{
    set<string> allNames;
    set<string> duplicates;
    for (auto& [district, voters] : votersByDistrict) {
        for (auto& name : voters) {
            if (!allNames.insert(name).second) {
                duplicates.insert(name);
            }
        }
    }
    return duplicates;
}
```

## 测试 auditVoterRolls 函数

这就是选民名单审计功能的完整实现。以下是一个小型测试程序：

```cpp
// Initialize map using uniform initialization
VotersMap voters = {
    {"Orange", {"Amy Andryck", "Bob Buffalo",
                "Charles Cat", "Dwayne Dog"}},
    {"Los Angeles", {"Elizabeth Elephant", "Fred Flamingo",
                     "Amy Aardvark"}},
    {"San Diego", {"George Goose", "Heidi Hen", "Fred Flamingo"}}
};
vector<string> felons = {"Bob Buffalo", "Charles Cat"};
// Local lambda expression to print a district
auto printDistrict = [](auto& districtPair) {
    cout << districtPair.first << ",";
    for (auto& str : district.second) {
        cout << " (" << str << ")";
    }
    cout << endl;
};

cout << "Before Audit:" << endl;
for (const auto& district : voters) { printDistrict(district); }
cout << endl;
auditVoterRolls(voters, felons);
cout << "After Audit:" << endl;
for (const auto& district : voters) { printDistrict(district); }
cout << endl;
```

程序的输出如下：

```
Before Audit:
Los Angeles: {Elizabeth Elephant} {Fred Flamingo} {Amy Aardvark}
Orange: {Amy Aardvark} {Bob Buffalo} {Charles Cat} {Dwayne Dog}
San Diego: {George Goose} {Heidi Hen} {Fred Flamingo}
After Audit:
Los Angeles: {Elizabeth Elephant}
Orange: {Dwayne Dog}
San Diego: {George Goose} {Heidi Hen}
```

## 总结

本章结束了标准库基础功能的介绍。它概述了可供你使用的各种算法和函数对象。它还向你展示了如何使用 lambda 表达式，这通常能让你更容易理解代码的作用。希望你已经认识到标准库容器、算法和函数对象的实用价值。如果没有，请花点时间思考一下，如果不使用标准库来重写选民登记审计示例会怎样。你需要编写自己的向量和映射类，以及自己的搜索、删除、迭代和其他算法。程序将会更长、更容易出错、更难调试，也更难维护。

以下章节将讨论 C++ 标准库的其他几个方面。第 19 章讨论正则表达式。第 20 章介绍了一些可供你使用的其他库实用工具，第 21 章则介绍了一些更高级的功能，例如分配器、迭代器适配器以及编写自己的算法。

## 19

# 字符串本地化和正则表达式

## 本章内容

- 如何本地化你的应用程序以触达全球受众
- 如何使用正则表达式进行强大的模式匹配

## 本章 WROX.COM 下载

请注意，本章的所有代码示例均可在本书网站 www.wrox.com/go/proc++4e 的“下载代码”选项卡中，作为本章代码下载的一部分获得。

本章首先讨论本地化，它允许你编写可针对世界各地不同地区进行本地化的软件。

本章的第二部分介绍了正则表达式库，它使对字符串进行模式匹配变得容易。它允许你搜索与给定模式匹配的子字符串，还可以验证、解析和转换字符串。正则表达式非常强大，建议你开始使用它们，而不是手动编写自己的字符串处理代码。

## 本地化

在学习如何使用 C 或 C++ 编程时，将字符视为等同于字节，并将所有字符视为 ASCII（美国信息交换标准代码）字符集的成员是有用的。ASCII 是一个 7 位集，通常存储在 8 位 char 类型中。实际上，有经验的 C++ 程序员认识到，成功的程序在世界各地都在使用。即使你最初编写程序时没有考虑国际受众，也不应阻止自己在以后对软件进行本地化，或使其具有区域感知能力。

> 注意 本章介绍了本地化、不同字符编码和字符串代码可移植性。超出本书范围详细讨论所有这些主题，因为每个主题都值得单独写一本书。

## 本地化字符串字面量

本地化的一个关键方面是，除非是面向开发者的调试字符串，否则绝不应在源代码中放置任何本地语言字符串字面量。在 Microsoft Windows 应用程序中，这是通过将字符串放入 STRINGTABLE 资源来实现的。大多数其他平台提供类似功能。如果你需要将应用程序翻译成另一种语言，翻译这些资源应该就是你需要做的全部工作，无需对源代码进行任何更改。有可用的工具可以帮助你完成此翻译过程。

为了使源代码可本地化，你不应由字符串字面量组成句子，即使单个字面量可以本地化。以下是一个示例：

```
cout << "Read " << n << " bytes" << endl;
```

此语句无法本地化为荷兰语，因为它需要重新排序单词。荷兰语翻译如下：

```
cout << n << " bytes gelezen" << endl;
```

为了确保你能正确本地化此字符串，可以实现类似这样的内容：

```
cout << Format(IDS_TRANSFERRED, n) << endl;
```

IDS_TRANSFERRED 是字符串资源表中一个条目的名称。对于英文版本，IDS_TRANSFERRED 可以定义为 "Read $1 bytes"，而该资源的荷兰语版本可以定义为 "$1 bytes gelezen"。Format() 函数加载字符串资源，并用 n 的值替换 $1。

## 宽字符

将字符视为字节的问题在于，并非所有语言或字符集都能完全用 8 位（即 1 字节）来表示。C++ 有一个名为 wchar_t 的内置类型，用于存储宽字符。带有非 ASCII（美国）字符的语言，例如日语和阿拉伯语，可以在 C++ 中使用 wchar_t 表示。但是，C++ 标准未定义 wchar_t 的大小。有些编译器使用 16 位，而其他编译器使用 32 位。要编写跨平台代码，不应假定 wchar_t 具有特定大小。

