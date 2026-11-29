

## 34.6 未初始化内存

大多数情况下，最好避免使用未初始化内存。这样做可以简化编程并消除多种错误。然而，在相对罕见的情况下，例如编写内存分配器、实现容器以及直接处理硬件时，直接使用未初始化内存（也称为原始内存）是必不可少的。

除了标准分配器之外，<memory> 头文件提供了 fill* 函数族用于处理未初始化内存（§32.5.6）。它们具有危险且偶尔必不可少的特性：使用类型名 T 来指代足以容纳类型 T 对象的空间，而不是指代一个已正确构造的类型 T 对象。这些函数主要面向容器和算法的实现者。例如，reserve() 和 resize() 最容易使用这些函数来实现（§13.6）。

### 34.6.1 临时缓冲区

算法通常需要临时缓冲区空间才能达到可接受的性能。这种临时空间通常最好在一次操作中分配，但直到实际需要某个特定位置时才进行初始化。因此，库提供了一对用于分配和释放未初始化空间的函数：

```
template<typename T>
pair<T*,ptrdiff_t> get_temporary_buffer(ptrdiff_t); // allocate, don't initialize
template<typename T>
void return_temporary_buffer(T*); // deallocate, don't destroy
```

get_temporary_buffer<X>(n) 操作尝试为 n 个或更多类型 X 的对象分配空间。如果成功分配了一些内存，它将返回指向第一个未初始化空间的指针，以及该空间可容纳的类型 X 对象的数量；否则，pair 的第二个值为零。其思想是，系统可能会保留空间以便快速分配，因此请求给定大小的 n 个对象的空间可能会得到多于 n 个对象的空间。然而，也可能得到更少，因此使用 get_temporary_buffer() 的一种方式是乐观地请求大量空间，然后使用碰巧可用的空间。

通过 get_temporary_buffer() 获得的缓冲区必须通过调用 return_temporary_buffer() 释放以供其他用途。正如 get_temporary_buffer() 在不构造的情况下分配内存，return_temporary_buffer() 在不销毁的情况下释放内存。由于 get_temporary_buffer() 是低级的，并且可能针对管理临时缓冲区进行了优化，因此不应将其作为获取长期存储的 new 或 allocator::allocate() 的替代方案。

### 34.6.2 raw_storage_iterator

向序列写入的标准算法假设该序列的元素之前已被初始化。也就是说，算法使用赋值而非拷贝构造来进行写入。因此，我们不能将未初始化内存作为算法的直接目标。这可能很不幸，因为赋值可能比初始化昂贵得多，而在覆盖之前立即初始化是一种浪费。解决方案是使用来自 <memory> 的 raw_storage_iterator，它执行初始化而不是赋值：

```
template<typename Out, typename T>
class raw_storage_iterator : public iterator<output_iterator_tag,void,void,void,void> {
    Out p;
public:
    explicit raw_storage_iterator(Out pp) : p(pp) { }
    raw_storage_iterator& operator*() { return *this; }
    raw_storage_iterator& operator=(const T& val)
    {
        new(&*p) T(val); // place val in *p (§11.2.4)
        return *this;
    }
    raw_storage_iterator& operator++() {++p; return *this; } // pre-increment
    raw_storage_iterator operator++(int)
    {
        auto t = *this;
        ++p;
        return t;
    }
};
```

raw_storage_iterator 永远不应用于写入已初始化的数据。这往往将其使用限制在容器和算法实现的深层。考虑生成一组字符串的排列（§32.5.5）以用于测试：

```
void test1()
{
    auto pp = get_temporary_buffer<string>(1000); // get uninitialized space
    if (pp.second!=1000) {
        // ... handle allocation failure ...
    }
    auto p = raw_storage_iterator<string*,string>(pp.first); // the iterator
    generate(pp.first, pp.first + pp.second, [&]{ next_permutation(seed, seed+sizeof(seed)-1); return seed; });
    // ...
    return_temporary_buffer(pp.first);
}
```

这是一个有些牵强的例子，因为我认为为字符串分配默认初始化的存储空间，然后分配测试字符串并没有什么问题。此外，它未能使用 RAII（§5.2，§13.3）。

请注意，raw_storage_iterator 没有 == 或 != 运算符，因此不要尝试使用它来写入 [b:e) 范围。例如，如果 b 和 e 是 raw_storage_iterators，则 iota(b,e,0)（§40.6）将无法工作。除非万不得已，否则不要随意处理未初始化内存。

## 34.7 建议

