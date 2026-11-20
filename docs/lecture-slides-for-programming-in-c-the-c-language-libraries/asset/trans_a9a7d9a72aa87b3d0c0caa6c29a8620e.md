

- 流插入符将数据写入输出流
- 重载 operator<<
- 具有通用形式

std::ostream& operator<<(std::ostream&, T) 其中类型 T 通常是 const 左值引用类型

- 示例:

```cpp
std::ostream& operator<<(std::ostream& outStream,
const Complex& a)
{
    outStream << a.real() << ' ' << a.imag();
    return outStream;
}
```

- 流插入符和流提取符应使用兼容格式（即，流插入符写入的内容应能被流提取符读取）

- 流提取符从输入流读取数据
- 重载 operator>>
- 具有通用形式
  std::istream& operator>>(std::istream&, T) 其中类型 T 通常是非 const 左值引用类型

- 示例:
  ```cpp
  std::istream& operator>>(std::istream& inStream,
                           Complex& a)
  {
      double real = 0.0;
      double imag = 0.0;
      inStream >> real >> imag;
      a = Complex(real, imag);
      return inStream;
  }
  ```

## 结构化绑定

- 结构化绑定允许通过单条语句，使用 pair、tuple、数组或结构体中的值来声明并初始化多个变量
- 声明使用 auto 关键字
- 变量用括号括起来
- 多个变量之间用逗号分隔

## 结构化绑定示例

```cpp
#include <tuple>
#include <array>
#include <cassert>
int main() {
  int a[3] = {1, 2, 3};
  auto [a0, a1, a2] = a;
  assert(a0 == a[0] && a1 == a[1] && a2 == a[2]);
  int b[3] = {0, 2, 3};
  auto& [b0, b1, b2] = b;
  ++b0;
  assert(b[0] == 1);
  std::array<int, 3> c = {1, 2, 3};
  auto [c0, c1, c2] = c;
  assert(c0 == c[0] && c1 == c[1] && c2 == c[2]);
  auto t = std::make_tuple(true, 42, 'A');
  auto [tb, ti, tc] = t;
  assert(tb == true && ti == 42 && tc == 'A');
}
```

```cpp
#include <map>
#include <string>
#include <iostream>

int main() {
    std::map<std::string, int> m = {
        {"apple", 1},
        {"banana", 2},
        {"orange", 3},
    };
    for (auto& [key, value] : m) {
        std::cout << key << ' ' << value << '\n';
    }
}
```

## 字面量类型

- 以下各类型均称为字面量类型：
  - `void`
  - 标量类型（例如，整型、浮点型、指针、枚举、成员指针）
  - 引用类型
  - 同时具有以下所有属性的类类型：
    - 具有平凡析构函数
    - 要么是：聚合类型；或至少具有一个非拷贝或移动构造函数的 constexpr 构造函数的类型；或闭包类型
    - 所有非静态数据成员和基类均为非易失性字面量类型
  - 字面量类型的数组

- 字面量类型示例：
  - `int`、`double` 和 `std::complex<double>`

- 不是字面量类型的类型示例：
  - `std::vector<int>` 和 `std::string`

- 字面量类型在 constexpr 变量、函数和构造函数的上下文中很重要

- constexpr 变量必须满足以下要求：
  - 其类型必须是字面量类型
  - 必须立即初始化
  - 其初始化的完整表达式必须是常量表达式（包括所有隐式转换和构造函数调用）

- constexpr 函数必须满足以下要求：
  - 不能是虚函数
  - 其返回类型必须是字面量类型
  - 每个参数必须是字面量类型
  - 函数体必须是 deleted 或 defaulted，或者只能包含以下语句以外的任何语句：
    - asm 声明
    - goto 语句
    - 除 `case` 和 `default` 以外的带标签语句
    - try 块
    - 非字面量类型变量的定义
    - 静态或线程存储持续时间变量的定义
    - 未执行初始化的变量的定义
  - 如果函数是默认的拷贝/移动赋值，则其所属类不能具有可变成员

