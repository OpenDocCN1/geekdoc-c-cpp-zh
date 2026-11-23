

```
template <typename T, typename Allocator>
ObjectPool<T, Allocator>::~ObjectPool()
{
    // Note: this implementation assumes that all objects handed out by this
    // pool have been returned to the pool before the pool is destroyed.
    // The following statement asserts if that is not the case.
    assert(m_freeObjects.size() ==
           ms_initialChunkSize * (std::pow(2, m_pool.size()) - 1));

    // Deallocate all allocated memory.
    std::size_t chunkSize{ ms_initialChunkSize };
    for (auto* chunk : m_pool) {
        m_allocator.deallocate(chunk, chunkSize);
        chunkSize *= 2;
    }
    m_pool.clear();
}
```

assert() 是在 <cassert> 中定义的宏。它接受一个布尔表达式，如果表达式的值为 false，则打印错误消息并终止程序。第 31 章“攻克调试”提供了更多详细信息。assert() 语句中使用的公式基于这样一个事实：每个分配的块大小是前一个块的两倍。

## 使用对象池

假设有一个应用程序，它使用大量带有大型数据成员的短生命周期对象，因此分配成本很高。让我们假设我们有一个 ExpensiveObject 类定义，如下所示：

```
class ExpensiveObject
{
    public:
        ExpensiveObject() { /* ... */ }
        virtual ~ExpensiveObject() = default;
        // Member functions to populate the object with specific information.
        // Member functions to retrieve the object data.

    private: // (not shown)
        // An expensive data member.
        array<double, 4 * 1024 * 1024> m_data;
        // Other data members (not shown)
};
```

与其在程序生命周期内分配和释放大量此类对象，不如使用前一节开发的对象池。我们可以使用 chrono 库（参见第 22 章“日期和时间实用程序”）对池进行基准测试，如下所示：

```
using MyPool = ObjectPool<ExpensiveObject>;

shared_ptr<ExpensiveObject> getExpensiveObject(MyPool& pool)
{
    // Obtain an ExpensiveObject object from the pool.
    auto object { pool.acquireObject() };
    // Populate the object. (not shown)
    return object;
}

void processExpensiveObject(ExpensiveObject& object) { /* ... */ }

int main()
{
    const size_t NumberOfIterations { 500'000 };

    println("Starting loop using pool...");
    MyPool requestPool;
    auto start1 { chrono::steady_clock::now() };
    for (size_t i { 0 }; i < NumberOfIterations; ++i) {
        auto object { getExpensiveObject(requestPool) };
        processExpensiveObject(*object.get());
    }

    auto end1 { chrono::steady_clock::now() };
    auto diff1 { end1 - start1 };
    println("{}", chrono::duration<double, milli>(diff1));

    println("Starting loop using new/delete...");
    auto start2 { chrono::steady_clock::now() };
    for (size_t i { 0 }; i < NumberOfIterations; ++i) {
        auto object { std::make_unique<ExpensiveObject>() };
        processExpensiveObject(*object);
    }

    auto end2 { chrono::steady_clock::now() };
    auto diff2 { end2 - start2 };
    println("{}", chrono::duration<double, milli>(diff2));
}
```

main() 函数包含对池性能的小型基准测试。它在循环中请求 500,000 个对象并计时所需时间。循环执行两次，一次使用我们的池，一次使用标准 new/delete 运算符。在使用代码的发布版本的测试机上，结果如下：

```
Starting loop using pool...
Allocating new chunk...
54.526ms
Starting loop using new/delete...
9463.239ms
```

在此示例中，使用对象池大约快 170 倍。不过请记住，这个对象池是专门为带有大型数据成员的对象设计的。示例中使用的 ExpensiveObject 类就是这种情况，它包含一个 32MB 的数组作为其数据成员之一。

## 性能分析

在设计和编码时考虑效率是件好事。如果可以通过常识或基于经验的直觉来避免，那么编写明显低效的程序就没有意义了。

不过，我敦促你不要在设计和编码阶段过分执着于性能。最好先进行简洁、结构良好的设计和实现，然后使用性能分析器，只优化被性能分析器标记为性能瓶颈的部分。请记住第 4 章中介绍的“90/10”法则，该法则指出大多数程序的运行时间中有 90% 花费在仅 10% 的代码中（Hennessy 和 Patterson，《计算机体系结构：量化方法》，第四版，[Morgan Kaufmann, 2006]）。这意味着你可以优化 90% 的代码，但程序的运行时间仍只能提高 10%。显然，你希望优化针对预期程序运行的特定工作负载而执行最多的代码部分。

