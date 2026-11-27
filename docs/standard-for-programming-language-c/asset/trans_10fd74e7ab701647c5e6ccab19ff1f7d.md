

效果：*this 和 rhs 的状态将被交换，但 rdbuf() 将返回函数调用前返回的相同值，且 rhs.rdbuf() 将返回函数调用前返回的相同值。

`void set_rdbuf(basic_streambuf<charT, traits>* sb);`

要求：sb != nullptr。

效果：将 sb 指向的 basic_streambuf 对象与此流关联，而不调用 clear()。

后置条件：rdbuf() == sb。

抛出：无。

### 27.5.5.4 basic_ios 标志函数 [iosstate.flags]

`explicit operator bool() const;`

- 1. 返回：!fail()。

`bool operator!() const;`

- 2. 返回：fail()。

`iostate rdstate() const;`

- 3. 返回：流缓冲区的错误状态。

`void clear(iostate state = goodbit);`

- 4. 后置条件：如果 rdbuf() != 0，则 state == rdstate()；否则 rdstate() == (state | ios_base::badbit)。

- 5. 效果：如果 ((state | rdbuf()) ? goodbit : badbit)) & exceptions() == 0，则返回。否则，该函数抛出类 basic_ios::failure (27.5.3.1.1) 的对象，使用实现定义的参数值构造。

`void setstate(iostate state);`

- 6. 效果：调用 clear(rdstate() | state)（可能抛出 basic_ios::failure (27.5.3.1.1)）。

`bool good() const;`

- 7. 返回：rdstate() == 0

`bool eof() const;`

- 8. 返回：如果 rdstate() 中设置了 eofbit，则为 true。

`bool fail() const;`

- 9. 返回：如果 rdstate() 中设置了 failbit 或 badbit，则为 true。297

`bool bad() const;`

- 10. 返回：如果 rdstate() 中设置了 badbit，则为 true。

`iostate exceptions() const;`

- 11. 返回：一个掩码，用于确定 rdstate() 中设置的哪些元素会导致抛出异常。

`void exceptions(iostate except);`

297) 在 fail() 中也检查 badbit 是历史惯例。

后置条件：except == exceptions()。
效果：调用 clear(rdstate())。

## 27.5.6 ios_base 操纵符

### 27.5.6.1 fmtflags 操纵符 [fmtflags.manip]

```
[std.ios.manip]
[fmtflags.manip]
```

`ios_base& boolalpha(ios_base& str);`

- 1. 效果：调用 str.setf(ios_base::boolalpha)。
- 2. 返回：str。

`ios_base& noboolalpha(ios_base& str);`

- 3. 效果：调用 str.unsetf(ios_base::boolalpha)。
- 4. 返回：str。

`ios_base& showbase(ios_base& str);`

- 5. 效果：调用 str.setf(ios_base::showbase)。
- 6. 返回：str。

`ios_base& noshowbase(ios_base& str);`

- 7. 效果：调用 str.unsetf(ios_base::showbase)。
- 8. 返回：str。

`ios_base& showpoint(ios_base& str);`

- 9. 效果：调用 str.setf(ios_base::showpoint)。
- 10. 返回：str。

`ios_base& noshowpoint(ios_base& str);`

- 11. 效果：调用 str.unsetf(ios_base::showpoint)。
- 12. 返回：str。

`ios_base& showpos(ios_base& str);`

- 13. 效果：调用 str.setf(ios_base::showpos)。
- 14. 返回：str。

`ios_base& noshowpos(ios_base& str);`

- 15. 效果：调用 str.unsetf(ios_base::showpos)。
- 16. 返回：str。

`ios_base& skipws(ios_base& str);`

- 17. 效果：调用 str.setf(ios_base::skipws)。
- 18. 返回：str。

`ios_base& noskipws(ios_base& str);`

- 19. 效果：调用 str.unsetf(ios_base::skipws)。
- 20. 返回：str。

`ios_base& uppercase(ios_base& str);`

- 21. 效果：调用 str.setf(ios_base::uppercase)。
- 22. 返回：str。

`ios_base& nouppercase(ios_base& str);`

- 23. 效果：调用 str.unsetf(ios_base::uppercase)。
- 24. 返回：str。

`ios_base& unitbuf(ios_base& str);`

- 25. 效果：调用 str.setf(ios_base::unitbuf)。
- 26. 返回：str。

`ios_base& nounitbuf(ios_base& str);`

- 27. 效果：调用 str.unsetf(ios_base::unitbuf)。
- 28. 返回：str。

### 27.5.6.2 adjustfield 操纵符 [adjustfield.manip]

`ios_base& internal(ios_base& str);`

- 1. 效果：调用 str.setf(ios_base::internal, ios_base::adjustfield)。
- 2. 返回：str。

`ios_base& left(ios_base& str);`

- 3. 效果：调用 str.setf(ios_base::left, ios_base::adjustfield)。
- 4. 返回：str。

`ios_base& right(ios_base& str);`

- 5. 效果：调用 str.setf(ios_base::right, ios_base::adjustfield)。
- 6. 返回：str。

### 27.5.6.3 basefield 操纵符 [basefield.manip]

`ios_base& dec(ios_base& str);`

- 1. 效果：调用 str.setf(ios_base::dec, ios_base::basefield)。
- 2. 返回：str。298)

