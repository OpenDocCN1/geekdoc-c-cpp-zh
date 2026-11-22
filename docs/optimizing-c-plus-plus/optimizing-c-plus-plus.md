# C++ 优化指南






哈丽雅特·盖克斯

```
if (x < 3)
goto jump;
switch (x) {
case 1:
x+6;
2*x;
if (x == 3)
break;
x+5;
x+4;
x+3;
x+2;
break;
case 2:
6-x;
2*x;
x+2;
```

## 简介

选择 C++ 作为软件实现语言，而非更简单或更高级的语言，主要原因在于：该语言允许构建比使用其他编程语言构建的软件更高效的复杂软件。请注意，该语言并不能自动保证构建出高效软件，而只是使其成为可能。实际上，当同一个程序在 C++ 和高级语言中都被草率地编写时，通常 C++ 版本的效率与用其他语言开发的版本相当。

不过，一名优秀的 C++ 程序员，通过遵循从专家程序员、自身经验或本书中学到的指南，首先能够编写出从初始版本起就相当高效的软件，然后对生成的程序进行 _优化_，即通过用等效但更快的特性替换某些语言特性，显著提升程序性能。这种优化首先要求软件源代码以足够模块化的方式编写，以隔离性能关键部分，然后使用工具、库、知识和时间，以提高生成软件速度的方式修改这些部分。

如今，许多优化替换已经由编译器执行，因此不再是程序员的负担。不过，当前编译器无法执行许多其他优化。本书解释的正是这类可以由程序员执行，但并非所有当前编译器都能执行的优化。

本书面向已经掌握 C++ 语言使用方法，并希望利用它开发高质量应用软件或软件库的人员。

所介绍的几乎所有优化技术都与平台无关，因此将很少提及特定操作系统、处理器架构或编译器。不过，所介绍的某些技术在某些操作系统/处理器/编译器组合中可能无效或不适用。

## 优化生命周期

构建高效应用程序应遵循以下开发流程：

- 1. 设计。首先，以符合应用程序逻辑且合理高效的方式设计算法和数据结构，但不考虑优化。当需要定义广泛使用的数据结构，且其最优实现并不明显时（例如，是使用数组还是链接列表更好存在争议），会定义一个抽象结构，其实现可在优化阶段更改。

- 2. 实现。然后编写实现所设计算法的代码，遵循可避免某些低效操作的指南，并封装可能需要优化的操作。

- 3. 功能测试。然后对生成的软件进行测试，以提高其不存在致命缺陷的概率。

- 4. 优化（调优）。在完成正确运行的应用程序开发后，开始优化阶段，包含以下子阶段：
  - a. 性能测试。识别性能不足的命令，即在处理典型数据时，所需时间或存储空间超过需求规定的命令被筛选出来。
  - b. 性能分析（性能分析）。对于每个性能不足的命令，使用性能分析器确定哪些代码部分是该命令的所谓瓶颈，即在命令开始到完成之间，花费更多时间并分配更多内存空间的代码部分被筛选出来。
  - c. 算法优化。在瓶颈中，应用与编程语言基本无关且与平台完全无关的优化技术。这些技术可在算法理论教科书中找到。此优化旨在尝试减少执行的机器指令数量，特别是昂贵例程的调用次数，或将昂贵指令转换为等效但代价更低的指令。例如，选择快速排序算法而非 *选择排序* 算法。如果此优化使程序足够快，则优化阶段完成。
  - d. **与平台无关的优化。** 在瓶颈中，应用依赖于编程语言及其标准库，但既不依赖软件平台也不依赖硬件平台的优化技术。例如，使用整数运算而非浮点运算，或在标准库可用的容器类中选择更合适的容器类。如果这使程序足够快，则优化阶段完成。
  - e. **与软件平台无关的优化。** 在瓶颈中，应用既依赖于编程语言又依赖于软件平台，但不依赖硬件平台的优化技术。例如，利用编译器选项、*pragma* 编译器指令、语言扩展、非标准库、直接调用操作系统。如果这使程序足够快，则优化阶段完成。
  - f. **与硬件平台无关的优化。** 在瓶颈中，应用依赖于硬件平台的优化技术，例如仅存在于特定处理器系列的机器指令，或即使对每种处理器架构都允许，但仅对某些处理器类型有利的高级特性。

此开发流程遵循两个原则：

- **收益递减原则。** 应首先应用付出少量努力即可带来巨大效果的优化，因为这可最小化达到性能目标所需的时间。

- **可移植性递减原则。** 最好先应用适用于多个平台的优化，因为它们在更改平台时仍然适用，且更易于其他程序员理解。

在软件需要与多个编译器和多个操作系统配合使用，但仅针对一种处理器架构的罕见情况下，应交换阶段 4.5 和 4.6。

此阶段序列并非旨在成为单向序列，即达到某一阶段后，前一阶段不再被触及。事实上，每个阶段可能成功或失败。如果成功，则进入下一阶段；如果失败，则回到前一阶段，类似于一种回溯算法。

此外，应在每次优化尝试后进行部分性能测试，仅为了检查该尝试是否有用，并在结果为肯定时，检查其是否为最终优化，即是否还需要更多优化。

最后，在完成优化后，应重复功能测试和完整性能测试，以保证新的优化版本软件既没有降低正确性，也没有降低整体性能。

本书仅涉及上述三个阶段：

- 阶段 2，具体涉及 C++ 语言的使用，见章节“编写高效代码”。
- 阶段 4.3 的一些通用技术，附有 C++ 示例，见章节“通用优化技术”。
- 阶段 4.4，具体涉及 C++ 语言的使用，见章节“代码优化”。

## 约定

对象是指已分配的内存区域。特别是，与基本类型（如 bool、double、unsigned long 或指针）变量关联的一段数据是一个对象，与类实例关联的数据结构也是如此。每个变量都关联一个对象，其大小由 C++ 的 sizeof 运算符给出，但对象可能没有关联变量，或关联多个变量。例如，指针是一个对象，但它可以指向另一个对象；该被指向对象未与任何变量关联。另一方面，在



以下代码中，变量 `a` 和变量 `b` 都与同一个对象关联：

```
int a;
int& b = a;
```

数组、结构体和类实例都是对象，如果非空，则包含子对象。因此，它们将被称为 *聚合* 对象。

当前一个对象的销毁会导致后一个对象的销毁时，我们说一个对象 **拥有** 另一个对象。例如，非空的 `vector` 对象通常包含一个指向存放所有元素的缓冲区的指针；`vector` 的销毁会导致该缓冲区的销毁，因此我们说该缓冲区由 `vector` 对象 *拥有*。

某些优化仅对短数据序列有用，另一些则对长序列有用。后面将使用以下对象大小分类：

- **微型**：不超过 8 字节。可放入一或两个 32 位寄存器或一个 64 位寄存器。
- **小型**：超过 8 字节，但不超过 64 字节。它不适合放入处理器寄存器，但可放入处理器数据缓存行，并且可以通过从起始地址开始的偏移量，使用非常紧凑的机器指令完全引用。
- **中型**：超过 64 字节，但不超过 4096 字节。它不适合放入处理器数据缓存行，不能用紧凑机器指令完全引用，但可放入处理器一级数据缓存，可放入一个虚拟内存页，并可放入大容量存储块簇。
- **大型**：超过 4096 字节。它不适合放入处理器一级数据缓存，不适合放入单个虚拟内存页，也不适合放入单个大容量存储块簇。

例如，`doubles` 数组仅当恰好包含一个元素时才被视为 *微型*，包含 2 到 8 个元素时为 *小型*，包含 9 到 512 个数字时为 *中型*，包含超过 512 个元素时为 *大型*。

由于存在非常不同的硬件架构，给出的数字仅供参考。不过，这些数字相当现实，可以作为开发涵盖主要架构且相当高效的软件的严格标准。

## 通用优化技术

| 通用优化技术 |
| :--- |
| 本节介绍一些最常见的算法优化技术，这些技术大多应与任何特定编程语言、软件或硬件平台无关。 |
| 所提出的一些技术将有 C++ 实现 |
| 1. 输入/输出 |
| 2. 备忘录法 |
| 3. 排序 |
| 4. 其他技术 |

### 1. 输出

**与其以文本模式存储数据，不如将其以二进制格式存储。**

平均而言，二进制数字占用的空间比格式化数字少，因此从内存传输到磁盘或反之所需时间更少，但主要的是，如果数据以处理器使用的相同格式传输，就不需要在文本格式和二进制格式之间进行昂贵的转换。

二进制格式的缺点是数据不可读，且该格式可能依赖于处理器架构。

### 打开文件

**与其每次访问时都打开和关闭一个经常需要的文件，不如仅在首次访问时打开它，并在使用完毕后关闭它。**

关闭并重新打开磁盘文件需要可变的时间，但大约相当于从磁盘缓存读取 15 到 20 KB 所需的时间。

因此，如果需要频繁访问某个文件，可以通过仅在访问前打开一次文件、通过将其句柄包装器提升到外部作用域来保持其打开状态，并在使用完毕后关闭它，从而避免这种开销。

### I/O 缓冲区

**与其对单个小型或微型对象执行多次 I/O 操作，不如对包含许多对象的 4 KB 缓冲区执行 I/O 操作。**

即使运行时支持的 I/O 操作是缓冲的，许多 I/O 函数的开销也高于将对象复制到缓冲区。

较大的缓冲区不具有良好的引用局部性。

### 内存映射文件

**除非在实时系统的关键部分中，如果您需要以非顺序方式访问二进制文件的大部分内容，与其反复使用定位操作访问它，或将其全部加载到应用程序缓冲区中，不如使用内存映射文件，前提是您的操作系统提供此功能。**

当需要以非顺序方式访问二进制文件的大部分内容时，有两种标准的替代技术：

- 打开文件但不读取其内容；每次需要数据时，使用文件定位操作（即 seek）跳转到数据位置，并从文件中读取该数据。
- 分配一个与整个文件一样大的缓冲区，打开文件，将其内容读入缓冲区，关闭文件；每次需要数据时，在缓冲区中搜索它。

与第一种技术相比，使用内存映射文件时，每个定位操作都被简单的指针赋值所取代，每个读取操作都被简单的内存到内存复制所取代。即使假设数据已在磁盘缓存中，内存映射文件操作也比相应的文件操作快得多，因为后者需要同样多的系统调用。

与将整个文件预加载到缓冲区的技术相比，使用内存映射文件具有以下优势：

- 使用文件读取系统调用时，数据通常先传输到磁盘缓存，再传输到进程内存；而使用内存映射文件时，直接访问包含从磁盘加载的数据的系统缓冲区，从而节省了复制操作和磁盘缓存空间。输出操作的情况类似。
- 读取整个文件时，程序会卡住一段显著的时间，而使用内存映射文件时，这段时间会分散在处理过程中，只要文件被访问。
- 如果某些会话只需要文件的一小部分，内存映射文件仅加载那些部分。
- 如果多个进程需要将同一文件加载到内存中，则为每个进程分配内存空间；而使用内存映射文件时，操作系统在内存中保留一份数据副本，由所有进程共享。
- 当内存匮乏时，操作系统必须将缓冲区中未更改的部分也写入交换磁盘区域，而内存映射文件中未更改的页面则直接被丢弃。

