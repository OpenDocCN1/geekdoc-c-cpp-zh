

示例 5.6 展示了一个包含成员和非成员运算符的类定义。

## 示例 5.6 src/complex/complex.h

```
#include <iostream>
using namespace std;

class Complex {
    // binary nonmember function declarations
    friend ostream& operator<<(ostream& out, const Complex& c);
    friend Complex operator-(const Complex& c1, const Complex& c2);
    friend Complex operator*(const Complex& c1, const Complex& c2);
    friend Complex operator/(const Complex& c1, const Complex& c2);

public:
    Complex(double re = 0.0, double im = 0.0);

    // binary member function operators
    Complex& operator+=(const Complex& c);
    Complex& operator-=(const Complex& c);

    Complex operator+(const Complex& c2);

private:
    double m_Re, m_Im;
};
```

- 1 默认构造函数和转换构造函数。
- 2 这应该是一个非成员友元，就像其他非变异运算符一样。

示例 5.6 中声明的所有运算符都是二元运算符（接受两个操作数）。对于成员函数，只有一个形式参数，因为第一个（左侧）操作数是隐式的：*this。成员运算符的定义在示例 5.7 中显示。

## 示例 5.7 src/complex/complex.cpp

```
{ . . . }
Complex& Complex::operator+=(const Complex& c) {
    m_Re += c.m_Re;
    m_Im += c.m_Im;
    return *this;
}

Complex Complex::operator+(const Complex& c2) {
	return Complex(m_Re + c2.m_Re, m_Im + c2.m_Im);
}

Complex& Complex::operator-=(const Complex& c) {
	m_Re -= c.m_Re;
	m_Im -= c.m_Im;
	return *this;
}
```

示例 5.8 显示了非成员友元函数的定义。它们像普通全局函数一样定义。

## 示例 5.8 src/complex/complex.cpp

```
[ . . . ]

ostream& operator<<(ostream& out, const Complex& c) {
	out << '(' << c.m_Re << ', ' << c.m_Im << ')' ;
	return out;
}

Complex operator-(const Complex& c1, const Complex& c2) {
	return Complex(c1.m_Re - c2.m_Re, c1.m_Im - c2.m_Im);
}
```

我们现在已用 C++ 代码表达了定义四种代数运算的数学规则。这些细节被封装和隐藏，因此客户端代码无需处理它们。示例 5.9 展示了一些用于演示和测试 Complex 类的客户端代码。

## 示例 5.9 src/complex/complex-test.cpp

```
#include "complex.h"
#include <iostream>

int main() {
	using namespace std;
	Complex c1(3.4, 5.6);
	Complex c2(7.8, 1.2);
	cout << c1 << " + " << c2 << " = " << c1 + c2 << endl;
	cout << c1 << " - " << c2 << " = " << c1 - c2 << endl;
	Complex c3 = c1 * c2;
	cout << c1 << " * " << c2 << " = " << c3 << endl;
	cout << c3 << " / " << c1 << " = " << c3 / c1 << endl;
	cout << c3 << " / " << c1 << " = " << c3 / c1 << endl;
	cout << c3 << " / " << c1 << " = " << c3 / c1 << endl;
	return 0;
}
```

以下是示例 5.9 中程序的输出。

```
(3.4, 5.6) + (7.8, 1.2) = (11.2, 6.8)
(3.4, 5.6) - (7.8, 1.2) = (-4.4, 4.4)
(3.4, 5.6) * (7.8, 1.2) = (19.8, 47.76)
(19.8, 47.76) / (7.8, 1.2) = (3.4, 5.6)
(19.8, 47.76) / (3.4, 5.6) = (7.8, 1.2)
```

## 成员运算符与全局运算符

如您所见，可以将运算符重载为成员函数或全局函数。您首先注意到的主要区别是它们的调用方式。特别是，成员函数运算符要求左操作数是一个对象。相比之下，全局函数允许对任一操作数进行相同类型的类型转换。

示例 5.10 说明了为什么 Complex::operator+() 更适合作为非成员函数。

## 示例 5.10 src/complex/complex-conversions.cpp

```
#include "complex.h"

int main() {
    Complex c1 (4.5, 1.2);
    Complex c2 (3.6, 1.5);

    Complex c3 = c1 + c2;
    Complex c4 = c3 + 1.4;
    Complex c5 = 8.0 + c4;
    Complex c6 = 1.2 + c4;
}
```

