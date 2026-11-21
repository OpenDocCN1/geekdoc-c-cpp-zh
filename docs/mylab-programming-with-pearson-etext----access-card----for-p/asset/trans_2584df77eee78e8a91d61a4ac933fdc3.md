
```
FUNCTION DECLARATIONS
class Class_Name
{
   public:
      . . .
      friend istream& operator >>(istream& Parameter_1,
                                         Class_Name& Parameter_2);
      friend ostream& operator <<(ostream& Parameter_3,
                                         const Class_Name&
                                         Parameter_4);
      . . .
DEFINITIONS
istream& operator >>(istream& Parameter_1,
                         Class_Name& Parameter_2)
{
   . . .
}
ostream& operator <<(ostream& Parameter_3,
                         const Class_Name& Parameter_4)
{
   . . .
}
```

## DISPLAY 11.8 重载 << 和 >>（第 1 部分，共 4 部分）

```
1 //Program to demonstrate the class Money
2 #include <iostream>
3 #include <fstream>
4 #include <cstdlib>
5 #include <cctype>
6 using namespace std;
7
8 //Class for amounts of money in U.S. currency.
9 class Money
10 {
11    public:
12       friend Money operator +(const Money& amount1,
13                                const Money& amount2);
14       friend Money operator -(const Money& amount);
```

这是我们在显示 11.6 中给出的 Money 类的改进版本。

虽然我们省略了显示 11.5 和 11.6 中的一些注释，但你应该包含它们。

## DISPLAY 11.8 重载 << 和 >>（第 2 部分，共 4 部分）

```
15 	 friend bool operator ==(const Money& amount1, const Money& amount2);
16 	 Money(long dollars, int cents);
17 	 Money(long dollars);
18 	 Money( );
19 	 double get_value( ) const;
20 	 friend istream& operator >>(istream& ins, Money& amount);
21 	 //Overloads the >> operator so it can be used to input values of type Money.
22 	 //Notation for inputting negative amounts is as in -$100.00.
23 	 //Precondition: If ins is a file input stream, then ins has already been
24 	 //connected to a file.
25 	 friend ostream& operator <<(ostream& outs, const Money& amount);
26 	 //Overloads the << operator so it can be used to output values of type Money.
27 	 //Precedes each output value of type Money with a dollar sign.
28 	 //Precondition: If outs is a file output stream,
29 	 //then outs has already been connected to a file.
30 	 private:
31 	 long all_cents;
32 	 };
33 int digit_to_int(char c);
34 //Used in the definition of the overloaded input operator >>.
35 //Precondition: c is one of the digits '0' through '9'.
36 //Returns the integer for the digit; for example, digit_to_int('3') returns 3.
37 int main( )
38 {
39 Money amount;
40 ifstream in_stream;
41 ofstream out_stream;
42 in_stream.open("infile.dat");
43 if ( in_stream.fail( ) )
44 {
45 cout << "Input file opening failed.\n";
46 exit(1);
47 }
48 out_stream.open("outfile.dat");
49 if (out_stream.fail( ) )
50 {
51 cout << "Output file opening failed.\n";
52 exit(1);
53 }
54 }
```

## DISPLAY 11.8 重载 << 和 >>（第 3 部分，共 4 部分）

```
57
58 in_stream >> amount;
59 out_stream << amount
60 << " copied from the file infile.dat.\n";
61 cout << amount
62 << " copied from the file infile.dat.\n";
63
64 in_stream.close();
65 out_stream.close();
66
67 return 0;
68 }
69 //Uses iostream, cctype, cstdlib:
70 istream& operator >> (istream& ins, Money& amount)
71 {
72 char one_char, decimal_point,
73 digit1, digit2; //digits for the amount of cents
74 long dollars;
75 int cents;
76 bool negative; //set to true if input is negative.
77 ins >> one_char;
78 if (one_char == '-')
79 {
80 negative = true;
81 ins >> one_char; //read '$'
82 }
83 else
84 negative = false;
85 //if input is legal, then one_char == '$'
86 ins >> dollars >> decimal_point >> digit1 >> digit2;
87 if (one_char != '$' || decimal_point != '.'
88 || !isdigit(digit1) || !isdigit(digit2))
89 {
90 cout << "Error illegal form for money input\n";
91 exit(1);
92 }
93 cents = digit_to_int(digit1) * 10 + digit_to_int(digit2);
94 amount.all_cents = dollars * 100 + cents;
95 if (negative)
96 amount.all_cents = -amount.all_cents;
97 return ins;
98 }
```

## DISPLAY 11.8 重载 << 和 >>（第 4 部分，共 4 部分）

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

<此处应包含成员函数和其他重载运算符的定义。有关定义，请参见显示 11.3、11.4、11.5 和 11.6。>

| infile.dat | outfile.dat |
| :--- | :--- |
| (程序未更改。) | (程序运行后。) |
| $1.11 $2.22 | $1.11 从文件 infile.dat 复制。 |
| $3.33 | |

### 屏幕输出

```
$1.11 copied from the file infile.dat.
```

## 自我测试练习

17. 以下是一个名为 Pairs 的类的定义。Pairs 类型的对象可以在任何需要有序对的地方使用。你的任务是编写重载运算符 >> 和重载运算符 << 的实现，以便 Pairs 类的对象可以以 (5,6) (5,-4) (-5,4) 或 (-5,-6) 的形式输入和输出。你无需实现任何构造函数或其他成员，也无需进行任何输入格式检查。

```
#include <iostream>
using namespace std;
class Pairs
{
public:
    Pairs( );
    Pairs(int first, int second);
    //other members and friends
    friend istream& operator >>(istream& ins, Pairs& second);
    friend ostream& operator <<(ostream& outs, const Pairs& second);
private:
    int f;
    int s;
};
```

18. 以下是名为 Percent 的类的定义。Percent 类型的对象表示百分比，例如 10% 或 99%。给出重载运算符 >> 和 << 的定义，以便它们可以用于 Percent 类对象的输入和输出。假设输入始终由一个整数后跟字符 % 组成，例如 25%。所有百分比均为整数，并存储在名为 value 的 int 成员变量中。你无需定义其他重载运算符，也无需定义构造函数。你只需定义重载运算符 >> 和 <<。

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
    Percent( );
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

你可以将数组、结构体和类组合起来，形成结构复杂的类型，例如结构体数组、类数组以及将数组作为成员变量的类。在本节中，我们将讨论一些简单示例，让你了解可能性。

### 类数组

数组的基类型可以是任何类型，包括你定义的类型，如结构体和类类型。如果你希望每个索引变量包含不同类型的项目，请将数组设为结构体数组。例如，假设你想让一个数组保存十个天气数据点，每个数据点包含风速和风向（北、南、东或西）。你可以使用以下类型定义和数组声明：

```
struct WindInfo
{
    double velocity; //in miles per hour
    char direction; //'N', 'S', 'E', or 'W'
};
WindInfo data_point[10];
```

要填充数组 data_point，可以使用以下 for 循环：

```
int i;
for (i = 0; i < 10; i++)
```