然而，在实时系统的关键部分中，使用内存映射文件并不合适，因为数据访问存在延迟，该延迟取决于数据是否已加载到系统内存中，或仍仅位于磁盘上。

严格来说，这是一种依赖于软件平台的技术，因为内存映射文件功能既不是 C++ 标准库的一部分，也不是所有操作系统都具备的功能。不过，鉴于该功能存在于所有支持虚拟内存的主要操作系统中，此技术具有广泛的适用性。

下面是一个通过内存映射文件封装文件读取访问的类，随后是一个演示该类用法的小程序。它既可用于 Posix 操作系统（如 Unix、Linux 和 Mac OS X），也可用于 Microsoft Windows。

封装通过内存映射文件进行文件写入访问的类会复杂一些。

### 文件 "memory_file.hpp":

```
#ifndef MEMORY_FILE_HPP
#define MEMORY_FILE_HPP

/*
Read-only memory-mapped file wrapper.
It handles only files that can be wholly loaded
into the address space of the process.
The constructor opens the file, the destructor closes it.
The "data" function returns a pointer to the beginning of the file,
if the file has been successfully opened, otherwise it returns 0.
The "length" function returns the length of the file in bytes,
if the file has been successfully opened, otherwise it returns 0.
*/

class InputMemoryFile {
public:
    InputMemoryFile(const char *pathname);
    ~InputMemoryFile();
    const void* data() const { return data_; }
    unsigned long length() const { return length_; }
private:
    void* data_;
    unsigned long length_;
#if defined(__unix__)
    int file_handle_;
#elif defined(WIN32)
    typedef void * HANDLE;
    HANDLE file_handle_;
    HANDLE file_mapping_handle_;
#else
    #error Only Posix or Windows systems can use memory-mapped files.
#endif
};
#endif
```

### 文件 "memory_file.cpp":

```
#include "memory_file.hpp"
#if defined(__unix__)
```





```cpp
#include <fcntl.h>
#include <unistd.h>
#include <sys/mman.h>
#if defined(__WIN32)
#include <windows.h>
#endif

InputMemoryFile::InputMemoryFile(const char *pathname):
    data_(0),
    length_(0),
#if defined(__unix__)
    file_handle_(-1)
{
    file_handle_ = open(pathname, O_RDONLY);
    if (file_handle_ == -1) return;
    struct stat sbuf;
    if (fstat(file_handle_, &sbuf) == -1) return;
    data_ = mmap(0, sbuf.st_size, PROT_READ,
                 MAP_SHARED, file_handle_, 0);
    if (data_ == MAP_FAILED) data_ = 0;
    else length_ = sbuf.st_size;
#elif defined(_WIN32)
    file_handle_(INVALID_HANDLE_VALUE),
    file_mapping_handle_(INVALID_HANDLE_VALUE)
{
    file_handle_ = ::CreateFile(pathname,
    GENERIC_READ,
    FILE_SHARE_READ, 0, OPEN_EXISTING,
    FILE_ATTRIBUTE_NORMAL, 0);
    if (file_handle_ == INVALID_HANDLE_VALUE)
    return;
    file_mapping_handle_ = ::CreateFileMapping(
        file_handle_, 0, PAGE_READONLY, 0, 0, 0);
    if (file_mapping_handle_ ==
    INVALID_HANDLE_VALUE) return;
    data_ = ::MapViewOfFile(
        file_mapping_handle_, FILE_MAP_READ, 0, 0,
    0);
if (data_) length_ =
::GetFileSize(file_handle_, 0);
#endif
```

InputMemoryFile::~InputMemoryFile() {
#if defined(__unix__)
munmap(data_, length_);
close(file_handle_);
#elif defined(_WIN32)
::UnmapViewOfFile(data_);
::CloseHandle(file_mapping_handle_);
::CloseHandle(file_handle_);
#endif
}

### 文件 "memory_file.test.cpp":

```cpp
#include "memory_file.hpp"
#include <iostream>
#include <iterator>

int main() {
// Write to console the contents of the source
file.
InputMemoryFile imf("memory_file_test.cpp");
if (imf.data())
copy((const char*)imf.data(),
(const char*)imf.data() + imf.length(),
std::ostream_iterator<char>(std::cout));
else std::cerr << "Can't open the file";
}
```

### 2. 记忆化

*记忆化技术（又称缓存技术）基于以下原则：如果你必须多次计算一个纯函数，即一个*引用透明*函数（又称数学函数），针对相同的参数，并且该计算需要耗费大量时间，你可以通过保存第一次求值的结果，并在其他时候检索该结果来节省时间。*

### 查找表

**如果你需要频繁调用一个定义域为小整数区间的纯函数，请在编译时或程序启动时预先计算函数对定义域中每个值的所有函数值，并将它们放入一个称为*查找表*的静态数组中。当你需要函数在定义域中某个特定值上的函数值时，读取该数组的对应值。**

例如，如果需要计算 0 到 9 之间整数的平方根，以下函数更快：

```cpp
double sqrt10(int i) {
    static double lookup_table[] = {
        0, 1, sqrt(2.), sqrt(3.), 2,
        sqrt(5.), sqrt(6.), sqrt(7.), sqrt(8.), 3,
    };
    assert (0 <= i && i < 10);
    return lookup_table[i];
}
```

数组访问非常快，尤其是当被访问的单元位于处理器数据缓存中时。因此，如果查找表不大，其访问几乎肯定比要计算的函数更快。

如果查找表相当大，则可能不再方便，无论是从内存占用、预先计算所有值的时间来看，主要是因为它不再适合处理器数据缓存。

但如果要计算的函数相当慢，被调用很多次，并且你可以为此使用大量内存，则应考虑使用大小可达数百 KB 的查找表。不过，很少有超过一兆字节的情况是合适的。

### 一处缓存

如果你需要用相同的参数频繁调用一个纯函数，第一次调用函数时将参数和结果保存在静态变量中；再次调用函数时，将新参数与保存的参数进行比较；如果匹配，则返回保存的结果，否则计算结果并存储新参数和新结果。

例如，与其使用以下函数：

```cpp
double f(double x, double y) {
    return sqrt(x * x + y * y);
}
```

你可以编写以下函数：

```cpp
double f(double x, double y) {
    static double prev_x = 0;
    static double prev_y = 0;
    static double result = 0;
    if (x == prev_x && y == prev_y) {
        return result;
    }
    prev_x = x;
    prev_y = y;
    result = sqrt(x * x + y * y);
    return result;
}
```

请注意，要获得加速，函数不必在整个程序会话中始终使用相同的参数调用。只要它有时使用相同的参数调用，然后有时使用其他参数，以此类推即可。在这种情况下，仅在参数更改时才执行计算。

显然，与提高速度相反，如果函数几乎总是使用变化的参数调用，或者新参数与旧参数之间的比较所需时间超过函数本身的计算时间，则此技术可能会降低速度。

请注意，使用静态变量会导致该函数不再线程安全，并且不能是递归的。如果该函数必须由多个线程并发调用，则有必要将静态变量替换为每个线程各不相同的变量。

还请注意，示例中假设当两个参数都为零时函数值为零。如果不成立，则应选择另一种解决方案，例如以下之一：

- 将变量 result 初始化为对应于全零参数的值。
- 将变量 prev_x 和 prev_y 初始化为永远不会作为参数传递的值。
- 添加一个静态标志，指示静态变量是否保存有效值，并在每次调用时检查该标志。

### N 处缓存

如果你需要多次调用一个纯函数，而其参数在大多数情况下属于一个小定义域，请使用一个最初为空的静态映射（又称字典）。调用函数时，在映射中搜索函数参数。如果找到，则返回关联的值；否则计算结果，并将参数-结果对插入映射中。

以下是一个示例，其中映射使用数组实现，用于本节指导“一处缓存”示例中使用的同一函数：

```cpp
double f(double x, double y) {
    static const int n_buckets = 8; // should be a power of 2
    static struct {
        double x; double y; double result;
    } cache[n_buckets];
    static int last_read_i = 0;
    static int last_written_i = 0;

    int i = last_read_i;
    do {
        if (cache[i].x == x && cache[i].y == y) {
            return cache[i].result;
        }
        i = (i + 1) % n_buckets;
    } while (i != last_read_i);
    last_read_i = last_written_i = (last_written_i + 1) % n_buckets;
    cache[last_written_i].x = x;
    cache[last_written_i].y = y;
    cache[last_written_i].result = sqrt(x * x + y * y);
    return cache[last_written_i].result;
}
```

有些函数，尽管其理论定义域很大，但大多数情况下只使用少数几个不同的参数调用。

例如，文字处理器可能安装了许多字体，但在典型文档中，大多数字符只使用非常少的字体。处理文档中每个字符字体的渲染函数通常会使用非常少的不同值调用。

对于这种情况，N 处缓存优于一处缓存，如示例所示。

本节指导“一处缓存”中关于静态变量的说明也适用于此情况。

对于小型缓存（示例中有 8 个位置），最有效的算法是对数组进行顺序扫描。不过，要实现更大的缓存，搜索树或哈希表可能更高效。

此外，示例中的缓存大小固定，但使用可变大小的缓存可能更合适。

通常，最后读取的元素最有可能是下一次调用的目标。因此，如示例所示，保存其位置并从该位置开始搜索可能更合适。





如果缓存不会无限地自行扩展，那么就存在选择要替换的元素的问题。显然，最好替换下一次调用最不可能请求的元素。

在示例中，假设在缓存的元素中，最先插入的元素是下一次调用最不可能的元素。因此，写操作会循环扫描数组。

通常，更好的标准是替换最近最少读取的元素，而不是最近最少写入的元素。要实现这样的标准，需要一个稍微复杂一些的算法。

### 3. Sorting

### Counting sort

要根据范围较小的整数键对数据集进行排序，请使用计数排序算法。

计数排序算法的复杂度为 O(N+M)，其中 N 是要排序的元素个数，M 是排序键的范围，即最高键与最低键之差。如果要排序的 N 个元素的键是属于包含不超过 2N 个值的区间的整数（即当 M <= 2 * N 成立时），该算法可能比快速排序快得多。在某些情况下，即使范围较大，它也更快。

该算法也可用于部分排序：例如，如果键是零到十亿之间的整数，你仍然可以只使用最高有效字节对它们进行排序，从而得到满足公式 a_n < a_n+1 + 256 * 256 * 256 的顺序。

### Partitioning

如果需要根据某个标准拆分序列，请使用分区算法，而不是排序算法。

STL 中有 std::partition 算法，它比 std::sort 算法快，因为它的复杂度为 O(N)，而不是 O(N log(N))。

### Stable partitioning and sorting

