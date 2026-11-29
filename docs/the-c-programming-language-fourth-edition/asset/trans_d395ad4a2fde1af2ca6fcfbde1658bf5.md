
## 第 19.2.6 节 用户定义字面量

```
0xD0 // hexadecimal unsigned
```

```
"as" // C-style string (const char[3])
```

此外，我们还可以为用户定义类型定义字面量，并为内置类型定义新的字面量形式。

例如：

```
"Hi!"s // string, not "zero-terminated array of char"
```

```
1.2i // imaginary
```

```
101010111000101b // binary
```

```
123s // seconds
```

```
123.56km // not miles! (units)
```

```
1234567890123456789012345678901234567890x // extended-precision
```

这种用户定义字面量是通过字面量运算符的概念来支持的，字面量运算符将带有给定后缀的字面量映射为所需的类型。字面量运算符的名称是 operator"" 后跟后缀。例如：

```
constexpr complex<double> operator"" i(long double d)
// imaginary literal
{
    return {0,d};
    // complex is a literal type
}
```

```
std::string operator"" s(const char* p, size_t n)
// std::string literal
{
    return string{p,n};
    // requires free-store allocation
}
```

这两个运算符分别定义了后缀 i 和 s。我使用 constexpr 来启用编译期求值。有了这些，我们就可以写：

```
template<typename T> void f(const T&);
```

```
void g()
{
    f("Hello"); // pass pointer to char*
    f("Hello"s); // pass (five-character) string object
    f("Hello\n"s); // pass (six-character) string object
    auto z = 2+1i; // complex {2,1}
}
```

基本（实现）思想是，在解析出可能是字面量的内容后，编译器总会检查后缀。用户定义字面量机制只是允许用户指定一个新的后缀，并定义在该字面量之前要做什么。不可能重新定义内置字面量后缀的含义，也不可能扩展字面量的语法。

有四种字面量可以添加后缀以构成用户定义字面量（§iso.2.14.8）：

-   整数字面量（§6.2.4.1）：由接受 **unsigned long long** 或 **const char*** 参数的字面量运算符或模板字面量运算符接受，例如 `123m` 或 `12345678901234567890X`
-   浮点字面量（§6.2.5.1）：由接受 **long double** 或 **const char*** 参数的字面量运算符或模板字面量运算符接受，例如 `12345678901234567890.976543210x` 或 `3.99s`
-   字符串字面量（§7.3.2）：由接受 (**const char***, **size_t**) 参数对的字面量运算符接受，例如 "string"s 和 R"(Foo\bar)"_path
-   字符字面量（§6.2.3.2）：由接受类型为 **char**、**wchar_t**、**char16_t** 或 **char32_t** 的字符参数的字面量运算符接受，例如 'f'_rune 或 u'BEEF'_w.

例如，我们可以定义一个字面量运算符来收集数字，用于表示任何内置整数类型都无法表示的整数值：

```
Bignum operator"" x(const char* p)
{
    return Bignum(p);
}
```

```
void f(Bignum);
f(1234567890123456789012345678901234567890123456789012345x);
```

这里，C 风格字符串 "1234567890123456789012345678901234567890123456789012345" 被传递给 operator"" x()。注意，我没有把这些数字放在双引号中。我为我的运算符请求了一个 C 风格字符串，编译器从提供的数字中生成了它。

为了从程序源代码文本获取 C 风格字符串并将其传入字面量运算符，我们同时请求字符串及其字符数。例如：

```
string operator"" s(const char* p, size_t n);
string s12 = "one two"s;
// calls operator""s("one two",7)
string s22 = "two\ntwo"s;
// calls operator""s("two\ntwo",7)
string sxx = R"(two\ntwo)"s; // calls operator""s("two\ntwo",8)
```

在原始字符串（§7.3.2.1）中，"\n" 表示两个字符 '\\' 和 'n'。

要求提供字符数的理由是，如果我们想要“一种不同的字符串”，我们几乎总是无论如何都想知道字符数。

仅接受 const char* 参数（且没有大小）的字面量运算符可以应用于整数和浮点字面量。例如：

