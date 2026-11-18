

## 30.8 String-based streams

### 30.8.1 Header <sstream> synopsis

```
namespace std {
  template <class charT, class traits = char_traits<charT>,
            class Allocator = allocator<charT>>
    class basic_stringbuf;

  using stringbuf  = basic_stringbuf<char>;
  using wstringbuf = basic_stringbuf<wchar_t>;

  template <class charT, class traits = char_traits<charT>,
            class Allocator = allocator<charT>>
    class basic_istringstream;

  using istringstream  = basic_istringstream<char>;
  using wistringstream = basic_istringstream<wchar_t>;

  template <class charT, class traits = char_traits<charT>,
            class Allocator = allocator<charT>>
    class basic_ostringstream;

  using ostringstream  = basic_ostringstream<char>;
  using wostringstream = basic_ostringstream<wchar_t>;

  template <class charT, class traits = char_traits<charT>,
            class Allocator = allocator<charT>>
    class basic_stringstream;

  using stringstream  = basic_stringstream<char>;
  using wstringstream = basic_stringstream<wchar_t>;
}
```

1 头文件 <sstream> 定义了四个类模板和八种类型，用于将流缓冲区与 basic_string 类的对象关联，如 24.3 中所述。

### 30.8.2 Class template basic_stringbuf

```
namespace std {
  template <class charT, class traits = char_traits<charT>,
            class Allocator = allocator<charT>>
    class basic_stringbuf : public basic_streambuf<charT, traits> {
    public:
      using char_type   = charT;
      using int_type    = typename traits::int_type;
      using pos_type    = typename traits::pos_type;
      using off_type    = typename traits::off_type;
      using traits_type = traits;
      using allocator_type = Allocator;

    // 30.8.2.1, constructors
    explicit basic_stringbuf(
      ios_base::openmode which = ios_base::in | ios_base::out);
    explicit basic_stringbuf(
      const basic_stringbuf<charT, traits, Allocator>& str,
      ios_base::openmode which = ios_base::in | ios_base::out);
    basic_stringbuf(basic_stringbuf<charT, traits>&& rhs);
    basic_stringbuf(basic_stringbuf&& rhs);
```

```
// 30.8.2.2, assign and swap
basic_stringbuf& operator=(const basic_stringbuf& rhs) = delete;
basic_stringbuf& operator=(basic_stringbuf&& rhs);
void swap(basic_stringbuf& rhs);
```

```
// 30.8.2.3, get and set
basic_string<charT, traits, Allocator> str() const;
void str(const basic_string<charT, traits, Allocator>& s);
```

```
protected:
// 30.8.2.4, overridden virtual functions
int_type underflow() override;
int_type pbackfail(int_type c = traits::eof()) override;
int_type overflow(int_type c = traits::eof()) override;
basic_streambuf<charT, traits>* setbuf(charT* s, streamsize) override;
pos_type seekoff(off_type off, ios_base::seekdir way,
ios_base::openmode which = ios_base::in | ios_base::out) override;
pos_type seekpos(pos_type sp,
ios_base::openmode which = ios_base::in | ios_base::out) override;
```

```
private:
ios_base::openmode mode; // exposition only
};
```

```
template <class charT, class traits, class Allocator>
void swap(basic_stringbuf<charT, traits, Allocator>& x,
basic_stringbuf<charT, traits, Allocator>& y);
}
```

1 类 basic_stringbuf 派生自 basic_streambuf，用于将可能的输入序列和可能的输出序列与任意字符序列关联。该序列可以从 basic_string 类的对象初始化，也可以作为该类的对象提供。

2 为便于说明，此处维护的数据呈现为：

- (2.1) — ios_base::openmode mode，如果可以读取输入序列，则设置 in；如果可以写入输出序列，则设置 out。

### 30.8.2.1 basic_stringbuf constructors [stringbuf.cons]

- 1 效果：构造 basic_stringbuf 类的对象，使用 basic_streambuf()（30.6.3.1）初始化基类，并使用 which 初始化 mode。

- 2 后置条件：str() == ""。

```
explicit basic_stringbuf(const basic_string<charT, traits, Allocator>& s,
ios_base::openmode which = ios_base::in | ios_base::out);
```

- 3 效果：构造 basic_stringbuf 类的对象，使用 basic_streambuf()（30.6.3.1）初始化基类，并使用 which 初始化 mode。然后调用 str(s)。

```
basic_stringbuf(basic_stringbuf&& rhs);
```

- 4 效果：从右值 rhs 移动构造。在 *this 中，序列指针（eback()、gptr()、egptr()、pbase()、pptr()、epptr()）是否获得 rhs 之前的值由实现定义。无论是否获得，构造完成后，*this 和 rhs 引用独立的缓冲区（如果有的话）。rhs 的 openmode、区域设置和其他任何状态也会被复制。

- 5 后置条件：设 rhs_p 表示此构造之前 rhs 的状态，rhs_a 表示此构造之后 rhs 的状态。