- constexpr 构造函数必须满足以下要求：
  - 每个参数必须是字面量类型
  - 类不能有任何虚基类
  - 构造函数不能有函数 try 块
  - 构造函数体必须是 deleted 或 defaulted，或者满足以下约束：
    - 构造函数体的复合语句必须满足 constexpr 函数体的约束
    - 每个基类子对象和每个非静态数据成员必须被初始化
    - 用于初始化非静态成员和基类的每个构造函数都必须是 constexpr 构造函数
  - 如果构造函数是默认的拷贝/移动构造函数，则其所属类不能具有可变成员

## 第 2.4.5 节

## 临时对象

- 临时对象是由编译器引入的无名对象。

- 临时对象在以下情况中使用：
  - 表达式求值
  - 参数传递
  - 函数返回（按值返回）
  - 引用初始化

- 了解何时会引入临时对象非常重要，因为临时对象的引入会影响性能。

- 表达式求值：

```cpp
std::string s1("Hello ");
std::string s2("World");
std::string s;
s = s1 + s2; // must create temporary
// std::string tmp(s1 + s2);
// s = tmp;
```

- 参数传递：

```cpp
double func(const double& x);
func(3); // must create temporary
// double tmp = 3;
// func(tmp);
```

- 引用初始化：

```cpp
int i = 2;
const double& d = i; // must create temporary
// double _tmp = i;
// const double& d = _tmp;
```

- 函数返回：

```cpp
std::string getMessage();
std::string s;
s = getMessage(); // must create temporary
// std::string _tmp(getMessage());
// s = _tmp;
```

- 在大多数（但并非所有）情况下，临时对象在包含创建临时对象的位置的完整表达式求值的最后一步被销毁。

## 临时对象示例

```cpp
class Complex {
public:
    Complex(double re = 0.0, double im = 0.0) : re_(re),
        im_(im) {}
    Complex(const Complex& a) = default;
    Complex(Complex&& a) = default;
    Complex& operator=(const Complex& a) = default;
    Complex& operator=(Complex&& a) = default;
    ~Complex() = default;
    double real() const {return re_;}
    double imag() const {return im_;}

private:
    double re_; // The real part.
    double im_; // The imaginary part.
};

Complex operator+(const Complex& a, const Complex& b) {
    return Complex(a.real() + b.real(), a.imag() + b.imag());
}

int main() {
    Complex a(1.0, 2.0);
    Complex b(1.0, 1.0);
    Complex c;
    // ...
    c = a + b;
}
```

### 原始代码:

```cpp
int main() {
    Complex a(1.0, 2.0);
    Complex b(1.0, 1.0);
    Complex c;
    // ...
    c = a + b;
}
```

### 显示临时对象的代码:

```cpp
int main() {
    Complex a(1.0, 2.0);
    Complex b(1.0, 1.0);
    Complex c;
    // ...
    Complex _tmp(a + b);
    c = _tmp;
}
```

## 前置与后置递增/递减

```cpp
class Counter {
public:
    Counter() : count_(0) {}
    int getCount() const {return count_;}
    Counter& operator++() { // prefix increment
        ++count_;
        return *this;
    }
    Counter operator++(int) { // postfix increment
        Counter old(*this);
        ++count_;
        return old;
    }
private:
    int count_; // counter value
};
int main() {
    Counter x;
    Counter y;
    y = ++x; // no temporaries, int increment, operator=
    y = x++; // 1 temporary, 1 named, 2 constructors,
             // 2 destructors, int increment, operator=
}
```

```cpp
#include <complex>
using std::complex;

int main() {
    complex<double> a(1.0, 1.0);
    complex<double> b(1.0, -1.0);
    complex<double> z(0.0, 0.0);

    // 2 temporary objects
    // 2 constructors, 2 destructors
    // 1 operator=, 1 operator+, 1 operator*
    z = b * (z + a);

    // no temporary objects
    // only 1 operator+= and 1 operator*=
    z += a;
    z *= b;
}
```

