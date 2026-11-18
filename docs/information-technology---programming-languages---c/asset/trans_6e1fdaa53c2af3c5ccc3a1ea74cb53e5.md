
效果：*this 和 rhs* 的状态将被交换，但 rdbuf() 将返回函数调用前返回的相同值，且 rhs.rdbuf() 将返回函数调用前返回的相同值。

```
void set_rdbuf(basic_streambuf<charT, traits>* sb);
```

- 22 要求：sb != nullptr。
- 23 效果：将 sb 指向的 basic_streambuf 对象与此流关联，而不调用 clear()。
- 24 后置条件：rdbuf() == sb。
- 25 抛出：无。

### 27.5.5.4 basic_ios 标志函数

```
explicit operator bool() const;

Returns: !fail().
```

```
bool operator!() const;

Returns: fail().
```

```
iostate rdstate() const;

Returns: The error state of the stream buffer.
```

```
void clear(iostate state = goodbit);

Postcondition: If rdbuf() != 0 then state == rdstate(); otherwise rdstate() == (state | ios_base::badbit).
```

效果：如果 ((state | rdbuf() ? goodbit : badbit)) & exceptions() == 0，则返回。否则，该函数抛出一个 basic_ios::failure (27.5.3.1.1) 类的对象，使用实现定义的参数值构造。

```
void setstate(iostate state);

Effects: Calls clear(rdstate() | state) (which may throw basic_ios::failure (27.5.3.1.1)).
```

```
bool good() const;

Returns: rdstate() == 0.
```

```
bool eof() const;

Returns: true if eofbit is set in rdstate().
```

```
bool fail() const;

Returns: true if failbit or badbit is set in rdstate().
```

```
bool bad() const;

Returns: true if badbit is set in rdstate().
```

```
iostate exceptions() const;

Returns: A mask that determines what elements set in rdstate() cause exceptions to be thrown.
```

303) 对 fail() 也检查 badbit 是历史惯例。

```
void exceptions(iostate except);
```

后置条件：except == exceptions()。

效果：调用 clear(rdstate())。

## 27.5.6 ios_base 操纵符

### 27.5.6.1 fmtflags 操纵符

```
ios_base& boolalpha(ios_base& str);
```

效果：调用 str.setf(ios_base::boolalpha)。

返回：str。

```
ios_base& noboolalpha(ios_base& str);
```

效果：调用 str.unsetf(ios_base::boolalpha)。

返回：str。

```
ios_base& showbase(ios_base& str);
```

效果：调用 str.setf(ios_base::showbase)。

返回：str。

```
ios_base& noshowbase(ios_base& str);
```

效果：调用 str.unsetf(ios_base::showbase)。

返回：str。

```
ios_base& showpoint(ios_base& str);
```

效果：调用 str.setf(ios_base::showpoint)。

返回：str。

```
ios_base& noshowpoint(ios_base& str);
```

效果：调用 str.unsetf(ios_base::showpoint)。

返回：str。

```
ios_base& showpos(ios_base& str);
```

效果：调用 str.setf(ios_base::showpos)。

返回：str。

```
ios_base& noshowpos(ios_base& str);
```

效果：调用 str.unsetf(ios_base::showpos)。

返回：str。

```
ios_base& skipws(ios_base& str);
```

- 17 效果：调用 str.setf(ios_base::skipws)。
- 18 返回：str。

```
ios_base& noskipws(ios_base& str);
```

- 19 效果：调用 str.unsetf(ios_base::skipws)。
- 20 返回：str。

```
ios_base& uppercase(ios_base& str);
```

- 21 效果：调用 str.setf(ios_base::uppercase)。
- 22 返回：str。

```
ios_base& nouppercase(ios_base& str);
```

- 23 效果：调用 str.unsetf(ios_base::uppercase)。
- 24 返回：str。

```
ios_base& unitbuf(ios_base& str);
```

- 25 效果：调用 str.setf(ios_base::unitbuf)。
- 26 返回：str。

```
ios_base& nounitbuf(ios_base& str);
```

- 27 效果：调用 str.unsetf(ios_base::unitbuf)。
- 28 返回：str。

### 27.5.6.2 adjustfield 操纵符 [adjustfield.manip]

```
ios_base& internal(ios_base& str);
```

- 1 效果：调用 str.setf(ios_base::internal, ios_base::adjustfield)。
- 2 返回：str。

```
ios_base& left(ios_base& str);
```