如果需要对可能交换等效实体的序列进行分区或排序，请不要使用稳定算法。

STL 中有 std::stable_partition 分区算法，它比 std::partition 算法稍慢；还有 std::stable_sort 排序算法，它比 std::sort 算法稍慢。

### Order partitioning

如果需要从序列中选出前 N 个元素，或序列中的第 N<sup>th</sup> 个元素，请使用顺序分区算法，而不是排序算法。

STL 中有 std::nth_element 算法，虽然它比 std::stable_partition 算法稍慢，但比 std::sort 算法快得多，因为它的复杂度为 O(N)，而不是 O(N log(N))。

### Order statistic

如果需要对更长序列的前 N 个元素进行排序，请使用顺序统计算法，而不是排序算法。

STL 中有 std::partial_sort 和 std::partial_sort_copy 算法，虽然它们比 std::nth_element 算法慢，但比 std::sort 算法快得多，因为要排序的部分序列比整个序列短。

### 4. Other techniques

### Query cursor

与其定义一个返回集合（又称快照）的函数，不如定义一个返回迭代器（又称游标或动态集）的函数，使用该迭代器可以生成或可能更改所需的数据。

此技术对数据库查询特别有用，但也适用于内部数据结构。

假设你有一个类封装的集合（或一组集合）。该类公开一个或多个成员函数，用于从该集合中提取（或过滤）子集。

实现此目的的一种方法是构建一个新集合，将提取的数据复制到其中，并返回该集合。在数据库术语中，这种集合称为快照。

这种技术有效但低效，因为快照的分配和复制需要大量时间和大量存储空间。此外，它的缺点在于，在提取所有数据之前，你无法继续处理已提取的数据。

这里有一种等效但更高效的技术。

查询函数返回一个迭代器。在数据库术语中，这种迭代器称为游标或动态集。调用者使用该迭代器一次提取一个过滤后的数据，并可能更改它们。

请注意，此解决方案并不完全等效，因为在使用迭代器期间，如果集合被另一个函数调用（可能来自另一个线程）更改，则可能发生迭代器失效，或者仅仅是过滤后的集合不符合指定条件。因此，只有在确定在迭代器的整个生命周期中，底层集合除了由迭代器本身更改外，不会以任何方式更改时，才能应用此技术。

此技术与编程语言无关，因为迭代器概念是一种抽象设计模式。

### Binary search

**如果需要在很少更改的集合中进行多次搜索，与其使用搜索树或哈希表，不如将数据放入数组，对数组进行排序，然后在其上执行二分查找，从而获得速度提升。**

数组上的二分查找具有对数复杂度，与搜索树一样，但具有数组典型的紧凑性和引用局部性优势。

如果数组发生更改，只要更改频率远低于搜索频率，该算法仍可能具有竞争力。

如果每次集合更改仅涉及极少数元素的插入、更改或删除，则最好在每次更改操作时移动数组。相反，如果集合更改规模较大，则最好重新创建并排序整个数组。

在 C++ 中，如果数组长度不是编译时常量，请使用 `vector`。

### Singly-linked lists

**如果对于列表你不需要双向迭代器，不需要在末尾或当前元素之前插入元素，也不需要知道列表中有多少个元素，请使用单链表，而不是双链表。**

这种容器虽然有许多缺点，但占用空间更小且速度更快。

通常，双链表的表头包含指向列表头部的指针、指向尾部的指针以及元素计数器，而单链表的表头仅包含指向列表头部的指针。此外，通常，双链表的每个节点包含指向前一个节点的指针和指向下一个节点的指针，而单链表的每个节点仅包含指向下一个节点的指针。最后，向双链表插入每个元素必须更新四个指针并递增计数器，而向单链表插入每个元素只需更新两个指针。

在 C++ 标准库中，`std::list` 容器由双链表实现。`slist` 容器（非标准，但在各种库中可用）和 `forward_list` 容器（将包含在 C++0x 标准库中）由单链表实现。

## Code optimization

本章提出了一些特定于 C++ 语言的技术。
这些技术仅应在瓶颈处应用，因为虽然它们可能加快执行速度，但也会使源代码更加复杂且更难以维护。

此外，此类准则在某些情况下可能会降低性能而不是提高性能，因此在发布前应始终测量其效果。

优化技术按其目标分组。

- 1. 内存分配与释放
- 2. 运行时支持
- 3. 指令计数
- 4. 构造与析构
- 5. 流水线
- 6. 内存访问
- 7. 更快的操作

### 1. Allocations and deallocations

即使使用非常高效的分配器，分配和释放操作也需要大量时间，而且分配器通常效率并不高。

本节描述了一些技术，用于减少内存分配及其相应释放的总次数。这些技术仅应在瓶颈处应用，即在测量后确认大量分配对性能有显著影响时。

### The alloca function

**在非递归函数中，要分配大小可变但不大的内存空间，请使用 alloca 函数。**

它非常高效，因为它在栈上分配空间。

它是一个非标准函数，但许多操作系统的多种编译器中都可用。

它甚至可用于分配带有构造函数的对象数组，只要在分配的空间上调用定位 new 运算符即可，但不应用于带有析构函数的对象数组，或直接或间接包含带有析构函数的成员变量的对象数组，因为此类析构函数永远不会被调用。

不过，它相当危险，因为如果调用次数过多或值过大，会导致栈溢出；如果用于带有析构函数的对象，会导致资源泄漏。因此，此函数应谨慎使用。

### Move allocations and deallocations

**将瓶颈前的内存分配移至瓶颈之前，将瓶颈后的匹配释放移至瓶颈之后。**

可变长度动态内存管理比自动内存管理慢得多。





对间接导致内存分配的操作也应进行类似优化，例如拷贝直接或间接拥有动态内存的对象。

### `reserve` 函数

在向 `vector` 或 `string` 对象添加元素之前，调用其成员函数 `reserve`，传入足以容纳大多数情况的大小。

如果反复向 `vector` 或 `string` 对象添加对象，将执行多次代价高昂的重新分配。为避免此类重新分配，最初分配所需空间即可。

### 保持 `vector` 的容量

要在不释放内存的情况下清空 `vector<T> x` 对象，请使用语句 `x.resize(0);`；要在释放内存的情况下清空它，请使用语句 `vector<T>().swap(x);`。

清空 `vector` 对象还可以使用 `clear()` 成员函数；不过，C++ 标准未规定此类函数是否保留 `vector` 已分配的容量。

如果你反复填充和清空一个 `vector` 对象，并希望确保避免频繁重新分配，请通过调用 `resize` 成员函数来执行清空操作，根据标准，该函数肯定会为下一次填充保留容量。

如果你刚使用完一个大型 `vector` 对象，并且一段时间内不会使用它，或者将使用更少的元素来使用它，因此希望确保释放它占用的内存，请在一个新的空临时 `vector` 对象上调用 `swap` 函数。

### `Swap` 函数重载

对于每个可拷贝的具体类 `T`，如果它直接或间接拥有一些动态内存，请重新定义适当的 `swap` 函数。

特别是，向类中添加具有以下签名的 `public` 成员函数：

```
void swap(T&) throw();
```

并在包含类 T 的同一命名空间中添加以下非成员函数：

```
void swap(T& lhs, T& rhs) { lhs.swap(rhs); }
```

并且，如果该类不是类模板，还在包含类 T 定义的同一文件中添加以下非成员函数：

```
namespace std { template<> swap(T& lhs, T& rhs) {
lhs.swap(rhs); } }
```

在标准库中，许多算法会频繁调用 swap 函数。该函数具有通用实现以及针对标准库中各种类型的专用实现。

如果非标准类的对象用于会对其调用 swap 的标准库算法，且 swap 函数未重载，则将使用通用实现。

swap 函数的通用实现会导致创建和销毁一个临时对象，并执行两次对象赋值。如果应用于拥有动态内存的对象，此类操作将耗费大量时间，因为该内存会被重新分配三次。

动态内存的所有权甚至可能只是间接的。例如，如果成员变量是 string 或 vector，或者是包含 string 或 vector 对象的对象，那么每次拷贝包含它们的对象时，这些对象拥有的内存都会被重新分配。因此，即使在这些情况下，也应重载 swap 函数。

如果对象不拥有动态内存，则对象拷贝速度快得多，而且与使用其他技术相比也不会明显变慢，因此不需要 swap 重载。

如果类不可拷贝或为抽象类，则绝不能对此类类型的对象调用 swap 函数，因此在这些情况下也不应重新定义 swap 函数。

为加速 `swap` 函数，你需要为你的类对其进行特例化。有两种可能的方法：在类所在的同一命名空间（可能是全局命名空间）中作为重载，或在 `std` 命名空间中作为标准模板的特例化。建议以两种方式定义，因为首先，如果是类模板，只有第一种方法可行；其次，有些编译器不接受或仅带警告接受仅以第一种方式定义的情况。

此类函数的实现必须访问对象的所有成员，因此它们需要调用一个成员函数，按惯例该函数同样名为 `swap`，用于执行实际工作。

此类工作包括交换两个对象的所有非静态成员，通常通过对它们调用 `swap` 函数来完成，且不限定其命名空间。

要将 `std::swap` 函数放入当前作用域，函数必须以以下语句开头：

```
using std::swap;
```

### 2. 运行时支持

C++ 运行时支持例程显然有显著开销，因为否则此类行为将不得不内联。此处介绍了避免导致隐式调用昂贵运行时支持例程的语言特性的技术。

### typeid 运算符

与其使用 typeid 运算符，不如使用虚函数。

此类运算符可能比虚函数调用耗时更长。

### dynamic_cast 运算符

与其使用 dynamic_cast 运算符，不如使用 typeid 运算符，或者更好的，使用虚函数调用。

此类运算符可能比虚函数调用长得多，也比 typeid 运算符长。

### 空异常规范

对于确定永远不会抛出异常的函数，使用空异常规范（即在声明后附加 throw()）。

有些编译器利用此类信息来简化处理异常所需的簿记工作。

### try/catch 语句

对于每个瓶颈，将 try 关键字移至瓶颈之前，将匹配的 catch 子句移至瓶颈之后。

换句话说，将 try/catch 语句从瓶颈中提取出来。

`try/catch` 语句的执行有时是免费的，但有时会导致减速。避免在瓶颈内重复执行此类块。

### 浮点运算与整数运算

如果目标处理器不包含浮点单元，请将浮点函数、常量和变量替换为相应的整数函数、常量和变量；如果目标处理器仅包含单精度浮点单元，请将 `double` 函数、常量和变量替换为其 `float` 对应项。

面向桌面或服务器计算机的现代处理器包含用于浮点运算的专用硬件，支持单精度和双精度，因此此类运算几乎与其整数对应项一样快。

相反，一些面向嵌入式系统的处理器不包含用于浮点运算的专用硬件，或仅包含能够处理单精度数字的硬件。因此，在这样的系统中，无法由硬件执行的操作会由非常缓慢的库函数模拟。在这种情况下，使用整数运算，或者如果硬件可用，使用单精度浮点运算，效率要高得多。

