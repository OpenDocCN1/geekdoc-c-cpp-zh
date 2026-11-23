
## DISPLAY 10.7 BankAccount 类的替代实现（第 1 部分，共 4 部分）

```
//Demonstrates an alternative implementation of the class BankAccount.
#include <iostream>
#include <cmath>
using namespace std;
//Class for a bank account:
class BankAccount
{
public:
BankAccount(int dollars, int cents, double rate);
//Initializes the account balance to $dollars.cents and
//Initializes the interest rate to rate percent.
BankAccount(int dollars, double rate);
//Initializes the account balance to $dollars.00 and
//Initializes the interest rate to rate percent.
BankAccount( );
//Initializes the account balance to $0.00 and the
//interest rate to 0.0%.
void set(int dollars, int cents, double rate);
//Postcondition: The account balance has been set to $dollars.cents;
//The interest rate has been set to rate percent.
void set(int dollars, double rate);
//Postcondition: The account balance has been set to $dollars.00.
//The interest rate has been set to rate percent.
void update( );
//Postcondition: One year of simple interest has been
//added to the account balance.
double get_balance( );
//Returns the current account balance.
double get_rate( );
//Returns the current account interest rate as a percentage.
void output(ostream& outs);
//Precondition: If outs is a file output stream, then
//outs has already been connected to a file.
//Postcondition: Account balance and interest rate
//have been written to the stream outs.
private:
int dollars_part;
int cents_part;
double interest_rate;
//Expressed as a fraction, for example, 0.057 for 5.7%
```

## DISPLAY 10.7 BankAccount 类的替代实现（第 2 部分，共 4 部分）

```
double fraction(double percent);
//Converts a percentage to a fraction. For example, fraction(50.3)
//returns 0.503.
double percent(double fraction_value);
//Converts a fraction to a percentage. For example, percent(0.503)
//returns 50.3.
};
```

![](img/c90b04008604404dac5baf37159858ca_626_0.png)

```
int main()
{
    BankAccount account1(100, 2.3), account2;
    cout << "account1 initialized as follows:\n";
    account1.output(cout);
    cout << "account2 initialized as follows:\n";
    account2.output(cout);
    account1 = BankAccount(999, 99, 5.5);
    cout << "account1 reset to the following:\n";
    account1.output(cout);
    return 0;
}
```

![](img/c90b04008604404dac5baf37159858ca_626_1.png)

```
BankAccount::BankAccount(int dollars, int cents, double rate)
{
    if ((dollars < 0) || (cents < 0) || (rate < 0))
    {
        cout << "Illegal values for money or interest rate.\n";
        exit(1);
    }
    dollars_part = dollars;
    cents_part = cents;
    interest_rate = fraction(rate);
}
```

![](img/c90b04008604404dac5baf37159858ca_626_2.png)

```
BankAccount::BankAccount(int dollars, double rate)
{
    if ((dollars < 0) || (rate < 0))
    {
        cout << "Illegal values for money or interest rate.\n";
        exit(1);
    }
    dollars_part = dollars;
    cents_part = 0;
    interest_rate = fraction(rate);
}
BankAccount::BankAccount() : dollars_part(0), cents_part(0), interest_rate(0.0)
```

## DISPLAY 10.7 BankAccount 类的替代实现（第 3 部分，共 4 部分）

```
86 {
87 //Body intentionally empty.
88 }
89 
90 double BankAccount::fraction(double percent_value)
91 {
92 return (percent_value/100.0);
93 }
94 //Uses cmath:
95 void BankAccount::update( )
96 {
97 double balance = get_balance( );
98 balance = balance + interest_rate * balance;
99 dollars_part = static_cast<int>(floor(balance));
100 cents_part = static_cast<int>((balance - dollars_part)*100);
101 }
102 
103 double BankAccount::get_balance( )
104 {
105 return (dollars_part + 0.01 * cents_part);
106 }
107 
108 double BankAccount::percent(double fraction_value)
109 {
110 return (fraction_value * 100);
111 }
112 
113 double BankAccount::get_rate( )
114 {
115 return percent(interest_rate);
116 }
117 
118 //Uses iostream:
119 void BankAccount::output(ostream& outs)
120 {
121 outs.setf(ios::fixed);
122 outs.setf(ios::showpoint);
123 outs.precision(2);
124 outs << "Account balance $" << get_balance( ) << endl;
125 outs << "Interest rate %" << get_rate( ) << "%" << endl;
126 }
127 
128 void BankAccount::set(int dollars, int cents, double rate)
129 {
130 if ((dollars < 0) || (cents < 0) || (rate < 0))
131 {
132 cout << "Illegal values for money or interest rate.\n";
133 exit(1);
134 }
```

