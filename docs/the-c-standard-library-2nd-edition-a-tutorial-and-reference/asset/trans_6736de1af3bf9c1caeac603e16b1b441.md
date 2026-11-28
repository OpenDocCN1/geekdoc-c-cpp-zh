

| 成员函数 | 含义 |
|---|---|
| pubimbue(loc) | 将区域设置 loc 赋予流缓冲区 |
| getloc() | 返回当前区域设置 |
| pubseekpos(pos) | 将当前位置重新定位到绝对位置 |
| pubseekpos(pos, which) | 与指定 I/O 方向相同 |
| pubseekoff(offset, rpos) | 相对于另一个位置重新定位当前位置 |
| pubseekoff(offset, rpos, which) | 与指定 I/O 方向相同 |
| pubsetbuf(buf, n) | 影响缓冲 |

表 15.44. 杂项公共流缓冲区函数

如果以 pubsetbuf(nullptr, 0) 调用它，这意味着不使用缓冲区。该函数在失败时返回 nullptr，否则返回流缓冲区。

函数 pubseekoff() 和 pubseekpos() 用于操作用于读取和/或写入的当前位置。被操作的位置取决于最后一个参数，其类型为 ios_base::openmode，如果未指定，则默认为 ios_base::in|ios_base::out。如果设置了 ios_base::in，则修改读取位置。相应地，如果设置了 ios_base::out，则修改写入位置。函数 pubseekpos() 将流移动到作为第一个参数指定的绝对位置，而函数 pubseekoff() 将流相对于某个其他位置移动。偏移量作为第一个参数指定。用作起点的位置作为第二个参数指定，可以是 ios_base::cur、ios_base::beg 或 ios_base::end（有关详细信息，请参见第 15.9.4 节，第 800 页）。两个函数都返回流定位到的位置或无效的流位置。无效的流位置可以通过将结果与对象 pos_type(off_type(-1)) 进行比较来检测（pos_type 和 off_type 是用于处理流位置的类型；有关详细信息，请参见第 15.9.4 节，第 799 页）。可以使用 pubseekoff() 获取流的当前位置：
sbuf.pubseekoff(0, std::ios::cur)

## 15.13.2 流缓冲区迭代器

使用成员函数进行非格式化 I/O 的另一种方法是使用流缓冲区迭代器类。这些类提供符合输入迭代器要求的迭代器，用于从流缓冲区读取或写入单个字符。这使得字符级 I/O 适合 C++ 标准库的算法库。

类模板 istreambuf_iterator<> 和 ostreambuf_iterator<> 分别用于从类型 basic_streambuf<> 的对象读取或写入单个字符。这些类在头文件 <iterator> 中定义如下：

```
namespace std {
template <typename charT,
typename traits = char_traits<charT> >
class istreambuf_iterator;

template <typename charT,
 typename traits = char_traits<charT> >
 class ostreambuf_iterator;
}
```

这些迭代器是流迭代器的特殊形式，在第 9.4.3 节，第 460 页中有描述。唯一的区别是它们的元素是字符。

### 输出流缓冲区迭代器

以下是如何使用 ostreambuf_iterator 将字符串写入流缓冲区：

```
// create iterator for buffer of output stream cout
std::ostreambuf_iterator<char> bufWriter(std::cout);

std::string hello("Hello, world\n");
std::copy(hello.begin(), hello.end(), // source: string
 bufWriter); // destination: output buffer of cout
```

本示例的第一行从对象 cout 构造类型为 ostreambuf_iterator 的输出迭代器。除了传递输出流外，还可以直接传递指向流缓冲区的指针。其余部分构造一个字符串对象，并将该对象中的字符复制到构造的输出迭代器中。

表 15.45 列出了输出流缓冲区迭代器的所有操作。实现与流迭代器类似（参见第 9.4.3 节，第 460 页）。此外，可以使用缓冲区初始化迭代器，并可以调用 failed() 来查询迭代器是否能够写入。如果之前任何字符写入失败，failed() 将返回 true。在这种情况下，使用 operator = 进行的任何写入都无效。

