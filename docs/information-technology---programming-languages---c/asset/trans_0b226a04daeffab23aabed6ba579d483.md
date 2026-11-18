

返回：*this。

int sync();
效果：表现为未格式化输入函数（如 27.7.2.3 第 1 段所述），但不计算提取的字符数，也不影响后续对 gcount() 调用所返回的值。在构造 sentry 对象后，如果 rdbuf() 是空指针，则返回 -1。否则，调用 rdbuf()->pubsync()，如果该函数返回 -1，则调用 setstate(badbit)（可能抛出 ios_base::failure（27.5.5.4）），并返回 -1。否则，返回零。

pos_type tellg();
效果：表现为未格式化输入函数（如 27.7.2.3 第 1 段所述），但不计算提取的字符数，也不影响后续对 gcount() 调用所返回的值。

返回：在构造 sentry 对象后，如果 fail() != false，则返回 pos_type(-1) 以指示失败。否则，返回 rdbuf()->pubseekoff(0, cur, in)。

basic_istream<charT, traits>& seekg(pos_type pos);
效果：表现为未格式化输入函数（如 27.7.2.3 第 1 段所述），但该函数首先清除 eofbit，不计算提取的字符数，也不影响后续对 gcount() 调用所返回的值。在构造 sentry 对象后，如果 fail() != true，则执行 rdbuf()->pubseekpos(pos, ios_base::in)。在失败情况下，该函数调用 setstate(failbit)（可能抛出 ios_base::failure）。

返回：*this。

basic_istream<charT, traits>& seekg(off_type off, ios_base::seekdir dir);
效果：表现为未格式化输入函数（如 27.7.2.3 第 1 段所述），但不计算提取的字符数，也不影响后续对 gcount() 调用所返回的值。在构造 sentry 对象后，如果 fail() != true，则执行 rdbuf()->pubseekoff(off, dir, ios_base::in)。在失败情况下，该函数调用 setstate(failbit)（可能抛出 ios_base::failure）。

返回：*this。

### 27.7.2.4 标准 basic_istream 操纵器 [istream.manip]

```
namespace std {
template <class charT, class traits>
basic_istream<charT, traits>& ws(basic_istream<charT, traits>& is);
}
```

效果：表现为未格式化输入函数（如 27.7.2.3 第 1 段所述），但不计算提取的字符数，也不影响后续对 gcount() 调用所返回的值。在构造 sentry 对象后，只要下一个可用字符 c 是空白字符，或者序列中不再有字符，就持续提取字符。空白字符的区分标准与 sentry::sentry（27.7.2.1.3）所使用的相同。如果 ws 因为没有更多可用字符而停止提取字符，则它设置 eofbit，但不设置 failbit。

返回：is。

### 27.7.2.5 类模板 basic_iostream [iostream.class]

```
namespace std {
template <class charT, class traits = char_traits<charT> >
class basic_iostream :
public basic_istream<charT, traits>,
public basic_ostream<charT, traits> {
public:
// types:
typedef charT char_type;
typedef typename traits::int_type int_type;
typedef typename traits::pos_type pos_type;
typedef typename traits::off_type off_type;
typedef traits traits_type;
// constructor/destructor:
explicit basic_iostream(basic_streambuf<charT, traits>* sb);
virtual ~basic_iostream();
protected:
basic_iostream(const basic_iostream& rhs) = delete;
basic_iostream& operator=(const basic_iostream& rhs);
// assign/swap
basic_iostream& operator=(const basic_iostream& rhs) = delete;
void swap(basic_iostream& rhs);
};
```

类 basic_iostream 继承了许多函数，这些函数允许读取输入和写入输出到由流缓冲区控制的序列。

### 27.7.2.5.1 basic_iostream 构造函数

```
explicit basic_iostream(basic_streambuf<charT, traits>* sb);
```

- 1. 效果：构造 basic_iostream 类的对象，通过调用 basic_istream<charT, traits>(sb)（27.7.2.1）和 basic_ostream<charT, traits>(sb)（27.7.3.1）为基类赋予初始值。

- 2. 后置条件：rdbuf() == sb 且 gcount() == 0。

```
basic_iostream(basic_iostream&& rhs);
```

- 3. 效果：通过使用 move(rhs) 构造 basic_istream 基类，从右值 rhs 移动构造。

### 27.7.2.5.2 basic_iostream 析构函数

```
virtual ~basic_iostream();
```

