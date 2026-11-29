

对于较大的对象，我们采用按引用传递。例如，因为 Matrix（一个 double 的简单矩阵；§17.5.1）很可能比几个字大，所以我们使用按引用传递：

```cpp
Matrix operator+(const Matrix&, const Matrix&); // pass-by-const-reference
```

特别是，我们使用 const 引用来传递那些被调用函数不打算修改的大对象（§12.2.1）。

通常，运算符返回一个结果。返回指向新创建对象的指针或引用通常是个非常糟糕的主意：使用指针会导致记号问题，而引用自由存储上的对象（无论是通过指针还是引用）会导致内存管理问题。相反，按值返回对象。对于大对象，例如 Matrix，定义移动操作以使这种值的传递高效（§3.2，§17.5.2）。例如

```cpp
Matrix operator+(const Matrix& a, const Matrix& b) // return-by-value
{
    Matrix res {a};
    res += b;
    return res;
}
```

请注意，返回其参数对象之一的运算符可以——而且通常也会——返回引用。例如，我们可以这样定义 Matrix 的 operator +=：

```cpp
Matrix& Matrix::operator+=(const Matrix& a) // return-by-reference
{
    if (dim[0]==a.dim[0] || dim[1]==a.dim[1])
        throw std::exception("bad Matrix += argument");
    double* p = elem;
    double* q = a.elem;
    double* end = p+dim[0]*dim[1];
    while(p!=end)
        *p++ += *q++;
    return *this;
}
```

这对于作为成员实现的运算函数尤其常见。

如果函数只是将对象传递给另一个函数，则应使用右值引用参数（§17.4.3，§23.5.2，§28.6.3）。

## 18.2.5 命名空间中的运算符

运算符要么是类的成员，要么定义在某个命名空间中（可能是全局命名空间）。请考虑标准库中字符串 I/O 的这个简化版本：

```cpp
namespace std { // simplified std
class string {
    // ...
};

class ostream {
  // ...
  ostream& operator<<(const char*);    // output C-style string
};

extern ostream cout;

ostream& operator<<(ostream&, const string&);  // output std::string
} // namespace std

int main() {
  const char* p = "Hello";
  std::string s = "world";
  std::cout << p << ", " << s << "\n";
}
```

自然，这会输出 Hello, world!。但是为什么呢？请注意，我没有通过编写以下内容使 std 中的所有内容都可访问：

```cpp
using namespace std;
```

相反，我为 string 和 cout 使用了 std:: 前缀。换句话说，我行为端正，没有污染全局命名空间或以其他方式引入不必要的依赖。

C 风格字符串的输出运算符是 std::ostream 的成员，因此按定义

```cpp
std::cout << p
```

表示

```cpp
std::cout::operator<<(p)
```

但是，std::ostream 没有输出 std::string 的成员函数，因此

```cpp
std::cout << s
```

表示

```cpp
operator<<(std::cout, s)
```

在命名空间中定义的运算符可以根据其操作数类型来查找，就像函数可以根据其参数类型来查找一样（§14.2.4）。特别是，cout 在命名空间 std 中，因此在查找 << 的合适定义时会考虑 std。这样一来，编译器找到并使用：

```cpp
std::operator<<(std::ostream&, const string&)
```

考虑二元运算符 @。如果 x 的类型是 X，y 的类型是 Y，则 x@y 的解析过程如下：

- 如果 X 是类，则在 X 的成员或 X 的基类的成员中查找 operator@；并且
- 在 x@y 周围的上下文中查找 operator@ 的声明；并且
- 如果 X 在命名空间 N 中定义，则在 N 中查找 operator@ 的声明；并且
- 如果 Y 在命名空间 M 中定义，则在 M 中查找 operator@ 的声明。

可能会找到多个 operator@ 的声明，并使用重载解析规则（§12.3）来找到最佳匹配（如果有的话）。只有当运算符至少有一个用户定义类型的操作数时，才应用此查找机制。因此，将考虑用户定义的转换（§18.3.2，§18.4）。请注意，类型别名只是同义词，而不是单独的用户定义类型（§6.5）。

一元运算符的解析过程类似。

请注意，在运算符查找中，成员并不优先于非成员。这与查找命名函数不同（§14.2.4）。运算符不被隐藏，这确保了内置运算符永远不可访问，并且用户可以在不修改现有类声明的情况下为运算符提供新含义。例如：

```cpp
X operator(X);
struct Z {
    Z operator();        // does not hide ::operator()()
    X f(X) { return ...; } // invoke ::operator(X)
    int(int x) { ... } // invoke the built-in for ints
};
```

特别是，标准 iostream 库定义了 << 成员函数来输出内置类型，用户可以定义 << 来输出用户定义类型，而无需修改类 ostream（§38.4.2）。

## 18.3 复数类型

§18.1 中介绍的复数实现过于限制，无法让任何人满意。例如，我们期望以下代码能正常工作：

```cpp
void f()
{
    complex a {1,2};
    complex b {3};
    complex c {a+2,3};
    complex d {2+b};
    b = c;
}
```

此外，我们期望提供一些额外的运算符，例如用于比较的 == 和用于输出的 <<，以及一组合适的数学函数，例如 sin() 和 sqrt()。

类 complex 是具体类型，因此其设计遵循 §16.3 的准则。此外，复数运算的用户严重依赖运算符，complex 的定义涉及运算符重载的大部分基本规则。

本节开发的 complex 类型将 double 用于其标量，大致相当于标准库的 complex<double>（§40.4）。

### 18.3.1 成员和非成员运算符

我倾向于尽量减少直接操作对象表示的函数数量。可以通过仅在类本身中定义那些本质上修改其第一个参数值的运算符（例如 +=）来实现这一点。那些仅根据参数值生成新值的运算符（例如 +）则在类外部定义，并在其实现中使用基本运算符：

```cpp
class complex {
    double re, im;
public:
    complex& operator+=(complex a); // needs access to representation
    // ...
};
```

```cpp
complex operator+(complex a, complex b)
{
    return a += b; // access representation through +=
}
```

此 operator+() 的参数按值传递，因此 a+b 不会修改其操作数。根据这些声明，我们可以编写：

```cpp
void f(complex x, complex y, complex z)
{
    complex r1 (x+y+z); // r1 = operator+(operator+(x,y),z)
    complex r2 (x); // r2 = x
    r2 += y; // r2.operator+=(y)
    r2 += z; // r2.operator+=(z)
}
```

除了可能的效率差异外，r1 和 r2 的计算是等价的。复合赋值运算符（例如 += 和 -=）通常比其“简单”的对应运算符（+ 和 -）更容易定义。这起初让大多数人感到惊讶，但这是因为 + 操作涉及三个对象（两个操作数和结果），而 += 操作只涉及两个对象。在后一种情况下，通过消除对临时变量的需求来提高运行时效率。例如：

```cpp
inline complex& complex::operator+=(complex a)
{
    re += a.re;
    im += a.im;
    return *this;
}
```

这不需要临时变量来保存加法结果，并且编译器可以完美地将其内联。

优秀的优化器也会为普通 + 运算符的使用生成接近最优的代码。然而，我们并不总是有优秀的优化器，并且并非所有类型都像 complex 那么简单，因此 §19.4 讨论了定义具有直接访问类表示的运算符的方法。

### 18.3.2 混合模式算术

为了处理 2*z（其中 z 是 complex），我们需要定义 operator * 以接受不同类型的操作数。用 Fortran 术语来说，我们需要混合模式算术。我们可以通过添加适当的运算符版本来简单地实现这一点：