- (5.1) — str() == rhs_p.str()
- (5.2) — gptr() - eback() == rhs_p.gptr() - rhs_p.eback()
- (5.3) — egptr() - eback() == rhs_p.egptr() - rhs_p.eback()
- (5.4) — pptr() - pbase() == rhs_p.pptr() - rhs_p.pbase()
- (5.5) — epptr() - pbase() == rhs_p.epptr() - rhs_p.pbase()
- (5.6) — 如果 (eback())，则 eback() != rhs_a.eback()
- (5.7) — 如果 (gptr())，则 gptr() != rhs_a.gptr()
- (5.8) — 如果 (egptr())，则 egptr() != rhs_a.egptr()
- (5.9) — 如果 (pbase())，则 pbase() != rhs_a.pbase()
- (5.10) — 如果 (pptr())，则 pptr() != rhs_a.pptr()
- (5.11) — 如果 (epptr())，则 epptr() != rhs_a.epptr()

### 30.8.2.2 Assign and swap

```
basic_stringbuf& operator=(basic_stringbuf&& rhs);
```

- 1 效果：移动赋值后，*this 具有如果从 rhs 移动构造而来时应具有的可观察状态（参见 30.8.2.1）。

- 2 返回：*this。

```
void swap(basic_stringbuf& rhs);
```

- 3 效果：交换 *this 和 rhs 的状态。

```
template <class charT, class traits, class Allocator>
void swap(basic_stringbuf<charT, traits, Allocator>& x,
         basic_stringbuf<charT, traits, Allocator>& y);
```

- 4 效果：等效于 x.swap(y)。

### 30.8.2.3 Member functions

```
basic_string<charT, traits, Allocator> str() const;
```

- 1 返回：一个 basic_string 对象，其内容等于 basic_stringbuf 底层字符序列。如果 basic_stringbuf 仅在输入模式下创建，则生成的 basic_string 包含范围 [eback(), egptr()) 中的字符序列。如果创建 basic_stringbuf 时 which & ios_base::out 非零，则生成的 basic_string 包含范围 [pbase(), high_mark) 中的字符序列，其中 high_mark 表示缓冲区中最高初始化字符之后的位置。字符可以通过向流写入、使用 basic_string 构造 basic_stringbuf，或调用 str(basic_string) 成员函数来初始化。在调用 str(basic_string) 成员函数的情况下，调用之前初始化的所有字符现在被视为未初始化（除了由新 basic_string 重新初始化的字符）。否则，basic_stringbuf 既未以输入模式也未以输出模式创建，将返回一个长度为零的 basic_string。

```
void str(const basic_string<charT, traits, Allocator>& s);
```

- 2 效果：将 s 的内容复制到 basic_stringbuf 底层字符序列，并根据 mode 初始化输入和输出序列。

- 3 后置条件：如果 mode & ios_base::out 非零，则 pbase() 指向第一个底层字符，且 epptr() > pbase() + s.size() 成立；此外，如果 mode & ios_base::ate 非零，则 pptr() == pbase() + s.size() 成立，否则 pptr() == pbase() 为真。如果 mode & ios_base::in 非零，则 eback() 指向第一个底层字符，且 gptr() == eback() 和 egptr() == eback() + s.size() 均成立。

### 30.8.2.4 Overridden virtual functions [stringbuf.virtuals]

```
int_type underflow() override;
```

- 1 返回：如果输入序列有可用的读取位置，则返回 traits::to_int_type(*gptr())。否则，返回 traits::eof()。底层缓冲区中任何已初始化的字符都被视为输入序列的一部分。

```
int_type pbackfail(int_type c = traits::eof()) override;
```

- 2 效果：如果可能，以三种方式之一将 c 指定的字符放回输入序列：

- (2.1) — 如果 traits::eq_int_type(c, traits::eof()) 返回 false，且输入序列有可用的回退位置，且 traits::eq(to_char_type(c), gptr()[-1]) 返回 true，则将 gptr() - 1 赋给 gptr()。返回：c。

- (2.2) — 如果 traits::eq_int_type(c, traits::eof()) 返回 false，且输入序列有可用的回退位置，且 mode & ios_base::out 非零，则将 c 赋给 *--gptr()。返回：c。

- (2.3) — 如果 traits::eq_int_type(c, traits::eof()) 返回 true，且输入序列有可用的回退位置，则将 gptr() - 1 赋给 gptr()。返回：traits::not_eof(c)。

- 3 返回：如上所述，或返回 traits::eof() 以指示失败。

- 4 备注：如果函数可以以多种方式之一成功，则选择哪种方式未指定。

```
int_type overflow(int_type c = traits::eof()) override;
```

- 5 效果：如果可能，以两种方式之一将 c 指定的字符追加到输出序列：

- (5.1) — 如果 traits::eq_int_type(c, traits::eof()) 返回 false，且输出序列有可用的写入位置，或函数使写入位置可用（如下所述），则通过返回 c 表示成功。

- (5.2) — 如果 traits::eq_int_type(c, traits::eof()) 返回 true，则没有字符可追加。通过返回不等于 traits::eof() 的值表示成功。

- 6 备注：函数可能会因任何调用而更改可用的写入位置数量。

- 7 返回：如上所述，或返回 traits::eof() 以指示失败。

- 8 只有当 (mode & ios_base::out) != 0 时，函数才能使写入位置可用。要使写入位置可用，函数会重新分配（或最初分配）一个数组对象，其元素数量足以容纳当前数组对象（如果有），再加上至少一个额外的写入位置。