要使用整数运算处理小数，每个数都应被视为乘以一个缩放因子。为此，每个数在输入时乘以该因子，在输出时除以相同的因子，或者反过来。

### 数字转字符串

### 使用优化的函数将数字转换为字符串。

将整数转换为字符串或将浮点数转换为字符串的标准函数效率相当低。为加速此类操作，请使用非标准的优化函数，最好是自己编写的。

### `cstdio` 函数的使用

要执行输入/输出操作，与其使用 C++ 流，不如使用在 `cstdio` 头文件中声明的旧式 C 函数。C++ I/O 原语主要为类型安全和定制而设计，而非性能，且许多库实现效率相当低。特别是，C 语言 I/O 函数 fread 和 fwrite 比 fstream 的 read 和 write 成员函数更高效。

### 3. 指令计数

即使生成内联代码的语言特性也可能有显著开销，因为这些指令无论如何都要执行。本节介绍了一些技术，以减少处理器执行给定操作所需的机器指令总数。

### switch 语句中 case 的顺序

### 在 switch 语句中，按递减概率对 case 进行排序。

在 3.1 节的指南“switch 语句中 case 的顺序”中，已经建议将最典型的 case（即 presumed 更可能的 case）放在前面。作为进一步优化，你可以在典型运行中统计每个 case 被选中的实际次数，并按从最频繁到最不频繁的顺序对 case 进行排序。

### 模板整数参数

### 如果一个整数值在应用程序代码中是常量，但在库代码中是变量，请将其设为模板参数。

假设你正在编写以下库函数，在开发库时 x 和 y 都没有已知值：

```
int f1(int x, int y) { return x * y; }
```

此类函数可能从以下应用程序代码中调用，其中 x 没有常量值，但 y 是常量 4：

```
int a = f1(b, 4);
```

如果在编写库时，你知道调用者肯定会为参数 y 传递一个常量，你可以将函数转换为以下函数模板：

```
template <int Y> int f2(int x) { return x * Y; }
```





Such function may be called from the following application code:

```
int a = f2<4>(b);
```

Such a call instantiates automatically the following function:

```
int f2(int x) { return x * 4; }
```

The latter function is faster than the former function f1, for the following reasons:

- Only one argument is passed to the function (x) instead of two (x and y).
- The multiplication by an integer constant (4) is always faster than a multiplication by an integer variable (y).
- As the constant value (4) is a power of two, the compiler, instead of performing an integer multiplication, performs a bit shift.

In general, the integer template parameters are constants for those who instantiate the template and therefore for the compiler, and constants are handled more efficiently than variables. In addition, some operations involving constants are pre-computed at compilation-time.

If, instead of a normal function, you already have a function template, it is enough to add a further parameter to that template.

### The Curiously Recurring Template Pattern

**If you have to write a library abstract base class such that in every algorithm in the application code only one class derived from such base class will be used, use the Curiously Recurring Template Pattern.**

Let's assume you are writing the following library base class:

```
class Base {
public:
    void g() { f(); }
private:
    virtual void f() = 0;
};
```

In this class, the function g performs an algorithm that calls the function f as an abstract operation for the algorithm. In design patterns terminology, g is a template method design pattern. The purpose of such class is to allow to write the following application code:

```
class Derived1: public Base {
private:
    virtual void f() { ... }
};
...
Base* p1 = new Derived1;
p1->g();
```

In such a case, it is possible to transform the previous library code into the following:

```
template <class Derived> class Base {
public:
    void g() { f(); }
private:
    void f() { static_cast<Derived*>(this)->f(); }
};
```

As a consequence, the application code will become the following:

```
class Derived1: public Base<Derived1> {
private:
    void f() { ... }
};
...
Derived1* p1 = new Derived1;
p1->g();
```

In such a way, the call to f in the function Base<Derived1>::g is statically bound to the member function Derived1::f, that is the call to such function is no more virtual, and can be inlined.

Though, let's assume you want to add the following definition:

```
class Derived2: public Base<Derived2> {
protected:
    void f() { ... }
};
```

With this technique it wouldn't be possible to define a pointer or a reference to a base class that is common to both `Derived1` and `Derived2`, as such base classes are two unrelated types; as a consequence, this technique is not applicable when you want to allow the application code to define a container of arbitrary objects derived from the class `Base`.

Other limitations are:

- `Base` is necessarily an abstract type;
- an object of type `Derived1` cannot be converted into an object of type `Derived2` or vice versa;
- for every derivation of `Base`, all the machine code generated for `Base` is duplicated.

### The Strategy design pattern

If an object that implements the `Strategy` design pattern (aka `Policy`) is a constant in every algorithm of the application code, eliminate such an object, make `static` all its members, and add its class as a template parameter.

Let's assume you are writing the following library code, that implements the `Strategy` design pattern:

```
class C;
class Strategy {
public:
    virtual bool is_valid(const C&) const = 0;
    virtual void run(C&) const = 0;
};
```

```
class C {
public:
    void set_strategy(const Strategy& s) : s_(s) { }
    void f() { if (s_.is_valid(*this)) s_.run(*this); }
private:
    Strategy s_;
};
```

This library code has the purpose to allow the following application code:

```
class MyStrategy: public Strategy {
public:
virtual bool is_valid(const C& c) const { ... }
virtual void run(C& c) const { ... }
};
...
MyStrategy s; // Object representing my strategy.
C c; // Object containing an algorithm with customizable
strategy.
c.set_strategy(s); // Assignment of the custom strategy.
c.f(); // Execution of the algorithm with assigned
strategy.
```

In such a case, it's possible to convert the previous library code into the following:

```
template <class Strategy>
class C {
public:
void f() {
if (Strategy::is_valid(*this))
Strategy::run(*this);
}
};
```

As a consequence, the application code will become the following:

```
class MyStrategy {
public:
static bool is_valid(const C<MyStrategy>& c) { ... }
static void run(C<MyStrategy>& c) { ... }
};
...
```

```
C<MyStrategy> c; // Object with statically assigned
strategy.
c.f(); // Execution with statically assigned strategy.
```

In such a way, the object-strategy is avoided, and the member functions MyStrategy::is_valid and MyStrategy::run are statically bound, that is calls to virtual functions are avoided.

Though, such solution does not allow to choose the strategy at run-time, and of course neither to change it during the object life. In addition, the algorithm code is duplicated for every instantiation of its class.

### Bitwise operators

If you have to perform boolean operations on a set of bits, put those bits in an *unsigned int* object, and use bitwise operators on it.

The bitwise operators (&, |, ^, <<, and >>) are translated in single fast instructions, and operate on all the bits of a register in a single instruction.

### 4. Constructions and destructions

Often it happens that, while processing an expression, a temporary object is created, which is destroyed at the end of that expression. If such object is of a fundamental type, almost always the compiler succeeds in avoiding its creation, and anyway the creation and destruction of an object of a fundamental type are quite fast. Instead, if the object is of a composite type, its creation and destruction have an unlimited cost, as they cause the call of a constructor and the call of the destructor, that may take any time.

In this section some techniques are presented to avoid that composite temporary objects are created, and therefore that their constructors and destructors are called.

### Functions return value

**For non-inlined functions, try to declare a return type for which an object copy moves no more than 8 bytes. If unfeasible, at least construct the result object in the `return` statement.**

While compiling a non-inlined function, the compiler cannot know if the return value will be used, and therefore it must generate it anyway. To generate and assign an object whose copy moves no more than 8 bytes has little or no cost, but to generate and assign more complex object takes time. If the temporary object owns resources, the taken time is enormously bigger, but even without allocations, the taken time grows with the number of machine words used by such object.

However, if the object to return is constructed in the `return` instructions themselves, therefore without assigning such value to a variable, the language standard guarantees an optimization called _Return Value Optimization_, that prevents the creation of temporaries.

Some compilers succeeds to create temporaries, even when the returned object is associated to a local variable (with the so-called _Named Return Value Optimization_), but this is not generally guaranteed and has anyway some limitations.

To check whether one of the above optimizations is applied, increment a static container in every constructor, destructor, and in assignment operators of the returned object class. In case no optimization is applied, resort to one of the following alternative techniques:

- Make void the function return type, and add to it a passed-by-reference argument, acting as return value.
- Transform the function into a constructor of the return type, taking the same function arguments.
- Make the function return an object of an auxiliary type, that steals the resources from the return object and passes them to the destination object, without copying their contents.
- Use an expression template, that is an advanced technique, part of the programming paradigm called template metaprogramming.
- If using the C++0x standard, use an rvalue reference.

### Moving declarations outside loops

**If a variable is declared in the body of a loop, and an assignment to it costs less than a construction plus a destruction, move that declaration before the loop.**

If the variable is declared in the body of a loop, the associated object is constructed and destructed at every iteration, while if it is outside the loop, such object is constructed and destructed only once, but is presumably assigned one more time in the body of the loop.

Though, in many cases, an assignment costs exactly as much as a pair construction+destruction, and thus in such cases there is no gain in moving the declaration outside the loop and adding an assignment inside.

### Assignment operator

**In an assignment operator overload (operator=), if you are sure that it will never throw exceptions, copy every member variable, instead of using the copy&swap idiom.**

The most efficient way to copy an object is to imitate an appropriate initialization list of a copy constructor, that is, first, to call the analogous member functions of the base classes, and then to copy every member variable, in declaration order.





不幸的是，这种技术不是 *异常安全* 的，也就是说，如果在该操作期间抛出异常，一些已经构造的子对象的析构函数可能永远不会被调用。因此，如果在复制期间可能抛出异常，你必须使用 *异常安全* 技术，尽管它可能无法达到最佳性能。

最优雅的 *异常安全* 赋值技术是所谓的 *复制&交换*。以下代码对此进行了示例，其中 `C` 表示类名，`swap` 表示要定义的成员函数：

```
C& C::operator=(C new_value) {
    swap(new_value);
    return *this;
}
```

### 为避免转换而重载

**为避免昂贵的转换，为最典型的参数类型定义重载函数。**

假设你编写了以下函数：

```
int f(const std::string& s) { return s[0]; }
```

其目的是允许编写以下代码：

```
std::string s("abc");
int n = f(s);
```

但也可以被以下代码使用：

```
int n = f(string("abc"));
```

并且，得益于从 `char*` 到 `std::string` 的隐式转换，它也可以被以下代码使用：

```
int n = f("abc");
```

对 `f` 函数的最后两次调用都效率低下，因为它们会创建一个非空的临时 `std::string` 对象。

为了保持第一个示例调用的效率，你还必须定义以下函数重载：

```
int f(const char* s) { return s[0]; }
```

一般来说，如果函数被传递了一个意外类型但可以隐式转换为预期类型的参数来调用，则会创建一个预期类型的临时对象。

为了避免此类临时对象，你必须定义原始函数的一个重载，该重载接受实际传递对象的类型作为参数，从而避免转换的需要。

### 5. 流水线

