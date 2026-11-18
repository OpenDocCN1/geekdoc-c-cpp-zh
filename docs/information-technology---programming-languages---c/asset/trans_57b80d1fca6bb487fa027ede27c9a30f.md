

## C.3.1 对头文件的修改 [diff.mods.to.headers]

为与标准 C 库兼容，C++ 标准库提供了 18 个 C 头文件（D.5），但在 C++ 中它们的使用已被弃用。

## C.3.2 对定义的修改 [diff.mods.to.definitions]

### C.3.2.1 类型 char16_t 和 char32_t [diff.char16]

类型 `char16_t` 和 `char32_t` 是不同的类型，而不是对现有整型类型的 typedef。

### C.3.2.2 类型 wchar_t [diff.wchar.t]

`wchar_t` 是本国际标准（2.12）中的关键字。它不作为在 `<cstddef>`、`<cstdint>` 或 `<cwchar>`（21.7）中定义的类型名出现。

### C.3.2.3 头文件 <iso646.h> [diff.header.iso646.h]

标记 `and`、`and_eq`、`bitand`、`bitor`、`compl`、`not_eq`、`not`、`or`、`or_eq`、`xor` 和 `xor_eq` 是本国际标准（2.12）中的关键字。它们不作为在 `<ciso646>` 中定义的宏名出现。

### C.3.2.4 宏 NULL [diff.null]

宏 `NULL`（定义于 `<clocale>`、`<cstddef>`、`<cstdio>`、`<cstdlib>`、`<cstring>`、`<ctime>` 或 `<cwchar>` 任一中）是本国际标准（18.2）中的实现定义的 C++ 空指针常量。

## C.3.3 对声明的修改 [diff.mods.to.declarations]

头文件 `<cstring>`：以下函数具有不同的声明：

- `strchr`
- `strpbrk`
- `strrchr`
- `strstr`
- `memchr`

21.7 描述了这些更改。

## C.3.4 对行为的修改 [diff.mods.to.behavior]

头文件 `<cstdlib>`：以下函数具有不同的行为：

- `atexit`
- `exit`
- `abort`

18.5 描述了这些更改。

头文件 `<csetjmp>`：以下函数具有不同的行为：

- `longjmp`

18.10 描述了这些更改。

### C.3.4.1 宏 offsetof(type, member-designator) [diff.offsetof]

1 宏 offsetof（定义于 <cstddef>）在本国际标准中接受一组受限的类型参数。18.2 描述了此更改。

### C.3.4.2 内存分配函数 [diff.malloc]

1 函数 calloc、malloc 和 realloc 在本国际标准中受到限制。20.6.13 描述了这些更改。

## 附录 D（规范性）兼容特性 [depr]

1 本章描述了为与现有实现兼容而指定的 C++ 标准特性。

2 这些是弃用特性，其中 *弃用* 定义为：对当前版本的标准具有规范性，但不保证在未来修订中成为标准的一部分。

## D.1 布尔型操作数的自增运算符 [depr.incr.bool]

1 将类型为 bool 的操作数与 ++ 运算符一起使用已被弃用（参见 5.3.2 和 5.2.6）。

## D.2 register 关键字 [depr.register]

1 将 register 关键字用作存储类说明符（7.1.1）已被弃用。

## D.3 复制函数的隐式声明 [depr.impldec]

1 如果类具有用户声明的复制赋值运算符或用户声明的析构函数，则将复制构造函数隐式定义为默认已被弃用。如果类具有用户声明的复制构造函数或用户声明的析构函数，则将复制赋值运算符隐式定义为默认已被弃用（12.4, 12.8）。在本国际标准的未来修订中，这些隐式定义可能变为删除（8.4）。

## D.4 动态异常规范 [depr.except.spec]

1 使用动态异常规范已被弃用。

## D.5 C 标准库头文件 [depr.c.headers]

1 为与 C 标准库和 C Unicode TR 兼容，C++ 标准库提供了 25 个 C 头文件，如表 154 所示。

表 154 — C 头文件

| <assert.h> | <inttypes.h> | <signal.h> | <stdio.h> | <wchar.h> |
| <complex.h> | <iso646.h> | <stdalign.h> | <stdbool.h> | <wctype.h> |
| <ctype.h> | <limits.h> | <stdarg.h> | <string.h> | |
| <errno.h> | <locale.h> | <stdbool.h> | <tgmath.h> | |
| <fenv.h> | <math.h> | <stddef.h> | <time.h> | |
| <float.h> | <setjmp.h> | <stdint.h> | <uchar.h> | |