get_balance 和 get_rate 的新定义确保输出仍将使用正确的单位。

## DISPLAY 10.7 BankAccount 类的替代实现（第 4 部分，共 4 部分）

```
129 dollars_part = dollars;
130 cents_part = cents;
131 interest_rate = fraction(rate);
132 }
133
134 void BankAccount::set(int dollars, double rate)
135 {
136 if ((dollars < 0) || (rate < 0))
137 {
138 cout << "Illegal values for money or interest rate.\n";
139 exit(1);
140 }
141 dollars_part = dollars;
142 interest_rate = fraction(rate);
143 }
```

请注意，公共成员函数和私有成员函数的处理方式存在重要区别。如果你希望保留 ADT 类的接口，以便使用它的任何程序都不需要更改（除了更改类及其成员函数的定义之外），那么你必须保持公共成员函数声明不变。但是，你可以自由添加、删除或更改任何私有成员函数。在本示例中，我们添加了一个名为 percent 的额外私有函数，它是函数 fraction 的逆函数。函数 fraction 将百分比转换为分数，而函数 percent 将分数转换回百分比。例如，fraction(4.7) 返回 0.047，而 percent(0.047) 返回 4.7。

### 更改私有成员函数

## 信息隐藏

我们在第 3 章介绍函数时讨论过信息隐藏。我们说过，应用于函数时，信息隐藏意味着你应该编写函数，使其可以作为黑盒使用，也就是说，使用函数的程序员不需要知道函数实现的任何细节。这一原则意味着，使用函数的程序员只需要知道函数声明和解释如何使用该函数的随附注释。在抽象数据类型的定义中使用私有成员变量和私有成员函数是实现信息隐藏的另一种方式，但现在我们将该原则应用于数据值以及函数。

## 自测练习

- 25. 当你将 ADT 定义为 C++ 类时，应该将成员变量设为 public 还是 private？应该将成员函数设为 public 还是 private？

- 26. 当你将 ADT 定义为 C++ 类时，哪些项目被视为 ADT 接口的一部分？哪些项目被视为 ADT 实现的一部分？

- 27. 假设你的朋友按照我们在第 10.3 节中描述的方式将 ADT 定义为 C++ 类。你被分配编写一个使用此 ADT 的程序的任务。也就是说，你必须编写程序的主部分以及主部分中使用的任何非成员函数。该 ADT 很长，而你没有太多时间来编写这个程序。你需要阅读 ADT 的哪些部分，哪些部分可以安全地忽略？

- 28. 重写 DISPLAY 10.7 中的三参数和两参数构造函数，使所有成员变量都使用构造函数初始化部分进行设置。

## 10.4 继承简介

C++ 最强大的特性之一是使用*派生类*。*继承*一词只是派生类主题的另一个名称。当我们说一个类是从另一个类派生时，我们的意思是派生类是通过在另一个类的基础上添加功能而获得的。例如，假设我们定义了一个车辆类，其中包含成员变量来记录车辆的轮子数量和最大乘员数。该类还具有访问器和修改器函数。想象一下，我们随后定义了一个汽车类，它具有与车辆类中的成员变量和函数完全相同的成员变量和函数。此外，我们的汽车类将添加诸如油箱中的燃油量和车牌号码等成员变量，并添加一些成员函数。与其在汽车类中重复车辆类的成员变量和函数定义，不如使用 C++ 的继承机制，让汽车类继承车辆类的所有成员变量和函数。

继承允许你定义一个通用类，然后稍后定义更专门的类，这些类为现有的通用类添加一些新细节。这节省了工作量，因为更专门的（或派生的）类继承了通用类的所有属性，而你作为程序员，只需编写新功能。本节将首先介绍继承和派生类的概念，然后我们简要描述如何创建自己的派生
