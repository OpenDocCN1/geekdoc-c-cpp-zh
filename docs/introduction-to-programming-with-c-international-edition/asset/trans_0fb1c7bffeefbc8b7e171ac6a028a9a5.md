

int denominator;
static int gcd(int n, int d);
};
// Define nonmember function operators for relational operators
bool operator<(const Rational& r1, const Rational& r2);
bool operator<=(const Rational& r1, const Rational& r2);
bool operator>(const Rational& r1, const Rational& r2);
bool operator>=(const Rational& r1, const Rational& r2);
bool operator==(const Rational& r1, const Rational& r2);
bool operator!=(const Rational& r1, const Rational& r2);
// Define nonmember function operators for arithmetic operators
Rational operator+(const Rational& r1, const Rational& r2);
Rational operator-(const Rational& r1, const Rational& r2);
Rational operator*(const Rational& r1, const Rational& r2);
Rational operator/(const Rational& r1, const Rational& r2);
#endif

清单 14.8 实现了头文件。复合赋值运算符 +=、-=、*= 和 /= 的成员函数会更改调用对象的内容（第 120-142 行）。你必须将操作结果赋给 this。比较运算通过调用 r1.compareTo(r2) 实现（第 213-241 行）。算术运算符 +、-、* 和 / 通过调用 add、subtract、multiply 和 divide 函数实现（第 244-262 行）。

## 清单 14.8 RationalWithOperators.cpp

```cpp
#include "RationalWithOperators.h"
#include <sstream>
#include <cstdlib> // For the abs function
Rational::Rational()
{
numerator = 0;
denominator = 1;
}

Rational::Rational(int numerator, int denominator)
{
int factor = gcd(numerator, denominator);
this->numerator = (denominator > 0 ? 1 : -1) * numerator / factor;
this->denominator = abs(denominator) / factor;
}

int Rational::getNumerator() const
{
return numerator;
}

int Rational::getDenominator() const
{
return denominator;
}

// Find GCD of two numbers
int Rational::gcd(int n, int d)
{
int n1 = abs(n);
int n2 = abs(d);
int gcd = 1;
for (int k = 1; k <= n1 && k <= n2; k++)
{
    if (n1 % k == 0 && n2 % k == 0)
        gcd = k;
}

return gcd;
}

Rational Rational::add(const Rational& secondRational) const
{
    int n = numerator * secondRational.getDenominator() +
        denominator * secondRational.getNumerator();
    int d = denominator * secondRational.getDenominator();

    return Rational(n, d);
}

Rational Rational::subtract(const Rational& secondRational) const
{
    int n = numerator * secondRational.getDenominator() -
        denominator * secondRational.getNumerator();
    int d = denominator * secondRational.getDenominator();

    return Rational(n, d);
}

Rational Rational::multiply(const Rational& secondRational) const
{
    int n = numerator * secondRational.getNumerator();
    int d = denominator * secondRational.getDenominator();

    return Rational(n, d);
}

Rational Rational::divide(const Rational& secondRational) const
{
    int n = numerator * secondRational.getDenominator();
    int d = denominator * secondRational.numerator;

    return Rational(n, d);
}

int Rational::compareTo(const Rational& secondRational) const
{
    Rational temp = subtract(secondRational);

    if (temp.getNumerator() < 0)
        return -1;
    else if (temp.getNumerator() == 0)
        return 0;
    else
        return 1;
}

bool Rational::equals(const Rational& secondRational) const
{
    if (compareTo(secondRational) == 0)
        return true;
    else
        return false;
}

int Rational::intValue() const
{
    return getNumerator() / getDenominator();
}

double Rational::doubleValue() const
{
    return 1.0 * getNumerator() / getDenominator();
}

string Rational::toString() const
{
    stringstream ss;
    ss << numerator;
    if (denominator > 1)
        ss << "/" << denominator;
    return ss.str();
}

Rational::Rational(int numerator) // Suitable for type conversion constructor
{
    this->numerator = numerator;
    this->denominator = 1;
}

// Define function operators for augmented operators
Rational& Rational::operator+=(const Rational& secondRational)
{
    *this = add(secondRational);
    return *this;
}

Rational& Rational::operator-=(const Rational& secondRational)
{
    *this = subtract(secondRational);
    return *this;
}

Rational& Rational::operator*=(const Rational& secondRational)
{
    *this = multiply(secondRational);
    return *this;
}

Rational& Rational::operator/=(const Rational& secondRational)
{
    *this = divide(secondRational);
    return *this;
}

// Define function operator []
int& Rational::operator[](int index)
{
    if (index == 0)
        return numerator;
    else
        return denominator;
}
```

### 前置 ++

```cpp
// Define function operators for prefix ++ and --
Rational& Rational::operator++()
{
    numerator += denominator;
    return *this;
}

Rational& Rational::operator--()
{
    numerator -= denominator;
    return *this;
}
```