条件跳转机器语言指令（又称 *分支*）可能由许多 C++ 语言特性生成，其中包括 *if-else*、*for*、*while*、*do-while* 和 *switch-case* 语句，以及布尔和条件表达式运算符。

现代处理器只有在能够预测分支的情况下才能高效处理分支。在预测错误的情况下，流水线对后续指令已经完成的步骤是无用的，处理器必须从分支目标指令重新开始。

分支预测基于对同一指令的先前迭代。如果分支遵循规律模式，预测将成功。

最佳情况是分支指令始终具有相同效果的情况；在这种情况下，预测几乎总是正确的。最坏情况是分支指令具有随机结果的情况，跳转概率约为 50%；在这种情况下，预测平均有一半时间是正确的，但并非不可能总是错误的。

在瓶颈中，应避免难以预测的分支。如果某个分支预测非常糟糕，即使用一组相当缓慢的指令替换它，也可能会带来加速。

本节介绍了一些用等效指令替换分支的技术。

### 整数区间检查

**如果你需要检查整数 `i` 是否在两个整数 `min_i` 和 `max_i` 之间（包含两端），并且确定 `min_i <= max_i`，请使用以下表达式：**

```
unsigned(i - min_i) <= unsigned(max_i - min_i)
```

在给定条件下，上述公式等效于以下更直观的公式：

```
min_i <= i && i <= max_i
```

前一个公式执行两次减法和一次比较，而后一个公式不执行减法且执行两次比较。对于流水线处理器，比较比减法慢，因为它们隐含一个分支。

此外，如果 `min_i` 是值为零的常量表达式，则两次减法消失。

特别是，要检查整数 `i` 是否为大小为 `size` 的数组的有效索引，即执行数组边界检查，请使用以下表达式：

```
unsigned(i) < unsigned(size)
```

显然，如果表达式已经是无符号类型，则不需要转换。

### 二进制查找表

与其使用两种情况均为常量的条件表达式，不如使用一个包含两个位置的查找表。

如果你有如下语句，其中 `c` 和 `d` 表示常量表达式，`b` 表示布尔表达式：

```
a = b ? c : d;
```

这等效于以下代码：

```
if (b) a = c;
else a = d;
```

尝试用以下等效但可能更快的代码替换它：

```
static const type lookup_table[] = { d, c };
a = lookup_table[b];
```

条件表达式被编译成一个分支。如果该分支预测不佳，其耗时将超过查找表。

此技术也可应用于一系列条件表达式。例如，与其使用以下代码：

```
a = b1 ? c : b2 ? d : b3 ? e : f;
```

这等效于以下代码：

```
if (b1) a = c;
else if (b2) a = d;
else if (b3) a = e;
else a = f;
```

尝试看看以下代码是否更快：

```
static const type lookup_table[] = { f, e, d, d, c, c, c, c };
a = lookup_table[b1 * 4 + b2 * 2 + b3];
```

### 早期地址计算

尝试在需要访问引用对象之前稍早地计算指针或迭代器的值。

例如，在循环中，以下语句：

```
a = **p++;
```

可能比以下语句效率稍低：

```
a = *p++;
```

在第一种情况下，指针或迭代器的值是在用于访问引用对象之前立即计算的，而在第二种情况下，它是在上一次迭代中计算的。在流水线处理器中，在第二种情况下，指针的递增可以与对引用对象的访问同时执行，而在第一种情况下，这两个操作必须串行化。

### 6. 内存访问

当应用程序访问主内存时，它隐式地同时使用各种处理器缓存和操作系统虚拟内存管理器的磁盘交换机制。

处理器缓存和虚拟内存管理器都以块为单位处理数据，因此如果少数内存块包含单个命令使用的代码和数据，软件会更快。命令处理的数据和代码应驻留在内存邻近区域的原则称为引用局部性。

在多核系统的多线程应用程序中，这一原则对性能变得更加重要，因为如果在不同核心上运行的多个线程访问同一缓存块，竞争会导致性能下降。

本节提出了一些技术，通过提高代码和数据的引用局部性，来优化处理器缓存和虚拟内存的使用。

### 靠近代码

#### 将属于同一瓶颈的所有函数定义放在同一编译单元中附近。

这样，编译这些函数生成的机器代码将具有邻近地址，从而具有更大的代码引用局部性。

另一个积极后果是，此类函数声明和使用的局部静态数据将具有邻近地址，从而具有更大的数据引用局部性。

在中型或大型数组或集合中，使用联合体。

联合体允许在可变类型结构中节省内存空间，从而使其更加紧凑。

不过，不要对小型或微小对象使用它们，因为没有显著的空间收益，并且某些编译器中放入联合体的对象不会保留在处理器寄存器中。

### 位字段

如果中型或大型对象包含多个范围较小的整数，请将其转换为位字段。

位字段会减小对象大小。

例如，与其使用以下结构：

```
struct {
    bool b;
    unsigned short ui1, ui2, ui3; // range: [0, 1000]
};
```

它占用 8 字节，你可以定义以下结构：

```
struct {
    unsigned b: 1;
    unsigned ui1: 10, ui2: 10, ui3: 10; // range: [0, 1000]
};
```

它仅占用 (1 + 10 + 10 + 10 = 31 位，31 <= 32) 4 字节。

另一个例子，与其使用以下数组：

```
unsigned char a[5]; // range: [-20, +20]
```

它占用 5 字节，你可以定义以下结构：

```
struct {
    signed a1: 6, a2: 6, a3: 6, a4: 6, a5: 6; // range: [-20, +20]
};
```

它仅占用 (6 + 6 + 6 + 6 + 6 = 30 位，30 <= 32) 4 字节。




不过，打包和解包字段会带来性能损耗。
此外，在上一个示例中，该字段不再可以通过索引访问。

### 与参数无关的模板代码

**如果在类模板中，一个非平凡的成员函数不依赖于任何模板参数，请定义一个具有相同函数体的非成员函数，并将原函数体替换为对新函数的调用。**

假设你编写了以下代码：

```
template <typename T>
class C {
public:
    C() : x_(0) {}
    int f(int i) { body(); return i; }
private:
    T x_;
};
```

尝试用以下代码替换上述代码：

```
template <typename T>
class C {
public:
    C() : x_(0) {}
    void f(int i) { return f_(i); }
private:
    T x_;
};
void f_(int i) { body(); return i; }
```

对于使用类模板中某个函数的每个类模板实例化，该函数的全部代码都会被实例化。如果类模板中的某个函数不依赖于任何模板参数，则在每次实例化时，该函数的机器代码都会被复制。这种代码复制会使程序膨胀。

在类模板或函数模板中，一个大型函数可能有一大部分不依赖于任何模板参数。在这种情况下，首先将这部分代码提取为一个独立的函数，然后应用本准则。

### 7. 更快的操作

有些基本操作，即使在概念上与其他操作一样简单，对处理器来说也快得多。聪明的程序员可以为任务选择更快的指令。

不过，每个优化编译器都已经能够为目标处理器选择最快的指令，因此某些技术在某些编译器上是无用的。

此外，某些技术甚至可能在某些处理器上降低性能。

本节介绍了一些技术，这些技术可能改善某些编译器/处理器组合的性能。

### 结构体字段顺序

**安排类和结构体的成员变量，使最常用的变量位于前128字节内，然后按从最长对象到最短对象排序。**

如果在以下结构体中，`msg` 成员仅用于错误消息，而其他成员用于计算：

```c
struct {
    char msg[400];
    double d;
    int i;
};
```

你可以通过将结构体替换为以下结构体来加快计算速度：

```c
struct {
    double d;
    int i;
    char msg[400];
};
```

在某些处理器上，如果成员距结构体开头的距离小于128字节，则对其寻址更高效。

在第一个示例中，使用指向结构体开头的指针寻址 `d` 和 `i` 字段时，至少需要400字节的偏移量。

相反，在第二个示例中，它以不同顺序包含相同的字段，寻址 `d` 和 `i` 的偏移量只有几个字节，这允许使用更紧凑的指令。

现在，假设你编写了以下结构体：

```
struct {
    bool b;
    double d;
    short s;
    int i;
};
```

由于字段对齐，它通常占用 1 (bool) + 7 (填充) + 8 (double) + 2 (short) + 2 (填充) + 4 (int) = 24 字节。

以下结构体是通过将前一个结构体的字段按从最长到最短排序得到的：

```
struct {
    double d;
    int i;
    short s;
    bool b;
};
```

它通常占用 8 (double) + 4 (int) + 2 (short) + 1 (bool) + 1 (填充) = 16 字节。排序将由对齐要求引起的填充（或空洞）最小化，从而生成更紧凑的结构体。

### 浮点数转整数

利用非标准例程将浮点数舍入为整数。

C++ 语言不提供用于舍入浮点数的原始操作。将浮点数 x 转换为最近整数 n 的最简单技术是以下语句：

```
n = int(floor(x + 0.5f));
```

使用这种技术，如果 x 正好位于两个整数的中间，n 将是较大的整数（例如，0.5 生成 1，1.5 生成 2，-0.5 生成 0，-1.5 生成 -1）。

不幸的是，在某些处理器上（特别是奔腾系列），此类表达式会被编译成非常慢的机器代码。某些处理器具有用于舍入数字的特定指令。

特别是，奔腾系列具有 fistp 指令，如以下代码所示使用，可生成更快（尽管不完全等价）的代码：

```
#if defined(__unix__) || defined(__GNU__)
// For 32-bit Linux, with Gnu/AT&T syntax
__asm ("fldl %1 \n fistpl %0 " : "=m"(n) : "m"(x) :
"memory" );
#else
// For 32-bit Windows, with Intel/MASM syntax
__asm fld qword ptr x;
__asm fistp dword ptr n;
#endif
```

上述代码将 x 舍入为最近整数，但如果 x 正好位于两个整数的中间，n 将是最近的偶数整数（例如，0.5 生成 0，1.5 生成 2，-0.5 生成 0，-1.5 生成 -2）。

如果此结果可以接受甚至是期望的，并且你被允许使用嵌入式汇编，则使用此代码。显然，它不可移植到其他处理器系列。

### 整数位操作

利用你对整数表示的知识来操作整数的位。

此类技巧集合在此。其中一些技巧实际上已被某些编译器使用，其他技巧有助于解决罕见问题，还有些仅在某些平台上有用。

### 浮点数位操作

利用你对浮点数表示的知识来操作浮点数的位。

对于最常见的操作，编译器已生成优化后的代码，但如果使用按位整数运算符操作位，某些不太常见的操作可能会稍快一些。

此类操作之一是乘以或除以 2 的幂。要执行此类操作，只需将 2 的幂的指数加到或减去浮点数的指数部分即可。

例如，给定类型为 `float`、符合 IEEE 754 格式的变量 `f`，以及正整数表达式 `n`，而不是以下语句：

```
f *= pow(2, n);
```

你可以使用以下代码：

```
if (*(int*)&f & 0x7FFFFFFF) // if f=0 do nothing
    *(int*)&f += n << 23; // add n to the exponent
```

