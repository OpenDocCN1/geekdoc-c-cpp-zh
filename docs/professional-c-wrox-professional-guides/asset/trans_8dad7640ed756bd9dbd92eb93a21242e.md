

敏锐的读者可能已经注意到一些性能问题。如果有成千上万个名字呢？填充数据库时涉及的许多线性搜索可能会变得缓慢。

为了完善示例，以下是两个公共方法的实现：

```
// Returns the rank of the name.
// First looks up the name to obtain the number of babies with that name.
// Then iterates through all the names, counting all the names with a higher
// count than the specified name. Returns that count as the rank.
int NameDB::getNameRank(const string& name) const
{
    // Make use of the getAbsoluteNumber() method.
    int num = getAbsoluteNumber(name);
    // Check if we found the name.
    if (num == -1)
    {
        return 1;
    }

    // Now count all the names in the vector that have a
    // count higher than this one. If no name has a higher count,
    // this name is rank number 1. Every name with a higher count
    // decreases the rank of this name by 1.
    int rank = 1;
    for (auto it = mNames.cbegin(); it != mNames.cend(); ++it)
    {
        if (it->second > num)
        {
            rank++;
        }
    }
    return rank;
}

// Returns the count associated with this name
int NameDB::getAbsoluteNumber(const string& name) const
{
    for (auto it = mNames.cbegin(); it != mNames.cend(); ++it)
    {
        if (it->first == name)
        {
            return it->second;
        }
    }
    return -1;
}
```

代码片段来自 NameDBFirstAttempt/NameDB.cpp

## 第一次尝试的性能分析

为了测试程序，你需要一个 main() 函数：

```
#include "NameDB.h"
#include <iostream>
using namespace std;
int main()
{
    NameDB boys("boys_long.txt");
    cout << boys.getNameRank("Daniel") << endl;
    cout << boys.getNameRank("Jacob") << endl;
    cout << boys.getNameRank("William") << endl;
    return 0;
}
```

代码片段来自 NameDBFirstAttempt/NameDBTest.cpp

这个 main() 函数创建了一个名为 boys 的 NameDB 数据库，并指示它使用文件 boys_long.txt 填充自身，该文件包含 500,500 个名字。

使用 gprof 有三个步骤：

- 1. 使用特殊标志编译你的程序，该标志会导致程序下次运行时记录原始执行信息。当使用 GCC 作为编译器时，该标志为 -pg，例如：

```
> gcc -lstdc++ -std=c++0x -pg -o nameDB NameDB.cpp NameDBTest.cpp
```

有关 -std=c++0x 标志的更多信息，请参阅网站上的附加章节 2（www.wrox.com）。

- 2. 接下来，运行你的程序。此次运行应在工作目录中生成一个名为 gmon.out 的文件。运行程序时请耐心等待，因为此第一个版本非常慢。

- 3. 最后一步是运行 gprof 命令，以分析 gmon.out 性能分析信息并生成一份（somewhat）可读的报告。gprof 将输出到标准输出，因此你应将输出重定向到文件：

```
> gprof nameDB gmon.out > gprof_analysis.out
```

现在你可以分析数据了。不幸的是，输出文件有些晦涩难懂，令人望而生畏。学习如何解读它需要一点时间。gprof 提供两组独立的信息。第一组汇总了程序中每个函数的执行时间。第二组（也是更有用的一组）汇总了每个函数及其后代函数的执行时间，也称为调用图。以下是 gprof_analysis.out 文件中的部分输出，已编辑以使其更易读。请注意，你的机器上的数字会有所不同。

| index | %time | self | children | called | name |
|---|---|---|---|---|---|
| [1] | 100.0 | 0.00 | 14.06 | | main [1] |
| | | 0.00 | 14.06 | 1/1 | NameDB::NameDB [2] |
| | | 0.00 | 0.04 | 3/3 | NameDB::getNameRank [25] |
| | | 0.00 | 0.01 | 1/1 | NameDB::~NameDB [28] |

以下列表解释了不同的列：

- index：一个索引，以便能够在调用图中引用此条目。
- %time：此函数及其后代函数所需的程序总执行时间的百分比。
- self：函数本身执行了多少秒。
- children：此函数的后代函数执行了多少秒。
- called：此函数被调用的次数。
- name：函数的名称。如果函数名称后跟方括号中的一个数字，该数字指的是调用图中的另一个索引。

