

## 30.2 Iostreams 要求

### 30.2.1 Imbue 限制

- 1 除第 30 章中描述的 ios_base::imbue 和 basic_filebuf::pubimbue 之外，没有任何函数会导致 basic_ios::imbue 或 basic_streambuf::imbue 的任何实例被调用。如果从第 30 章中声明的函数或作为第 30 章中任何类的覆盖虚函数调用的任何用户函数调用 imbue，则行为未定义。

### 30.2.2 定位类型限制

- 1 第 30 章的类，若模板参数 charT 和 traits 使得 traits::pos_type 和 traits::off_type 分别为 streampos 和 streamoff，则其行为如所述。除下文明确指出者外，当 traits::pos_type 和 traits::off_type 为其他类型时，其行为由实现定义。

- 2 在第 30 章的类中，名为 charT 的模板参数表示包含 char、wchar_t 以及任何满足 iostream 组件可实例化的字符要求的其他实现定义字符类型的集合中的成员。

### 30.2.3 线程安全

- 1 多个线程对流对象（30.8, 30.9）、流缓冲区对象（30.6）或 C 库流（30.11）的并发访问，除非另有规定（30.4），否则可能导致数据竞争（4.7）。[注：数据竞争会导致未定义行为（4.7）。— 结束注]

- 2 如果一个线程进行库调用 a 向流写入值，并且因此另一个线程通过库调用 b 从流读取该值，且这不会导致数据竞争，则 a 的写入与 b 的读取同步。

## 30.3 前置声明

### 30.3.1 头文件 <iosfwd> 概要

```
namespace std {
template<class charT> class char_traits;
template<> class char_traits<char>;
template<> class char_traits<char16_t>;
template<> class char_traits<char32_t>;
template<> class char_traits<wchar_t>;

template<class T> class allocator;

template<class charT, class traits = char_traits<charT>>
class basic_ios;
template<class charT, class traits = char_traits<charT>>
class basic_streambuf;
template<class charT, class traits = char_traits<charT>>
class basic_istream;
template<class charT, class traits = char_traits<charT>>
class basic_ostream;
template<class charT, class traits = char_traits<charT>>
class basic_iostream;

template<class charT, class traits = char_traits<charT>,
class Allocator = allocator<charT>>
class basic_stringbuf;
template<class charT, class traits = char_traits<charT>,
class Allocator = allocator<charT>>
class basic_istringstream;
```

```
template <class charT, class traits = char_traits<charT>,
class Allocator = allocator<charT>>
class basic_ostringstream;
template <class charT, class traits = char_traits<charT>,
class Allocator = allocator<charT>>
class basic_istringstream;
```

```
template <class charT, class traits = char_traits<charT>>
class basic_filebuf;
template <class charT, class traits = char_traits<charT>>
class basic_ifstream;
template <class charT, class traits = char_traits<charT>>
class basic_ofstream;
template <class charT, class traits = char_traits<charT>>
class basic_fstream;
template <class charT, class traits = char_traits<charT>>
class basic_stringbuf;
template <class charT, class traits = char_traits<charT>>
class basic_istringstream;
template <class charT, class traits = char_traits<charT>>
class basic_ostringstream;
template <class charT, class traits = char_traits<charT>>
class basic_stringstream;
```

```
using ios = basic_ios<char>;
using wios = basic_ios<wchar_t>;
```

```
using streambuf = basic_streambuf<char>;
using iostream = basic_iostream<char>;
using ostream = basic_ostream<char>;
using istream = basic_istream<char>;
```

```
using stringbuf = basic_stringbuf<char>;
using istringstream = basic_istringstream<char>;
using ostringstream = basic_ostringstream<char>;
using stringstream = basic_stringstream<char>;
```

```
using filebuf = basic_filebuf<char>;
using ifstream = basic_ifstream<char>;
using ofstream = basic_ofstream<char>;
using fstream = basic_fstream<char>;
```

```
using wstreambuf = basic_streambuf<wchar_t>;
using wiostream = basic_iostream<wchar_t>;
using wostream = basic_ostream<wchar_t>;
using wistream = basic_istream<wchar_t>;
```

```
using wstringbuf = basic_stringbuf<wchar_t>;
using wistringstream = basic_istringstream<wchar_t>;
using wostringstream = basic_ostringstream<wchar_t>;
using wstringstream = basic_stringstream<wchar_t>;
```

```
using wfilebuf = basic_filebuf<wchar_t>;
using wifstream = basic_ifstream<wchar_t>;
using wofstream = basic_ofstream<wchar_t>;
using wfstream = basic_fstream<wchar_t>;
```

```
template <class state> class fpos;
```

```
using streamp = fpos<char_traits<char>::state_type>;
using wstreamp = fpos<char_traits<wchar_t>::state_type>;
}
```