- 3 效果：调用 str.setf(ios_base::left, ios_base::adjustfield)。
- 4 返回：str。

```
ios_base& right(ios_base& str);
```

- 5 效果：调用 str.setf(ios_base::right, ios_base::adjustfield)。
- 6 返回：str。

### 27.5.6.3 basefield 操纵符 [basefield.manip]

```
ios_base& dec(ios_base& str);
```

- 1 效果：调用 str.setf(ios_base::dec, ios_base::basefield)。
- 2 返回：str。

```
ios_base& hex(ios_base& str);
```

- 3 效果：调用 str.setf(ios_base::hex, ios_base::basefield)。
- 4 返回：str。

```
ios_base& oct(ios_base& str);
```

- 5 效果：调用 str.setf(ios_base::oct, ios_base::basefield)。
- 6 返回：str。

304) 函数签名 dec(ios_base&) 可以由函数签名 basic_ostream& stream::operator<<(ios_base& (*)(ios_base&)) 调用，以允许形式为 cout << dec 的表达式更改存储在 cout 中的格式标志。

### 27.5.6.4 floatfield 操纵符 [floatfield.manip]

```
ios_base& fixed(ios_base& str);
```

- 1 效果：调用 str.setf(ios_base::fixed, ios_base::floatfield)。
- 2 返回：str。

```
ios_base& scientific(ios_base& str);
```

- 3 效果：调用 str.setf(ios_base::scientific, ios_base::floatfield)。
- 4 返回：str。

```
ios_base& hexfloat(ios_base& str);
```

- 5 效果：调用 str.setf(ios_base::fixed | ios_base::scientific, ios_base::floatfield)。
- 6 返回：str。
- 7 [注意：使用 ios_base::hex 指定十六进制浮点格式的更明显用法会更改现有明确定义程序的含义。C++2003 对 fixed 和 scientific 的组合没有赋予含义。——结束注意]

```
ios_base& defaultfloat(ios_base& str);
```

- 8 效果：调用 str.unsetf(ios_base::floatfield)。
- 9 返回：str。

### 27.5.6.5 错误报告 [error.reporting]

```
error_code make_error_code(io_errc e);
```

- 1 返回：error_code(static_cast<int>(e), iostream_category())。

```
error_condition make_error_condition(io_errc e);
```

- 2 返回：error_condition(static_cast<int>(e), iostream_category())。

```
const error_category& iostream_category();
```

返回：对派生自 error_category 类的类型的对象的引用。

该对象的 default_error_condition 和 equivalent 虚函数的行为应符合 error_category 类的规定。该对象的 name 虚函数应返回指向字符串 "iostream" 的指针。

## 27.6 流缓冲区

### 27.6.1 概述

头文件 <streambuf> 概要

```
namespace std {
template <class charT, class traits = char_traits<charT> >
class basic_streambuf;
typedef basic_streambuf<char> streambuf;
typedef basic_streambuf<wchar_t> wstreambuf;
}
```

- 1 头文件 <streambuf> 定义了控制来自字符序列的输入和输出到字符序列的类型。

### 27.6.2 流缓冲区要求

- 1 流缓冲区可以对其控制的序列施加各种约束。一些约束为：

  - 受控输入序列可能不可读。
  - 受控输出序列可能不可写。
  - 受控序列可以与其他字符序列表示的内容相关联，例如外部文件。
  - 受控序列可以直接与相关联的序列进行读写操作。
  - 受控序列可以限制程序如何从序列读取字符、向序列写入字符、将字符放回输入序列，或更改流位置。

- 2 每个序列由三个指针特征描述，如果非空，则都指向同一个 charT 数组对象。该数组对象在任一时刻表示序列中的一个（子）序列。对序列执行的操作会更改存储在这些指针中的值，直接与相关联的序列进行读写，并根据需要更改“流位置”和转换状态，以维持这种子序列关系。三个指针为：

  - 开始指针，即数组中最低元素地址（此处称为 xbeg）；
  - 下一个指针，即当前读写候选的下一个元素地址（此处称为 xnext）；
  - 结束指针，即数组末尾之后的第一个元素地址（此处称为 xend）。

- 3 对于序列的任意三个指针集合，以下语义约束始终适用，使用上述给出的指针名称：

  - 如果 xnext 不是空指针，则 xbeg 和 xend 也应为指向同一 charT 数组的非空指针，如上所述；否则，xbeg 和 xend 也应为空。
