

```
explicit basic_ofstream(const string& s,
 ios_base::openmode mode = ios_base::out);
```

效果：与 basic_ofstream(s.c_str(), mode) 相同。

```
basic_ofstream(basic_ofstream&& rhs);
```

效果：从值 rhs 移动构造。这是通过移动构造基类和构造的 basic_filebuf 来完成的。接下来调用 basic_ostream<charT, traits>::set_rdbuf(&sb) 来安装包含的 basic_filebuf。

### 27.9.4.2 赋值和交换

```
basic_ofstream& operator=(basic_ofstream&& rhs);
```

- 1 效果：从 rhs 的基类和对应成员移动赋值给 *this 的基类和成员。
- 2 返回：*this。

```
void swap(basic_ofstream& rhs);
```

- 3 效果：通过调用 basic_ostream<charT, traits>::swap(rhs) 和 sb.swap(rhs.sb) 交换 *this 和 rhs 的状态。

```
template <class charT, class traits>
void swap(basic_ofstream<charT, traits>& x,
 basic_ofstream<charT, traits>& y);
```

- 4 效果：仿佛通过 x.swap(y)。

### 27.9.4.3 成员函数

```
basic_filebuf<charT, traits>* rdbuf() const;
```

- 1 返回：const_cast<basic_filebuf<charT, traits>*>(&sb)。

```
bool is_open() const;
```

- 2 返回：rdbuf()->is_open()。

```
void open(const char* s, ios_base::openmode mode = ios_base::out);
```

- 3 效果：调用 rdbuf()->open(s, mode | ios_base::out)。如果该函数不返回空指针，则调用 clear()，否则调用 setstate(failbit)（可能抛出 ios_base::failure）（27.5.5.4）。

```
void close();
```

- 4 效果：调用 rdbuf()->close()，并且如果该函数失败（返回空指针），则调用 setstate(failbit)（可能抛出 ios_base::failure）（27.5.5.4）。

```
void open(const string& s, ios_base::openmode mode = ios_base::out);
```

- 5 效果：调用 open(s.c_str(), mode)。

## 27.9.5 类模板 basic_fstream

```
namespace std {
template <class charT, class traits = char_traits<charT>>
class basic_fstream : public basic_iostream<charT, traits> {
public:
using char_type = charT;
using int_type = typename traits::int_type;
using pos_type = typename traits::pos_type;
using off_type = typename traits::off_type;
using traits_type = traits;

// 27.9.5.1 constructors

basic_fstream();
explicit basic_fstream(
    const char* s,
    ios_base::openmode mode = ios_base::in | ios_base::out);
explicit basic_fstream(
    const string& s,
    ios_base::openmode mode = ios_base::in | ios_base::out);
basic_fstream(const basic_fstream& rhs) = delete;
basic_fstream(basic_fstream&& rhs) = delete;
~basic_fstream();

// 27.9.5.2 assign and swap

basic_fstream& operator=(const basic_fstream& rhs) = delete;
basic_fstream& operator=(basic_fstream&& rhs);
void swap(basic_fstream& rhs);

// 27.9.5.3 members

basic_filebuf<charT, traits>* rdbuf() const;
bool is_open() const;
void open(
    const char* s,
    ios_base::openmode mode = ios_base::in | ios_base::out);
void open(
    const string& s,
    ios_base::openmode mode = ios_base::in | ios_base::out);
void close();

private:
    basic_filebuf<charT, traits>* sb; // exposition only
};
template <class charT, class traits>
void swap(basic_fstream<charT, traits>& x,
          basic_fstream<charT, traits>& y);
}
```

1 类模板 basic_fstream<charT, traits> 支持对命名文件进行读写。它使用 basic_filebuf<charT, traits> 对象来控制关联的序列。为便于说明，此处将维护的数据表示为：

(1.1) — sb，basic_filebuf 对象。

### 27.9.5.1 basic_fstream 构造函数

```
basic_fstream();
```

1 效果：构造 basic_fstream<charT, traits> 类的对象，使用 basic_iostream(&sb) 初始化基类，并使用 basic_filebuf<charT, traits>() 初始化 sb。

1 效果：构造 basic_fstream<charT, traits> 类的对象，使用 basic_iostream(&sb) 初始化基类，并初始化 basic_filebuf<charT, traits>()。然后调用 rdbuf()->open(s, mode)。如果该函数返回空指针，则调用 setstate(failbit)。

```
explicit basic_fstream(
const string& s,
ios_base::openmode mode = ios_base::in | ios_base::out);
```