因此，对程序进行性能分析以确定哪些部分需要优化通常很有帮助。有许多可用的性能分析工具，它们在程序运行时分析程序以生成有关其性能的数据。大多数性能分析工具在函数级别提供分析，指定程序中每个函数花费的时间（或总执行时间的百分比）。在程序上运行性能分析器后，你通常可以立即知道程序的哪些部分需要优化。优化前后进行性能分析对于证明你的优化产生了效果至关重要。

如果你使用 Microsoft Visual C++，你已经拥有一个出色的内置性能分析器，本章后面将对其进行讨论。如果你尚未使用 Visual C++，Microsoft 提供了一个社区版（visualstudio.microsoft.com），供学生、开源开发者和个人开发者免费用于创建免费和付费应用程序。对于小型组织中的最多五名用户，它也是免费的。另一个出色的性能分析工具是 IBM 的 Rational PurifyPlus（www.almtoolbox.com/purify.php）。还有许多较小的免费性能分析工具可用：Very Sleepy（www.codersnotes.com/sleepy）和 Luke Stackwalker（lukestackwalker.sourceforge.net）是 Windows 上流行的性能分析器，Valgrind（valgrind.org）和 gprof（GNU 性能分析器，sourceware.org/binutils/docs/gprof）是 Unix/Linux 系统上知名的性能分析器，还有很多其他选择。本节演示了两个性能分析器：用于 Linux 的 gprof，以及随 Visual C++ 2022 提供的性能分析器。

### 使用 gprof 的性能分析示例

性能分析的威力最好通过真实的编码示例来体现。作为免责声明，此处展示的第一个实现中的性能错误并不微妙！真实的效率问题可能会更复杂，但一个足够长以展示它们的程序对于这本书来说太长了。

假设你为美国社会保障局工作。每年，该局都会搭建一个网站，允许用户查询前一年新生儿姓名的流行程度。你的工作是编写后端程序来为用户查询姓名。你的输入是一个包含每个新生儿姓名的文件。这个文件显然会包含重复的姓名。例如，在 2003 年男孩的文件中，姓名 Jacob 最流行，出现了 29,195 次。你的程序必须读取文件以构建内存数据库。用户随后可以请求给定姓名的婴儿绝对数量，或该姓名在所有婴儿中的排名。

### 第一次设计尝试

该程序的一个合理设计包含一个 NameDB 类，具有以下公共成员函数：

```
export class NameDB
{
public:
// Reads list of baby names in namefile to populate the database.
// Throws invalid_argument if namefile cannot be opened or read.
explicit NameDB(const std::string& namefile);
// Returns the rank of the name (1st, 2nd, etc).
// Returns -1 if the name is not found.
int getNameRank(const std::string& name) const;
// Returns the number of babies with a given name.
// Returns -1 if the name is not found.
int getAbsoluteNumber(const std::string& name) const;

}; // Private members not shown yet ...
```

难点在于为内存数据库选择一个良好的数据结构。第一次尝试是一个名称/计数对的 vector。请记住，pair 是一个实用程序类，用于组合两个可能类型不同的值。vector 中的每个条目存储一个名称，以及该名称在原始数据文件中出现的次数。以下是使用此设计的完整类定义：

```
export class NameDB
{
public:
    explicit NameDB(const std::string& namefile);
    int getNameRank(const std::string& name) const;
    int getAbsoluteNumber(const std::string& name) const;

private:
    std::vector<std::pair<std::string, int>> m_names;

    // Helper member functions
    bool nameExists(const std::string& name) const;
    void incrementNameCount(const std::string& name);
    void addNewName(const std::string& name);
};
```

以下是构造函数和辅助成员函数 nameExists()、incrementNameCount() 和 addNewName() 的实现。nameExists() 和 incrementNameCount() 中的循环遍历 vector 的所有元素。

```
// Reads the names from the file and populates the database.
// The database is a vector of name/count pairs, storing the
// number of times each name shows up in the raw data.
NameDB::NameDB(const std::string& namefile)
{
    // Open the file and check for errors.
    ifstream inputFile { namefile };
    if (!inputFile) {
        throw invalid_argument { "Unable to open file" };
    }

    // Read the names one at a time.
    string name;
    while (inputFile >> name) {
        // Look up the name in the database so far.
        if (nameExists(name)) {
```

