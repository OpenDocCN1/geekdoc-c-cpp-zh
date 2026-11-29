

一种更具选择性，而且通常更好的方法是为特定类提供这些操作。这个类可能是许多派生类的基类。例如，我们可能希望类 Employee 为其自身及其所有派生类提供专用的分配器和释放器：

```
class Employee {
public:
// ...
void operator new(size_t);
void operator delete(void*, size_t);
void operator new[](size_t);
void operator delete[](void*, size_t);
};
```

成员 operator new(s) 和 operator delete(s) 是隐式静态成员。因此，它们没有 this 指针且不修改对象。它们提供可由构造函数初始化和由析构函数清理的存储。

```
void* Employee::operator new(size_t s)
{
// allocate s bytes of memory and return a pointer to it
}
```

```
void Employee::operator delete(void* p, size_t s)
{
if (p) {
// delete only if p!=0; see §11.2, §11.2.3
// assume p points to bytes of memory allocated by Employee::operator new()
// and free that memory for reuse
}
}
```

此前神秘的 size_t 参数的用途现在变得显而易见了。它是被删除对象的大小。删除一个“普通” Employee 时，参数值为 sizeof(Employee)；删除从 Employee 派生且没有自己的 operator delete() 的 Manager 时，参数值为 sizeof(Manager)。这使得类特定的分配器可以避免为每次分配存储大小信息。当然，类特定的分配器可以存储此类信息（如通用分配器所必须的那样）并忽略 operator delete() 的 size_t 参数。但是，这样做会使得在速度和内存消耗方面显著优于通用分配器变得更加困难。

编译器如何知道如何向 operator delete() 提供正确的大小？delete 操作中指定的类型与被删除对象的类型匹配。如果我们通过指向基类的指针删除对象，该基类必须具有虚析构函数（§17.2.5），才能给出正确的大小：

```
Employee* p = new Manager; // potential trouble (the exact type is lost)
delete p; // hope Employee has a virtual destructor
```

原则上，随后由析构函数（它知道其类的大小）执行释放操作。

## 19.2.6 用户定义字面量

C++ 为多种内置类型提供了字面量（§6.2.6）：

```
123 // int
1.2 // double
1.2F // float
'a' // char
1ULL // unsigned long long
0xD0 // hexadecimal unsigned
"as" // C-style string (const char[3])
```

此外，我们可以为用户定义类型定义字面量，也可以为内置类型定义新形式的字面量。例如：

```
"Hi!"s // string, not "zero-terminated array of char"
1.2i // imaginary
101010111000101b // binary
123s // seconds
123.56km // it's not miles! (units)
1234567890123456789012345678901234567890x // extended-precision
```

此类用户定义字面量通过字面量运算符的概念来支持，该运算符将带有给定后缀的字面量映射到所需类型。字面量运算符的名称是 operator"" 后跟后缀。例如：

```
constexpr complex<double> operator"" i(long double d) // imaginary literal
{
    return {0,d}; // complex is a literal type
}
```

```
std::string operator"" s(const char* p, size_t n) // std::string literal
{
    return string(p,n); // requires free-store allocation
}
```

这两个运算符分别定义后缀 i 和 s。我使用 constexpr 以启用编译时求值。有了这些，我们可以写：

```
template<typename T> void f(const T&);
```

```
void g()
{
    f("Hello"); // pass pointer to char"
    f("Hello"s); // pass (five-character) string object
    f("Hello""s"); // pass (six-character) string object
    auto z = 2+1i; // complex(2,1)
}
```

基本（实现）思想是，在解析可能是字面量的内容后，编译器总是会检查后缀。用户定义字面量机制仅允许用户指定新后缀并定义对其之前的字面量要做什么。不可能重新定义内置字面量后缀的含义或扩展字面量的语法。

有四种字面量可以加后缀来构成用户定义字面量（iso.2.14.8）：

