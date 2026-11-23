

```
FUNCTION DECLARATIONS
class Class_Name
{
public:
   ...
   friend istream& operator >>(istream& Parameter_1,
                                Class_Name& Parameter_2);
   friend ostream& operator <<(ostream& Parameter_3,
                               const Class_Name& Parameter_4);
   ...
DEFINITIONS
istream& operator >>(istream& Parameter_1,
                     Class_Name& Parameter_2)
{
   ...
}
ostream& operator <<(ostream& Parameter_3,
                     const Class_Name& Parameter_4)
{
   ...
}
```

### DISPLAY 11.8 重载 << 和 >> (第 1 部分，共 4 部分)

```
1 //Program to demonstrate the class Money
2
3 #include <iostream>
4 #include <fstream>
5 #include <cstdlib>
6 #include <cctype>
7 using namespace std;
8
9 //Class for amounts of money in U.S. currency.
10 class Money
11 {
12 public:
13    friend Money operator +(const Money& amount1, const Money& amount2);
14    friend Money operator -(const Money& amount1, const Money& amount2);
15    friend Money operator -(const Money& amount);
```

### DISPLAY 11.8 重载 << 和 >> (第 2 部分，共 4 部分)

```
15	friend bool operator ==(const Money& amount1, const Money& amount2);
16	Money(long dollars, int cents);
17	Money(long dollars);
18	Money( );
19	double get_value( ) const;
20	friend istream& operator >>(istream& ins, Money& amount);
21	//Overloads the >> operator so it can be used to input values of type Money.
22	//Notation for inputting negative amounts is as in -$100.00.
23	//Precondition: If ins is a file input stream, then ins has already been
24	//connected to a file.
25	friend ostream& operator <<(ostream& outs, const Money& amount);
26	//Overloads the << operator so it can be used to output values of type Money.
27	//Precedes each output value of type Money with a dollar sign.
28	//Precondition: If outs is a file output stream,
29	//then outs has already been connected to a File.
30	private:
31	long all_cents;
32	};
33	
34	int digit_to_int(char c);
35	//Used in the definition of the overloaded input operator >>.
36	//Precondition: c is one of the digits '0' through '9'.
37	//Returns the integer for the digit; for example, digit_to_int('3') returns 3.
38	int main( )
39	{
40	Money amount;
41	ifstream in_stream;
42	ofstream out_stream;
43	
44	in_stream.open("infile.dat");
45	if (in_stream.fail( ))
46	{
47	cout << "Input file opening failed.\n";
48	exit(1);
49	}
50	
51	out_stream.open("outfile.dat");
52	if (out_stream.fail( ))
53	{
54	cout << "Output file opening failed.\n";
55	exit(1);
56	}
```

### DISPLAY 11.8 重载 << 和 >> (第 3 部分，共 4 部分)

```
in_stream >> amount;
out_stream << amount
<< " copied from the file infile.dat.\n";

cout << amount
<< " copied from the file infile.dat.\n";

in_stream.close();
out_stream.close();

return 0;
}

//Uses iostream, cctype, cstdlib:
istream& operator>>(istream& ins, Money& amount)
{
    char one_char, decimal_point,
    digit1, digit2; //digits for the amount of cents
    long dollars;
    int cents;
    bool negative;//set to true if input is negative.

    ins >> one_char;
    if (one_char == '-')
    {
        negative = true;
        ins >> one_char; //read '$'
    }
    else
        negative = false;

    //if input is legal, then one_char == '$'
    ins >> dollars >> decimal_point >> digit1 >> digit2;
    if (one_char != '$' || decimal_point != '.'
    || !isdigit(digit1) || !isdigit(digit2))
    {
        cout << "Error illegal form for money input\n";
        exit(1);
    }

    cents = digit_to_int(digit1) * 10 + digit_to_int(digit2);
    amount.all_cents = dollars * 100 + cents;
    if (negative)
        amount.all_cents = -amount.all_cents;
    return ins;
```

### DISPLAY 11.8 重载 << 和 >> (第 4 部分，共 4 部分)

```
int digit_to_int(char c)
{
    return ( static_cast<int>(c) - static_cast<int>('0') );
}
//Uses cstdlib and iostream:
ostream& operator <<(ostream& outs, const Money& amount)
{
    long positive_cents, dollars, cents;
    positive_cents = labs(amount.all_cents);
    dollars = positive_cents/100;
    cents = positive_cents%100;
    if (amount.all_cents < 0)
        outs << "-" << "$" << dollars << '.';
    else
        outs << "$" << dollars << '.';
    if (cents < 10)
        outs << '0';
    outs << cents;
    return outs;
}
```

<成员函数和其他重载运算符的定义放在此处。有关定义，请参见显示 11.3、11.4、11.5 和 11.6。>

| infile.dat | outfile.dat |
| :--- | :--- |
| (程序未更改。) | (运行程序后。) |
| $1.11 $2.22<br>$3.33 | $1.11 已从文件 infile.dat 复制。 |