```
string operator"" SS(const char* p); // warning: this will not work as expected
string s12 = "one two"SS;
// error: no applicable literal operator
string s13 = 13SS;
// OK, but why would anyone do that?
```

将数值转换为字符串的字面量运算符可能会相当令人困惑。

模板字面量运算符是一种字面量运算符，它将其参数作为模板参数包而不是函数参数来接受。例如：

```
template<char...>
constexpr int operator"" _b3();
// base 3, i.e., ternary
```

这样，我们得到：

```
201_b3 // means operator""_b3<'2','0','1'>(); so 9*2+0*3+1 == 19
```

```
241_b3 // means operator""_b3<'2','4','1'>(); so error: 4 isn't a ternary digit
```

可变参数模板技术（§28.6）可能令人困惑，但这是在编译期为数字赋予非标准含义的唯一方法。

为了定义 operator"" _b3()，我们需要一些辅助函数：

```
constexpr int ipow(int x, int n) // x to the nth power for n>=0
{
    return (n>0) ? x*ipow(n-1) : 1;
}
```

```
template<char c>
// handle the single ternary digit case
constexpr int b3_helper()
{
    static_assert(c<'3',"not a ternary digit");
    return c;
}
```

```
template<char c, char... tail>
// peel off one ternary digit
constexpr int b3_helper()
{
    static_assert(c<'3',"not a ternary digit");
    return ipow(3,sizeof...(tail))*(c-'0')+b3_helper(tail...);
}
```

这样，我们就可以定义我们的三进制字面量运算符：

```
template<char... chars>
constexpr int operator"" _b3()
// base 3, i.e., ternary
{
    return b3_helper(chars...);
}
```

许多后缀都会很短（例如，s 用于 std::string，i 用于虚数，m 用于米（§28.7.3），x 用于扩展），因此不同的用途很容易冲突。使用命名空间来防止冲突：

```
namespace Numerics {
    // ...
    class Bignum {/* ... */};
    namespace literals {
        Bignum operator"" x(char const*);
    }
}
using namespace Numerics::literals;
```

标准库保留所有不以初始下划线开头的后缀，因此请以下划线开头定义你的后缀，否则你的代码将来可能会出问题：

```
123km // reserved by the standard library
123_km // available for your use
```

## 19.3 String 类

本节介绍的相对简单的字符串类说明了几种技术，这些技术对使用常规定义运算符的类设计与实现很有用。这个 **String** 是标准库 **string**（§4.2，第 36 章）的简化版本。**String** 提供值语义、带检查和不带检查的字符访问、流 I/O、对范围 **for** 循环的支持、相等性操作以及连接运算符。我还添加了一个 **String** 字面量，而 **std::string** 尚未拥有。

为了与 C 风格字符串（包括字符串字面量（§7.3.2））简单互操作，我将字符串表示为以零结尾的字符数组。为了贴近实际，我实现了*短字符串优化*。也就是说，只有少量字符的 **String** 会将这些字符存储在类对象自身中，而不是存储在自由存储区。这优化了小字符串的使用。经验表明，对于大量应用来说，大多数字符串都很短。在多线程系统中，这种优化尤其重要，因为通过指针（或引用）共享不可行，而自由存储区的分配和释放相对昂贵。

为了让 **Strings** 通过在末尾添加字符来高效地“增长”，我实现了一种保留额外空间以供此类增长的方案，类似于 **vector**（§13.6.1）所用的方案。这使 **String** 成为各种输入形式的合适目标。

编写一个更好的字符串类和/或一个提供更多功能的字符串类是一项很好的练习。完成之后，我们就可以丢掉这些练习，使用 std::string（第 36 章）。

### 19.3.1 基本操作

String 类提供通常的一组构造函数、一个析构函数和赋值操作（§17.1）：

```
class String {
public:
    String(); // default constructor: x {""}
    explicit String(const char* p); // constructor from C-style string: x {"Euler"}
    String(const String&);
    // copy constructor
    String& operator=(const String&);
    // copy assignment
    String(String&& x);
    // move constructor
    String& operator=(String&& x);
    // move assignment
    ~String() { if (short_max<sz) delete[] ptr; }
    // destructor
```