2 每个 C 头文件（其名称形式为 name.h）的行为表现为：相应的 cname 头文件将每个名称放入标准库命名空间，仿佛这些名称被放置在全局命名空间作用域中。未指定这些名称是否首先在命名空间 std 的命名空间作用域（3.3.6）中声明或定义，然后通过显式 using-声明（7.3.3）注入到全局命名空间作用域中。

[示例：头文件 <cstdlib> 确保在命名空间 std 中提供其声明和定义。它也可能在全局命名空间中提供这些名称。头文件 <stdlib.h> 确保在全局命名空间中提供相同的声明和定义，与 C 标准中的情况类似。它也可能在命名空间 std 中提供这些名称。——示例结束]

## D.6 旧 iostreams 成员

1 以下成员名称是第 27 章中指定名称之外的名称：

```
namespace std {
class ios_base {
public:
typedef T1 io_state;
typedef T2 open_mode;
typedef T3 seek_dir;
typedef implementation-defined streamoff;
typedef implementation-defined streampos;
};// remainder unchanged
}
```

2 类型 io_state 是整型类型（此处表示为 T1）的同义词，它允许某些成员函数在类型为 iostate 的参数上重载其他函数并提供相同的行为。

3 类型 open_mode 是整型类型（此处表示为 T2）的同义词，它允许某些成员函数在类型为 openmode 的参数上重载其他函数并提供相同的行为。

4 类型 seek_dir 是整型类型（此处表示为 T3）的同义词，它允许某些成员函数在类型为 seekdir 的参数上重载其他函数并提供相同的行为。

5 类型 streamoff 是实现定义的类型，满足 27.2.2 中 off_type 的要求。

6 类型 streampos 是实现定义的类型，满足 27.2.2 中 pos_type 的要求。

7 实现可以提供以下附加成员函数，其效果是调用 bumpc()（27.6.3.2.3）：

```
namespace std {
template<class charT, class traits = char_traits<charT> >
class basic_streambuf {
public:
void stossc();
};// remainder unchanged
}
```

8 实现可以提供以下成员函数，这些函数重载第 27 章中指定的签名：

```
namespace std {
template<class charT, class traits> class basic_ios {
public:
void clear(io_state state);
void setstate(io_state state);
void exceptions(io_state);
};// remainder unchanged
}
```

```
class ios_base {
public:
// remainder unchanged
};
```

```
template<class charT, class traits = char_traits<charT> >
class basic_streambuf {
public:
pos_type pubseekoff(off_type off, ios_base::seekdir way,
ios_base::open_mode which = ios_base::in | ios_base::out);
pos_type pubseekpos(pos_type sp,
ios_base::open_mode which);
// remainder unchanged
};
```

```
template <class charT, class traits = char_traits<charT> >
class basic_filebuf : public basic_streambuf<charT,traits> {
public:
basic_filebuf<char,traits>* open
(const char* s, ios_base::open_mode mode);
// remainder unchanged
};
```

```
template <class charT, class traits = char_traits<charT> >
class basic_ifstream : public basic_istream<charT,traits> {
public:
void open(const char* s, ios_base::open_mode mode);
// remainder unchanged
};
```

```
template <class charT, class traits = char_traits<charT> >
class basic_ofstream : public basic_ostream<charT,traits> {
public:
void open(const char* s, ios_base::open_mode mode);
// remainder unchanged
};
```

9 这些函数的效果是调用第 27 章中指定的相应成员函数。

## D.7 char* 流 [depr.str.strstreams]

1 头文件 <strstream> 定义了三种类型，这些类型将流缓冲区与字符数组对象关联，并协助读写此类对象。

### D.7.1 类 strstreambuf [depr.strstreambuf]

```
namespace std {
class strstreambuf : public basic_streambuf<char> {
public:
explicit strstreambuf(streamsize alsize_arg = 0);
strstreambuf(void* (*palloc_arg)(size_t), void (*pfree_arg)(void*));
strstreambuf(char* gnext_arg, streamsize n, char* pbeg_arg = 0);
strstreambuf(const char* gnext_arg, streamsize n);
strstreambuf(signed char* gnext_arg, streamsize n,
```

