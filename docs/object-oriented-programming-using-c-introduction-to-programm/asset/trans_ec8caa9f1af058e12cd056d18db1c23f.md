
当你在图 9-12 中使用 operator-() 函数时，必须按正确顺序使用要相减的两个 Employee 对象。就像整数减法在交换操作数时会产生不同的结果（8 – 2 与 2 – 8 不同）一样，重载的运算符减法也是如此。当你在 C++ 程序中使用类似 diff = clerk – driver 的减法表达式时，clerk 对象是调用 operator-() 函数的对象。在图 9-12 的函数中，对 salary 的引用是对 this.salary（即 clerk 的薪水）的引用。表达式 clerk – driver 中的第二个操作数是 driver；是 driver 成为函数头中传递的参数 emp，并且需要在函数体中使用对象名和点运算符。由于 Employee::operator-() 的编写方式，减法按通常且预期的顺序进行。

## 关于重载算术运算符的两个真相和一个谎言

- 1. 重载 + 符号的函数名为 operator+() 函数。
- 2. 调用 operator+() 函数时，可以将函数名中的运算符关键字符号化，只使用 + 符号。
- 3. 重载算术运算符时，运算符函数参数列表中引用的对象是 this 对象。

## 重载运算符以使其能够与对象和原始类型一起工作

使用 + 运算符（或任何二元运算符）相加两个对象时，运算符两侧的对象不必是相同类型。例如，你可以使用类似 5 + 7.84 的表达式来相加整数和 double。如果你想将对象与原始数据类型相加，可以这样做，但必须恰当地重载 + 运算符。图 9-13 显示了一个重载的 operator+() Employee 类函数，它将 double 添加到 Employee；更具体地说，它将 double 添加到 Employee 的薪水中。该函数接受一个 double 参数，并声明一个临时 Employee 对象。函数中的 this 指针包含调用函数的对象（即 + 运算符左侧的对象）；该对象包含 idNum 和 salary。你为临时对象使用现有的 idNum，但使用增加了 raise 值的薪水。

```
Employee Employee::operator+(double raise)
{
    Employee temp;
    temp.idNum = idNum;
    temp.salary = salary + raise;
    return temp;
}
```

Figure 9-13 将 Employee 和 double 相加的 operator+() 函数

将图 9-8 中的 operator+() 函数添加到 Employee 类并声明名为 aClerk 的 Employee 对象后，你可以编写类似 aClerk = aClerk + 50.00; 的语句。该语句将 aClerk 的薪水增加 $50。或者，语句 anotherClerk = aClerk + 50.00; 保持 aClerk 薪水的原始值不变。在 operator+() 函数中，临时 Employee 对象被赋予 aClerk 的 idNum 和加上 $50.00 的薪水。临时对象返回给调用函数，在那里它被赋给 anotherClerk。换句话说，加法语句将 anotherClerk 的 idNum 设置为 aClerk 的 idNum，并将 anotherClerk 的薪水设置为比 aClerk 的薪水多 $50.00。每个表达式中 + 左侧的 aClerk 对象是 operator+() 函数中的 this 对象。你可以将 + 左侧的 aClerk 对象视为“驱动”该函数。当函数返回 temp Employee 对象时，一个薪水增加的 Employee 会返回给调用函数。

> 当你编写运算符函数时，你定义运算符在你的应用程序中应具有的任何含义。例如，你可以编写一个 Employee 类的 operator+() 函数来增加 idNum 而不是薪水，或者你可以编写它来增加两个字段的值。

你不能重载仅使用 C++ 内置数据类型的运算符。例如，你不能重载用于两个 double 的 + 运算符；两个 double 之间的 + 运算符只能相加两个 double。但是，你可以重载第一个操作数是内置类型对象且第二个操作数是对象的运算符。例如，你可以编写一个允许你编写 aClerk = 50.00 + aClerk; 的函数，其中 double 是 + 运算符前面的驱动操作数，但由于你无法修改内置数据类型的操作，必须将运算符函数设为友元函数。

例如，图 9-14 显示了一个包含友元 operator+() 函数的 Employee 类；带阴影的原型显示它接受 double 和 Employee 作为参数并返回 double。带阴影的函数实现显示如何将 double 参数和 Employee 参数的 salary 字段相加以产生和，该和为返回值。在图底部的 main() 函数中，将 double 添加到 Employee。图 9-15 显示输出：结果是 double 和 Employee 薪水的和。

```
#include<iostream>
#include<string>
using namespace std;
class Employee
{
    friend double operator+(double, Employee);
    private:
        int idNum;
        double salary;
    public:
        Employee(int, double);
};
Employee::Employee(int id, double sal)
{
    idNum = id;
    salary = sal;
}
double operator+(double raise, Employee emp)
{
    double newSalary = raise + emp.salary;
    return newSalary;
}
int main()
{
    Employee oneEmp(1234, 14.55);
    double newSalary = 2.33 + oneEmp;
    cout << "New salary will be $" << newSalary << endl;
    return 0;
}
```

Figure 9-14 包含友元 operator+() 函数的 Employee 类

![](img/931ae0131a3043a96531f0f62c6ccd8c_431_0.png)

Figure 9-15 图 9-14 程序的输出

29 重载运算符的至少一个参数必须是对象或用户定义类型的引用。

30 图 9-14 中的 Employee 类可以同时包含两个重载运算符——类成员和友元。此外，只要参数列表不同，类可以包含任意数量的 operator+() 函数。

## 关于重载运算符以使其能够与对象和原始类型一起工作的两个真相和一个谎言

- 1. 使用二元运算符对两个对象进行算术运算时，运算符两侧的对象不必是相同类型。
- 2. 如果你想将对象与原始数据类型相加，可以这样做，但必须恰当地重载 + 运算符。
- 3. 你不能重载第一个操作数是内置类型对象的运算符，无论第二个操作数是内置类型还是对象。

## 在表达式中使用多个操作

大多数现代编程语言允许你链式操作，也就是说，它们允许在同一表达式中使用多个运算符。例如，要在 C++ 中相加三个值，你可以编写类似以下的语句：

```
total = a + b + c;
```

由于运算符重载的一个目的是创建像内置运算符一样“自然”工作的类运算符，你应该考虑为自己的类创建具有相同功能的运算符。这意味着，对于许多操作，你希望返回类型是与运算符一起使用的参数相同类型的对象。

33 如果你想在汇编或 RPG 等旧编程语言中求和三个值，你必须先相加两个值，生成一个临时总和。然后，在单独的语句中，将第三个值添加到该总和。旧语言更清晰地反映了计算机的运行方式。尽管现代语言允许表达式中有多个操作，但计算机实际上一次只执行一个操作。

当你使用整数或 double 编写类似 total = a + b + c; 的语句时，首先相加 a 和 b，创建一个临时值。然后，将 c 添加到临时值，并将最终结果存储在 total 中。例如，如果 a 和 c 都是整数，则 c 被添加到 total 中的临时整数结果。但是，如果 a 是整数且 b 是 double，则临时结果是 double，并且 c 被添加到该结果。当你希望创建可以在语句中使用多个操作的对象时，适用相同的操作规则。

33 当加法操作链式连接时，中间值的数据类型不会影响最终结果。但是，当使用除法或取模运算时，数据类型会产生影响。例如，cout << 5 / 3 + 1; 显示 2，但 cout << 5.0 / 3 + 1; 显示 2.66667。

图 9-16 显示了一个包含重载 operator+() 函数的 Sale 类。假设当商店进行销售时，会创建一个 Sale 对象，存储收据号和销售金额。重载的 operator+() 函数是为了允许添加而编写的。
