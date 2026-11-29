

# 36.1 引言

标准库在 `cctype` 中提供字符分类操作（§36.2），在 `string` 中提供带有相关操作的字符串（§36.3），在 `regex` 中提供正则表达式匹配（第37章），并在 `cstring` 中支持 C 风格字符串（§43.4）。有关不同字符集、编码和约定（`locales`，即区域设置）的处理，将在第39章中讨论。

§19.3 中展示了一个简化版的 `string` 实现。

# 36.2 字符分类

标准库提供分类函数，帮助用户操作字符串（以及其他字符序列）；并提供指定字符类型属性的特性，以帮助实现字符串操作。

### 36.2.1 分类函数

在 `cctype` 中，标准库提供了用于分类基本执行字符集中字符的函数：

| 函数 | 描述 |
| :--- | :--- |
| `isspace(c)` | c 是否为空白字符（空格 ' '、水平制表符 '\t'、换行符 '\n'、垂直制表符 '\v'、换页符 '\f'、回车符 '\r'）？ |
| `isalpha(c)` | c 是否为字母（'a'..'z'，'A'..'Z'）？注意：不包括下划线 '_' |
| `isdigit(c)` | c 是否为十进制数字（'0'..'9'）？ |
| `isxdigit(c)` | c 是否为十六进制数字（十进制数字或 'a'..'f' 或 'A'..'F'）？ |
| `isupper(c)` | c 是否为大写字母？ |
| `islower(c)` | c 是否为小写字母？ |
| `isalnum(c)` | `isalpha(c)` 或 `isdigit(c)` |
| `iscntrl(c)` | c 是否为控制字符（ASCII 0..31 和 127）？ |
| `ispunct(c)` | c 是否不是字母、数字、空白字符或不可见控制字符？ |
| `isprint(c)` | c 是否可打印（ASCII ' '..'~'）？ |
| `isgraph(c)` | `isalpha(c)` 或 `isdigit(c)` 或 `ispunct(c)`？注意：不包括空格 |

此外，标准库提供了两个有用的函数，用于消除大小写差异：

| 函数 | 描述 |
| :--- | :--- |
| `toupper(c)` | c 或 c 的大写等价形式 |
| `tolower(c)` | c 或 c 的小写等价形式 |

宽字符的等价函数在 `cwctype` 中提供。

这些字符分类函数对"C"区域设置敏感（§39.5.1, §39.5.2）。其他区域设置的等价函数在 `locale`（§39.5.1）中提供。

这些字符分类函数有用的原因之一是，字符分类可能比看上去的更棘手。例如，新手可能会这样写：

```
if ('a'<=ch && ch<='z')    // 一个字符
```

这比以下方式更冗长（而且很可能更慢）：

```
if (islower(ch))    // 一个小写字符
```

此外，没有保证字符在代码空间中是连续的。而且，使用标准字符分类要转换到另一个区域设置容易得多：

```
if (islower,danish)    // 丹麦语中的小写字符
                       // （假设 "danish" 是丹麦语区域设置的名称）
```

注意，丹麦语比英语多三个小写字符，因此最初使用 'a' 和 'z' 进行的显式测试将完全错误。

### 36.2.2 字符特性

如 §23.2 所示，字符串模板原则上可以使用任何具有适当拷贝操作的类型作为其字符类型。然而，对于没有用户定义拷贝操作的类型，效率可以提高，实现也可以简化。因此，标准 **string** 要求其字符类型必须是 POD（§8.2.6）。这也有助于使字符串的 I/O 简单且高效。

字符类型的属性由其 **char_traits** 定义。**char_traits** 是以下模板的特化：

```cpp
template<typename C> struct char_traits { };
```

所有 **char_traits** 都定义在 *std* 中，标准版本在 *<cstring>* 中展示。**char_traits** 本身没有属性；只有特定字符类型的 **char_traits** 特化才有。考虑 **char_traits<char>**：

```cpp
template<>
struct char_traits<char> {
    using char_type = char;        // char_traits 操作不应抛出异常
    using int_type = int;          // 字符的整数值类型
    using off_type = streamoff;    // 流中的偏移量
    using pos_type = streampos;    // 流中的位置
    using state_type = mbstate_t;  // 多字节流状态（§39.4.6）
    // ...
};
```

标准提供了 **char_traits** 的四个特化（§iso.21.2.3）：

```cpp
template<> struct char_traits<char>;
template<> struct char_traits<char16_t>;
template<> struct char_traits<char32_t>;
template<> struct char_traits<wchar_t>;
```

标准 **char_traits** 的成员都是 **static** 函数：