- 1 默认模板参数被描述为同时出现在 <iosfwd> 和其他头文件的概要中，但同时包含 <iosfwd> 和一个或多个其他头文件是格式正确的。267

### 30.3.2 概述 [iostream.forward.overview]

- 1 类模板特化 basic_ios<charT, traits> 作为类模板 basic_istream、basic_ostream 及其派生类模板的虚基类。basic_istream 是同时从 basic_istream<charT, traits> 和 basic_ostream<charT, traits> 派生的类模板。

- 2 类模板特化 basic_streambuf<charT, traits> 作为类模板 basic_stringbuf 和 basic_filebuf 的基类。

- 3 类模板特化 basic_istream<charT, traits> 作为类模板 basic_istringstream 和 basic_ifstream 的基类。

- 4 类模板特化 basic_ostream<charT, traits> 作为类模板 basic_ostringstream 和 basic_ofstream 的基类。

- 5 类模板特化 basic_iostream<charT, traits> 作为类模板 basic_stringstream 和 basic_fstream 的基类。

- 6 其他 typedef 名称定义为 char 或 wchar_t 类型特化的类模板实例。

- 7 类模板 fpos 的特化用于指定文件位置信息。

- 8 类型 streamp 和 wstreamp 分别用于对 char 和 wchar_t 特化的流进行定位。

- 9 [注：此概要暗示 streamp 与 char_traits<char> 之间存在循环依赖。实现可以通过替换等效类型来避免这种循环依赖。一种方法可能是

```
template<class stateT> class fpos { ... }; // depends on nothing
using _STATE = ... ; // implementation private declaration of stateT

using streamp = fpos<_STATE>;

template<> struct char_traits<char> {
using pos_type = streamp;
};
```

— 结束注]

## 30.4 标准 iostream 对象 [iostream.objects]

### 30.4.1 头文件 <iostream> 概要 [iostream.syn]

```
#include <iostream>       // see 30.5.1
#include <streambuf>      // see 30.6.1
#include <istream>        // see 30.7.1
#include <ostream>        // see 30.7.2
```

```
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

287) 实现有责任实现头文件，使得包含 <iosfwd> 和其他头文件不会违反关于多次出现默认参数的规则。

### 30.4.2 概述

- 1 在本章中，类型名称 FILE 指在 <cstdio>（30.11.1）中声明的 FILE 类型。

- 2 头文件 <iostream> 声明将对象与由 <cstdio>（30.11）中声明的函数提供的标准 C 流关联的对象，并包含使用这些对象所需的所有头文件。

- 3 对象的构造和关联的建立发生在类 ios_base::Init 的对象首次构造之前或期间，且无论如何在 main（6.6.1）函数体开始执行之前。288) 对象在程序执行期间不会被销毁。288) 在翻译单元中包含 <iostream> 的结果应仿佛 <iostream> 定义了一个具有静态存储期的 ios_base::Init 实例。

- 4 将相应的宽字符流和窄字符流上的操作混合使用，遵循与在 C 标准库中规定的对 FILEs 混合此类操作相同的语义。

- 5 多个线程对同步（30.5.3.4）标准 iostream 对象的格式化和非格式化输入（30.7.4.1）及输出（30.7.5.1）函数或标准 C 流的并发访问不得导致数据竞争（4.7）。[注：如果用户希望避免字符交错，仍必须对这些对象和流的多线程并发使用进行同步。— 结束注] 另见：ISO C 7.21.2

### 30.4.3 窄流对象

```
istream cin;
```

- 1 对象 cin 控制与在 <cstdio>（30.11.1）中声明的对象 stdin 关联的流缓冲区的输入。

- 2 对象 cin 初始化后，cin.tie() 返回 &cout。其状态否则与 basic_ios<char>::init（30.5.5.2）所要求的相同。

```
ostream cout;
```

- 3 对象 cout 控制与在 <cstdio>（30.11.1）中声明的对象 stdout 关联的流缓冲区的输出。

```
ostream cerr;
```

- 4 对象 cerr 控制与在 <cstdio>（30.11.1）中声明的对象 stderr 关联的流缓冲区的输出。

- 5 对象 cerr 初始化后，cerr.flags() & unitbuf 非零且 cerr.tie() 返回 &cout。其状态否则与 basic_ios<char>::init（30.5.5.2）所要求的相同。

```
ostream clog;
```

- 6 对象 clog 控制与在 <cstdio>（30.11.1）中声明的对象 stderr 关联的流缓冲区的输出。

288) 如果可能，实现应比要求更早地初始化这些对象。

289) 静态对象的构造函数和析构函数可以访问这些对象，以从 stdin 读取输入或向 stdout 或 stderr 写入输出。

