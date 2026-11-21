

## 显示 11.5 重载运算符（第 1 部分，共 2 部分）

```
//Program to demonstrate the class Money. (This is an improved version of
//the class Money that we gave in Display 11.3 and rewrote in Display 11.4.)
#include <iostream>
#include <cstdlib>
#include <cctype>
using namespace std;

//Class for amounts of money in U.S. currency.
class Money
{
public:
    friend Money operator +(const Money& amount1, const Money& amount2);
    //Precondition: amount1 and amount2 have been given values.
    //Returns the sum of the values of amount1 and amount2.
    friend bool operator ==(const Money& amount1, const Money& amount2);
    //Precondition: amount1 and amount2 have been given values.
    //Returns true if amount1 and amount2 have the same value;
    //otherwise, returns false.
    Money(long dollars, int cents);
    Money(long dollars);
    Money( );
    double get_value( ) const;
    void input(istream& ins);
    void output(ostream& outs) const;
private:
    long all_cents;
};

<Any extra function declarations from Display 11.3 go here>

int main( )
{
    Money cost(1, 50), tax(0, 15), total;
    total = cost + tax;
    cout << "cost = ";
    cost.output(cout);
    cout << endl;
    cout << "tax = ";
    tax.output(cout);
    cout << endl;
    cout << "total bill = ";
    total.output(cout);
    cout << endl;
}
```

> 为节省本书篇幅，已省略显示 11.4 中的一些注释，但在实际程序中应包含它们。

## 显示 11.5 重载运算符（第 2 部分，共 2 部分）

```
if (cost == tax)
    cout << "Move to another state.\n";
else
    cout << "Things seem normal.\n";
return 0;
}

Money operator +(const Money& amount1, const Money& amount2)
{
    Money temp;
    temp.all_cents = amount1.all_cents + amount2.all_cents;
    return temp;
}

bool operator ==(const Money& amount1, const Money& amount2)
{
    return (amount1.all_cents == amount2.all_cents);
}
```

<成员函数的定义与显示 11.3 中的相同，只是在多个地方向函数头部添加了 const，以使函数头部与前面类定义中的函数声明匹配。成员函数定义中不需要其他更改。成员函数定义的函数体与显示 11.3 中的完全相同>

## 输出

```
cost = $1.50
tax = $0.15
total bill = $1.65
Things seem normal.
```

## 自我测试练习

- 12. （二元）运算符与函数有什么区别？
- 13. 假设你希望重载运算符 < 使其适用于显示 11.5 中定义的类型 Money。你需要向显示 11.5 中给出的 Money 描述添加什么？
- 14. 假设你希望重载运算符 <= 使其适用于显示 11.5 中定义的类型 Money。你需要向显示 11.5 中给出的 Money 描述添加什么？
- 15. 使用运算符重载能否更改 + 对整数的行为？为什么或为什么不？

## 重载运算符的规则

- 重载运算符时，重载运算符的至少一个参数必须是类类型。
- 重载运算符可以是类的友元，但不必是；运算符函数可以是类的成员，也可以是普通（非友元）函数。（将运算符重载为类成员在附录 8 中讨论。）
- 你无法创建新运算符。你所能做的只是重载现有运算符，例如 +、-、*、/、% 等等。
- 你无法更改运算符接受的参数数量。例如，重载 % 时，不能将 % 从二元运算符改为一元运算符；重载 ++ 时，不能将 ++ 从一元运算符改为二元运算符。
- 你无法更改运算符的优先级。重载运算符的优先级与运算符的普通版本相同。例如，x*y+z 始终表示 (x*y)+z，即使 x、y 和 z 是对象，并且 + 和 * 运算符已为相应的类重载。
- 以下运算符不能重载：点运算符 (.)、作用域解析运算符 (::) 以及运算符 .* 和 ?:（本书不讨论后两者）。
- 虽然可以重载赋值运算符 = 以用新含义替换 = 的默认含义，但这必须以与这里描述的不同的方式完成。重载 = 在本章后面的“重载赋值运算符”部分中讨论。其他一些运算符（包括 [] 和 ->）也可以以与本章描述不同的方式重载。运算符 [] 和 -> 将在本书后面讨论。

