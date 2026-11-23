

```cpp
// If the name exists in the database, just increment the count.
    incrementNameCount(name);
} else {
    // If the name doesn't yet exist, add it with a count of 1.
    addNewName(name);
}
}
```

```cpp
// Returns true if the name exists in the database, false otherwise.
bool NameDB::nameExists(const string& name) const
{
    // Iterate through the vector of names looking for the name.
    for (auto& entry : m_names) {
        if (entry.first == name) {
            return true;
        }
    }
    return false;
}
```

```cpp
// Precondition: name exists in the vector of names.
// Postcondition: the count associated with name is incremented.
void NameDB::incrementNameCount(const string& name)
{
    for (auto& entry : m_names) {
        if (entry.first == name) {
            entry.second += 1;
            return;
        }
    }
}
```

```cpp
// Adds a new name to the database.
void NameDB::addNewName(const string& name)
{
    m_names.emplace_back(name, 1);
}
```

请注意，您可以使用像 std::find_if() 这样的算法（在第 20 章“掌握标准库算法”中讨论过），来完成与 nameExists() 和 incrementNameCount() 中循环相同的事情。循环被明确显示出来是为了强调性能问题。

您可能已经注意到一些性能问题。如果有几十万个名字怎么办？填充数据库时涉及的大量线性搜索将变得缓慢。

为了完善示例，以下是两个公共成员函数的实现：

```cpp
// Returns the rank of the name.
// First looks up the name to obtain the number of babies with that name.
// Then iterates through all the names, counting all the names with a higher
// count than the specified name. Returns that count as the rank.
int NameDB::getNameRank(const string& name) const
{
    // Make use of the getAbsoluteNumber() member function.
    int num { getAbsoluteNumber(name) };

    // Check if we found the name.
    if (num == -1) {
        return -1;
    }

    // Now count all the names in the vector that have a
    // count higher than this one. If no name has a higher count,
    // this name is rank number 1. Every name with a higher count
    // decreases the rank of this name by 1.
    int rank { 1 };
    for (auto& entry : m_names) {
        if (entry.second > num) {
            ++rank;
        }
    }
    return rank;
}
```

```cpp
// Returns the count associated with the given name.
int NameDB::getAbsoluteNumber(const string& name) const
{
    for (auto& entry : m_names) {
        if (entry.first == name) {
            return entry.second;
        }
    }
    return -1;
}
```

## 对首次设计尝试进行性能分析

要测试程序，您需要一个 main() 函数：

```cpp
import name_db;
import std;
using namespace std;

int main()
{
    NameDB boys { "boys_long.txt" };
    print("{}", boys.getNameRank("Daniel"));
    print("{}", boys.getNameRank("Jacob"));
    print("{}", boys.getNameRank("William"));
}
```

这个 main() 函数创建了一个名为 boys 的 NameDB 数据库，并指示它使用文件 boys_long.txt 填充自身，该文件包含 500,500 个名字。

使用 gprof 有三个步骤：

- 1. 编译完 name_db 模块后，您应该使用一个特殊标志编译主程序，该标志会使程序在运行时记录原始执行信息。使用 GCC 作为编译器时，标志为 -pg，如下例所示：

```bash
> gcc -lstdc++ -std=c++2b -pg -fmodules-ts -o namedb NameDB.cpp NameDBTest.cpp
```

注意 撰写本文时，GCC 尚未完全支持 C++ 模块。一旦 GCC 完全支持模块，请查阅其文档以了解如何编译和使用模块。此外，目前您必须指定 -std=c++2b 来启用 C++23 特性。将来这将更改为 -std=c++23。请查阅文档。

- 2. 运行您的程序。这应该在工作目录中生成一个名为 gmon.out 的文件。运行程序时请耐心等待，因为这个初始版本很慢。

- 3. 运行 gprof 命令。此步骤使您能够分析 gmon.out 性能分析信息并生成一份（ somewhat ）可读的报告。gprof 将输出到标准输出，因此您应将输出重定向到文件：> gprof namedb gmon.out > gprof_analysis.out

