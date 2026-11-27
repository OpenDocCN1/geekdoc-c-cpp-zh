

效果：通过调用 basic_ostream<charT, traits>::swap(rhs) 和 sb.swap(rhs) 交换 *this 和 rhs 的状态。

```cpp
template <class charT, class traits, class Allocator>
void swap(basic_ostringstream<charT, traits, Allocator>& x,
       basic_ostringstream<charT, traits, Allocator>& y);
```

效果：等价于 x.swap(y)。

### 27.8.4.3 成员函数 [ostringstream.members]

```cpp
basic_stringbuf<charT, traits, Allocator>* rdbuf() const;
```

- 1 返回：const_cast<basic_stringbuf<charT, traits, Allocator>*>(&sb)。

```cpp
basic_stringbuf<charT, traits, Allocator> str() const;
```

- 2 返回：rdbuf()->str()。

```cpp
void str(const basic_string<charT, traits, Allocator>& s);
```

- 3 效果：调用 rdbuf()->str(s)。

## 27.8.5 类模板 basic_stringstream [stringstream]

```cpp
namespace std {
template <class charT, class traits = char_traits<charT>,
         class Allocator = allocator<charT>>
class basic_stringstream : public basic_istream<charT, traits> {
public:
using char_type = charT;
using int_type = typename traits::int_type;
using pos_type = typename traits::pos_type;
using off_type = typename traits::off_type;
using traits_type = traits;
using allocator_type = Allocator;

// 27.8.5.1, constructors
explicit basic_stringstream(
    ios_base::openmode which = ios_base::out | ios_base::in);
explicit basic_stringstream(
    const basic_string<charT, traits, Allocator>& str,
    ios_base::openmode which = ios_base::out | ios_base::in);
basic_stringstream(basic_stringstream&& rhs) = delete;
basic_stringstream(const basic_stringstream& rhs);

// 27.8.5.2, assign and swap
basic_stringstream& operator=(const basic_stringstream& rhs) = delete;
void swap(basic_stringstream& rhs);

// 27.8.5.3, members
basic_stringbuf<charT, traits, Allocator>* rdbuf() const;
basic_string<charT, traits, Allocator> str() const;
void str(const basic_string<charT, traits, Allocator>& str);

private:
basic_stringbuf<charT, traits> sb; // exposition only
};
```

```cpp
template <class charT, class traits, class Allocator>
void swap(basic_stringstream<charT, traits, Allocator>& x,
        basic_stringstream<charT, traits, Allocator>& y);
}
```

1 类模板 basic_stringstream<charT, traits, Allocator> 支持从 basic_string<charT, traits, Allocator> 类的对象进行读取和写入。它使用 basic_stringbuf<charT, traits, Allocator> 对象来控制关联的序列。出于说明目的，此处维护的数据表示为

- (1.1) — sb，stringbuf 对象。

### 27.8.5.1 basic_stringstream 构造函数

```cpp
explicit basic_stringstream(
ios_base::openmode which = ios_base::out | ios_base::in);
```

- 1 效果：构造 basic_stringstream<charT, traits> 类的对象，使用 basic_iostream(&sb) 初始化基类，并使用 basic_stringbuf<charT, traits, Allocator>(which) 初始化 sb。

```cpp
explicit basic_stringstream(
const basic_string<charT, traits, Allocator>& str,
ios_base::openmode which = ios_base::out | ios_base::in);
```

- 2 效果：构造 basic_stringstream<charT, traits> 类的对象，使用 basic_iostream(&sb) 初始化基类，并使用 basic_stringbuf<charT, traits, Allocator>(str, which) 初始化 sb。

```cpp
basic_stringstream(basic_stringstream&& rhs);
```

- 3 效果：从右值 rhs 移动构造。这是通过移动构造基类和包含的 basic_stringbuf 完成的。接下来调用 basic_istream<charT, traits>::set_rdbuf(&sb) 来安装包含的 basic_stringbuf。

### 27.8.5.2 赋值和交换

```cpp
basic_stringstream& operator=(basic_stringstream&& rhs);
```

- 1 效果：从 rhs 的基类和对应成员移动赋值给 *this 的基类和成员。

- 2 返回：*this。

```cpp
void swap(basic_stringstream& rhs);
```

- 3 效果：通过调用 basic_iostream<charT, traits>::swap(rhs) 和 sb.swap(rhs.sb) 交换 *this 和 rhs 的状态。

```cpp
template <class charT, class traits, class Allocator>
void swap(basic_stringstream<charT, traits, Allocator>& x,
        basic_stringstream<charT, traits, Allocator>& y);
```

- 4 效果：等价于 x.swap(y)。