| 成员 | 描述 |
| :--- | :--- |
| `c==to_char_type(i)` | 将 int i 转换为 char c |
| `i==to_int_type(c)` | 将 char c 转换为 int i |
| `eq_int_type(c1,c2)` | `to_int_type(c1)==to_int_type(c2)` |
| `eq(c1,c2)` | c1 是否被视为等于 c2？ |
| `lt(c1,c2)` | c1 是否被视为小于 c2？ |
| `i==compare(p1,p2,n)` | 对 [p1;p1+n) 和 [p2;p2+n) 进行字典序比较 |
| `assign(c1,c2)` | 对于 char_type 的 `c1=c2` |
| `p2=assign(p1,n,c)` | 将 c 的 n 个副本赋给 [p1;p1+n)；`p2=p` |
| `p3=move(p1,p2,n)` | 将 [p2;p2+n) 复制到 [p1;p1+n)；[p1;p1+n) 和 [p2;p2+n) 可能重叠；`p3=p1` |
| `p3=copy(p1,p2,n)` | 将 [p2;p2+n) 复制到 [p1;p1+n)；[p1;p1+n) 和 [p2;p2+n) 不得重叠；`p3=p1` |
| `n=length(p)` | n 是 p[n] 中的字符数 |
| `p2=find(p,n,c)` | p 指向 c 在 p[n:n] 中的首次出现位置，或 nullptr |
| `i=eof()` | i 是表示文件结束（end-of-file）的 int 值 |
| `i=not_eof(i)` | 如果 `eq_int_type(i,eof())` 则 i 为任意不等于 eof() 的值，否则为 i |

使用 `eq()` 进行比较往往不仅仅是 `==`。例如，大小写不敏感的 `char_traits` 会定义其 `eq()`，使得 `eq('b','B')` 返回 true。

由于 `copy()` 不保护重叠范围，它可能比 `move()` 更快。

`compare()` 函数使用 `lt()` 和 `eq()` 来比较字符。它返回一个 int，其中 0 表示完全匹配，负数表示第一个参数在字典序上位于第二个参数之前，正数表示第一个参数位于第二个参数之后。

与 I/O 相关的函数用于底层 I/O（§38.6）的实现。

# 36.3 字符串

在 `<string>` 中，标准库提供了一个通用字符串模板 `basic_string`：

```cpp
template<typename C,
         typename Tr = char_traits<C>,
         typename A = allocator<C>>
class basic_string {
public:
    using traits_type = Tr;
    using value_type = typename Tr::char_type;
    using allocator_type = A;
    using size_type = typename allocator_traits<A>::size_type;
    using difference_type = typename allocator_traits<A>::difference_type;
    using reference = value_type&;
    using const_reference = const value_type&;
    using pointer = typename allocator_traits<A>::pointer;
    using const_pointer = typename allocator_traits<A>::const_pointer;
    using iterator = /* 实现定义 */;
    using const_iterator = /* 实现定义 */;
    using reverse_iterator = std::reverse_iterator<iterator>;
    using const_reverse_iterator = std::reverse_iterator<const_iterator>;

    static const size_type npos = -1;  // 表示字符串结束的整数

    // ...
};
```

元素（字符）是连续存储的，因此底层输入操作可以安全地将 `basic_string` 的字符序列用作源或目标。

`basic_string` 提供强保证（§13.2）：如果 `basic_string` 操作抛出异常，字符串将保持不变。

为几种标准字符类型提供了特化：

```cpp
using string = basic_string<char>;
using u16string = basic_string<char16_t>;
using u32string = basic_string<char32_t>;
using wstring = basic_string<wchar_t>;
```

所有这些字符串都提供了大量操作。

与容器（第31章）类似，`basic_string` 不适合作为基类使用，并且提供了移动语义，以便可以高效地按值返回。

### 36.3.1 string 与 C 风格字符串

由于本书中有许多示例，我假设读者对 `string` 有一定的熟悉度，因此我从一些对比 `string` 使用与 C 风格字符串（§43.4）使用的例子开始，C 风格字符串在主要熟悉 C 和 C 风格 C++ 的程序员中很流行。

考虑通过拼接用户标识符和域名来创建电子邮件地址：

```cpp
string address(const string& identifier, const string& domain)
{
    return identifier + '@' + domain;
}

void test()
{
    string t = address("bs","somewhere");
    cout << t << '\n';
}
```

这很琐碎。现在考虑一个合理的 C 风格版本。C 风格字符串是指向零终止字符数组的指针。用户控制分配并负责释放：

```cpp
char* address(const char* identifier, const char* domain)
{
    int iden_len = strlen(identifier);
    int dom_len = strlen(domain);
    char* addr = (char*)malloc(iden_len+dom_len+2);    // 记住为 0 和 '@' 保留空间
    strcpy(addr, identifier);
    addr[iden_len] = '@';
    strcpy(addr+iden_len+1, domain);
    return addr;
}

void test2()
{
    char* t = address("bs","somewhere");
    printf("%s\n",t);
    free(t);
}
```

