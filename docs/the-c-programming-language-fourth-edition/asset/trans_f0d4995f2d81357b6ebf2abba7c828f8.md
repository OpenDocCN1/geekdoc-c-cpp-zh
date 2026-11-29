

## `narrow` 与 `widen`
调用 `narrow(b,e,def,v)` 会取出范围 [b:e) 中的每个字符，并将窄化后的版本放入数组 `v` 的相应位置。

总体思路是：`narrow()` 从较大的字符集转换到较小的字符集，而 `widen()` 执行逆操作。对于来自较小字符集的字符 `c`，我们期望：
`c == narrow(widen(c,0)) // not guaranteed`

只要 `c` 所表示的字符在“较小字符集”中只有唯一一种表示，这一点就成立。然而，这并不能保证。如果 `char` 所表示的字符不是较大字符集（`C`）所表示字符的子集，那么我们就应当预期会出现异常，以及以通用方式处理字符的代码可能遇到问题。

类似地，对于来自较大字符集的字符 `ch`，我们可能会期望：
`widen(narrow(ch,def)) == ch || widen(narrow(ch,def)) == widen(def) // not guaranteed`

然而，尽管情况常常如此，但对于在较大字符集中由多个值表示、而在较小字符集中只表示一次的字符，这一点无法保证。例如，数字（比如 7）在大型字符集中往往有若干种各自独立的表示。其原因通常在于：大型字符集把若干传统字符集作为子集，而较小字符集中的字符被复制了一份，以便于转换。

对于基本源字符集（§6.1.2）中的每个字符，都保证 `widen(narrow(ch_lit,0)) == ch_lit`

例如：

`widen(narrow('x',0)) == 'x'`

`narrow()` 和 `widen()` 函数会尽可能尊重字符分类。例如，如果 `is(alpha,c)`，那么只要 `alpha` 是所用 `locale` 的有效掩码，就有 `is(alpha,narrow(c,'a'))` 和 `is(alpha,widen(c))`。

总体上使用 `ctype` facet、特别是使用 `narrow()` 和 `widen()` 函数的一个主要理由，是能够编写对任意字符集进行 I/O 和字符串操作的代码，也就是说，让这类代码相对于字符集是通用的。这意味着 `iostream` 的实现严重依赖这些设施。通过依赖 `<iostream>` 和 `<string>`，用户可以避免大多数直接使用 `ctype` facet 的情况。

提供了 `ctype` 的 `_byname` 版本（§39.4、§39.4.1）：

```cpp
template<class C>
class ctype_byname : public ctype<C> {
// ...
};
```

### 39.4.6 字符编码转换
有时，存储在文件中的字符表示与这些相同字符在主存中所需的表示不同。例如，日文字符常常以文件形式存储，其中用指示符（“shift”）来标明给定字符序列属于四种常用字符集（汉字、片假名、平假名和罗马字）中的哪一种。这有点笨拙，因为每个字节的含义取决于其“shift 状态”，但它可以节省内存，因为只有汉字的表示需要多于 1 个字节。在主存中，当这些字符以多字节字符集表示（其中每个字符大小相同）时，操作起来更容易。这类字符（例如 Unicode 字符）通常被放入宽字符（`wchar_t`；§6.2.3）中。因此，`codecvt` facet 提供了一种在读取或写入时把字符从一种表示转换为另一种表示的机制。例如：

- 磁盘表示：JIS
- 由 `codecvt` 控制的 I/O 转换
- 主存表示：Unicode

这种代码转换机制足够通用，可以提供任意的字符表示转换。它使我们能够编写程序，使用一种合适的内部字符表示（存储在 `char`、`wchar_t` 或别的类型中），然后通过调整 `iostreams` 所使用的 locale 来接受各种输入字符流表示。另一种做法则是修改程序本身，或者把输入和输出文件在各种格式之间来回转换。

当字符在流缓冲区与外部存储之间移动时，`codecvt` facet 提供不同字符集之间的转换：

```cpp
class codecvt_base {
public:
enum result {
// result indicators
ok, partial, error, nocnv
};
};

template<class In, class Ex, class SS>
class codecvt : public locale::facet, public codecvt_base {
public:
using intern_type = In;
using extern_type = Ex;
using state_type = SS;
// ...
};
```

`codecvt<In,Ex,SS>` facet（§iso.22.5）

