

效果：以本条款（27.8.2, 27.9.2）中为从 basic_streambuf 派生的每个类单独定义的方式，更改一个或多个受控序列中的流位置。

默认行为：返回 pos_type(off_type(-1))。

```
int sync();
```

效果：将受控序列与数组同步。也就是说，如果 pbase() 不为空，则 pbase() 和 pptr() 之间的字符将被写入受控序列。随后可根据需要重置指针。

返回：失败时返回 -1。构成失败的情况由每个派生类确定（27.9.2.4）。

默认行为：返回零。

## 27.6.3.4.3 取值区域

[streambuf.virt.get]

```
streamsize showmanyc();
```

返回：序列中可用字符数量的估计值，或 -1。如果返回正值，则在从流中提取至少那么多字符之前，连续调用 underflow() 不会返回 traits::eof()。如果 showmanyc() 返回 -1，则对 underflow() 或 uflow() 的调用将失败。

默认行为：返回零。

备注：使用 traits::eof()。

```
streamsize xsgetn(char_type* s, streamsize n);
```

效果：将最多 n 个字符分配给以 s 指定的第一个元素为首的数组的连续元素。所分配的字符仿佛通过反复调用 sbumpc() 从输入序列读取。当分配了 n 个字符或调用 sbumpc() 将返回 traits::eof() 时，分配停止。

返回：分配的字符数。

备注：使用 traits::eof()。

```
int_type underflow();
```

备注：basic_streambuf 的公共成员仅在 gptr() 为空或 gptr() >= egptr() 时调用此虚函数。

返回：traits::to_int_type(c)，其中 c 是待处理序列的第一个字符，且不移动输入序列位置超过它。如果待处理序列为空，则该函数返回 traits::eof() 以指示失败。

字符的待处理序列定义为以下内容的连接：

- 如果 gptr() 为空则为空序列，否则为 [gptr(), egptr()) 中的字符，随后是
- 从输入序列读取的一些（可能为空）字符序列。

结果字符是待处理序列的第一个字符（如果非空），否则是将从输入序列读取的下一个字符。

备份序列如果 eback() 为空则为空序列，否则为 [eback(), gptr()) 中的字符。

300) showmanyc 的词素是 "es-how-many-see"，而非 "show-manic"。

301) underflow 或 uflow 可能通过过早抛出异常而失败。其意图不仅是调用不会返回 eof()，而且它们会“立即”返回。

302) 从 basic_streambuf 派生的类可以通过覆盖基类中的这些定义，提供实现 xsgetn() 和 xsputn() 的更高效方式。

效果：该函数设置 gptr() 和 egptr()，使得如果待处理序列非空，则 egptr() 不为空且 [gptr(), egptr()) 中的字符是待处理序列中的字符，否则 gptr() 为空或 gptr() == egptr()。如果 eback() 和 gptr() 都不为空，则该函数对其内容不做限制，但“常规备份条件”是以下情况之一：
- 备份序列包含至少 gptr() - eback() 个字符，在这种情况下 [eback(), gptr()) 中的字符与备份序列的最后 gptr() - eback() 个字符一致，或
- [gptr() - n, gptr()) 中的字符与备份序列一致（其中 n 是备份序列的长度）。

默认行为：返回 traits::eof()。

```
int_type uflow();
```

要求：约束与 underflow() 相同，但结果字符应从待处理序列传输到备份序列，且在传输前待处理序列不得为空。

默认行为：调用 underflow()。如果 underflow() 返回 traits::eof()，则返回 traits::eof()。否则，返回 traits::to_int_type(*gptr()) 的值并递增输入序列的下一个指针的值。

返回：traits::eof() 以指示失败。

## 27.6.3.4.4 回退

```
int_type pbackfail(int_type c = traits::eof());
```

备注：basic_streambuf 的公共函数仅在 gptr() 为空、gptr() == eback() 或 traits::eq(traits::to_char_type(c), gptr()[-1]) 返回 false 时调用此虚函数。其他调用也应满足该约束。

待处理序列定义与 underflow() 相同，但有以下修改：
- 如果 traits::eq_int_type(c, traits::eof()) 返回 true，则在确定待处理序列之前，输入序列回退一个字符。
- 如果 traits::eq_int_type(c, traits::eof()) 返回 false，则 c 被前置。输入序列是否回退或以其他方式修改未指定。

后条件：返回时，gptr()、eback() 和 pptr() 的约束与 underflow() 相同。

返回：traits::eof() 以指示失败。失败可能是因为输入序列无法回退，或出于其他原因无法将指针设置为与约束一致。pbackfail() 仅在回退确实失败时调用。

返回：除 traits::eof() 以外的某个值以指示成功。

默认行为：返回 traits::eof()。

## 27.6.3.4.5 存放区域

```
streamsize xsputn(const char_type* s, streamsize n);
```

效果：将最多 n 个字符写入输出序列，仿佛通过反复调用 sputc(c)。写入的字符从以 s 指定的第一个元素为首的数组的连续元素获得。当写入了 n 个字符或调用 sputc(c) 将返回 traits::eof() 时，写入停止。当 pptr() == epptr() 变为 true 时，该函数是否调用 overflow() 或通过其他方式实现相同效果未指定。

返回：写入的字符数。

```
int_type overflow(int_type c = traits::eof());
```

效果：消耗待处理序列字符的某个初始子序列。待处理序列效果定义为以下内容的连接：

- 如果 pbase() 不为空则为空序列，否则为从 pbase() 开始的 pptr() - pbase() 个字符，随后是
- 如果 traits::eq_int_type(c, traits::eof()) 返回 true 则为空序列，否则为由 c 组成的序列。

备注：成员函数 sputc() 和 sputn() 在无法在输出缓冲区中找到足够容纳参数字符序列的空间时调用此函数。

要求：此虚函数的每个覆盖定义都应遵守以下约束：

- 1. 消耗一个字符对关联输出序列的影响已指定。
- 2. 设 r 为待处理序列中未消耗的字符数。如果 r 非零，则应设置 pbase() 和 pptr()，使得：pptr() - pbase() == r 且从 pbase() 开始的 r 个字符是关联输出流。如果 r 为零（待处理序列的所有字符均已消耗），则 pbase() 设置为 nullptr，或 pbase() 和 pptr() 均设置为相同的非空值。
- 3. 如果向关联输出流追加某个字符失败，或无法根据上述规则建立 pbase() 和 pptr()，则该函数可能失败。

返回：如果函数失败，则返回 traits::eof() 或抛出异常。

否则，返回除 traits::eof() 以外的某个值以指示成功。304

默认行为：返回 traits::eof()。

## 27.7 格式化和操纵器

### 27.7.1 头部 <istream> 概要

```
namespace std {
template <class charT, class traits = char_traits<charT>>
class basic_istream;
using istream = basic_istream<char>;
using wistream = basic_istream<wchar_t>;

template <class charT, class traits = char_traits<charT>>
class basic_iostream;
using iostream = basic_iostream<char>;
using wiostream = basic_iostream<wchar_t>;

template <class charT, class traits>
basic_istream<charT, traits>& ws(basic_istream<charT, traits>& is);
```

303) 也就是说，对于本条款（27.8.2, 27.9.2）中从 basic_streambuf 实例派生的每个类，都给出了消耗字符如何影响关联输出序列的规范。对程序定义的类没有要求。

304) 通常 overflow 返回 c 以指示成功，但当 traits::eq_int_type(c, traits::eof()) 返回 true 时除外，此时它返回 traits::not_eof(c)。