### 数组单元大小

确保数组或 `vector` 中非大型单元的大小（由 `sizeof` 运算符得出）为 2 的幂，而大型单元的大小不是 2 的幂。

直接访问数组单元是通过将索引乘以单元大小（一个常数）来完成的。如果此乘法的第二个因子是 2 的幂，此操作会快得多，因为它作为位移执行。类似地，在多维数组中，除了最多第一个维度外，所有大小都应为 2 的幂。

这种大小调整是通过向结构体添加未使用字段和向数组添加未使用单元来实现的。例如，如果每个单元是 3 个 `float` 对象的元组，则只需向每个单元添加第四个 `dummy float` 对象即可。

不过，当访问多维数组的单元且最后一个维度是足够大的 2 的幂时，你可能会陷入 *数据缓存竞争* 现象（又称 *数据缓存冲突*），这可能会使计算速度减慢 10 倍或更多。这种现象仅在数组单元超过一定大小时发生，该大小取决于数据缓存，但大约为 1 到 8 KB。因此，如果算法需要处理的数组单元大小为或可能为大于或等于 1024 字节的 2 的幂，首先，你应该检测是否发生数据缓存竞争，如果发生，应避免这种现象。

例如，100 x 512 个 `float` 对象的矩阵是 100 个包含 512 个 `float` 的数组的数组。第一级数组的每个单元大小为 512 x 4 = 2048 字节，因此存在数据缓存竞争风险。

要检测竞争，只需向每个最底层数组添加一个基本单元（一个 `float`），但继续处理与之前相同的单元，并测量处理时间是否显著减少（至少 20%）。在这种情况下，你必须确保这种改进得到稳定。为此，可以采用以下技术之一：

- 在每个最底层数组末尾添加一个或多个未使用的单元。例如，数组 `double a[100][1024]` 可以变为 `double a[100][1026]`，即使计算将处理该数组直到之前的大小。
- 保持数组大小，但将其分区为矩形块，一次处理一个块中的所有单元。

### 显式内联

如果你不使用整程序优化的编译器选项来允许编译器内联任何函数，请尝试将在瓶颈处调用的函数移动到头文件中，并将其声明为 `inline`。





如第 3.1 节指南“内联函数”中所述，每个内联函数都更快，但过多的内联函数会减慢整个程序。

尝试一次声明几个 `inline` 函数，只要在单个命令中获得显著的速度提升（至少 10%）。

### 与二的幂相关的运算

如果需要选择一个经常用于乘法或除法的整数常量，请选择二的幂。

当第二个操作数是二的幂常量时，整数之间的乘法、除法和取模运算会快得多，因为在这种情况下，它们被实现为位移或位掩码操作。

### 除以常量的整数除法

如果一个 `signed` 整数肯定是非负数，在用常量除以它时，将其转换为 `unsigned`。

如果 `s` 是 `signed` 整数，`u` 是 `unsigned` 整数，而 `c` 是常量整数表达式（正或负），则操作 `s / c` 比 `u / c` 慢，操作 `s % c` 比 `u % c` 慢，尤其是当 `c` 是二的幂时，但即使不是二的幂也是如此，因为在前一种情况下必须考虑符号。

另一方面，从 `signed` 到 `unsigned` 的转换是免费的，因为它只是对同一对象位的重新解释。因此，如果 `s` 是已知肯定为正或零的 signed 整数，可以使用以下等效表达式来加速其除法：`unsigned(s) / c` 和 `unsigned(s) % c`。

### 数据总线缩减的处理器

如果目标处理器的数据总线小于处理器寄存器，则尽可能对除函数参数和最常用局部变量外的所有变量使用不大于数据总线的整数类型。

`int` 和 `unsigned int` 类型在加载到处理器寄存器后是最高效的。然而，对于某些处理器系列，它们在内存中访问时可能不是最高效的类型。

例如，有些处理器拥有 16 位寄存器但 8 位数据总线，还有些处理器拥有 32 位寄存器但 16 位数据总线。对于数据总线小于内部寄存器的处理器，通常 `int` 和 `unsigned int` 类型与寄存器大小匹配。

对于此类系统，在内存中加载和存储一个 `int` 对象所需的时间，比不大于数据总线的整数更长。

函数参数和最常用的局部变量通常分配在寄存器中，因此不会导致内存访问。

## 编写高效代码

本章介绍了在 C++ 编程时避免低效操作并为可能的后续优化阶段做好源代码准备的指南，但不会危及代码安全性或可维护性。

此类指南可能不会带来性能优势，但很可能也不会带来任何劣势，因此你可以放心应用它们，无需担心其对性能的影响。建议你养成始终遵循此类指南的习惯，即使在没有特定效率要求的代码部分也是如此。

- 1. 性能改进特性
- 2. 性能恶化特性
- 3. 构造与析构
- 4. 分配与释放
- 5. 内存访问
- 6. 线程使用

### 1. 性能改进特性

C++ 语言的一些特性，如果正确使用，可以提高生成软件的速度。

本节介绍了利用此类特性的指南。

### 最高效的类型

定义用于存储整数的对象时，使用 int 或 unsigned int 类型，除非需要更长的类型；定义用于存储字符的对象时，使用 char 类型，除非需要 wchar_t 类型；定义用于存储浮点数的对象时，使用 double 类型，除非需要 long double 类型。如果生成的聚合对象是中等或大型尺寸，请将所有整数类型替换为足够容纳它的最小整数类型，但不要使用位字段，并将浮点类型替换为 float 类型，除非需要更高精度。

int 和 unsigned int 类型在定义上是任何平台上最高效的类型。

double 类型与 float 类型一样高效，但精度更高。

某些处理器类型处理 signed char 对象更高效，而其他处理器类型处理 unsigned char 对象更高效。因此，在 C 和 C++ 中，char 类型（不同于 signed char 类型）被引入为目标处理器最高效的字符类型。

char 类型只能包含小型字符集；通常最多包含 255 个不同字符。要处理更大的字符集，应使用 wchar_t 类型，它显然效率较低。

对于包含在中等或大型聚合对象中的数字，或可能为中等或大型尺寸的集合中的数字，最好尽量减少聚合对象或集合的字节大小。可以通过将 int 替换为 short 或 signed char，将 unsigned int 替换为 unsigned short 或 unsigned char，将 double 替换为 float 来实现。例如，要存储范围为 0 到 1000 的整数，可以使用 unsigned short，而要存储范围为 -100 到 100 的整数，可以使用 signed char。

位字段可能有助于尽量减少聚合对象的字节大小，但其处理会导致可能适得其反的减速；因此，将其引入推迟到优化阶段。

### 函数对象

**与其作为函数参数传递函数指针，不如传递函数对象，或者，如果使用 C++0x 标准，则传递 lambda 表达式。**

例如，如果你有以下结构体数组：

```
struct S {
    int a, b;
};
S arr[n_items];
```

如果你想按 b 字段对其进行排序，可以定义以下比较函数：

```
bool compare(const S& s1, const S& s2) {
    return s1.b < s2.b;
}
```

并将其传递给标准排序算法：

```
std::sort(arr, arr + n_items, compare);
```

但可能更高效的做法是定义以下函数对象类（又称仿函数）：

```
struct Comparator {
    bool operator()(const S& s1, const S& s2) const
    {
        return s1.b < s2.b;
    }
};
```

并将其临时实例传递给标准排序算法：

```
std::sort(arr, arr + n_items, Comparator());
```

函数对象函数通常会被内联展开，因此与内联代码一样高效，而通过指针传递的函数很少被内联。

lambda 表达式被实现为函数对象，因此具有相同的性能。

### qsort 和 bsearch 函数

与其使用 C 标准库函数 qsort 和 bsearch，不如使用 C++ 标准库函数 std::sort 和 std::lower_bound。

前两个函数需要函数指针作为参数，而后两个函数可以接受函数对象参数（或者，使用 C++0x 标准，接受 lambda 表达式）。函数指针通常不会被内联展开，因此不如几乎总是被内联的函数对象高效。

### 封装的集合

将可从多个编译单元访问的集合封装在特定类中，以便轻松互换实现。

在设计时，很难决定哪种数据结构在软件实际使用中具有最佳性能。在优化时，你可以衡量通过更改容器类型（例如从 std::vector 切换到 std::list）是否可以提高性能。然而，这种实现更改会导致直接使用已更改类型的集合的大部分源代码发生更改。





如果集合仅对一个编译单元私有，此类更改只会影响该单元中包含的源代码，因此没有必要封装该集合。如果该集合不是私有的，即可以直接从其他编译单元访问，那么在未来，针对此类集合类型的更改可能需要修改大量代码。因此，为了使此类优化可行，你应该将该集合封装在一个类中，当容器实现更改时，该类的接口保持不变。

STL 容器已经遵循这一原则，但某些操作仅适用于部分容器（例如 `operator[]`，适用于 `std::vector`，但不适用于 `std::list`）。

### STL 容器的使用

### 使用 STL 容器时，如果多个等价表达式性能相同，请选择更通用的表达式。

例如，调用 `a.empty()` 而非 `a.size() == 0`，调用 `iter != a.end()` 而非 `iter < a.end()`，并调用 `distance(iter1, iter2)` 而非 `iter2 - iter1`。前者适用于每种容器，而后者仅适用于某些容器，且前者的效率不低于后者。

不幸的是，并非总是能够为每种容器编写同样正确且高效的代码。然而，通过减少依赖于容器类型的语句数量，也就减少了在优化阶段更改容器类型时需要修改的语句数量。

### 默认容器的选择

### 选择可变长度容器时，如无把握，请选择 `vector`。

对于最多 8 个元素的集合，`vector` 是任何操作中最高效的可变长度容器。

对于更大的集合，其他容器在某些操作上可能变得越来越高效，但 `vector` 仍然是空间开销最小（只要没有多余容量）且引用局部性最好的容器。

### 内联函数

如果你使用支持全程序优化和函数自动内联展开的编译器，请启用此类选项，且不要将任何函数声明为 `inline`。如果没有此类编译器功能，则仅在头文件中将包含不超过三行代码且不含循环的函数声明为 `inline`。

内联展开的函数避免了函数调用的开销，该开销随函数参数数量的增加而增长。此外，由于内联调用靠近调用者代码，因此具有更好的引用局部性。最后，由于编译器为内联函数生成的中间代码与调用者代码合并，此类代码可以被编译器轻松优化。

内联展开一个微小函数（即仅包含简单赋值或简单 `return` 语句的函数）甚至会减少生成的机器代码。

不过，每次对包含大量代码的函数进行内联时，机器代码都会被复制，因此程序的总体积会增加，导致引用局部性变差。

此外，内联代码更难进行性能分析。如果非内联函数是瓶颈，性能分析器可以找到它。但如果该函数在所有调用位置都被内联，其运行时间会分散到许多函数中。

在非微小函数中，只有性能关键的函数才应在优化阶段声明为 `inline`。

### 符号表示