| 表达式 | 效果 |
| :--- | :--- |
| ostreambuf_iterator<char>(ostream) | 为 ostream 创建输出流缓冲区迭代器 |
| ostreambuf_iterator<char>(buffer_ptr) | 为 buffer_ptr 引用的缓冲区创建输出流缓冲区迭代器 |
| *iter = c | 空操作（返回 iter） |
| iter = c | 通过为其调用 sputc(c) 将字符 c 写入缓冲区 |
| ++iter | 空操作（返回 iter） |
| iter++ | 空操作（返回 iter） |
| failed() | 返回输出流迭代器是否不再能够写入 |

表 15.45. 输出流缓冲区迭代器的操作

### 输入流缓冲区迭代器

表 15.46 列出了输入流缓冲区迭代器的所有操作。实现与 istream 迭代器类似（参见第 9.4.3 节，第 462 页）。此外，可以使用缓冲区初始化迭代器，并提供成员函数 equal()，它返回两个输入流缓冲区迭代器是否相等。当两个输入流缓冲区迭代器都是流结束迭代器或都不是流结束迭代器时，它们相等。

| 表达式 | 效果 |
| :--- | :--- |
| `istreambuf_iterator<char>()` | 创建流结束迭代器 |
| `istreambuf_iterator<char>(istream)` | 为 `istream` 创建输入流缓冲区迭代器，并可能使用 `sgetc()` 读取第一个字符 |
| `istreambuf_iterator<char>(buffer_ptr)` | 为 `buffer_ptr` 引用的缓冲区创建输入流缓冲区迭代器，并可能使用 `sgetc()` 读取第一个字符 |
| `*iter` | 返回当前字符，之前已使用 `sgetc()` 读取（如果构造函数未执行，则读取第一个字符）。 |
| `*iter++` | 使用 `sbumpc()` 读取下一个字符并返回其位置 |
| `iter++` | 使用 `sbumpc()` 读取下一个字符，但返回一个迭代器（代理），其中 `*` 产生前一个字符 |
| `iter1.equal(iter2)` | 返回两个迭代器是否相等 |
| `iter1 == iter2` | 测试 `iter1` 和 `iter2` 是否相等 |
| `iter1 != iter2` | 测试 `iter1` 和 `iter2` 是否不相等 |

表 15.46. 输入流缓冲区迭代器的操作

有些晦涩的是，两个类型为 istreambuf_iterator 的对象等价是什么意思：如果两个迭代器都是流结束迭代器，或者都不是流结束迭代器，则两个 istreambuf_iterator 对象等价（输出缓冲区是否相同无关紧要）。获得流结束迭代器的一种可能性是使用默认构造函数构造迭代器。此外，当尝试将迭代器推进到流结束位置时（换句话说，如果 sbumpc() 返回 traits_type::eof()），istreambuf_iterator 将变为流结束迭代器。此行为有两个主要影响：

- 1. 从流中的当前位置到流结束的范围由两个迭代器定义：用于当前位置的 istreambuf_iterator<charT, traits>(stream) 和用于流结束的 istreambuf_iterator<charT, traits>()（stream 的类型为 basic_istream<charT, traits> 或 basic_istream<charT,traits>）。
- 2. 无法使用 istreambuf_iterators 创建子范围。

### 流缓冲区迭代器示例用法

以下示例是经典的过滤器框架，它只是使用流缓冲区迭代器写入所有读取的字符。它是第 15.5.3 节，第 772 页中示例的修改版本：

```
// io/charcat2.cpp
#include <iostream>
#include <iterator>
using namespace std;

int main()
{
    // input stream buffer iterator for cin
    istreambuf_iterator<char> inpos(cin);

    // end-of-stream iterator
    istreambuf_iterator<char> endpos;

    // output stream buffer iterator for cout
    ostreambuf_iterator<char> outpos(cout);

    // while input iterator is valid
    while (inpos != endpos)
    {
        *outpos = *inpos; // assign its value to the output iterator
        ++inpos;
        ++outpos;
    }
}
```

还可以将流缓冲区迭代器传递给算法，以处理从输入流读取的所有字符（有关完整示例，请参见 io/countlines.cpp）：

```
int countLines (std::istream& in)
{
    return std::count(std::istreambuf_iterator<char>(in),
                      std::istreambuf_iterator<char>(),
                      '\n');
}
```

有关使用从标准输入读取的所有字符来初始化字符串的示例，请参见第 14.6 节，第 732 页。