`ios_base& hex(ios_base& str);`

- 3. 效果：调用 str.setf(ios_base::hex, ios_base::basefield)。
- 4. 返回：str。

`ios_base& oct(ios_base& str);`

- 5. 效果：调用 str.setf(ios_base::oct, ios_base::basefield)。
- 6. 返回：str。

### 27.5.6.4 floatfield 操纵符 [floatfield.manip]

`ios_base& fixed(ios_base& str);`

298) 函数签名 dec(ios_base&) 可以由函数签名 basic_ostream& stream::operator<<(ios_base& (*)(ios_base&)) 调用，以允许形式为 cout << dec 的表达式更改存储在 cout 中的格式标志。

- 效果：调用 str.setf(ios_base::fixed, ios_base::floatfield)。
- 返回：str。

`ios_base& scientific(ios_base& str);`

- 效果：调用 str.setf(ios_base::scientific, ios_base::floatfield)。
- 返回：str。

`ios_base& hexfloat(ios_base& str);`

- 效果：调用 str.setf(ios_base::fixed | ios_base::scientific, ios_base::floatfield)。
- 返回：str。

> [ 注：使用 ios_base::hex 指定十六进制浮点格式的更明显用法会更改现有定义良好的程序的含义。C++ 2003 对 fixed 和 scientific 的组合没有定义含义。—— 结束注 ]

`ios_base& defaultfloat(ios_base& str);`

- 效果：调用 str.unsetf(ios_base::floatfield)。
- 返回：str。

### 27.5.6.5 错误报告

`error_code make_error_code(io_errc e) noexcept;`

- 1. 返回：error_code(static_cast<int>(e), iostream_category())。

`error_condition make_error_condition(io_errc e) noexcept;`

- 2. 返回：error_condition(static_cast<int>(e), iostream_category())。

`const error_category& iostream_category() noexcept;`

- 3. 返回：对从类 error_category 派生的类型的对象的引用。
- 4. 该对象的 default_error_condition 和等效虚函数应按类 error_category 的规定行为。该对象的 name 虚函数应返回指向字符串 "iostream" 的指针。

## 27.6 流缓冲区

### 27.6.1 头文件 <streambuf> 概要

```
namespace std {
template <class charT, class traits = char_traits<charT>>
class basic_streambuf;
using streambuf = basic_streambuf<char>;
using wstreambuf = basic_streambuf<wchar_t>;
}
```

1 头文件 <streambuf> 定义了控制字符序列输入和输出的类型。

### 27.6.2 流缓冲区要求

流缓冲区可以对其控制的序列施加各种约束。一些约束为：

- (1.1) 受控输入序列可能不可读。
- (1.2) 受控输出序列可能不可写。
- (1.3) 受控序列可以与字符序列的其他表示（如外部文件）的内容关联。
- (1.4) 受控序列可以支持直接与关联序列进行操作。
- (1.5) 受控序列可以对程序如何从序列读取字符、向序列写入字符、将字符放回输入序列或更改流位置施加限制。

2 每个序列由三个指针特征，如果非空，则都指向同一个 charT 数组对象。该数组对象在任何时刻都表示序列中的一个（子）序列。对序列执行的操作会更改存储在这些指针中的值，直接与关联序列进行读写，并根据需要更改“流位置”和转换状态，以维持这种子序列关系。三个指针为：

- (2.1) 开始指针，即数组中最低元素地址（此处称为 xbeg）；
- (2.2) 下一个指针，即当前读写候选的下一个元素地址（此处称为 xnext）；
- (2.3) 结束指针，即数组末尾之后的第一个元素地址（此处称为 xend）。

3 对于序列的任何三个指针集合，以下语义约束始终适用，使用上述给定的指针名称：

- (3.1) 如果 xend 不是空指针，则 xbeg 和 xend 也应为指向同一 charT 数组的非空指针，如上所述；否则，xbeg 和 xend 也应为空。
- (3.2) 如果 xnext 不是空指针且对于输出序列 xnext < xend，则可用写入位置。在此情况下，*xnext 应可作为下一个要写入（放入或存储字符值到）序列的元素进行赋值。
- (3.3) 如果 xnext 不是空指针且对于输入序列 xbeg < xnext，则可用回退位置。在此情况下，xnext[-1] 应有定义的值，并且是要存储放回输入序列的字符的下一个（前一个）元素。
- (3.4) 如果 xnext 不是空指针且对于输入序列 xnext < xend，则可用读取位置。在此情况下，*xnext 应有定义的值，并且是要从序列读取（获取或获得字符值）的下一个元素。

### 27.6.3 类模板 basic_streambuf [streambuf]

```
namespace std {
template <class charT, class traits = char_traits<charT>>
class basic_streambuf {
public:
using char_type = charT;
using int_type = typename traits::int_type;
using pos_type = typename traits::pos_type;
using off_type = typename traits::off_type;
using traits_type = traits;

virtual ~basic_streambuf();

// 27.6.3.3.1, locales
locale pubimbue(const locale& loc);
locale getloc() const;

// 27.6.3.2.2, buffer and positioning
basic_streambuf* pubsetbuf(char_type* s, streamsize n);
pos_type pubseekoff(off_type off, ios_base::seekdir way,
ios_base::openmode which
= ios_base::in | ios_base::out);
```