要表示内部符号，请使用枚举，而不是字符串。

例如，不要使用以下代码：

```
const char* directions[] = { "North", "South",
"East", "West" };
```

请改用以下代码：

```
enum directions { North, South, East, West };
```

枚举被实现为整数。通常，与整数相比，字符串占用更多空间，且复制和比较速度更慢。

### if 和 switch 语句

如果需要将整数值与一组常量值进行比较，请不要使用一系列 if 语句，而应使用 switch 语句。

例如，不要使用以下代码：

```
if (a[i] == 1) f();
else if (a[i] == 2) g();
else if (a[i] == 5) h();
```

请改用以下代码：

```
switch (a[i]) {
case 1: f(); break;
case 2: g(); break;
case 5: h(); break;
}
```

编译器可能会利用 switch 语句的规律性来应用某些优化，特别是如果应用了本节中的指导原则“switch 语句的情况值”。

### switch 语句的情况值

作为 switch 语句情况的常量，请使用紧凑的值序列，即没有间隙或只有少量小间隙的序列。

优化编译器在编译 switch 语句时，如果其情况值包含整数区间中的大部分值，则不会生成一系列 if 语句，而是生成一个跳转表，即每个情况代码起始地址的数组，并在执行 switch 语句时使用该表跳转到与情况编号关联的代码。

例如，以下 C++ 代码：

```
switch (i) {
case 10:
case 13:
    func_a();
    break;
case 11:
    func_b();
    break;
}
```

可能生成与以下伪代码对应的机器代码：

```
// N.B.: This is not C++ code
static address jump_table[] = { case_a, case_b,
end, case_a };
unsigned int index = i - 10;
if (index > 3) goto end;
goto jump_table[index];
case_a: func_a(); goto end;
case_b: func_b();
end:
```

相反，以下 C++ 代码：

```
switch (i) {
case 100:
case 130:
    func_a();
    break;
case 110:
    func_b();
    break;
}
```

可能生成与以下代码对应的机器代码：

```
if (i == 100) goto case_a;
if (i == 130) goto case_a;
if (i == 110) goto case_b;
goto end;
case_a: func_a(); goto end;
case_b: func_b();
end;
```

对于如此少的情况，两种情况可能差别不大，但随着情况数量的增加，前者代码变得更高效，因为它只执行一次 *计算 goto* 而不是一系列分支。

### switch 语句中情况的顺序

### 在 switch 语句中，将最典型的情况放在前面。

如果编译器不使用 *跳转表*，则情况按出现顺序求值；因此，对更频繁的情况进行的比较更少。

### 将多个数组分组为单个结构体数组

### 与其并行处理两个或多个长度相同的数组，不如处理单个聚合对象数组。

例如，不要使用以下代码：

```
const int n = 10000;
double a[n], b[n], c[n];
for (int i = 0; i < n; ++i) {
    a[i] = b[i] + c[i];
}
```

请改用以下代码：

```
const int n = 10000;
struct { double a, b, c; } s[n];
for (int i = 0; i < n; ++i) {
    s[i].a = s[i].b + s[i].c;
}
```

这样一来，需要一起处理的数据在内存中彼此更近，从而可以优化数据缓存的使用，并使用更紧凑的指令引用此类数据，同时也优化了代码缓存的使用。

### 分组函数参数

如果函数接收至少六个参数，并且在循环中使用相同的值（最多两个除外）进行调用，那么在循环之前定义一个包含所有参数的结构体，并将此结构体传递给函数。

例如，不要使用以下代码：

```
for (int i = 0; i < 1000; ++i) {
  f(i, a1, a2, a3, a4, a5, a6, a7, a8);
}
```

请改用以下代码：

```
struct {
  int i;
  type a1, a2, a3, a4, a5, a6, a7, a8;
} s;
s.a1 = a1; s.a2 = a2; s.a3 = a3; s.a4 = a4;
s.a5 = a5; s.a6 = a6; s.a7 = a7; s.a8 = a8;
for (int i = 0; i < 1000; ++i) {
  s.i = i;
  f(s);
}
```

如果函数接收的参数很少，它们会直接放入处理器寄存器，因此传递非常快；但如果参数不那么少，则每次调用都必须在栈上分配，即使它们没有更改。

相反，如果仅将结构体的地址传递给函数，该地址可能会放入寄存器，并且在初始化结构体后，只需分配连续调用之间发生变化的结构体字段。

### 容器成员函数的使用





### 在有序序列中搜索

要在容器中搜索元素，应使用容器的成员函数，而不是STL算法。

如果在已有通用STL算法的情况下创建了这样特定的成员函数，那仅仅是因为该成员函数效率更高。

例如，要搜索`std::set`对象，可以使用`std::find`通用算法，或`std::set::find`成员函数；但前者具有线性复杂度（O(n)），而后者具有对数复杂度（O(log(n))）。

### 2. 性能劣化的特性

相比于C语言，C++增加了一些特性，其使用会降低效率。

其中一些无论如何都相当高效，因此在有用时可以大胆使用，但当你不需要它们时，也应避免承担其开销。

而其他一些特性则相当低效，因此应谨慎使用。

本节将介绍准则，以避免降低性能的C++特性的代价。

### throw 运算符

仅在想要通知用户当前命令失败时才调用throw运算符。

与函数调用相比，抛出异常的开销非常高，达数千个处理器周期。如果仅在消息显示在用户界面上或写入日志文件时执行此操作，则可以保证它不会在不被察觉的情况下过于频繁地执行。

相反，如果出于算法目的执行异常抛出，即使最初认为该操作很少执行，最终也可能过于频繁地执行。

### 静态成员函数

在每个类中，将所有不访问类非静态成员的成员函数声明为static。

换句话说，尽可能将所有成员函数声明为static。

这样，就不会传递隐式this参数。

### 虚成员函数

在每个类中，仅当类包含至少另一个`virtual`成员函数时，才将析构函数定义为`virtual`；并且，除了构造函数和析构函数外，仅将你认为有用的可重写函数定义为`virtual`。

具有某些`virtual`成员函数的类比没有它们的相同类占用更多存储空间。至少有一个`virtual`成员函数的类的实例占用更多空间（通常是一个指针和可能的填充），并且其构造比没有`virtual`成员函数的类的实例需要更多时间（通常是为了设置指针）。

此外，每个`virtual`成员函数的调用速度都比相同的非`virtual`成员函数慢。

### 虚继承

仅当多个类必须共享公共基类的表示时，才使用`virtual`继承。

例如，考虑以下类定义：

```
class A { ... };
class B1: public A { ... };
class B2: public A { ... };
class C: public B1, public B2 { ... };
```

使用这样的定义，每个C类对象包含两个不同的类A对象，一个继承自B1基类，另一个来自B2类。

如果类A没有非静态成员变量，这不是问题。

相反，如果类A包含一些成员变量，并且你希望这些成员变量对每个C类实例都是唯一的，则必须以以下方式使用`virtual`继承：

```
class A { ... };
class B1: virtual public A { ... };
class B2: virtual public A { ... };
```

```
class C: public B1, public B2 { ... };
```

这种情况是虚派生必要的唯一情况。

如果使用虚继承，在C类对象上调用类A的成员函数会稍慢一些。

### 多态类的模板

### 不要定义多态类的模板。

换句话说，不要在同一个类定义中同时使用"template"和"virtual"关键字。

类模板每次实例化时，都会生成所有使用的成员函数的副本，如果这些类包含虚函数，甚至它们的vtable和RTTI数据也会被复制。这些数据会使代码膨胀。

### 使用自动释放器

**仅当你能证明其在特定情况下的必要性时，才使用基于垃圾回收或引用计数智能指针（如Boost库中的shared_ptr）的内存管理器。**

垃圾回收，即自动回收未引用的内存，提供了无需关心内存释放的便利，并防止内存泄漏。标准库不提供此类功能，但非标准库提供。不过，这种内存管理技术可能导致比显式释放（即显式调用delete运算符）更差的性能。此外，当垃圾回收器运行时，程序的其余部分会停止，因此这种技术会增加命令执行时间的方差。

C++98标准库只包含一种智能指针，即auto_ptr，它相当高效。其他智能指针由非标准库（如Boost）提供，或将由C++0x标准库提供。其中，基于引用计数的智能指针（如Boost的shared_ptr）效率低于简单指针，因此只有在证明其必要时才应使用。特别是，如果使用Boost的线程安全版本，此类智能指针库在创建、销毁和复制这些指针方面性能非常差，因为它必须为这些操作保证互斥。

通常，你应该在设计时尝试将每个动态分配的对象分配给一个所有者，即拥有它的另一个对象。只有当这种分配很困难时（即多个对象倾向于将销毁对象的责任相互推卸），使用引用计数智能指针来处理此类对象才变得必要。

### volatile 修饰符

**仅将那些由硬件设备异步更改的变量定义为volatile。**

使用volatile修饰符会阻止编译器将变量分配到寄存器中，即使是短时间内也是如此。这保证了所有设备看到相同的变量，但会大大减慢访问该变量的操作。

volatile**不**保证其他线程会看到相同的值，因为它不强制编译器生成必要的内存屏障和锁指令。因此，对volatile值的读写访问即使在同一CPU上也可能乱序（在中断和信号的情况下很重要），尤其是跨越内存缓存和总线到其他CPU时可能乱序。你**必须**使用适当的线程或原子内存API或编写机器代码，以保证操作的正确顺序，从而实现安全的多线程。

### 3. 构造和析构

对象的构造和析构需要时间，特别是当该对象直接或间接拥有其他对象时。

本节将介绍准则，以减少对象构造的数量，从而减少相应的析构数量。

### 变量作用域：尽可能晚地声明变量。

尽可能晚地声明变量，意味着在尽可能内层的作用域中声明它，并且在其作用域内尽可能推迟声明。处于最内层作用域意味着，如果未到达该作用域，则与变量关联的对象既不会被构造也不会被销毁。在作用域内尽可能推迟声明意味着，如果在该声明之前存在使用`return`、`break`或`continue`语句的提前退出，则与变量关联的对象既不会被构造也不会被析构。

此外，通常在例程开始时，你还没有适当的值来初始化与变量关联的对象，因此必须先用默认值初始化它，然后再为其赋予适当的值。相反，如果在拥有适当值时声明该变量，则可以使用该值初始化对象，而无需后续赋值，正如本节"初始化"准则所建议的那样。

### 初始化

使用初始化而非赋值。特别是，在构造函数中，使用初始化列表。

例如，不要编写：

```
string s;
...
s = "abc"
```

而要编写：



```
string s("abc");
```

即使类的实例没有显式初始化，它也会被默认构造函数自动初始化。

调用默认构造函数然后再用一个值进行赋值，可能不如只调用一个带相同值的构造函数高效。

### 自增/自减运算符

**如果表达式的值未被使用，请使用前置自增（`++`）或自减（`--`）运算符，而不是相应的后置运算符。**