- 整数字面量（§6.2.4.1）：可被接受 unsigned long long 或 const char* 参数的字面量运算符，或由模板字面量运算符接受，例如，123m 或 12345678901234567890X
- 浮点字面量（§6.2.5.1）：可被接受 long double 或 const char* 参数的字面量运算符，或由模板字面量运算符接受，例如，12345678901234567890.976543210x 或 3.99e
- 字符串字面量（§7.3.2）：可被接受 (const char*, size_t) 参数对的字面量运算符，例如，"string"s 和 R"("Foo\bar")-path"
- 字符字面量（§6.2.3.2）：可被接受 char、wchar_t、char16_t 或 char32_t 类型字符参数的字面量运算符，例如，f、'r'unic 或 bEEF'、w。

例如，我们可以定义一个字面量运算符来收集无法用任何内置整数类型表示的整数值的数字：

```
Bignum operator"" x(const char* p)
{
    return Bignum(p);
}
```

```
void f(Bignum);
```

```
f(123456789012345678901234567890123456789012345x);
```

在这里，C 风格字符串 "123456789012345678901234567890123456789012345" 被传递给 operator"" x()。请注意，我没有将这些数字放在双引号中。我为我的运算符请求了 C 风格字符串，编译器从提供的数字中交付了它。

要将程序源文本中的 C 风格字符串传入字面量运算符，我们需要同时请求字符串及其字符数。例如：

```
string operator"" s(const char* p, size_t n);
```

```
string s1 = "one two"s; // calls operator ""("one two",7)
string s22 = "two"twos"; // calls operator ""("twotwo",7)
string sxx = R"("twotwo"s); // calls operator ""("twotwo",8)
```

在原始字符串（§7.3.2.1）中，"\m" 表示两个字符 '\' 和 'm'。

要求字符数的理由是，如果我们想要“另一种字符串”，我们几乎总是需要知道字符数。

仅接受 const char* 参数（不带大小）的字面量运算符可以应用于整数和浮点字面量。例如：

```
string operator"" SS(const char* p); // warning: this will not work as expected
```

```
string s12 = "one two"SS; // error: no applicable literal operator
string s13 = 13SS; // OK, but why would anyone do that?
```

将数值转换为字符串的字面量运算符可能会非常令人困惑。

模板字面量运算符是将其参数作为模板参数包而非函数参数的字面量运算符。例如：

```
template<char...>
constexpr int operator"" _b3(); // base 3, i.e., ternary
```

有了这个，我们得到：

```
201_b3 // means operator"" b3<2,'0','1'>(); so 9*2+0*3+1 == 19
241_b3 // means operator"" b3<2,'4','1'>(); so error: 4 isn't a ternary digit
```

可变参数模板技术（§28.6）可能令人望而却步，但这是在编译时为数字赋予非标准含义的唯一方法。

要定义 operator"" _b3()，我们需要一些辅助函数：

```
constexpr int ipow(int x, int n) // x to the nth power for n>=0
{
    return (n>0) ? x*ipow(n-1) : 1;
}
```

```
template<char>
constexpr int b3_helper() // handle the single ternary digit case
{
    static_assert(c<'3',"not a ternary digit");
    return c;
}
```

```
template<char c, char... tail> // peel off one ternary digit
constexpr int b3_helper()
{
    static_assert(c<'3',"not a ternary digit");
    return ipow(3,sizeof...(tail))*(c-'0')+b3_helper<tail...>();
}
```

有了这些，我们可以定义我们的基 3 字面量运算符：

```
template<char... chars>
constexpr int operator"" _b3() // base 3, i.e., ternary
{
    return b3_helper<chars...>();
}
```

许多后缀都很短（例如，s 表示 std::string，i 表示虚数，m 表示米（§28.7.3），x 表示扩展），因此不同用途很容易冲突。使用命名空间来防止冲突：

```
namespace Numerics {
    // ...
    class Bignum { /* ... */ };
    namespace literals {
        Bignum operator"" x(char const*);
    }
}

