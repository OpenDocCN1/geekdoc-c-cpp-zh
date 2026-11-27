

```cpp
path& operator*=(basic_string_view<value_type> x);
path& operator*=(const value_type* x);
path& operator*=(value_type x);
template <class Source>
path& operator+=(const Source& x);
template <class EcharT>
path& operator+=(EcharT x);
template <class Source>
path& concat(const Source& x);
template <class InputIterator>
path& concat(InputIterator first, InputIterator last);
```

```cpp
// 27.10.8.4.5, modifiers
void clear() noexcept;
path& make_preferred();
path& remove_filename();
path& replace_filename(const path& replacement);
path& replace_extension(const path& replacement = path());
void swap(path& rhs) noexcept;
```

```cpp
// 27.10.8.4.6, native format observers
const string_type& native() const;
const value_type* c_str() const noexcept;
operator string_type() const;
template <class EcharT, class traits = char_traits<EcharT>,
class Allocator = allocator<EcharT>>
basic_string<EcharT, traits, Allocator>
string(const Allocator& a = Allocator()) const;
std::string string() const;
std::wstring wstring() const;
std::u16string u16string() const;
std::u32string u32string() const;
```

```cpp
// 27.10.8.4.7, generic format observers
template <class EcharT, class traits = char_traits<EcharT>,
class Allocator = allocator<EcharT>>
basic_string<EcharT, traits, Allocator>
generic_string(const Allocator& a = Allocator()) const;
std::string generic_string() const;
std::wstring generic_wstring() const;
std::u16string generic_u16string() const;
std::u32string generic_u32string() const;
```

```cpp
// 27.10.8.4.8, compare
int compare(const path& p) const noexcept;
int compare(const string_type& s) const;
int compare(const value_type* s) const;
```

```cpp
// 27.10.8.4.9, decomposition
path root_name() const;
path root_directory() const;
path root_path() const;
path relative_path() const;
path parent_path() const;
path filename() const;
path stem() const;
path extension() const;
```

```cpp
// 27.10.8.4.10 query
bool empty() const noexcept;
bool has_root_name() const;
bool has_root_directory() const;
bool has_root_path() const;
bool has_relative_path() const;
bool has_parent_path() const;
bool has_filename() const;
bool has_stem() const;
bool has_extension() const;
bool is_absolute() const;
bool is_relative() const;
```

```cpp
// 27.10.8.4.11 generation
path lexically_normal() const;
path lexically_relative(const path& base) const;
path lexically_proximate(const path& base) const;
```

```
// 27.10.8.5. Iterators
class iterator;
using const_iterator = iterator;

iterator begin() const;
iterator end() const;

private:
  string_type pathstring; // exposition only
};
```

- 2 value_type 是用于表示路径名的操作系统相关编码字符类型的 typedef。

- 3 preferred_separator 的值是操作系统相关的首选分隔符字符（27.10.8.1）。

- 4 [示例：对于基于 POSIX 的操作系统，value_type 是 char，preferred_separator 是斜杠字符 ('/')。对于基于 Windows 的操作系统，value_type 是 wchar_t，preferred_separator 是反斜杠字符 (L'\\')。— 示例结束]

## 27.10.8.1 通用路径名格式 [path.generic]

pathname: root-name root-directory_opt relative-path_opt relative-path

root-name: 一个依赖于操作系统的名称，用于标识绝对路径的起始位置。[注：许多操作系统将以两个目录分隔符字符开头的名称定义为标识网络或其他资源位置的 root-name。某些操作系统将单个字母后跟冒号定义为驱动器说明符——即标识特定设备（如磁盘驱动器）的 root-name。— 注结束]

root-directory:
directory-separator
relative-path:
filename
relative-path directory-separator
relative-path directory-separator filename
filename:
name
dot
dot-dot

name: 除目录分隔符字符外的字符序列。[注：操作系统通常会限制文件名中可使用的字符。为了广泛的可移植性，用户可能希望将文件名字符限制在 POSIX 可移植文件名字符集中：
A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
a b c d e f g h i j k l m n o p q r s t u v w x y z
0 1 2 3 4 5 6 7 8 9 . _ - — 注结束]

dot: 仅由单个句点字符 (.) 组成的文件名。

dot-dot: 仅由两个句点字符 (..) 组成的文件名。

directory-separator:
slash
slash directory-separator
preferred-separator
preferred-separator directory-separator

