
use_facet<codecvt<charT, char, typename traits::state_type>>(getloc());

## 27.9.2.1 basic_filebuf 构造函数 [filebuf.cons]

```
basic_filebuf();
```

- 1 效果：构造 basic_filebuf<charT, traits> 类的对象，使用 basic_streambuf<charT, traits>() 初始化基类（27.6.3.1）。

- 2 后置条件：is_open() == false。

```
basic_filebuf(basic_filebuf&& rhs);
```

- 3 效果：从右值 rhs 移动构造。*this 中的序列指针（eback(), gptr(), pbase(), pptr(), epptr()）是否获得 rhs 曾经拥有的值，由实现定义。无论是否如此，构造后 *this 和 rhs 引用独立的缓冲区（如果有的话）。此外，*this 引用构造前 rhs 引用的文件，而构造后 rhs 不引用任何文件。rhs 的 openmode、区域设置以及任何其他状态也会被复制。

- 4 后置条件：设 rhs_p 表示此构造前 rhs 的状态，rhs_a 表示此构造后 rhs 的状态。

- (4.1) — is_open() == rhs_p.is_open()
- (4.2) — rhs_a.is_open() == false
- (4.3) — gptr() - eback() == rhs_p.gptr() - rhs_p.eback()
- (4.4) — egptr() - eback() == rhs_p.egptr() - rhs_p.eback()
- (4.5) — pptr() - pbase() == rhs_p.pptr() - rhs_p.pbase()
- (4.6) — epptr() - pbase() == rhs_p.epptr() - rhs_p.pbase()
- (4.7) — if (eback()) eback() != rhs_a.eback()
- (4.8) — if (gptr()) gptr() != rhs_a.gptr()
- (4.9) — if (egptr()) egptr() != rhs_a.egptr()
- (4.10) — if (pbase()) pbase() != rhs_a.pbase()
- (4.11) — if (pptr()) pptr() != rhs_a.pptr()
- (4.12) — if (epptr()) epptr() != rhs_a.epptr()

```
virtual ~basic_filebuf();
```

- 5 效果：销毁 basic_filebuf<charT, traits> 类的对象。调用 close()。如果在对象销毁期间（包括对 close() 的调用）发生异常，则捕获该异常但不重新抛出（参见 17.5.5.12）。

## 27.9.2.2 赋值和交换 [filebuf.assign]

```
basic_filebuf& operator=(basic_filebuf&& rhs);
```

- 1 效果：调用 close()，然后从 rhs 移动赋值。移动赋值后，*this 具有的可观察状态与如果从 rhs 移动构造所具有的状态相同（参见 27.9.2.1）。

- 2 返回：*this。

```
void swap(basic_filebuf& rhs);
```

- 3 效果：交换 *this 和 rhs 的状态。

```
template <class charT, class traits>
void swap(basic_filebuf<charT, traits>& x,
       basic_filebuf<charT, traits>& y);
```

效果：仿佛通过 x.swap(y) 调用。

## 27.9.2.3 成员函数

```
bool is_open() const;
```

返回：如果之前的 open 调用成功（返回了非空值）且中间没有调用过 close，则返回 true。

```
basic_filebuf<charT, traits>* open(const char* s,
       ios_base::openmode mode);
```

效果：如果 is_open() != false，则返回空指针。否则，按要求初始化 filebuf。然后，如果可能，打开一个名为 NTBS s 的文件（仿佛通过调用 fopen(s, modstr)）。NTBS modstr 根据 mode & ~ios_base::ate 确定，如表 117 所示。如果 mode 不是表中所示的某些标志组合，则打开失败。

| ios_base 标志组合 | stdio 等价物 |
|---|---|
| binary in out trunc app | |
| + + | "w" |
| + + | "a" |
| + + + | "a" |
| + + + | "w" |
| + + | "r" |
| + + + | "r+" |
| + + + + | "w+" |
| + + + | "a+" |
| + + + | "a+" |
| + + | "wb" |
| + + + | "ab" |
| + + + | "ab" |
| + + + + | "wb" |
| + + | "rb" |
| + + + | "r+b" |
| + + + + | "w+b" |
| + + + + | "a+b" |
| + + + + | "a+b" |

如果打开操作成功且 (mode & ios_base::ate) != 0，则将文件定位到末尾（仿佛通过调用 fseek(file, 0, SEEK_END)）。327)

如果重定位操作失败，则调用 close() 并返回空指针以指示失败。

返回：成功时返回 this，否则返回空指针。

```
basic_filebuf<charT, traits>* open(const string& s,
       ios_base::openmode mode);
```

327) 宏 SEEK_END 已定义，函数签名 fopen(const char*, const char*) 和 fseek(FILE*, long, int) 在 <cstdio> (27.11.1) 中声明。

返回：open(s.c_str(), mode);

```
basic_filebuf<charT, traits>* close();
```