前面的摘录告诉我们，main() 及其后代函数占用了程序总执行时间的 100%，总共 14.06 秒。第二行显示，NameDB 构造函数占用了总共 14.06 秒中的 14.00 秒。因此，性能问题所在立刻就很清楚了。要追踪构造函数中哪个部分耗时这么长，你需要跳转到索引为 2 的调用图条目，因为那是最后一列名称后面方括号中的索引。索引为 2 的调用图条目在我的测试笔记本电脑上如下所示：

```
[2] 99.6 0.00 14.00 1 NameDB::NameDB [2]
1.20 6.14 500500/500500 NameDB::nameExists [3]
1.24 5.24 499500/499500 NameDB::incrementNameCount [4]
0.00 0.18 1000/1000 NameDB::addNewName [19]
0.00 0.00 1/1 vector::vector [69]
```

NameDB::NameDB 下方的嵌套条目显示了哪个后代函数耗时最多。在这里你可以看到，nameExists() 耗时 6.14 秒，incrementNameCount() 耗时 5.24 秒。请记住，这些时间是对函数所有调用的求和。这些行中的第四列显示了函数的调用次数（nameExists() 为 500,500 次，incrementNameCount() 为 499,500 次）。没有其他函数耗费了显著的时间。

在不再深入分析的情况下，有两点应该会立即引起你的注意：

- 1. 填充约 500,000 个名字的数据库需要 14 秒，这很慢。也许你需要一个更好的数据结构。

- 2. nameExists() 和 incrementNameCount() 耗时几乎相同，且被调用的次数也几乎相同。如果你考虑应用领域，这很合理：文本文件输入中的大多数名字都是重复的，因此对 nameExists() 的绝大多数调用后面都会跟着对 incrementNameCount() 的调用。如果你回头看代码，可以看到这些函数几乎相同；它们可能可以合并。此外，它们大部分工作都在搜索向量。使用排序后的数据结构可能更好，以减少搜索时间。

## 第二次尝试

基于 gprof 输出中的这两个观察，是时候重新设计程序了。新设计使用映射而不是向量。第 12 章解释说，STL 映射保持条目排序，并提供 O(log n) 查找，而不是向量中的 O(n) 搜索。

程序的新版本还将 nameExists() 和 incrementNameCount() 合并为一个 nameExistsAndIncrement() 方法。

以下是新的类定义：

```
#include <string>
#include <stdexcept>
#include <map>
using std::string;
class NameDB
{
  public:
    NameDB(const string& nameFile) throw (std::invalid_argument);
    int getNameRank(const string& name) const;
    int getAbsoluteNumber(const string& name) const;
protected:
    std::map<string, int> mNames;
    bool nameExistsAndIncrement(const string& name);
    void addNewName(const string& name);
};
```

代码片段来自 NameDBSecondAttempt/NameDB.h

### 以下是新的方法实现：

![](img/54b594caaf7430c479dc1b5dd490a4e6_909_0.png)

// Reads the names from the file and populates the database.
// The database is a map associating names with their frequency.
NameDB::NameDB(const string& nameFile) throw (invalid_argument)
{
    // Open the file and check for errors.
    ifstream inFile(nameFile.c_str());
    if (!inFile)
        throw invalid_argument("Unable to open file");
}

// Read the names one at a time.
string name;
while (inFile >> name) {
    // Look up the name in the database so far.
    if (nameExistsAndIncrement(name)) {
        // If the name exists in the database, the
        // method incremented it, so we just continue.
        // We get here if it didn't exist, in which case
        // we add it with a count of 1.
        addNewName(name);
    }
}

inFile.close();
}

// Returns true if the name exists in the database, false
// otherwise. If it finds it, it increments it.
bool NameDB::nameExistsAndIncrement(const string& name)
{
    // Find the name in the map.
    auto res = mNames.find(name);
    if (res != mNames.end()) {
        res->second++;
        return true;
    }
    return false;
}

// Add a new name to the database
void NameDB::addNewName(const string& name)
{
    mNames[name] = 1;
}