preferred-separator: 依赖于操作系统的目录分隔符字符。可能是 slash 的同义词。

slash: 斜杠字符 (/).

- 1 多个连续的目录分隔符字符被视为同一个目录分隔符字符。

- 2 文件名 dot 被视为对当前目录的引用。文件名 dot-dot 被视为对父目录的引用。dot-dot 相对于 root-directory 的指向由实现定义。特定文件名在特定操作系统中可能具有特殊含义。

## 27.10.8.2 路径转换 [path.cvt]

## 27.10.8.2.1 路径参数格式转换 [path.fmt.cvt]

- 1 [注：本节描述的格式转换不应用于基于 POSIX 或 Windows 的操作系统，因为在这些系统上：

- (1.1) — 通用格式可作为原生路径使用。

- (1.2) — 函数参数中无需区分原生格式和通用格式。

- (1.3) — 普通文件路径和目录路径共享相同的语法。
- — 注结束]

- 2 接受表示路径的字符序列的函数参数可以使用通用路径名格式语法（27.10.8.1）或原生路径名格式（27.10.4.11）。仅当此类参数采用通用格式且操作系统不将通用格式作为原生路径可接受时，才应在参数处理过程中执行转换为原生格式。

- 3 [注：某些操作系统可能没有明确的方法来区分原生格式参数和通用格式参数。这是出于设计考虑，以简化不需要消歧的操作系统的使用。对于需要消歧的操作系统，其实现被允许区分这两种格式。— 注结束]

- 4 如果原生格式要求普通文件路径与目录路径格式不同，则如果路径的最后一个元素是目录分隔符，该路径应被视为目录路径，否则应被视为普通文件路径。

## 27.10.8.2.2 路径类型和编码转换 [path.type.cvt]

- 1 对于接受表示路径的字符序列的成员函数参数以及返回字符串的成员函数，如果参数或返回值的值类型与 path::value_type 不同，则执行值类型和编码转换。对于参数或返回值，转换方法和要转换到的编码由其值类型确定：

- (1.1) — charT：编码是原生窄编码（27.10.4.10）。转换方法（如果有）依赖于操作系统。[注：对于基于 POSIX 的操作系统，path::value_type 是 char，因此不会对 char 值类型参数或 char 值类型返回值执行转换。对于基于 Windows 的操作系统，原生窄编码通过调用 Windows API 函数确定。— 注结束] [注：这导致的行为与其他使用窄字符字符串标识路径来执行文件操作的 C 和 C++ 标准库函数相同。更改此行为会令人惊讶且容易出错。— 注结束]

- (1.2) — wchar_t：编码是原生宽编码（27.10.4.10）。转换方法未指定。[注：对于基于 Windows 的操作系统，path::value_type 是 wchar_t，因此不会对 wchar_t 值类型参数或 wchar_t 值类型返回值执行转换。— 注结束]

- (1.3) — char16_t：编码是 UTF-16。转换方法未指定。

- (1.4) — char32_t：编码是 UTF-32。转换方法未指定。

- 2 如果要转换到的编码对某些字符没有表示，则生成的转换字符（如果有）未指定。

## 27.10.8.3 路径要求 [path.req]

- 1 除了要求（27.10.5）之外，名为 Source 的函数模板参数应为以下之一：

- (1.1) — basic_string<EcharT, traits, Allocator>。函数参数 const Source& source 的有效范围应为 [source.begin(), source.end())。

- (1.2) — basic_string_view<EcharT, traits>。函数参数 const Source& source 的有效范围应为 [source.begin(), source.end())。

- (1.3) — 满足输入迭代器要求且遍历 NTCTS 的类型。值类型应为编码字符类型。函数参数 const Source& source 的有效范围应为 [source, end)，其中 end 是第一个元素值等于 iterator_traits<Source>::value_type() 的迭代器值。

- (1.4) — 经过数组到指针退化后得到指向 NTCTS 开头的指针的字符数组。值类型应为编码字符类型。函数参数 const Source& source 的有效范围应为 [source, end)，其中 end 是第一个元素值等于 iterator_traits<decay_t<Source>>::value_type() 的迭代器值。

- 2 接受名为 Source 的模板参数的函数不应参与重载决策，除非 Source 是 basic_string 或 basic_string_view 的特化，或者限定标识符 iterator_traits<decay_t<Source>>::value_type 有效且表示可能为 const 的编码字符类型（14.8.2）。