```cpp
using CI = const In; 
using CE = const Ex; 
result in(SS& st, CE* b, CE* e, CE*& next, In* b2, In* e2, In*& next2) const; 
result out(SS& st, CI* b, CI* e, CI*& next, Ex* b2, Ex* e2, Ex*& next2) const; 
result unshift(SS& st, Ex* b, Ex* e, Ex*& next) const; 
int encoding() const noexcept; 
bool always_noconv() const noexcept; 
int length(SS& st, CE* b, CE* e, size_t max) const; 
int max_length() const noexcept;
```

`basic_filebuf`（§38.2.1）使用 `codecvt` facet 来读取或写入字符。`basic_filebuf` 从流的 locale（§38.1）获取该 facet。

`State` 模板参数是用于保存被转换流的 shift 状态的类型。`State` 还可以通过指定特化来标识不同的转换。后一种做法很有用，因为各种字符编码（字符集）的字符都可以存储在相同类型的对象中。例如：

```cpp
class JISstate { /* ... */ };

p = new codecvt<wchar_t,char,mbstate_t>; // standard char to wide char
q = new codecvt<wchar_t,char,JISstate>;   // JIS to wide char
```

如果没有不同的 `State` 参数，facet 就无法知道该对 `char` 流假定哪种编码。来自 `<cwchar>` 或 `<wchar.h>` 的 `mbstate_t` 类型标识了系统在 `char` 与 `wchar_t` 之间的标准转换。

也可以把新的 `codecvt` 创建为派生类，并按名称标识。例如：

```cpp
class JIScvt : public codecvt<wchar_t,char,mbstate_t> {
// ...
};
```

调用 `in(st,b,e,next,b2,e2,next2)` 会读取范围 [b:e) 中的每个字符并尝试转换它。如果某个字符被转换了，`in()` 就把其转换后的形式写入 [b2:e2) 范围中的相应位置；如果没有转换，`in()` 就在该处停止。返回时，`in()` 把最后读取的字符之后一个位置存入 `next`（下一个要读取的字符），并把最后写入的字符之后一个位置存入 `next2`（下一个要写入的字符）。`in()` 返回的结果值表明完成了多少工作：

| 结果 | 说明 |
| :--- | :--- |
| `ok` | [b:e) 范围内的所有字符都被转换了 |
| `partial` | [b:e) 中并非所有字符都被转换 |
| `error` | 某个字符无法被转换 |
| `noconv` | 不需要转换 |

注意，部分转换并不一定是错误。可能还需要读取更多字符，多字节字符才完整并可以写出；也可能需要清空输出缓冲区，以便腾出空间容纳更多字符。

`state_type` 参数 `st` 表示调用 `in()` 开始时输入字符序列的状态。当外部字符表示使用 shift 状态时，这一点很重要。注意 `st` 是一个（非 const）引用参数：调用结束时，`st` 保存输入序列的 shift 状态。这使得程序员能够处理部分转换，并通过多次调用 `in()` 来转换长序列。

调用 `out(st,b,e,next,b2,e2,next2)` 以与 `in()` 从外部表示转换到内部表示相同的方式，把 [b:e) 从内部表示转换到外部表示。

字符流必须以“中性”（未 shift）状态开始和结束。通常，该状态就是 `state_type{}`。

调用 `unshift(ss,b,e,next)` 会查看 `st`，并按需要在 [b:e) 中放入字符，以把字符序列带回那个未 shift 的状态。`unshift()` 的结果以及 `next` 的用法与 `out()` 相同。

调用 `length(st,b,e,max)` 返回 `in()` 能够从 [b:e) 转换的字符数。

`encoding()` 的返回值含义如下：

- `-1`：外部字符集的编码使用状态（例如使用 shift 和 unshift 字符序列）。
- `0`：该编码使用可变数量的字节来表示单个字符（例如，字符表示可能使用某个字节中的一位来指示该字符是用 1 个字节还是 2 个字节表示）。
- `n`：外部字符表示的每个字符都是 `n` 个字节。

如果内部字符集与外部字符集之间不需要转换，调用 `always_noconv()` 返回 `true`，否则返回 `false`。显然，`always_noconv()==true` 使实现有可能提供最高效的实现，即根本不调用转换函数。

调用 `cvt.max_length()` 返回对于一组有效参数，`cvt.length(ss,p,q,n)` 所能返回的最大值。

我能想到的最简单的代码转换，是把输入转换为大写。因此，这差不多就是一个 `codecvt` 在仍能提供服务的情况下所能达到的最简单程度：

