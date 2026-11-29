

## 39.4.6 字符编码转换

有时，文件中存储的字符表示形式与主存中相同字符所需的表示形式不同。例如，日文字符通常存储在使用指示符（“shift”）来指明给定字符序列属于哪四种常见字符集（汉字、片假名、平假名和罗马字）之一的文件中。由于每个字节的含义取决于其“shift 状态”，这在某种程度上显得笨拙，但它可以节省内存，因为只有一个汉字需要超过 1 个字节的表示。在主存中，当这些字符表示为多字节字符集（其中每个字符具有相同的大小）时，操作起来更容易。此类字符（例如，Unicode 字符）通常被放置在宽字符（**wchar_t**，§6.2.3）中。因此，**codecvt** facet 提供了一种机制，用于在读取或写入时将字符从一种表示形式转换为另一种表示形式。例如：

![](img/5a770be110e10d07c9c365ae98349a20_1160_0.png)

这种字符转换机制具有足够的通用性，可以提供字符表示形式的任意转换。它允许我们编写程序，使用合适的内部字符表示形式（存储在 **char**、**wchar_t** 或其他类型中），然后通过调整 **iostreams** 使用的 **locale** 来接受各种输入字符流表示形式。替代方案是修改程序本身，或者将输入/输出文件从/转换为各种格式。

当字符在流缓冲区和外部存储之间移动时，**codecvt** facet 提供不同字符集之间的转换：

```
class codecvt_base { public: enum result { // result indicators ok, partial, error, noconv }; }; template<class In, class Ex, class SS> class codecvt : public locale::facet, public codecvt_base { public: using intern_type = In; using extern_type = Ex; using state_type = SS; // ... };
codecvt<In,Ex,SS> facet (§iso.22.5)
using CI = const In; using CE = const Ex;
result in(state_type& st, CE* b, CE* e, CE*& next, In* b2, In* e2, In*& next2) const;
result out(state_type& st, CI* b, CI* e, CI*& next, Ex* b2, Ex* e2, Ex*& next2) const;
result unshift(state_type& st, Ex* b, Ex* e, Ex*& next) const;
int encoding() const noexcept;
bool always_noconv() const noexcept;
int length(state_type& st, CE* b, CE* e, size_t max) const;
int max_length() const noexcept;
```

**basic_filebuf**（§38.2.1）使用 **codecvt** facet 来读取或写入字符。**basic_filebuf** 从流的 **locale**（§38.1）中获取此 facet。

模板参数 **State** 是用于保存正在转换的流的 shift 状态的类型。**State** 也可以通过指定特化来标识不同的转换。后者很有用，因为各种字符编码（字符集）的字符可以存储在同一类型的对象中。例如：

```
class JIState { /* */ };
p = new codecvt<wchar_t,char,mbstate_t>; // standard char to wide char
q = new codecvt<wchar_t,char,JIState>; // JIS to wide char
```

如果没有不同的 **State** 参数，facet 将无法知道应为 **chars** 流假设哪种编码。**<cwchar>** 或 **<wchar.h>** 中的 **mbstate_t** 类型标识了 **char** 和 **wchar_t** 之间的系统标准转换。

也可以创建作为派生类的新 **codecvt**，并通过名称进行标识。例如：

```
class JIScvt : public codecvt<wchar_t,char,mbstate_t> {
    // ...
};
```

调用 **in(st, b, e, next, b2, e2, next2)** 读取范围 **[b:e]** 中的每个字符并尝试转换它。如果字符被转换，**in()** 将其转换后的形式写入 **[b2:e2]** 范围中的对应位置；如果没有，**in()** 在该点停止。返回时，**in()** 将最后读取的字符之后的位置存储在 **next** 中（下一个要读取的字符），并将最后写入的字符之后的位置存储在 **next2** 中（下一个要写入的字符）。**in()** 返回的 **result** 值指示完成了多少工作：

| codecvt_base result (§iso.22.4.1.4) | |
| :--- | :--- |
| **ok** | **[b:e]** 范围中的所有字符都已转换 |
| **[b:e]** 中的并非所有字符都已转换 |
| 无法转换某个字符 |
| 不需要转换 |

