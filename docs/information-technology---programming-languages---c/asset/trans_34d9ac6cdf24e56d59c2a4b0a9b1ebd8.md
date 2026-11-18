
bool is_open() const;
2 返回：rdbuf()->is_open()。
void open(const char* s, ios_base::openmode mode = ios_base::out);
3 效果：调用 rdbuf()->open(s, mode | ios_base::out)。如果该函数不返回空指针，则调用 clear()，否则调用 setstate(failbit)（可能抛出 ios_base::failure (27.5.5.4)）。
void close();
4 效果：调用 rdbuf()->close()，并且如果该函数失败（返回空指针），则调用 setstate(failbit)（可能抛出 ios_base::failure (27.5.5.4)）。
void open(const string& s, ios_base::openmode mode = ios_base::out);
5 效果：调用 open(s.c_str(), mode)。

## 27.9.1.14 类模板 basic_fstream [fstream]

```
namespace std {
template <class charT, class traits=char_traits<charT> >
class basic_fstream
: public basic_iostream<charT,traits> {
public:
typedef charT char_type;
typedef typename traits::int_type int_type;
typedef typename traits::pos_type pos_type;
typedef typename traits::off_type off_type;
typedef traits traits_type;
// constructors/destructor
basic_fstream();
explicit basic_fstream(const char* s,
ios_base::openmode mode = ios_base::in|ios_base::out);
explicit basic_fstream(const basic_string& s,
ios_base::openmode mode = ios_base::in|ios_base::out);
basic_fstream(const basic_fstream& rhs) = delete;
basic_fstream(basic_fstream&& rhs);
// 27.9.1.16 Assign/swap:
basic_fstream& operator=(const basic_fstream& rhs) = delete;
basic_fstream& operator=(basic_fstream&& rhs);
void swap(basic_fstream& rhs);
// Members:
basic_filebuf<charT,traits>* rdbuf() const;
bool is_open() const;
void open(const char* s, ios_base::openmode mode = ios_base::in|ios_base::out);
void open(const string& s, ios_base::openmode mode = ios_base::in|ios_base::out);
void close();
private:
basic_filebuf<charT,traits> sb; // exposition only
};

template <class charT, class traits>
void swap(basic_fstream<charT, traits>& x,
        basic_fstream<charT, traits>& y);
}
```

1 类模板 `basic_fstream<charT,traits>` 支持对命名文件进行读写。它使用一个 `basic_filebuf<charT,traits>` 对象来控制关联的序列。为便于说明，此处维护的数据呈现如下：

- sb，`basic_filebuf` 对象。

## 27.9.1.15 basic_fstream 构造函数

```
basic_fstream();
```

- 1 效果：构造类 `basic_fstream<charT,traits>` 的对象，使用 `basic_iostream(&sb)` 初始化基类，并使用 `basic_filebuf<charT,traits>()` 初始化 `sb`。

```
explicit basic_fstream(const char* s,
       ios_base::openmode mode = ios_base::in|ios_base::out);
```

- 2 效果：构造类 `basic_fstream<charT, traits>` 的对象，使用 `basic_iostream(&sb)` 初始化基类，并使用 `basic_filebuf<charT, traits>()` 初始化 `sb`。然后调用 `rdbuf()->open(s, mode)`。如果该函数返回空指针，则调用 `setstate(failbit)`。

```
explicit basic_fstream(const string& s,
       ios_base::openmode mode = ios_base::in|ios_base::out);
```

- 3 效果：与 `basic_fstream(s.c_str(), mode)` 相同；

```
basic_fstream(basic_fstream&& rhs);
```

- 4 效果：从右值 `rhs` 移动构造。这通过移动构造基类和包含的 `basic_filebuf` 来完成。接下来调用 `basic_istream<charT,traits>::set_rdbuf(&sb)` 来安装包含的 `basic_filebuf`。

## 27.9.1.16 赋值和交换

```
basic_fstream& operator=(basic_fstream& rhs);
```

- 1 效果：从 `rhs` 的基类和对应成员移动赋值给 `*this` 的基类和成员。

- 2 返回：`*this`。

```
void swap(basic_fstream& rhs);
```

- 3 效果：通过调用 `basic_istream<charT,traits>::swap(rhs)` 和 `sb.swap(rhs.sb)` 交换 `*this` 和 `rhs` 的状态。

```
template <class charT, class traits>
void swap(basic_fstream<charT, traits>& x,
        basic_fstream<charT, traits>& y);
```

- 4 效果：`x.swap(y)`。

## 27.9.1.17 成员函数

basic_filebuf<char,traits>* rdbuf() const;

1 返回：const_cast<basic_filebuf<char,traits>*>(&sb)。

bool is_open() const;

2 返回：rdbuf()->is_open()。