- 1. 效果：销毁 basic_iostream 类的对象。

- 2. 备注：不对 rdbuf() 执行任何操作。

### 27.7.2.5.3 basic_iostream 赋值和交换

```
basic_istream& operator=(basic_istream& rhs);
1       Effects: swap(rhs).

void swap(basic_istream& rhs);
2       Effects: Calls basic_istream<charT, traits>::swap(rhs).
```

### 27.7.2.6 右值流提取

```
template <class charT, class traits, class T>
basic_istream<charT, traits>&
operator>>(basic_istream<charT, traits>&& is, T&& x);
1       Effects: is >> x

2       Returns: is
```

## 27.7.3 输出流

头文件 <ostream> 定义了一种类型和若干函数签名，用于控制向流缓冲区输出，以及一个函数模板，用于向流右值插入数据。

### 27.7.3.1 类模板 basic_ostream

```
namespace std {
template <class charT, class traits = char_traits<charT> >
class basic_ostream : virtual public basic_ios<charT, traits> {
public:
// types (inherited from basic_ios (27.5.5)):
typedef charT char_type;
typedef typename traits::int_type int_type;
typedef typename traits::pos_type pos_type;
typedef typename traits::off_type off_type;
typedef typename traits::traits_type;

// 27.7.3.2 Constructor/destructor:
explicit basic_ostream(basic_streambuf<char_type, traits>* sb);
virtual ~basic_ostream();

// 27.7.3.4 Prefix/suffix:
class sentry;

// 27.7.3.6 Formatted output:
basic_ostream<charT, traits>& operator<<(
basic_ostream<charT, traits>& (*pf)(basic_ostream<charT, traits>&));
basic_ostream<charT, traits>& operator<<(
basic_ostream<charT, traits>& (*pf)(basic_ios<charT, traits>&));
basic_ostream<charT, traits>& operator<<(bool n);
basic_ostream<charT, traits>& operator<<(short n);
basic_ostream<charT, traits>& operator<<(unsigned short n);
basic_ostream<charT, traits>& operator<<(int n);
basic_ostream<charT, traits>& operator<<(unsigned int n);
```

```
basic_ostream<charT, traits>& operator<<(long n);
basic_ostream<charT, traits>& operator<<(unsigned long n);
basic_ostream<charT, traits>& operator<<(long long n);
basic_ostream<charT, traits>& operator<<(unsigned long long n);
basic_ostream<charT, traits>& operator<<(float f);
basic_ostream<charT, traits>& operator<<(double f);
basic_ostream<charT, traits>& operator<<(long double f);

basic_ostream<charT, traits>& operator<<(const void* p);
basic_ostream<charT, traits>& operator<<(
    basic_streambuf<charT, traits>* sb);
```

```
// 27.7.3.7 Unformatted output:
basic_ostream<charT, traits>& put(char_type c);
basic_ostream<charT, traits>& write(const char_type* s, streamsize n);
basic_ostream<charT, traits>& flush();
```

```
// 27.7.3.5 tellp:
pos_type tellp();
basic_ostream<charT, traits>& seekp(pos_type);
basic_ostream<charT, traits>& seekp(off_type, ios_base::seekdir);
```

```
protected:
basic_ostream(const basic_ostream& rhs) = delete;
basic_ostream(basic_ostream& rhs);
```

```
// 27.7.3.3 Assign/swap
basic_ostream& operator=(basic_ostream& rhs) = delete;
basic_ostream& operator=(const basic_ostream& rhs);
void swap(basic_ostream& rhs);
};
```

```
// 27.7.3.6.4 character inserters
template <class charT, class traits>
basic_ostream<charT, traits>& operator<<(basic_ostream<charT, traits>&,
    charT);
template <class charT, class traits>
basic_ostream<charT, traits>& operator<<(basic_ostream<charT, traits>&,
    char);
template <class traits>
basic_ostream<char, traits>& operator<<(basic_ostream<char, traits>&,
    char);
```

```
// signed and unsigned
template <class traits>
basic_ostream<char, traits>& operator<<(basic_ostream<char, traits>&,
    signed char);
template <class traits>
basic_ostream<char, traits>& operator<<(basic_ostream<char, traits>&,
    unsigned char);
```

```
template <class charT, class traits>
basic_ostream<charT, traits>& operator<<(basic_ostream<charT, traits>&,
    const charT*);
template <class charT, class traits>
```