效果：与 basic_fstream(s.c_str(), mode) 相同。

```
basic_fstream(basic_fstream&& rhs);
```

效果：从右值 rhs 移动构造。这是通过移动构造基类和包含的 basic_filebuf 来完成的。接下来调用 basic_iostream<charT, traits>::set_rdbuf(&sb) 来安装包含的 basic_filebuf。

### 27.9.5.2 赋值和交换 [fstream.assign]

```
basic_fstream& operator=(basic_fstream&& rhs);
```

- 1 效果：从 rhs 的基类和对应成员移动赋值给 *this 的基类和成员。
- 2 返回：*this。

```
void swap(basic_fstream& rhs);
```

- 3 效果：通过调用 basic_iostream<charT, traits>::swap(rhs) 和 sb.swap(rhs.sb) 交换 *this 和 rhs 的状态。

```
template <class charT, class traits>
void swap(basic_fstream<charT, traits>& x,
basic_fstream<charT, traits>& y);
```

- 4 效果：仿佛通过 x.swap(y)。

### 27.9.5.3 成员函数 [fstream.members]

```
basic_filebuf<charT, traits>* rdbuf() const;
```

- 1 返回：const_cast<basic_filebuf<charT, traits>*>(&sb)。

```
bool is_open() const;
```

- 2 返回：rdbuf()->is_open()。

```
void open(
const char* s,
ios_base::openmode mode = ios_base::in | ios_base::out);
```

- 3 效果：调用 rdbuf()->open(s, mode)。如果该函数不返回空指针，则调用 clear()，否则调用 setstate(failbit)（可能抛出 ios_base::failure）（27.5.5.4）。

```
void open(
const string& s,
ios_base::openmode mode = ios_base::in | ios_base::out);
```

- 4 效果：调用 open(s.c_str(), mode)。

```
void close();
```

- 5 效果：调用 rdbuf()->close()，并且如果该函数返回空指针，则调用 setstate(failbit)（可能抛出 ios_base::failure）（27.5.5.4）。

## 27.10 文件系统

### 27.10.1 总则

1 本小节描述对文件系统及其组件（如路径、常规文件和目录）的操作。

### 27.10.2 符合性

1 符合性以行为的方式指定。理想行为并不总是可实现的，因此符合性小节考虑了这一点。

### 27.10.2.1 POSIX 符合性

1 有些行为通过引用 POSIX（27.10.3）来指定。此类行为的实际实现未指定。[注：这构成了一条“仿佛”规则，允许实现调用本机操作系统或其他 API。——注结束]

2 鼓励实现提供 POSIX 定义的此类行为。实现应记录与 POSIX 定义的行为不同的任何行为。不支持精确 POSIX 行为的实现，鼓励在考虑实际操作系统和文件系统的限制的前提下，提供尽可能接近 POSIX 行为的行为。如果实现无法提供任何合理的行为，则实现应按 27.10.7 的规定报告错误。[注：这允许用户依赖在实现无法提供任何合理行为时抛出异常或设置错误代码。——注结束]

3 实现无需提供特定文件系统不支持的行为。[示例：某些存储卡、相机内存和软盘使用的 FAT 文件系统不支持硬链接、符号链接以及更强大文件系统的许多其他功能，因此实现无需在 FAT 文件系统上支持这些功能。——示例结束]

### 27.10.2.2 操作系统相关行为符合性

1 有些行为被指定为依赖于操作系统（27.10.4.13）。实现所依赖的操作系统由实现定义。

2 实现可以依赖于操作系统模拟器，而不是实际的底层操作系统，这是允许的。

### 27.10.2.3 文件系统竞争行为

1 如果对本小节提供的函数的调用引入了文件系统竞争（27.10.4.6），则行为未定义。

2 如果文件系统竞争的可能性会使程序在调用本文所述函数之前测试前置条件变得不可靠，则该函数不指定 Requires:。[注：作为一种设计惯例，当程序在调用函数之前检测前置条件不合理时，不指定前置条件。——注结束]

### 27.10.3 规范性引用

1 本小节出于说明目的提及了商业上可用的操作系统。328)

### 27.10.4 术语和定义

### 27.10.4.1 绝对路径

绝对路径是指不参考额外的起始位置而明确标识文件位置的路径。决定路径是否为绝对路径的元素取决于操作系统。

328) POSIX® 是 IEEE 的注册商标。Windows® 是 Microsoft Corporation 的注册商标。此信息仅为本文档用户的方便而提供，并不构成 ISO 或 IEC 对这些产品的认可。

