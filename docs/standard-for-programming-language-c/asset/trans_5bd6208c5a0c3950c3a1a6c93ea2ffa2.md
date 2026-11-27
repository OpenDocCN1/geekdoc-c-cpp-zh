

```
template <class charT, class traits = char_traits<charT>,
          class Allocator = allocator<charT>>
class basic_ostringstream;

template <class charT, class traits = char_traits<charT>,
          class Allocator = allocator<charT>>
class basic_stringstream;

template <class charT, class traits = char_traits<charT>>
class basic_filebuf;

template <class charT, class traits = char_traits<charT>>
class basic_ifstream;

template <class charT, class traits = char_traits<charT>>
class basic_ofstream;

template <class charT, class traits = char_traits<charT>>
class basic_fstream;

template <class charT, class traits = char_traits<charT>>
class basic_istreambuf_iterator;

template <class charT, class traits = char_traits<charT>>
class basic_ostreambuf_iterator;

using ios      = basic_ios<char>;
using wios     = basic_ios<wchar_t>;

using streambuf  = basic_streambuf<char>;
using istream    = basic_istream<char>;
using ostream    = basic_ostream<char>;
using iostream   = basic_iostream<char>;

using stringbuf   = basic_stringbuf<char>;
using istringstream = basic_istringstream<char>;
using ostringstream = basic_ostringstream<char>;
using stringstream  = basic_stringstream<char>;

using filebuf   = basic_filebuf<char>;
using ifstream  = basic_ifstream<char>;
using ofstream  = basic_ofstream<char>;
using fstream   = basic_fstream<char>;

using wstreambuf  = basic_streambuf<wchar_t>;
using wistream    = basic_istream<wchar_t>;
using wostream    = basic_ostream<wchar_t>;
using wiostream   = basic_iostream<wchar_t>;

using wstringbuf   = basic_stringbuf<wchar_t>;
using wistringstream = basic_istringstream<wchar_t>;
using wostringstream = basic_ostringstream<wchar_t>;
using wstringstream  = basic_stringstream<wchar_t>;

using wfilebuf   = basic_filebuf<wchar_t>;
using wifstream  = basic_ifstream<wchar_t>;
using wofstream  = basic_ofstream<wchar_t>;
using wfstream   = basic_fstream<wchar_t>;

template <class state> class fpos;

using streampos = fpos<char_traits<char>::state_type>;
using wstreampos = fpos<char_traits<wchar_t>::state_type>;
}
```

- 1 默认模板参数被描述为同时出现在 <iosfwd> 和其他头文件的概要中，但同时包含 <iosfwd> 和一个或多个其他头文件是格式正确的。287)

### 27.3.2 概览

- 1 类模板特化 basic_ios<charT, traits> 作为类模板 basic_istream、basic_ostream 及其派生类模板的虚基类。basic_iostream 是从 basic_istream<charT, traits> 和 basic_ostream<charT, traits> 双重派生的类模板。
- 2 类模板特化 basic_streambuf<charT, traits> 作为类模板 basic_stringbuf 和 basic_filebuf 的基类。
- 3 类模板特化 basic_istream<charT, traits> 作为类模板 basic_istringstream 和 basic_ifstream 的基类。
- 4 类模板特化 basic_ostream<charT, traits> 作为类模板 basic_ostringstream 和 basic_ofstream 的基类。
- 5 类模板特化 basic_iostream<charT, traits> 作为类模板 basic_stringstream 和 basic_fstream 的基类。
- 6 其他 typedef 名称定义为针对 char 或 wchar_t 类型特化的类模板的实例。
- 7 类模板 fpos 的特化用于指定文件位置信息。
- 8 类型 streampos 和 wstreampos 分别用于对专门针对 char 和 wchar_t 的流进行定位。
- 9 [注意：此概要暗示 streampos 和 char_traits<char> 之间存在循环依赖。实现可以通过替换等效类型来避免这种循环依赖。一种方法可能是
  template<class stateT> class fpos { ... }; // depends on nothing
  using _STATE = ... ; // implementation private declaration of stateT
  using streampos = fpos<_STATE>;
  template<> struct char_traits<char> {
  using pos_type = streampos;
  } — 注释结束]

## 27.4 标准 iostream 对象

### 27.4.1 头文件 <iostream> 概要

```
#include <ios> // see 27.5.1
#include <streambuf> // see 27.6.1
#include <istream> // see 27.7.1
#include <ostream> // see 27.7.2

namespace std {
extern istream cin;
extern ostream cout;
extern ostream cerr;
extern ostream clog;
extern wistream wcin;
extern wostream wcout;
extern wostream wcerr;
extern wostream wclog;
}
```