void open(const char* s, ios_base::openmode mode = ios_base::in|ios_base::out);

3 效果：调用 rdbuf()->open(s,mode)。如果该函数不返回空指针，则调用 clear()，否则调用 setstate(failbit)（可能抛出 ios_base::failure）（27.5.5.4）。

void open(const string& s, ios_base::openmode mode = ios_base::in|ios_base::out);

4 效果：调用 open(s.c_str(), mode)。

void close();

5 效果：调用 rdbuf()->close()，并且如果该函数返回空指针，则调用 setstate(failbit)（27.5.5.4）（可能抛出 ios_base::failure）。

## 27.9.2 C 库文件

1 表 134 描述头文件 <cstdio>。

| 类型 | 名称 |
| --- | --- |
| 宏： | |
| BUFSIZ | FOPEN_MAX | SEEK_CUR | TMP_MAX | _IOFBF | stdout |
| EOF | L_tmpnam | SEEK_END | _IOFBF | stderr |
| FILENAME_MAX | NULL | SEEK_SET | _IOFBF | stdin |
| 类型： | FILE | fpos_t | size_t |
| 函数： | |
| clearerr | fopen | fsetpos | putc | setbuf | vprintf |
| fclose | fprintf | ftell | putchar | setvbuf | vscanf |
| feof | fputc | fwrite | puts | snprintf | vsnprintf |
| ferror | fputs | getc | remove | sprintf | vsprintf |
| fflush | fread | getchar | rename | tmpfile | vsscanf |
| fgetc | freopen | gets | rewind | tmpnam |
| fgetpos | fscanf | perror | scanf | ungetc |
| fgets | fseek | printf | scanf | vfprintf |

2 使用 NULL 参数调用函数 tmpnam 可能会与其他使用 NULL 参数调用 tmpnam 的情况引入数据竞争（17.6.5.9）。

另请参阅：ISO C 7.9，修正案 1 4.6.2。

3 表 135 描述头文件 <cinttypes>。[注意：<cinttypes> 定义的宏无条件提供。特别是，C 标准脚注 182 中提到的符号 __STDC_FORMAT_MACROS 在 C++ 中不起作用。——结束注意]

## 表 135 — 头文件 <cinttypes> 概要

| 类型 | 名称 |
| :--- | :--- |
| 宏： | PRI[d i o u x X] {FAST LEAST} {8 16 32 64} PRI[d i o u x X] {MAX PTR} SCN[d i o u x X] {FAST LEAST} {8 16 32 64} SCN[d i o u x X] {MAX PTR} |
| 类型： | imaxdiv_t |
| 函数： | abs imaxabs strtoimax wcstoimax div imaxdiv strtoumax wcstoumax |

4 头文件 <cinttypes> 的内容与标准 C 库头文件 <inttypes.h> 相同，有以下更改：

- — 头文件 <cinttypes> 包含头文件 <cstdint> 而不是 <stdint.h>，并且
- — 当且仅当类型 intmax_t 指定扩展整数类型（3.9.1）时，添加以下函数签名：

```
intmax_t abs(intmax_t);
imaxdiv_t div(intmax_t, intmax_t);
```

这些签名应分别与函数签名 intmax_t imaxabs(intmax_t) 和 imaxdiv_t imaxdiv(intmax_t, intmax_t) 具有相同的语义。

## 28 正则表达式库 [re]

### 28.1 总则 [re.general]

1 本章描述 C++ 程序可用于执行涉及正则表达式匹配和搜索操作的组件。

2 以下小节描述一个基本正则表达式类模板及其特性，可处理 char 类模板参数；两个处理 char 和 wchar_t 序列的该类模板特化；一个保存正则表达式匹配结果的类模板；一系列允许字符序列被正则表达式操作的算法；以及两个用于枚举正则表达式匹配的迭代器类型，如表 136 所示。

| 小节 | 头文件 |
| :--- | :--- |
| 28.2 定义 | |
| 28.3 要求 | |
| 28.5 常量 | |
| 28.6 异常类型 | |
| 28.7 特性 | |
| 28.8 正则表达式模板 | <regex> |
| 28.9 子匹配 | |
| 28.10 匹配结果 | |
| 28.11 算法 | |
| 28.12 迭代器 | |
| 28.13 语法 | |

### 28.2 定义 [re.def]

1 以下定义适用于本章：

### 28.2.1 排序元素 [defns.regex.collating.element]

当前语区中一个或多个字符的序列，这些字符排序时仿佛是一个单个字符。

### 28.2.2 有限状态机 [defns.regex.finite.state.machine]

一种未指定的数据结构，用于表示正则表达式，并允许针对正则表达式获得高效匹配。

### 28.2.3 格式说明符 [defns.regex.format.specifier]

一个或多个字符的序列，将被替换为正则表达式匹配的某部分。
