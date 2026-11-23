
以下是新成员函数的实现：

```cpp
// Reads the names from the file and populates the database.
// The database is a map associating names with their frequency.
NameDB::NameDB(const string& nameFile)
{
    // Open the file and check for errors.
    ifstream inputFile { nameFile };
    if (!inputFile) {
        throw invalid_argument { "Unable to open file" };
    }

    // Read the names one at a time.
    string name;
    while (inputFile >> name) {
        // Look up the name in the database so far.
        if (incrementIfExists(name)) {
            // If the name exists in the database, the
            // number frequency incremented it, so we just continue.
            // We get here if it didn't exist, in which case
            // we insert it with a count of 1.
            addNewName(name);
        }
    }
}
```

```cpp
// Returns true if the name exists in the database, false
// otherwise. If it finds it, it increments it.
bool NameDB::incrementIfExists(const string& name)
{
    // Find the name in the map.
    auto res = m_names.find(name);
    if (res != end(m_names)) {
        res->second += 1;
        return true;
    }

    return false;
}
```

```cpp
// Adds a new name to the database.
void NameDB::addNewName(const string& name)
{
    m_names[name] = 1;
}
```

```cpp
int NameDB::getNameRank(const string& name) const { /* Omitted, same as before */ }
```

```cpp
// Returns the count associated with the given name.
int NameDB::getAbsoluteNumber(const string& name) const
{
    auto res = m_names.find(name);
    if (res != end(m_names)) {
        return res->second;
    }

    return -1;
}
```

## 第二次设计尝试的性能分析

按照前面所示的相同步骤，你可以获取新版程序的gprof性能数据。数据非常鼓舞人心：

| 索引 | 时间百分比 | 自身时间 | 子调用时间 | 调用次数 | 名称 |
|------|------------|----------|------------|----------|------|
| [1] | 100.0 | 0.00 | 0.21 | | main [1] |
| | | 0.00 | 0.18 | 1/1 | NameDB::NameDB [2] |
| | | 0.00 | 0.01 | 1/1 | NameDB::getNameRank [13] |
| | | 0.00 | 0.00 | 3/3 | NameDB::getNameRank [2] |
| [2] | 95.2 | 0.02 | 0.18 | 1/1 | NameDB::NameDB [2] |
| | | 0.02 | 0.16 | 500500/500500 | NameDB::incrementIfExists |
| | | 0.00 | 0.00 | 1000/1000 | NameDB::addNewName [24] |
| [3] | 0.00 | 0.00 | 0.00 | 1/1 | map::map [87] |

如果在你的机器上运行此程序，输出将会不同。甚至有可能你在输出中看不到任何NameDB成员函数的数据。由于第二次尝试的高效性，耗时变得非常小，以至于你可能在输出中看到更多map成员函数而非NameDB成员函数。

在我的测试系统上，main()现在仅需0.21秒——提升了67倍！你当然还可以对该程序进行进一步改进。例如，当前构造函数会执行查找以查看名称是否已存在于映射中，如果不存在，则将其添加到映射中。你可以用以下单行代码简单地合并这两个操作：

```
m_names[name] += 1;
```

如果名称已在映射中，该语句仅递增其计数器。如果名称尚未在映射中，该语句首先使用给定名称作为键和零初始化值向映射添加一个条目，然后递增该值，从而使计数器为1。

有了此改进，你可以移除incrementIfExists()和addNewName()成员函数，并按如下方式更改构造函数：

```cpp
NameDB::NameDB(const string &mapFile)
{
    // Open the file and check for errors.
    ifstream inputFile { nameFile };
    if (!inputFile) {
        throw invalid_argument { "Unable to open file" };
    }

    // Read the names one at a time.
    string name;
    while (inputFile >> name) {
        m_names[name] += 1;
    }
}
```

getNameRank()仍然使用遍历映射中所有元素的循环。一个值得你尝试的好练习是设计另一种数据结构，以避免getNameRank()中的线性迭代。

## 使用Visual C++ 2022的性能分析示例

大多数Microsoft Visual C++ 2022版本都自带一个出色的内置性能分析器，本节将简要讨论。VC++性能分析器拥有完整的图形用户界面。本书并不推崇某一特定性能分析器，但了解命令行式性能分析器（如gprof）与图形界面式性能分析器（如VC++自带的）相比能提供什么，总是有好处的。

在Visual C++ 2022中开始对应用程序进行性能分析之前，你首先需要在Visual Studio中打开项目。本示例使用前面部分中第一个低效设计尝试的NameDB代码。该代码在此不再重复。一旦项目在Visual Studio中打开，请确保配置设置为Release而非Debug，然后单击Debug菜单，并选择性能分析器。将出现一个新窗口，类似于图29.1所示。

![](img/1e3dba313b3eae12647163eeefc3f762_1139_0.png)

图29.1

取决于你的VC++版本，此窗口中将有多种不同的分析工具可用。以下非详尽列表解释了其中两种：

- **CPU 使用率**：用于以低开销监控应用程序。这意味着对应用程序进行性能分析的行为不会对目标应用程序产生重大性能影响。
- **插桩**：向应用程序添加额外代码，以便能够准确统计函数调用次数并计时单个函数调用。然而，此工具对应用程序的性能影响要大得多。建议先使用CPU 使用率工具来了解应用程序中的瓶颈。如果该工具无法提供足够信息，你可以尝试插桩工具。

对于此性能分析示例，仅启用CPU 使用率工具并单击Start按钮。这将执行你的程序并分析其CPU使用率。当程序执行完成后，Visual Studio将自动打开性能分析报告。图29.2展示了在修复NameDB应用程序的第一个尝试时，此报告可能的样子。

从此报告中，你可以立即看到热路径。与gprof一样，它显示NameDB构造函数占据了程序大部分运行时间。Visual Studio性能分析报告是交互式的。例如，你可以通过在图29.2的热路径树中单击它来深入NameDB::NameDB构造函数。这将生成该函数的深入报告，如图29.3所示。

![](img/1e3dba313b3eae12647163eeefc3f762_1140_0.png)

## 图29.2

此深入视图顶部显示热路径，底部显示成员函数的实际代码。代码视图显示一行代码所需的运行时间百分比。耗时最长的行以红色深浅显示。此视图立即清楚地表明incrementNameCount()和nameExists()大致耗时相同。

此报告顶部有一个名为Current View的下拉列表，你可以使用它来获取性能分析数据的不同视图。

![](img/1e3dba313b3eae12647163eeefc3f762_1141_0.png)

图29.3

## 总结

本章讨论了C++程序中效率和性能的关键方面，并提供了若干具体的技巧和技术，用于设计和编写更高效的应用程序。理想情况下，你已经认识到性能的重要性以及性能分析工具的强大之处。

从本章中有两点重要内容需要记住。第一点是，在设计和编码时不应过分痴迷于性能。建议先做出正确且结构良好的设计和实现，然后使用性能分析器，仅优化被性能分析器标记为性能瓶颈的部分。

从本章中需要记住的第二点也是最重要的一点是，设计层面的效率远比语言层面的效率重要。例如，如果有更好的算法或数据结构可用，你就不应该使用复杂度较差的算法或数据结构。

## 练习

通过解决以下练习，你可以练习本章讨论的内容。所有练习的答案均可随书籍网站www.wiley.com/go/proc++6e上的代码下载获得。但是，如果你在某个练习上卡住了，请先重新阅读本章的部分内容，尝试自己找到答案，再查看网站上的解答。