287) 实现有责任实现头文件，使得包含 <iosfwd> 和其他头文件不会违反关于默认参数多次出现的规则。

### 27.4.2 概览 [iostream.objects.overview]

1 在本节中，类型名 FILE 指的是在 <cstdio> (27.11.1) 中声明的类型 FILE。

2 头文件 <iostream> 声明了将对象与由 <cstdio> (27.11) 中声明的函数提供的标准 C 流关联的对象，并包含使用这些对象所需的所有头文件。

3 这些对象在类 ios_base::Init 的对象首次构造之前或期间的某个时间构造，并建立关联，且无论如何在 main (3.6.1) 函数体开始执行之前。288) 这些对象在程序执行期间不会被销毁。289) 在翻译单元中包含 <iostream> 的结果应仿佛 <iostream> 定义了一个具有静态存储持续时间的 ios_base::Init 实例。

4 对相应的宽字符和窄字符流进行操作的混合遵循与在 FILEs 上混合此类操作相同的语义，如 C 标准库中所规定。

5 多个线程对同步 (27.5.3.4) 标准 iostream 对象的格式化和非格式化输入 (27.4.4.1) 及输出 (27.7.5.1) 函数或标准 C 流的并发访问不应导致数据竞争 (1.10)。[ 注意：如果用户希望避免字符交错，仍必须同步多个线程对这些对象和流的并发使用。— 注释结束 ] 另请参见：ISO C 7.21.2。

### 27.4.3 窄流对象 [narrow.stream.objects]

```
istream cin;
```

1 对象 cin 控制与在 <cstdio> (27.11.1) 中声明的对象 stdin 关联的流缓冲区的输入。

2 对象 cin 初始化后，cin.tie() 返回 &cout。其状态否则与 basic_ios<char>::init (27.5.5.2) 所要求的相同。

```
ostream cout;
```

3 对象 cout 控制向与在 <cstdio> (27.11.1) 中声明的对象 stdout 关联的流缓冲区的输出。

```
ostream cerr;
```

4 对象 cerr 控制向与在 <cstdio> (27.11.1) 中声明的对象 stderr 关联的流缓冲区的输出。

5 对象 cerr 初始化后，cerr.flags() & unitbuf 非零且 cerr.tie() 返回 &cout。其状态否则与 basic_ios<char>::init (27.5.5.2) 所要求的相同。

```
ostream clog;
```

6 对象 clog 控制向与在 <cstdio> (27.11.1) 中声明的对象 stderr 关联的流缓冲区的输出。

288) 如果可能，鼓励实现比要求更早地初始化这些对象。

289) 静态对象的构造函数和析构函数可以访问这些对象以从 stdin 读取输入或向 stdout 或 stderr 写入输出。

### 27.4.4 宽流对象

```
wistream wcin;
```

对象 wcin 控制与在 <cstdio> (27.11.1) 中声明的对象 stdin 关联的流缓冲区的输入。

对象 wcin 初始化后，wcin.tie() 返回 &wcout。其状态否则与 basic_ios<wchar_t>::init (27.5.5.2) 所要求的相同。

```
wostream wcout;
```

对象 wcout 控制向与在 <cstdio> (27.11.1) 中声明的对象 stdout 关联的流缓冲区的输出。

```
wostream wcerr;
```

对象 wcerr 控制向与在 <cstdio> (27.11.1) 中声明的对象 stderr 关联的流缓冲区的输出。

对象 wcerr 初始化后，wcerr.flags() & unitbuf 非零且 wcerr.tie() 返回 &wcout。其状态否则与 basic_ios<wchar_t>::init (27.5.5.2) 所要求的相同。

```
wostream wclog;
```

对象 wclog 控制向与在 <cstdio> (27.11.1) 中声明的对象 stderr 关联的流缓冲区的输出。

## 27.5 iostream 基类

### 27.5.1 头文件 <ios> 概要

```
#include <iosfwd> // see 27.3.1

namespace std {
using streamoff = implementation-defined;
using streamsize = implementation-defined;
template <class stateT> class fpos;

class ios_base;
template <class charT, class traits = char_traits<charT>>
class basic_ios;
}
// 27.5.6, manipulators
ios_base& boolalpha (ios_base& str);
ios_base& noboolalpha(ios_base& str);
ios_base& showbase (ios_base& str);
ios_base& noshowbase (ios_base& str);
ios_base& showpoint (ios_base& str);
ios_base& noshowpoint(ios_base& str);
ios_base& showpos (ios_base& str);
ios_base& noshowpos (ios_base& str);
ios_base& skipws (ios_base& str);
ios_base& noskipws (ios_base& str);
ios_base& uppercase (ios_base& str);
```