## 用于自动类型转换的构造函数

如果类定义包含适当的构造函数，系统将自动执行某些类型转换。例如，如果程序包含显示 11.5 中给出的类 Money 的定义，则可以在程序中使用以下代码：

```
Money base_amount(100, 60), full_amount;
full_amount = base_amount + 25;
full_amount.output(cout);
```

输出将为

![](img/5a11fc34633840a56950175c34ea4b9c_678_0.png)

上面的代码看起来可能足够简单自然，但有一个微妙之处。表达式 base_amount + 25 中的 25 不是适当的类型。在显示 11.5 中，我们只重载了运算符 +，使其可以与两个类型为 Money 的值一起使用。我们没有重载 +，使其可以与类型为 Money 的值和一个整数一起使用。常量 25 是整数，不是类型为 Money。常量 25 可以被视为 int 类型或 long 类型，但除非类定义以某种方式告诉系统如何将整数转换为类型为 Money 的值，否则 25 不能用作类型为 Money 的值。系统知道 25 表示 $25.00 的唯一方式是我们包含了一个接受单个 long 类型参数的构造函数。当系统看到表达式

```
base_amount + 25
```

它首先检查运算符 + 是否已为类型为 Money 的值与整数的组合重载。由于没有这样的重载，系统接下来会查看是否存在接受单个参数（即整数）的构造函数。如果找到接受单个整数参数的构造函数，它将使用该构造函数将整数 25 转换为类型为 Money 的值。带有一个 long 类型参数的构造函数告诉系统如何将整数（例如 25）转换为类型为 Money 的值。单参数构造函数表示 25 应该转换为类型为 Money 的对象，其成员变量 all_cents 等于 2500；换句话说，构造函数将 25 转换为表示 $25.00 的类型为 Money 的对象。（构造函数的定义在显示 11.3 中。）

请注意，除非有合适的构造函数，否则这种类型转换将不起作用。例如，类型 Money（显示 11.5）没有接受 double 类型参数的构造函数，因此以下代码是非法的，如果将其放在声明 base_amount 和 full_amount 为类型为 Money 的程序中，将产生错误消息：

```
full_amount = base_amount + 25.67;
```

为了使这种 + 的用法合法，你可以通过添加另一个构造函数来更改类 Money 的定义。你需要添加的构造函数的函数声明如下：

```
class Money
{
public:
...
Money(double amount);
//Initializes the object so its value represents $amount.
...
```

编写这个新构造函数的定义是自我测试练习 16。

这些自动类型转换（由构造函数产生）与重载的数值运算符（如 + 和 -）一起使用时最常见且最有说服力。然而，这些自动转换以完全相同的方式应用于普通函数的参数、成员函数的参数以及其他重载运算符的参数。

## 自我测试练习

- 16. 给出前一节末尾讨论的构造函数的定义。该构造函数将添加到显示 11.5 中的类 Money。定义如下开始：

```
Money::Money(double amount)
{
```

## 重载一元运算符

除了二元运算符（例如 x+y 中的 +）之外，还有单元运算符，例如用于表示取负的运算符 -。在以下语句中，单元运算符 - 用于将变量 x 的值设置为变量 y 值的负值：

```
x = -y;
```

自增运算符 ++ 和自减运算符 -- 是单元运算符的其他示例。

你可以重载单元运算符，也可以重载二元运算符。例如，你可以重新定义显示 11.5 中给出的类型 Money，使其同时具有一元和二元减法/取负运算符 - 的版本。重新定义的类定义在显示 11.6 中给出。假设你的程序包含此类定义和以下代码：

```
Money amount1(10), amount2(6), amount3;
```

然后，以下代码将 amount3 的值设置为 amount1 减去 amount2：

```
amount3 = amount1 - amount2;
```

然后，以下代码将向屏幕输出 $4.00：

```
amount3.output(cout);
```

另一方面，以下代码将 amount3 设置为 amount1 的负值：

```
amount3 = -amount1;
```

