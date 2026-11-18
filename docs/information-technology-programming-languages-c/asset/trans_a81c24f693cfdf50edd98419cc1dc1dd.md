
### 30.4.4 宽流对象 [wide.stream.objects]

```
wistream wcin;
The object wcin controls input from a stream buffer associated with the object stdin, declared in <cstdio> (30.11.1).
After the object wcin is initialized, wcin.tie() returns &wcout. Its state is otherwise the same as required for basic_ios<charT>::init (30.5.5.2).
wostream wcout;
The object wcout controls output to a stream buffer associated with the object stdout, declared in <cstdio> (30.11.1).
wostream wcerr;
The object wcerr controls output to a stream buffer associated with the object stderr, declared in <cstdio> (30.11.1).
After the object wcerr is initialized, wcerr.flags() & unitbuf is nonzero and wcerr.tie() returns &wcout. Its state is otherwise the same as required for basic_ios<charT>::init (30.5.5.2).
wostream wclog;
The object wclog controls output to a stream buffer associated with the object stderr, declared in <cstdio> (30.11.1).
```

## 30.5 Iostreams 基类 [iostreams.base]

### 30.5.1 头文件 <ios> 概要 [ios.syn]

```
#include <iosfwd> // see 30.3.1

namespace std {
  using streamsize = implementation-defined;
  using streamoff = implementation-defined;
  template <class stateT> class fpos;

  class ios_base;
  template <class charT, class traits = char_traits<charT>>
  class basic_ios;

  // 30.5.6, manipulators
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
  ios_base& nouppercase(ios_base& str);

  ios_base& unitbuf (ios_base& str);
  ios_base& nounitbuf (ios_base& str);

  // 30.5.6.2, adjustfield
  ios_base& internal (ios_base& str);
  ios_base& left (ios_base& str);
  ios_base& right (ios_base& str);

  // 30.5.6.3, basefield
  ios_base& dec (ios_base& str);
  ios_base& hex (ios_base& str);
  ios_base& oct (ios_base& str);

  // 30.5.6.4, floatfield
  ios_base& fixed (ios_base& str);
  ios_base& scientific (ios_base& str);
  ios_base& hexfloat (ios_base& str);
  ios_base& defaultfloat(ios_base& str);

  // 30.5.6.5, error reporting
  enum class io_errc {
    stream = 1
  };

  template <> struct is_error_code_enum<io_errc> : public true_type { };
  error_code make_error_code(io_errc e) noexcept;
  error_condition make_error_condition(io_errc e) noexcept;
  const error_category& iostream_category() noexcept;
}
```

### 30.5.2 类型

```
using streamoff = implementation-defined;
```

类型 streamoff 是一个同义词，指代足够大的有符号基本整数类型之一，能够表示操作系统可能的最大文件大小。290)

```
using streamsize = implementation-defined;
```

类型 streamsize 是一个同义词，指代有符号基本整数类型之一。它用于表示 I/O 操作中传输的字符数，或 I/O 缓冲区的大小。291

### 30.5.3 类 ios_base

```
namespace std {
class ios_base {
public:
  class failure; // see below

  // 30.5.5.1.2, fmtflags
  using fmtflags = T1;

  static constexpr fmtflags boolalpha = unspecified;
  static constexpr fmtflags dec = unspecified;
  static constexpr fmtflags fixed = unspecified;
  static constexpr fmtflags hex = unspecified;
  static constexpr fmtflags internal = unspecified;
  static constexpr fmtflags left = unspecified;
  static constexpr fmtflags oct = unspecified;
  static constexpr fmtflags right = unspecified;
  static constexpr fmtflags scientific = unspecified;
  static constexpr fmtflags showbase = unspecified;
  static constexpr fmtflags showpoint = unspecified;
  static constexpr fmtflags showpos = unspecified;
  static constexpr fmtflags skipws = unspecified;
  static constexpr fmtflags unitbuf = unspecified;
  static constexpr fmtflags uppercase = unspecified;
  static constexpr fmtflags adjustfield = see below;
  static constexpr fmtflags basefield = see below;
  static constexpr fmtflags floatfield = see below;

  // 30.5.3.1.3, iostate
  using iostate = T2;
  static constexpr iostate badbit = unspecified;
  static constexpr iostate eofbit = unspecified;
  static constexpr iostate failbit = unspecified;
  static constexpr iostate goodbit = see below;

  // 30.5.3.1.4, openmode
  using openmode = T3;
  static constexpr openmode app = unspecified;
  static constexpr openmode ate = unspecified;
  static constexpr openmode binary = unspecified;
  static constexpr openmode in = unspecified;
  static constexpr openmode out = unspecified;
  static constexpr openmode trunc = unspecified;

  // 30.5.3.1.5, seekdir
  using seekdir = T4;
  static constexpr seekdir beg = unspecified;
  static constexpr seekdir cur = unspecified;
  static constexpr seekdir end = unspecified;

  class Init;
  // 30.5.3.2, fmtflags state
  fmtflags flags() const;
  fmtflags flags(fmtflags fmtfl);
  fmtflags setf(fmtflags fmtfl);
  fmtflags setf(fmtflags fmtfl, fmtflags mask);
  void unsetf(fmtflags mask);

  streamsize precision() const;
  streamsize precision(streamsize prec);
  streamsize width() const;
  streamsize width(streamsize wide);

  // 30.5.3.3, locales
  locale imbue(const locale& loc);
  locale getloc() const;

  // 30.5.3.5, storage
  static int xalloc();
  long iword(int index);
  void* pword(int index);

  // destructor:
  virtual ~ios_base();

  // 30.5.5.6, callbacks:
  enum event { erase_event, imbue_event, copyfmt_event };
  using event_callback = void (*)(event, ios_base&, int index);
  void register_callback(event_callback fn, int index);

  ios_base(const ios_base&) = delete;
  ios_base& operator=(const ios_base&) = delete;

  static bool sync_with_stdio(bool sync = true);

protected:
    ios_base();

private:
    static int index; // exposition only
    long* iarray; // exposition only
    void** parray; // exposition only
};
```