- 1 右操作数被提升。
- 2 左操作数被提升。
- 3 错误：成员运算符的左操作数不会被提升。

运算符重载有一些限制。只有内置运算符可以被重载。无法为诸如 $ " * 等不已具有运算符定义的符号引入定义。此外，虽然可以为内置运算符定义新含义，但不能更改其结合性和优先级。

可以重载所有内置二元和一元运算符，除了以下这些：

- 三元条件运算符 `testExpr ? valueIfTrue : valueIfFalse`
- 作用域解析运算符 `::`
- 成员选择运算符 `.` 和 `.*`

> **提示**
> 这是一个记住哪些运算符可以重载的方法。如果符号中包含点号（.），则可能不允许重载。

> **注意**
> 允许重载逗号运算符，但不建议在您成为 C++ 专家之前这样做。

您可以在第 19.1 节中找到运算符符号及其特性的完整表格。

**注意**

可以为内置运算符符号定义新含义，以便它可以与不同类型的操作数一起使用。但 *不可能* 更改内置运算符符号的结合性或优先级。

## 5.3.1 练习：运算符重载

- 1. 通过为加法、减法、乘法、除法和各种比较添加重载运算符，继续开发 Fraction 类。在每种情况下，参数都应为 const Fraction。编写客户端代码来测试您的新运算符。

- 2. 为了有用，Fraction 对象应能与其他类型的数字交互。扩展 Fraction 的定义，使问题 1 中解决方案的运算符也适用于 int 和 double。例如，应清楚如何正确求值 frac + num。您将如何处理表达式 num + frac，其中 frac 是分数，num 是 int？编写客户端代码来测试您的新函数。

- 3. 向 Complex 类添加算术和比较运算符。编写客户端代码来测试您扩展的类。

## 5.4 按值传递参数

默认情况下，C++ 参数按值传递。调用函数时，会为每个参数对象创建一个临时（局部）副本并将其放在程序堆栈上。函数内部只操作局部副本，调用块中的参数对象不受这些操作的影响。函数返回时，所有临时堆栈变量都会被销毁。思考值参数的一个有用方法是：值参数只是由函数调用时指定的相应参数对象的副本初始化的局部变量。示例 5.11 进行了简短演示。

## 示例 5.11 src/functions/summit.cpp

```
#include <iostream>

int summit(int num) {
    int sum = 0;
    for ( ; num ; --num)
        sum += num;
    return sum;
}

int main() {
    using namespace std;
    int n = 10;
    cout << n << endl;
    cout << summit(n) << endl;
    cout << n << endl;
    return 0;
}
```

## 输出：

10
55
10

- 1 参数被减至 0。
- 2 看看 summit() 对 n 做了什么。

如果将指针传递给函数，该指针的临时副本会放在堆栈上。对该指针的更改不会影响调用块中的指针。例如，临时指针可能被赋予不同的值（参见示例 5.12）。

## 示例 5.12 src/functions/pointerparam.cpp

```
#include <iostream>
using namespace std;

void messAround(int* ptr) {
    *ptr = 34;
    ptr = 0;
}

int main() {
    int n(12);
    int* pn(&n);
    cout << " n = " << n << "\tpn = " << pn << endl;
    messAround(pn);
    cout << " n = " << n << "\tpn = " << pn << endl;
    return 0;
}
```

## 输出：

```
n = 12 pn = 0xbffff524
n = 34 pn = 0xbffff524
```

- 1. 更改所指向的值。
- 2. 更改 ptr 存储的地址。最好不要解引用此指针！
- 3. 初始化一个 int。
- 4. 初始化一个指向 n 的指针。
- 5. 看看 messAround() 更改了什么。

输出显示了指针 pn 的十六进制值和 n 的值，以便毫无疑问地了解函数操作更改了什么。

> **注意**
> 总结：
> - 当对象按值传递给函数时，会创建该对象的副本。
> - 副本被函数视为局部变量。
> - 函数返回时，副本会被 **销毁**。

## 5.5 按引用传递参数

大型对象，或具有昂贵拷贝构造函数的对象，不应按值传递，因为创建副本会不必要地消耗机器周期和时间。在 C 语言中，可以通过传递指向对象的指针来避免复制对象；然而，使用指针