效果：如果 is_open() == false，则返回空指针。如果存在输出区，则调用 overflow(traits::eof()) 刷新字符。如果在 *this 上调用的最后一个虚拟成员函数（在 underflow、overflow、seekoff 和 seekpos 之间）是 overflow，则调用 a_codecvt.unshift（可能多次，以确定终止序列，插入这些字符并再次调用 overflow(traits::eof())）。最后，无论前面的调用是否失败或抛出异常，该函数都会关闭文件（仿佛通过调用 fclose(file)）。如果函数进行的任何调用（包括 fclose）失败，close 通过返回空指针来失败。如果这些调用之一抛出异常，则在关闭文件后捕获并重新抛出该异常。
返回：成功时返回 this，否则返回空指针。
后置条件：is_open() == false。

## 27.9.2.4 被重写的虚函数 [filebuf.virtuals]

```
streamsize showmanyc() override;
```

1 效果：与 basic_streambuf::showmanyc() (27.6.3.4) 的行为相同。
2 备注：如果实现可以确定可以从输入序列读取更多字符，则可能会为该函数签名提供重写定义。

```
int_type underflow() override;
```

3 效果：根据 basic_streambuf<charT, traits>::underflow() 的描述行为，其特殊之处在于：从输入序列读取一系列字符，仿佛是将关联文件读入内部缓冲区（extern_buf），然后仿佛执行以下操作：
```
char extern_buf[XSIZE];
char* extern_end;
charT intern_buf[ISIZE];
charT* intern_end;
codecvt_base::result r =
    a_codecvt.in(state, extern_buf, extern_buf+XSIZE, extern_end,
                 intern_buf, intern_buf+ISIZE, intern_end);
```
此操作应以这样的方式进行，使得类可以恢复 intern_buf 和 intern_end 之间每个字符对应的位置（fpos_t）。如果 r 的值表明 a_codecvt.in() 在 intern_buf 中空间不足，则使用更大的 intern_buf 重试。

```
int_type uflow() override;
```

4 效果：根据 basic_streambuf<charT, traits>::uflow() 的描述行为，其特殊之处在于：从输入读取一系列字符，使用与 underflow 相同的方法。

```
int_type pbackfail(int_type c = traits::eof()) override;
```

5 效果：如果可能，以三种方式之一将 c 指定的字符放回输入序列：
- (5.1) — 如果 traits::eq_int_type(c, traits::eof()) 返回 false，并且该函数提供了一个可用的回退位置，并且 traits::eq(to_char_type(c), gptr()[-1]) 返回 true，则递减输入序列的下一个指针 gptr()。
返回：c。
- (5.2) — 如果 traits::eq_int_type(c, traits::eof()) 返回 false，并且该函数被允许向回退位置赋值，则递减输入序列的下一个指针，并将 c 存储在那里。
返回：c。
- (5.3) — 如果 traits::eq_int_type(c, traits::eof()) 返回 true，并且输入序列有一个可用的回退位置或该函数提供了一个回退位置，则递减输入序列的下一个指针 gptr()。
返回：traits::not_eof(c)。

6 返回：traits::eof() 以指示失败。
7 备注：如果 is_open() == false，则该函数始终失败。
8 该函数不会直接将字符放回输入序列。
9 如果该函数可以以多种方式之一成功，则选择哪种方式未指定。该函数可能会因任何调用而更改可用的回退位置数量。

```
int_type overflow(int_type c = traits::eof()) override;
```

10 效果：根据 basic_streambuf<charT, traits>::overflow(c) 的描述行为，但“消耗字符”的行为首先通过以下方式进行转换：
```
charT* b = pbase();
charT* p = pptr();
charT* end;
char xbuf[XSIZE];
char* xbuf_end;
codecvt_base::result r =
a_codecvt.out(state, b, p, end, xbuf, xbuf+XSIZE, xbuf_end);
```
然后
- (10.1) — 如果 r == codecvt_base::error，则失败。
- (10.2) — 如果 r == codecvt_base::noconv，则输出从 b 到 p（不包括 p）的字符。
- (10.3) — 如果 r == codecvt_base::partial，则将 xbuf 到 xbuf_end 的字符输出到文件，并使用 end 到 p 的字符重复。如果输出失败，则失败（不重复）。
- (10.4) — 否则，从 xbuf 输出到 xbuf_end，如果输出失败则失败。此时，如果 b != p 且 b == end（xbuf 不够大），则增加 XSIZE 并从头开始重复。

11 返回：traits::not_eof(c) 以指示成功，traits::eof() 以指示失败。如果 is_open() == false，则该函数始终失败。

```
basic_streambuf* setbuf(char_type* s, streamsize n) override;
```

12 效果：如果在流上发生任何 I/O 之前对该流调用 setbuf(0, 0)，则该流变为无缓冲。否则，结果由实现定义。“无缓冲”意味着 pbase() 和 pptr() 始终返回空，并且对文件的输出应尽快出现。

```
pos_type seekoff(off_type off, ios_base::seekdir way,
ios_base::openmode which = ios_base::in | ios_base::out) override;
```

13 效果：设 width 表示 a_codecvt.encoding()。如果 is_open() == false，或 off != 0 && width <= 0，则定位操作失败。否则，如果 way != basic_ios::cur 或 off != 0，并且最后一次操作是输出，则更新输出序列并写入任何 unshift 序列。接下来，定位到新位置：如果 width > 0，则调用 fseek(file, width * off, whence)，否则调用 fseek(file, 0, whence)。

14 备注：“最后一次操作是输出”意味着最后一次虚拟操作是 overflow 或
