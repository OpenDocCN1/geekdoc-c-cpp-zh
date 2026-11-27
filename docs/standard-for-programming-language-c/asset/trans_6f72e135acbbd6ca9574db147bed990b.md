
template <class charT, class traits, class T>
basic_istream<charT, traits>& operator>>(basic_istream<charT, traits>&& is, T&& x);
}

## 27.7.2 头文件 <ostream> 概要

```cpp
namespace std {
template <class charT, class traits = char_traits<charT>>
class basic_ostream;

using ostream = basic_ostream<char>;
using wostream = basic_ostream<wchar_t>;

template <class charT, class traits>
basic_ostream<charT, traits>& endl(basic_ostream<charT, traits>& os);
template <class charT, class traits>
basic_ostream<charT, traits>& ends(basic_ostream<charT, traits>& os);
template <class charT, class traits>
basic_ostream<charT, traits>& flush(basic_ostream<charT, traits>& os);

template <class charT, class traits, class T>
basic_ostream<charT, traits>& operator<<(basic_ostream<charT, traits>&& os, const T& x);
}
```

## 27.7.3 头文件 <iomanip> 概要

```cpp
namespace std {
// types T1, T2, ... are unspecified implementation types
T1 resetiosflags(ios_base::fmtflags mask);
T2 setiosflags(ios_base::fmtflags mask);
T3 setbase(int base);
template<class charT> T4 setfill(charT c);
T5 setprecision(int n);
T6 setw(int n);
template <class moneyT> T7 get_money(moneyT& mon, bool intl = false);
template <class moneyT> T8 put_money(const moneyT& mon, bool intl = false);
template <class charT> T9 get_time(struct tm* tmb, const charT* fmt);
template <class charT> T10 put_time(const struct tm* tmb, const charT* fmt);

template <class charT>
T11 quoted(const charT* s, charT delim = charT('"'), charT escape = charT('\\'));

template <class charT, class traits, class Allocator>
T12 quoted(const basic_string<charT, traits, Allocator>& s,
           charT delim = charT('"'), charT escape = charT('\\'));

template <class charT, class traits, class Allocator>
T13 quoted(basic_string<charT, traits, Allocator>& s,
           charT delim = charT('"'), charT escape = charT('\\'));
}
```

## 27.7.4 输入流

头文件 <istream> 定义了两种类型和一个函数签名，用于控制来自流缓冲区的输入，以及一个从流右值中提取数据的函数模板。

### 27.7.4.1 类模板 basic_istream

```cpp
namespace std {
template <class charT, class traits = char_traits<charT>>
class basic_istream : virtual public basic_ios<charT, traits> {
public:
// types (inherited from basic_ios (27.5.5)):
using char_type = charT;
using int_type = typename traits::int_type;
using pos_type = typename traits::pos_type;
using off_type = typename traits::off_type;
using traits_type = traits;

// 27.7.4.1.1 constructor/destructor
explicit basic_istream(basic_streambuf<charT, traits>* sb);
virtual ~basic_istream();
```

```cpp
// 27.7.4.1.3, prefix/suffix
class sentry;
```

```cpp
// 27.7.4.2, formatted input
basic_istream<charT, traits>&
operator>>(basic_istream<charT, traits>& (*pf)(basic_istream<charT, traits>&));
basic_istream<charT, traits>&
operator>>(basic_ios<charT, traits>& (*pf)(basic_ios<charT, traits>&));
basic_istream<charT, traits>&
operator>>(ios_base& (*pf)(ios_base&));

basic_istream<charT, traits>& operator>>(bool& n);
basic_istream<charT, traits>& operator>>(short& n);
basic_istream<charT, traits>& operator>>(unsigned short& n);
basic_istream<charT, traits>& operator>>(int& n);
basic_istream<charT, traits>& operator>>(unsigned int& n);
basic_istream<charT, traits>& operator>>(long& n);
basic_istream<charT, traits>& operator>>(unsigned long& n);
basic_istream<charT, traits>& operator>>(long long& n);
basic_istream<charT, traits>& operator>>(unsigned long long& n);
basic_istream<charT, traits>& operator>>(float& f);
basic_istream<charT, traits>& operator>>(double& f);
basic_istream<charT, traits>& operator>>(long double& f);

basic_istream<charT, traits>& operator>>(void*& p);
basic_istream<charT, traits>& operator>>(basic_streambuf<char_type, traits>* sb);
```

```cpp
// 27.7.4.3, unformatted input
streamsize get();
int_type get();
basic_istream<charT, traits>& get(char_type& c);
basic_istream<charT, traits>& get(char_type* s, streamsize n);
basic_istream<charT, traits>& get(char_type* s, streamsize n, char_type delim);
basic_istream<charT, traits>& get(basic_streambuf<char_type, traits>& sb);
basic_istream<charT, traits>& get(basic_streambuf<char_type, traits>& sb, char_type delim);

basic_istream<charT, traits>& getline(char_type* s, streamsize n);
basic_istream<charT, traits>& getline(char_type* s, streamsize n, char_type delim);

basic_istream<charT, traits>& ignore(streamsize n = 1, int_type delim = traits::eof());
int_type peek();
```