如果被递增的对象是基本类型，前置和后置运算符没有区别；但如果是复合对象，后置运算符会导致创建临时对象，而前置运算符不会。

由于当前是基本类型的对象未来可能变成类的实例，因此最好始终使用在任何情况下都最高效的运算符。

不过，如果由自增或自减运算符生成的表达式的值在更大的表达式中被使用，使用后置运算符可能更合适。

### 赋值复合运算符

**使用赋值复合运算符（如 `a += b`），而不是简单运算符与赋值运算符的组合（如 `a = a + b`）。**

例如，不要使用以下代码：

```
string s1("abc");
string s2 = s1 + " " + s1;
```

改用以下代码：

```
string s1("abc");
string s2 = s1;
s2 += "";
s2 += s1;
```

通常，简单运算符会创建临时对象。在示例中，运算符 + 会创建临时字符串，其创建和销毁需要大量时间。

相反，使用 += 运算符的等效代码不会创建临时对象。

### 函数参数传递

当将类型 T 的对象 x 作为参数传递给函数时，请使用以下标准：

- 如果 x 是仅输入参数，
  - 如果 x 可能为 null，
    - 通过指向常量的指针传递（`const T* x`），
  - 否则，如果 T 是基本类型、迭代器或函数对象，
    - 按值传递（`T x`）或按常量值传递（`const T x`），
  - 否则，
    - 通过指向常量的引用传递（`const T& x`），
- 否则，即如果 x 是仅输出或输入/输出参数，
  - 如果 x 可能为 null，
    - 通过指向非常量的指针传递（`T* x`），
  - 否则，
    - 通过指向非常量的引用传递（`T& x`）。

按引用传递比按指针传递更高效，因为它有助于编译器进行变量消除，并且被调用者不需要检查引用是否有效或为 null；不过，指针的优势在于能够表示 null 值，并且仅传递一个指针比传递一个可能为虚拟对象的引用以及一个指示引用是否有效的布尔值更高效。

对于可能包含在一两个寄存器中的对象，按值传递比按引用传递更高效或同样高效，因为此类对象可能存储在寄存器中且没有间接层级；因此，

这是传输确定微小对象（如基本类型、迭代器和函数对象）的最快方式。对于大于几个寄存器的对象，按引用传递比按值传递更高效，因为按值传递会导致此类对象被复制到栈中。

复制速度快的复合对象可以高效地按值传递，但除非它是迭代器或函数对象（假设其复制效率高），否则这种技术有风险，因为未来该对象可能变得复制较慢。例如，如果类 Point 的对象仅包含两个 float，则可以高效地按值传递；但如果未来添加第三个 float，或者两个 float 变成两个 double，则按引用传递可能更高效。

### 显式声明

**声明所有可能只接收一个参数的构造函数为 explicit，具体类的拷贝构造函数除外。**

当编译器执行自动类型转换时，非 explicit 构造函数可能会被自动调用。此类构造函数的执行可能耗时较长。

如果此类转换被强制声明为 explicit，并且代码中未指定新类名，编译器可能会选择另一个重载函数，从而避免调用昂贵的构造函数，或生成错误，迫使程序员选择另一种方式来避免构造函数调用。

对于具体类的拷贝构造函数，必须做出区分，以允许按值传递。对于抽象类，甚至可以将拷贝构造函数声明为 explicit，因为根据定义，抽象类不能被实例化，因此此类类型的对象永远不应按值传递。

### 转换运算符

**仅为了与过时库保持兼容性而声明转换运算符（在 C++0x 中，将其声明为 explicit）。**

转换运算符允许隐式转换，因此会带来与本节指南“显式声明”中描述的隐式构造函数相同的问题。

如果需要此类转换，请改为提供等效的成员函数，因为它只能显式调用。

转换运算符唯一可接受的剩余用途是当新库必须与旧的类似库共存时。在这种情况下，拥有自动将旧库对象转换为新库相应类型（反之亦然）的运算符可能很方便。

### Pimpl 惯用法

**仅当希望程序的其余部分独立于类的实现时，才使用 Pimpl 惯用法。**

Pimpl 惯用法（即指向实现的指针）是指在对象中仅存储一个指向包含该对象所有有用信息的数据结构的指针。

此惯用法的主要优点是加快代码的增量编译，即减少源代码的小更改导致需要重新编译大量代码行的可能性。

此惯用法还可以加快某些操作（如交换两个对象），但通常由于增加了间接层级，它会减慢对对象数据的每次访问，并且每次创建或复制此类对象都会导致额外的内存分配。因此，不应将其用于公共成员函数被频繁调用的类。

### 迭代器和函数对象

**确保自定义迭代器和函数对象足够小且不分配动态内存。**

STL 算法按值传递此类对象。因此，如果其复制不是极其高效，STL 算法将变慢。

### 4. 内存分配与释放

与自动内存分配和释放相比，动态内存分配和释放是非常缓慢的操作。换句话说，堆比栈慢得多。

此外，此类分配会导致每次分配的开销、虚拟内存碎片以及数据引用的局部性差，进而导致处理器数据缓存和虚拟内存空间的使用效率低下。

在 C 语言中，动态内存分配/释放是使用 `malloc` 和 `free` 标准库函数执行的。在 C++ 中，尽管这些函数仍然可用，但通常为此目的使用 `new`、`new[]`、`delete` 和 `delete[]` 运算符。

显然，减少分配次数的一种方法是减少构造对象的数量，因此本章中的“构造与析构”部分也间接地对本节的目的有用。

然而，这里提供了指南，以减少给定数量的 `new` 运算符调用的分配次数。

### 固定长度数组

如果静态或非大型数组具有编译时常量长度，请使用 C 语言数组或 Boost 库的 **array** 对象，而不是 **vector** 对象。

vector 在动态分配的缓冲区中存储数据，而其他解决方案在对象内部分配数据。这可以避免动态内存的分配/释放并有利于数据局部性。

如果数组很大，这些优势会减弱，反而更重要的是避免使用过多的栈空间。

### 块分配器





**如果必须分配大量相同大小的对象，请确保使用块分配器。**

块分配器（又称池分配器）分配中等到大的内存块，并提供分配/释放固定大小较小块的服务。它允许高分配/释放速度、低内存碎片化、高效利用数据缓存和虚拟内存。

特别是，此类分配器能大大提高 `std::list`、`std::set`、`std::multi_set`、`std::map` 和 `std::multi_map` 标准容器的性能。

如果你的标准库实现尚未为这些容器使用块分配器，你应该获取一个（例如：http://www.codeproject.com/KB/stl/blockallocator.aspx），并将其指定为这些容器模板实例的模板参数。

### 向集合追加元素

**当需要向集合追加元素时，使用 `push_back` 追加单个元素，使用 `insert` 追加一组元素，并使用 `back_inserter` 使 STL 算法将元素追加到序列中。**

`push_back` 函数保证摊销线性时间，因为在 `vector` 的情况下，它会以指数方式增加容量。

`back_inserter` 类在内部调用 `push_back` 函数。

`insert` 函数允许以优化的方式插入整个序列，因此单次调用它比多次调用 `push_back` 更快。

### 5. 内存访问

本节介绍通过利用处理器缓存和操作系统虚拟内存管理器的二级内存交换特性，来改进主内存访问性能的准则。

### 内存访问顺序

按地址递增顺序访问内存。特别是：

- 按递增顺序扫描数组；
- 使用最右侧索引扫描多维数组的最内层循环；
- 在类构造函数和赋值运算符（`operator=`）中，按声明顺序访问成员变量。

数据缓存优化按递增顺序的顺序内存访问。

扫描多维数组时，最内层循环应迭代最后一个索引，次内层循环应迭代倒数第二个索引，依此类推。这样，可以保证数组单元的处理顺序与它们在内存中的排列顺序相同。

例如，以下代码是经过优化的：

```
float a[num_levels][num_rows][num_columns];
for (int lev = 0; lev < num_levels; ++lev) {
    for (int r = 0; r < num_rows; ++r) {
        for (int c = 0; c < num_columns; ++c) {
            a[lev][r][c] += 1;
        }
    }
}
```

### 内存对齐

保持编译器默认的内存对齐。

编译器默认对基本类型使用对齐准则，对象的内存地址只能是特定因子的倍数。该准则保证最高性能，但可能在连续对象之间添加填充（或空洞）。

如果某些结构体需要避免此类填充，请仅在该类结构体定义周围使用 pragma 指令。

### 在编译单元中分组函数

**在同一编译单元中定义类的所有成员函数、该类的所有友元函数以及该类友元类的所有成员函数，除非生成的文件因大小而难以处理。**

这样，这些函数编译生成的机器代码以及这些类和函数中定义的静态数据将具有相互靠近的地址；此外，即使不执行整程优化的编译器也可能优化这些函数之间的调用。

### 在编译单元中分组变量

**在使用频率最高的编译单元中定义每个全局变量。**

这样，这些变量将具有相互靠近的地址，并且靠近在该编译单元中定义的静态变量；此外，即使不执行整程优化的编译器也可能优化从更频繁使用这些变量的函数访问这些变量。

### 编译单元中的私有函数和变量

**在匿名命名空间中声明对编译单元全局但不被其他编译单元使用的变量和函数。**

在 C 语言和 C++ 中，此类变量和函数可以声明为 static。不过，在现代 C++ 中，使用静态全局变量和函数已被弃用，应替换为在匿名命名空间中声明的变量和函数。

在这两种情况下，编译器都会被告知这些标识符永远不会被其他编译单元使用。这允许不执行整程优化的编译器优化这些变量和函数的使用。

### 6. 线程使用

### 工作线程

每次在交互式应用程序中必须执行可能超过几秒的操作时，将此操作分配给特定的工作线程，其优先级低于正常优先级。

这样，主线程就可以处理其他用户命令。通过给工作线程分配低于正常优先级，用户界面仍然几乎同样快速。

严格来说，此准则并不提高应用程序的速度，而仅提高其响应性。不过，用户会将其感知为速度提升。

### 多个工作线程

在多核系统中，如果可以将操作拆分为多个线程，请使用与处理器核心数量相同的工作线程数量。

这样，每个核心都可以处理一个工作线程。如果工作线程多于核心，将会发生大量线程切换，这会减慢操作速度。主线程不会减慢操作速度，因为它几乎处于非活动状态。

### 使用多线程库

如果你正在开发单线程应用程序，请不要使用仅为多线程应用程序设计的库。

使库线程安全的技术可能带来内存和时间开销。如果你不使用线程，请避免支付其成本。

### 创建多线程库

如果你正在开发库，请正确处理库被多线程应用程序使用的情况，同时也要优化库被单线程应用程序使用的情况。

使库线程安全的技术可能带来内存和时间开销。如果你的库的用户不使用线程，请避免强迫用户支付线程的成本。

### 互斥

仅在多个线程并发访问相同数据且至少有一次访问是写入时，才使用互斥原语。

互斥原语有开销。

如果你确定在给定期间内没有线程向某个内存区域写入，则无需同步该区域的读取访问。