### 27.8.5.3 成员函数

```cpp
basic_stringbuf<charT, traits, Allocator>* rdbuf() const;
```

- 1 返回：const_cast<basic_stringbuf<charT, traits, Allocator>*>(&sb)。

```cpp
basic_string<charT, traits, Allocator> str() const;
```

- 2 返回：rdbuf()->str()。

```cpp
void str(const basic_string<charT, traits, Allocator>& str);
```

- 3 效果：调用 rdbuf()->str(str)。

## 27.9 基于文件的流

### 27.9.1 头文件 <fstream> 概要

```cpp
namespace std {
 template <class charT, class traits = char_traits<charT>>
 class basic_filebuf;
 using filebuf = basic_filebuf<char>;
 using wfilebuf = basic_filebuf<wchar_t>;

 template <class charT, class traits = char_traits<charT>>
 class basic_ifstream;
 using ifstream = basic_ifstream<char>;
 using wifstream = basic_ifstream<wchar_t>;

 template <class charT, class traits = char_traits<charT>>
 class basic_ofstream;
 using ofstream = basic_ofstream<char>;
 using wofstream = basic_ofstream<wchar_t>;

 template <class charT, class traits = char_traits<charT>>
 class basic_fstream;
 using fstream = basic_fstream<char>;
 using wfstream = basic_fstream<wchar_t>;
}
```

1 头文件 <fstream> 定义了四个类模板和八种类型，用于将流缓冲区与文件关联并协助读取和写入文件。

2 [注：类模板 basic_filebuf 将文件视为字节的源或接收器。在使用大字符集的环境中，文件通常保存多字节字符序列，basic_filebuf 对象将这些多字节序列转换为宽字符序列。——注结束]

### 27.9.2 类模板 basic_filebuf

```cpp
namespace std {
 template <class charT, class traits = char_traits<charT>>
 class basic_filebuf : public basic_streambuf<charT, traits> {
 public:
 using char_type = charT;
 using int_type = typename traits::int_type;
 using pos_type = typename traits::pos_type;
 using off_type = typename traits::off_type;
 using traits_type = traits;

 // 27.9.2.1, constructors/destructor
 basic_filebuf();
 basic_filebuf(const basic_filebuf& rhs) = delete;
 basic_filebuf(basic_filebuf&& rhs);
 virtual ~basic_filebuf();
}
```

```cpp
// 27.9.2.2 assign and swap
basic_filebuf& operator=(const basic_filebuf& rhs) = delete;
basic_filebuf& operator=(basic_filebuf&& rhs);
void swap(basic_filebuf& rhs);
```

```cpp
// 27.9.2.3 members
bool is_open() const;
basic_filebuf<charT, traits>* open(const char* s,
                                   ios_base::openmode mode);
basic_filebuf<charT, traits>* open(const string& s,
                                   ios_base::openmode mode);
basic_filebuf<charT, traits>* close();
protected:
// 27.9.2.4 overridden virtual functions
streamsize showmanyc() override;
int_type underflow() override;
int_type uflow() override;
int_type pbackfail(int_type c = traits::eof()) override;
int_type overflow(int_type c = traits::eof()) override;
basic_streambuf<charT, traits>* setbuf(char_type* s,
                                       streamsize n) override;
pos_type seekoff(off_type off, ios_base::seekdir way,
               ios_base::openmode which = ios_base::in | ios_base::out) override;
pos_type seekpos(pos_type sp,
               ios_base::openmode which = ios_base::in | ios_base::out) override;
int sync() override;
void imbue(const locale& loc) override;
};
template <class charT, class traits>
void swap(basic_filebuf<charT, traits>& x,
          basic_filebuf<charT, traits>& y);
}
```

1 类 basic_filebuf<charT, traits> 将输入序列和输出序列都与文件关联。

2 对由 basic_filebuf<charT, traits> 类对象控制的序列进行读取和写入的限制，与使用 C 标准库 FILEs 进行读取和写入的限制相同。

3 特别是：

- (3.1) — 如果文件未打开用于读取，则无法读取输入序列。
- (3.2) — 如果文件未打开用于写入，则无法写入输出序列。
- (3.3) — 为输入序列和输出序列维护一个共同的文件位置。

4 如果 traits::pos_type 是 fpos<traits::state_type>，则 basic_filebuf 的实例按 27.9.2 中描述的行为表现。否则行为未定义。

5 为了支持文件 I/O 和多字节/宽字符转换，转换是使用一个方面（facet）的成员执行的，该方面在后续章节中称为 a_codecvt，获取方式仿佛通过

```cpp
const codecvt<charT, char, typename traits::state_type>& a_codecvt =
```