290) 通常为 long long。
291) streamsize 在大多数 ISO C 会使用 size_t 的地方被使用。streamsize 的大多数用途都可以使用 size_t，除了 streambuf 构造函数，它们需要负值。它可能应该是与 size_t 对应的有符号类型（即 Posix2 所称的 ssize_t）。

1 ios_base 定义了若干成员类型：

- (1.1) — 类型 failure，定义为派生自 system_error 的类或派生自 system_error 的类的同义词；
- (1.2) — 类 Init；
- (1.3) — 三种掩码类型，fmtflags、iostate 和 openmode；
- (1.4) — 枚举类型 seekdir。

2 它维护几种数据：

- (2.1) — 反映流缓冲区完整性的状态信息；
- (2.2) — 影响如何解释（格式化）输入序列以及如何生成（格式化）输出序列的控制信息；
- (2.3) — 程序为其私有用途存储的附加信息。

3 [注：为便于说明，此处呈现的维护数据如下：

- (3.1) — static int index，指定为程序私有用途维护的整数或指针数组的下一个可用唯一索引，初始化为未指定的值；
- (3.2) — long* iarray，指向为程序私有用途维护的任意长度 long 数组的第一个元素；
- (3.3) — void** parray，指向为程序私有用途维护的任意长度指针数组的第一个元素。

— 结束注]

### 30.5.3.1 类型 [ios.types]

### 30.5.3.1.1 类 ios_base::failure [ios::failure]

```
namespace std {
class ios_base::failure : public system_error {
public:
explicit failure(const string& msg, const error_code& ec = io_errc::stream);
explicit failure(const char* msg, const error_code& ec = io_errc::stream);
};
};
```

1 实现被允许将 ios_base::failure 定义为与本小节所示类 ios_base::failure 具有等效功能的类的同义词。[ 注：当 ios_base::failure 是另一种类型的同义词时，它应提供嵌套类型 failure，以模拟注入的类名。— 结束注 ] 类 failure 定义了 iostreams 库中函数抛出的所有作为异常抛出的对象的基类，用于报告流缓冲区操作期间检测到的错误。

2 在抛出 ios_base::failure 异常时，实现应提供标识失败特定原因的 ec 值。[ 注：源自操作系统的错误通常会作为 error_category() 错误报告，其错误值为操作系统报告的错误编号。源自流库内部的错误通常会作为 error_code(io_errc::stream, iostream_category)() 报告。— 结束注 ]

3 效果：使用 msg 和 ec 构造基类，从而构造类 failure 的对象。

4 效果：使用 msg 和 ec 构造基类，从而构造类 failure 的对象。

### 30.5.3.1.2 类型 ios_base::fmtflags [ios::fmtflags]

```
using fmtflags = T1;
```

1 类型 fmtflags 是一种掩码类型（20.4.2.1.4）。设置其元素具有表 107 中指示的效果。

2 类型 fmtflags 还定义了表 108 中指示的常量。

### 30.5.3.1.3 类型 ios_base::iostate [ios::iostate]

```
using iostate = T2;
```

1 类型 iostate 是一种掩码类型（20.4.2.1.4），包含表 109 中指示的元素。

2 类型 iostate 还定义了常量 goodbit，其值为零。

### 30.5.3.1.4 类型 ios_base::openmode [ios::openmode]

```
using openmode = T3;
```

1 类型 openmode 是一种掩码类型（20.4.2.1.4）。它包含表 110 中指示的元素。

### 30.5.3.1.5 类型 ios_base::seekdir [ios::seekdir]

```
using seekdir = T4;
```

1 类型 seekdir 是一种枚举类型（20.4.2.1.3），包含表 111 中指示的元素。