请注意，**partial** 转换不一定是错误。可能还需要读取更多字符才能完成多字节字符并写入，或者可能需要清空输出缓冲区以为更多字符腾出空间。

`state_type` 参数 `st` 指示在调用 `in()` 开始时输入字符序列的状态。当外部字符表示形式使用 shift 状态时，这一点很重要。注意 `st` 是一个（非 `const`）引用参数：在调用结束时，`st` 保存输入序列的 shift 状态。这允许程序员处理 `partial` 转换，并使用多次调用 `in()` 来转换长序列。

调用 `out(st,b,e,next,b2,e2,next2)` 以与 `in()` 从外部表示形式转换到内部表示形式相同的方式，将 `[b:e)` 从内部表示形式转换到外部表示形式。

字符流必须以“中性”（未 shift）状态开始和结束。通常，该状态为 `state_type()`。

调用 `unshift(st,b,e,next)` 查看 `st` 并在 `[b:e)` 中放置必要的字符，使字符序列恢复到未 shift 状态。`unshift()` 的结果和 `next` 的使用方式与 `out()` 相同。

调用 `length(st,b,e,max)` 返回 `in()` 可以从 `[b:e)` 转换的字符数。`encoding()` 的返回值含义如下：

- -1 外部字符集的编码使用状态（例如，使用 shift 和 unshift 字符序列）。
- 0 编码使用不同数量的字节来表示单个字符（例如，字符表示形式可能使用字节中的位来指示该字符使用 1 个还是 2 个字节表示）。
- n 外部字符表示形式中的每个字符为 n 字节。

如果内部字符集和外部字符集之间不需要转换，调用 `always_noconv()` 返回 `true`，否则返回 `false`。显然，`always_noconv()==true` 为实现提供仅提供最高效实现（即不调用转换函数）的可能性。

调用 `max_length()` 返回对于有效参数集，`length(st,b,e,max)` 可以返回的最大值。

我能想到的最简单的代码转换是将输入转换为大写。因此，这是 `codecvt` 在提供服务的简单程度极限：

```
class Cvt_to_upper : public codecvt<char,char,mbstate_t> {
   // convert to uppercase
   public:
      explicit Cvt_to_upper(size_t r = 0) : codecvt(r) { }

   protected:
      // read external representation, write internal representation:
      result do_in(State& s,
               const char* from, const char* from_end, const char*& from_next,
               char* to, char* to_end, char*& to_next
               ) const override;

      // read internal representation, write external representation:
      result do_out(State& s,
               const char* from, const char* from_end, const char*& from_next,
               char* to, char* to_end, char*& to_next
               ) const override;
result do_unshift(State&, char* to, char* to_end, char*& to_next) const override { return ok; }
int do_encoding() const noexcept override { return 1; }
bool do_always_noconv() const noexcept override { return false; }
int do_length(const State&, const char* from, const char* from_end, size_t max) const override;
int do_max_length() const noexcept override; // maximum possible length()
};
codecvt<char,char,mbstate_t>::result
Cvt_to_upper::do_in(State& s,
const char* from, const char* from_end, const char*& from_next,
char* to, char* to_end, char*& to_next) const
{
return codecvt<char,char,mbstate_t>::do_out(s,from,from_end,from_next,to,to_end,to_next);
}
codecvt<char,char,mbstate_t>::result
Cvt_to_upper::do_in(State& s,
const char* from, const char* from_end, const char*& from_next,
char* to, char* to_end, char*& to_next) const
{
// ...
}
int main() // trivial test
{
locale ulocale(locale(), new Cvt_to_upper);
cin.imbue(ulocale);
for (char ch; cin>>ch; )
cout<<ch;
}
```

提供了 codecvt 的 _byname_ 版本（§39.4，§39.4.1）：

```
template<class I, class E, class State>
class codecvt_byname : public codecvt<I,E,State> {
// ...
};
```

## 39.4.7 消息

自然，大多数最终用户更喜欢使用其母语与程序交互。然而，我们无法提供一种标准的机制来表达特定于 locale 的通用交互。相反，库提供了一种简单的机制，用于保持一组特定于 locale 的字符串，程序员可以用其组成简单消息。本质上，messages 实现了一个琐碎的只读数据库：