```cpp
basic_istream<charT, traits>& read(char_type* s, streamsize n);
basic_istream<charT, traits>& putback(char_type c);
basic_istream<charT, traits>& unget();
int sync();
pos_type tellg();
basic_istream<charT, traits>& seekg(pos_type);
basic_istream<charT, traits>& seekg(off_type, ios_base::seekdir);
```

```cpp
protected:
// 27.7.4.1.1, copy/move constructor
basic_istream(const basic_istream& rhs) = delete;
basic_istream(basic_istream&& rhs);
// 27.7.4.1.2, assign and swap
basic_istream& operator=(const basic_istream& rhs) = delete;
basic_istream& operator=(basic_istream&& rhs);
void swap(basic_istream& rhs);
};
```

```cpp
// 27.7.4.2.3, character extraction templates
template<class charT, class traits>
basic_istream<charT, traits>& operator>>(basic_istream<charT, traits>&, charT&);
template<class traits>
basic_istream<char, traits>& operator>>(basic_istream<char, traits>&, unsigned char&);
template<class traits>
basic_istream<char, traits>& operator>>(basic_istream<char, traits>&, signed char&);
template<class charT, class traits>
basic_istream<charT, traits>& operator>>(basic_istream<charT, traits>&, charT*);
template<class traits>
basic_istream<char, traits>& operator>>(basic_istream<char, traits>&, unsigned char*);
template<class traits>
basic_istream<char, traits>& operator>>(basic_istream<char, traits>&, signed char*);
};
```

1 类模板 basic_istream 定义了一系列成员函数签名，用于协助读取和解释由流缓冲区控制的序列中的输入。

2 两组成员函数签名共享共同属性：格式化输入函数（或提取器）和非格式化输入函数。这两组输入函数都被描述为通过调用 rdbuf()->sbumpc() 或 rdbuf()->sgetc() 来获取（或提取）输入字符。它们可能使用 istream 的其他公共成员。

3 如果 rdbuf()->sbumpc() 或 rdbuf()->sgetc() 返回 traits::eof()，则除非另有明确说明，否则输入函数完成其操作并在返回前调用 setstate(eofbit)，这可能会抛出 ios_base::failure（27.5.5.4）。

4 如果这些被调用的函数之一抛出异常，则除非另有明确说明，否则输入函数在错误状态中设置 badbit。如果 badbit 在 exceptions() 中处于开启状态，则输入函数在不完成其操作的情况下重新抛出异常，否则它不抛出任何内容，并继续执行，就好像被调用的函数返回了失败指示一样。

### 27.7.4.1.1 basic_istream 构造函数

explicit basic_istream(basic_streambuf<charT, traits>* sb);

1 效果：构造 basic_istream 类的对象，并使用 basic_ios::init(sb)（27.5.5.2）初始化基类子对象。

2 后置条件：gcount() == 0。

basic_istream(basic_istream&& rhs);

3 效果：从值 rhs 移动构造。这是通过默认构造基类、从 rhs 复制 gcount()、调用 basic_ios<charT, traits>::move(rhs) 来初始化基类，并将 rhs 的 gcount() 设置为 0 来完成的。

virtual ~basic_istream();

4 效果：销毁 basic_istream 类的对象。

5 备注：不执行任何 rdbuf() 的操作。

### 27.7.4.1.2 类 basic_istream 的赋值和交换 [istream.assign]

basic_istream& operator=(basic_istream&& rhs);

1 效果：仿佛通过 swap(rhs) 完成。

2 返回：*this。

void swap(basic_istream& rhs);

3 效果：调用 basic_ios<charT, traits>::swap(rhs)。交换 gcount() 和 rhs.gcount() 返回的值。

### 27.7.4.1.3 类 basic_istream::sentry [istream:sentry]

```cpp
namespace std {
  template <class charT, class traits = char_traits<charT>>
  class basic_istream<charT, traits>::sentry {
    using traits_type = traits;
    bool ok_; // exposition only
  public:
    explicit sentry(basic_istream<charT, traits>& is, bool noskipws = false);
    ~sentry();
    explicit operator bool() const { return ok_; }
    sentry(const sentry&) = delete;
    sentry& operator=(const sentry&) = delete;
  };
}
```

类 sentry 定义了一个负责执行异常安全前缀和后缀操作的类。

explicit sentry(basic_istream<charT, traits>& is, bool noskipws = false);

2 效果：如果 is.good() 为 false，则调用 is.setstate(failbit)。否则，为格式化或非格式化输入做准备。首先，如果 is.tie() 不是空指针，则该函数调用 is.tie()->flush() 以将输出序列与任何关联的外部 C 流同步。但如果 is.tie() 的输出区为空，则可以禁止此调用。此外，实现可以将 flush 调用推迟到发生 is.rdbuf()->underflow() 调用时。如果在 sentry 对象销毁前未发生此类调用，则可以完全省略 flush 调用。305) 如果 noskipws 为零且 is.flags() & ios_base::skipws 非零，则该函数提取并丢弃每个字符

305) 这仅在库函数中才有可能实现。用户代码中使用的构造函数的语义按指定说明。