- [1] 当你需要一个具有 `constexpr` 大小的序列时，使用 `array`；§34.2.1。
- [2] 优先使用 `array` 而非内置数组；§34.2.1。
- [3] 如果你需要 `N` 位，且 `N` 不一定是内置整数类型的位数，请使用 `bitset`；§34.2.2。
- [4] 避免使用 `vector<bool>`；§34.2.3。
- [5] 使用 `pair` 时，考虑使用 `make_pair()` 进行类型推导；§34.2.4.1。
- [6] 使用 `tuple` 时，考虑使用 `make_tuple()` 进行类型推导；§34.2.4.2。
- [7] 使用 `unique_ptr` 表示独占所有权；§34.3.1。
- [8] 使用 `shared_ptr` 表示共享所有权；§34.3.2。
- [9] 尽量减少 `weak_ptr` 的使用；§34.3.3。
- [10] 仅在通常的 `new`/delete 语义出于逻辑或性能原因不足时才使用分配器；§34.4。
- [11] 优先使用具有特定语义的资源句柄，而非智能指针；§34.5。
- [12] 优先使用 `unique_ptr` 而非 `shared_ptr`；§34.5。
- [13] 优先使用智能指针而非垃圾回收；§34.5。
- [14] 为一般资源的管理制定一致且完整的策略；§34.5。
- [15] 垃圾回收对于处理指针使用混乱的程序中的泄漏非常有用；§34.5。
- [16] 垃圾回收是可选的；§34.5。
- [17] 不要伪装指针（即使你不使用垃圾回收）；§34.5。
- [18] 如果你使用垃圾回收，请使用 `declare_no_pointers()` 让垃圾回收器忽略不能包含指针的数据；§34.5。
- [19] 除非万不得已，否则不要随意处理未初始化内存；§34.6。

*此页故意留空*

## 实用工具

> 你享受浪费的时间并非浪费的时间。
> – 伯特兰·罗素

- 简介
- 时间
  - duration; time_point; 时钟; 时间特性
- 编译时有理数运算
- 类型函数
  - 类型特征; 类型生成器
- 次要实用工具
  - move() 和 forward(); swap(); 关系运算符; 比较和哈希 type_info
- 建议

### 35.1 简介

标准库提供了许多“实用组件”，它们非常有用，以至于不容易被归类为某个主要标准库组件的一部分。

### 35.2 时间

在 <chrono> 中，标准库提供了处理时间持续时间和时间点的设施。所有 chrono 设施都在 std::chrono（子）命名空间中，因此我们必须显式使用 chrono:: 限定，或添加 using 指令：
using namespace std::chrono;

我们经常需要对事物计时，或执行依赖于时序的操作。例如，标准库的互斥量和锁提供了让线程等待一段时间（duration）或等待到某个给定时间点（time_point）的选项。

如果你想知道当前的 time_point，可以为三个时钟之一调用 now()：system_clock、steady_clock、high_resolution_clock。例如：

```
steady_clock::time_point t = steady_clock::now();
// ... do something ...
steady_clock::duration d = steady_clock::now()-t; // something took d time units
```

时钟返回一个 time_point，而 duration 是同一时钟的两个 time_point 之间的差值。通常，如果你不关心细节，auto 就是你的朋友：

```
auto t = steady_clock::now();
// ... do something ...
auto d = steady_clock::now()-t; // something took d time units
cout << "something took " << duration_cast<milliseconds>(d).count() << "ms"; // print as milliseconds
```

这里的时间设施旨在高效支持系统深层的用途；它们不提供帮助你维护社交日历的便利设施。事实上，时间设施起源于高能物理学的严格需求。

事实证明，“时间”比我们通常认为的要复杂得多。例如，我们有闰秒、不准确且必须调整的时钟（可能导致时钟报告的时间倒流）、精度不同的时钟等。此外，用于处理短时间跨度（例如 nanoseconds）的语言设施本身不得耗费大量时间。因此，chrono 设施并不简单，但对这些设施的许多用途可以非常简单。

C 风格的时间实用程序可以在 §43.6 中找到。

### 35.2.1 duration

在 <chrono> 中，标准库提供了类型 duration 来表示两个时间点之间的时间（§35.2.2）：

```
template<typename Rep, typename Period = ratio<>>
class duration {
public:
using rep = Rep;
using period = Period;
// ...
};
```

| duration<Rep,Period> (§iso.20.11.5) |
|---|
| duration d(); 默认构造函数：d 变为 {Rep(),Period()}；constexpr |
| duration d (r); 从 r 构造；r 必须可转换为 Rep 且不收窄；constexpr；explicit |
| duration d (d2); 拷贝构造函数：d 获得与 d2 相同的值；d2 必须可转换为 Rep 且不收窄；constexpr |
| d=d2 d 获得与 d2 相同的值；d2 必须可表示为 Rep |
| rd.count() r 是 d 中的时钟滴答数；constexpr |

我们可以定义一个具有特定周期值的 duration。例如：