### 后置 ++

```cpp
// Define function operators for postfix ++ and --
Rational Rational::operator++(int dummy)
{
    Rational temp(numerator, denominator);
    numerator += denominator;
    return temp;
}

Rational Rational::operator--(int dummy)
{
    Rational temp(numerator, denominator);
    numerator -= denominator;
    return temp;
}
```

### 一元 + 运算符

```cpp
// Define function operators for unary + and -
Rational Rational::operator+()
{
    return *this;
}

Rational Rational::operator-()
{
    return Rational(-numerator, denominator);
}
```

### << 运算符

```cpp
// Define the output and input operator
ostream& operator<<(ostream& out, const Rational& rational)
{
    if (rational.denominator == 1)
        out << rational.numerator;
    else
        out << rational.numerator << "/" << rational.denominator;
    return out;
}

istream& operator>>(istream& in, Rational& rational)
{
    cout << "Enter numerator: ";
    in >> rational.numerator;
    cout << "Enter denominator: ";
    in >> rational.denominator;
    return in;
}
```

```cpp
// Define function operators for relational operators
bool operator<(const Rational& r1, const Rational& r2)
{
    return r1.compareTo(r2) < 0;
}

bool operator<=(const Rational& r1, const Rational& r2)
{
    return r1.compareTo(r2) <= 0;
}

bool operator>(const Rational& r1, const Rational& r2)
{
    return r1.compareTo(r2) > 0;
}

bool operator>=(const Rational& r1, const Rational& r2)
{
    return r1.compareTo(r2) >= 0;
}

bool operator==(const Rational& r1, const Rational& r2)
{
    return r1.compareTo(r2) == 0;
}

bool operator!=(const Rational& r1, const Rational& r2)
{
    return r1.compareTo(r2) != 0;
}
```

```cpp
// Define nonmember function operators for arithmetic operators
Rational operator+(const Rational& r1, const Rational& r2)
{
    return r1.add(r2);
}

Rational operator-(const Rational& r1, const Rational& r2)
{
    return r1.subtract(r2);
}

Rational operator*(const Rational& r1, const Rational& r2)
{
    return r1.multiply(r2);
}

Rational operator/(const Rational& r1, const Rational& r2)
{
    return r1.divide(r2);
}
```

清单 14.9 提供了一个用于测试新 Rational 类的程序。

## 清单 14.9 TestRationalWithOperators.cpp

```cpp
#include <iostream>
#include <string>
#include "RationalWithOperators.h"
using namespace std;
```

```cpp
int main()
{
    // Create and initialize two rational numbers r1 and r2.
    Rational r1(4, 2);
    Rational r2(2, 3);

    // Test relational operators
    cout << "r1 == r1 is " << (r1 == r1 ? "true" : "false") << endl;
    cout << "(r1 == r2) ? \"true\" : \"false\" is " << endl;
    cout << "(r1 != r2) ? \"true\" : \"false\" is " << endl;
    cout << "(r1 < r2) ? \"true\" : \"false\" is " << endl;
    cout << "(r1 > r2) ? \"true\" : \"false\" is " << endl;
    cout << "(r1 <= r1) ? \"true\" : \"false\" is " << endl;
    cout << "(r1 == r2) ? \"true\" : \"false\" is " << endl;
    cout << "(r1 != r1) ? \"true\" : \"false\" is " << endl;
    cout << "(r1 <= r2) ? \"true\" : \"false\" is " << endl;

    // Test toString, add, subtract, multiply, and divide operators
    cout << r1 << " + " << r2 << " = " << r1 + r2 << endl;
    cout << r1 << " - " << r2 << " = " << r1 - r2 << endl;
    cout << r1 << " * " << r2 << " = " << r1 * r2 << endl;
    cout << r1 << " / " << r2 << " = " << r1 / r2 << endl;

    // Test augmented operators
    Rational r3(1, 2);
    r3 += r1;
    cout << "r3 is " << r3 << endl;

    // Test function operator []
    Rational r4(1, 2);
    r4[0] = 3; r4[1] = 4;
    cout << "r4 is " << r4 << endl;

    // Test postfix operators for prefix ++ and --
    r3 = r4++;
    cout << "r3 is " << r3 << endl;
    cout << "r4 is " << r4 << endl;

    // Test function operator for conversion
    cout << "1 + " << r4 << " is " << (1 + r4) << endl;

    return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_574_0.png)

```
2 > 2/3 is true
2 < 2/3 is false
2 == 2/3 is false
2 != 2/3 is true
2 += 2/3 = 8/3
2 - 2/3 = 4/3
2 * 2/3 = 4/3
2 / 2/3 = 3
r3 is 5/2
r4 is 3/4
r3 is 3/4
r4 is 7/4
1 + 7/4 is 11/4
```