现在您可以分析数据了。不幸的是，输出文件有些晦涩难懂且令人生畏，因此需要花些时间来学习如何解读它。gprof 提供两组独立的信息。第一组汇总了程序中每个函数的执行时间。第二组更有用的信息汇总了每个函数及其后代的执行时间；这组也称为调用图。以下是 gprof_analysis.out 文件中的部分输出，已编辑以使其更易读。请注意，您的机器上的数字会有所不同。

```
index %time self children called name
[1] 100.0 0.00 14.06 main [1]
0.00 14.00 1/1 NameDB::NameDB [2]
0.00 0.04 3/3 NameDB::getNameRank [25]
0.00 0.01 1/1 NameDB::~NameDB [28]
```

以下列表解释了不同的列：

- index：用于在调用图中引用此条目的索引。
- %time：此函数及其后代所需的程序总执行时间的百分比。
- self：函数本身执行了多少秒。
- children：此函数的后代执行了多少秒。
- called：此函数被调用的次数。
- name：函数的名称。如果函数名称后跟方括号中的数字，则该数字引用调用图中的另一个索引。

前面的摘录告诉您，main() 及其后代占用了程序总执行时间的 100%，总计 14.06 秒。第二行显示，NameDB 构造函数占用了总计 14.06 秒中的 14.00 秒。因此，性能问题所在立即就很明显了。要找出构造函数中哪个部分耗时这么长，您需要跳转到索引为 2 的调用图条目，因为那是最后一列名称后面方括号中的索引。我在测试系统上的索引为 2 的调用图条目如下：

```
[2] 99.6     0.00    14.00     1     NameDB::NameDB [2]
    1.20    6.14  500500/500500     NameDB::NameDB::NameDB [3]
    1.24    5.24  499500/499500     NameDB::incrementNameCount [4]
    0.00    0.18  1000/1000         NameDB::addNewName [19]
    0.00    0.00     1/1            vector::vector [69]
```

NameDB::NameDB 下方的嵌套条目显示了哪些后代耗时最多。在这里可以看到，nameExists() 耗时 6.14 秒，incrementNameCount() 耗时 5.24 秒。这些时间是对函数所有调用的总和。这些行中的第四列显示了函数的调用次数（nameExists() 为 500,500 次，incrementNameCount() 为 499,500 次）。没有其他函数耗费了大量时间。

无需在此分析中深入，有两点应该立即引起您的注意：

- 填充包含约 500,000 个名字的数据库耗时 14 秒，这很慢。也许您需要一个更好的数据结构。
- nameExists() 和 incrementNameCount() 耗时几乎相同，且被调用的次数也几乎相同。如果考虑应用领域，这很合理：输入文本文件中的大多数名字都是重复的，因此对 nameExists() 的绝大多数调用后面都会跟一个对 incrementNameCount() 的调用。如果回头看代码，您会发现这些函数几乎相同；它们很可能可以合并。此外，它们大部分工作都是在搜索 vector。使用排序后的数据结构可能更好，以减少搜索时间。

## 第二次设计尝试

根据 gprof 输出中的这两个观察结果，是时候重新设计程序了。新设计使用 map 而不是 vector。第 18 章解释说，标准库 map 保持条目排序，并提供 O(log n) 查找，而不是 vector 中的 O(n) 搜索。一个值得您尝试的好练习是使用 std::unordered_map，其查找的预期复杂度为 O(1)，并使用性能分析器查看对于此应用程序它是否比 std::map 更快。

程序的新版本还将 nameExists() 和 incrementNameCount() 合并为一个 incrementIfExists()。

以下是新的类定义：

```cpp
export class NameDB
{
public:
    explicit NameDB(const std::string& nameFile);
    int getNameRank(const std::string& name) const;
    int getAbsoluteNumber(const std::string& name) const;

private:
    std::map<std::string, int> m_names;
    bool incrementIfExists(const std::string& name);
    void addNewName(const std::string& name);
};
```