### 屏幕输出

```
$1.11 copied from the file infile.dat.
```

- 17. 以下是名为 Pairs 的类的定义。Pairs 类型的对象可用于需要有序对的任何情况。您的任务是编写重载运算符 >> 和重载运算符 << 的实现，以便 Pairs 类的对象可以以 (5,6) (5,-4) (-5,4) 或 (-5,-6) 的形式输入和输出。您无需实现任何构造函数或其他成员，也无需进行任何输入格式检查。

```
#include <iostream>
using namespace std;
class Pairs
{
public:
    Pairs();
    Pairs(int first, int second);
    //other members and friends
    friend istream& operator >>(istream& ins, Pairs& second);
    friend ostream& operator <<(ostream& outs, const Pairs& second);
private:
    int f;
    int s;
};
```

- 18. 以下是名为 Percent 的类的定义。Percent 类型的对象表示百分比，例如 10% 或 99%。请给出重载运算符 >> 和 << 的定义，以便它们可用于 Percent 类对象的输入和输出。假设输入始终由一个整数和字符 % 组成，例如 25%。所有百分比均为整数，并存储在名为 value 的 int 成员变量中。您无需定义其他重载运算符，也无需定义构造函数。您只需定义重载运算符 >> 和 <<。

```
#include <iostream>
using namespace std;
class Percent
{
public:
    friend bool operator ==(const Percent& first,
                            const Percent& second);
    friend bool operator <(const Percent& first,
                           const Percent& second);
    Percent();
    Percent(int percent_value);
    friend istream& operator >>(istream& ins,
        Percent& the_object);
    //Overloads the >> operator to input values of type
    //Percent.
    //Precondition: If ins is a file input stream, then ins
    //has already been connected to a file.
    friend ostream& operator <<(ostream& outs,
        const Percent& a_percent);
    //Overloads the << operator for output values of type
    //Percent.
    //Precondition: If outs is a file output stream, then
    //outs has already been connected to a file.
private:
    int value;
};
```

## 11.3 数组和类

您可以将数组、结构体和类组合起来，形成结构复杂的类型，例如结构体数组、类数组以及包含数组作为成员变量的类。在本节中，我们将讨论一些简单示例，以让您了解可能性。

### 类数组

数组的基类型可以是任何类型，包括您定义的类型，例如结构体和类类型。如果希望每个索引变量包含不同类型的项目，请将数组设为结构体数组。例如，假设您希望一个数组容纳十个天气数据点，其中每个数据点包含风速和风向（北、南、东或西）。您可以使用以下类型定义和数组声明：

```
struct WindInfo
{
    double velocity; //in miles per hour
    char direction; //'N', 'S', 'E', or 'W'
};
```

```
WindInfo data_point[10];
```

要填充数组 data_point，可以使用以下 for 循环：

```
int i;
for (i = 0; i < 10; i++)
{
    cout << "Enter velocity for "
         << i << " numbered data point: ";
    cin >> data_point[i].velocity;
    cout << "Enter direction for that data point"
         << " (N, S, E, or W): ";
    cin >> data_point[i].direction;
}
```

读取类似 data_point[i].velocity 的表达式时，应从左到右并非常仔细地阅读。首先，data_point 是一个数组。因此，data_point[i] 是该数组的第 i 个索引变量。该数组的索引变量类型为 WindInfo，它是一个包含名为 velocity 和 direction 的两个成员变量的结构体。因此，data_point[i].velocity 是第 i 个数组元素中名为 velocity 的成员变量。通俗地说，data_point[i].velocity 是第 i 个数据点的风速。同样，data_point[i].direction 是第 i 个数据点的风向。

数组 data_point 中的十个数据点可以使用以下 for 循环写入屏幕：

```
for (i = 0; i < 10; i++)
    cout << "Wind data point number " << i << ": \n"
         << data_point[i].velocity
         << " miles per hour\n"
         << "direction " << data_point[i].direction
         << endl;
```

显示 11.9 包含名为 Money 的类的定义。Money 类的对象用于表示美元金额。该类的成员函数、成员运算和友元函数的定义可在显示 11.3 至 11.8 以及自测练习 13 的答案中找到。您可以拥有基类型为 Money 类型的数组。显示 11.9 给出了一个简单示例。该程序读取五个金额列表，并计算每个金额与这五个金额中最大金额的差异。请注意，基类型为类的数组的处理方式基本上与任何其他数组相同。事实上，显示 11.9 中的程序与显示 7.1 中的程序非常相似，只是在显示 11.9 中基类型是一个类。

声明类数组时，会调用默认构造函数来初始化索引变量，因此为任何将作为数组基类型的类提供默认构造函数非常重要。类数组的操作方式与基类型为 int 或 double 等简单类型的数组相同。例如，每个金额与最大金额之间的差异存储在名为 difference 的数组中，如下所示：

```
Money difference[5];
for (i = 0; i < 5; i++)
    difference[i] = max - amount[i];
```

