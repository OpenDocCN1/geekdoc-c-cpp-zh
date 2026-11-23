

由一名程序员设计和编写ADT，其他程序员使用该ADT。即使你是项目中唯一的程序员，你也已将一项较大的任务分解为两项较小的任务，这使得你的程序更易于设计，也更易于调试。

## 编程示例 类的替代实现

显示10.7包含前一小节中讨论的ADT类BankAccount的替代实现。在此版本中，银行账户的数据被实现为三个成员值：一个用于账户余额的美元部分，一个用于账户余额的美分部分，一个用于利率。

请注意，尽管显示10.6中的实现和显示10.7中的实现都有一个名为interest_rate的成员变量，但两种实现中存储的值略有不同。如果账户以4.7%的利率支付利息，那么在显示10.6中的实现（基本上与显示10.5中的相同）中，interest_rate的值为4.7。然而，在显示10.7中的实现中，interest_rate的值将为0.047。这种替代实现（如显示10.7所示）将利率存储为分数，而不是百分比数字。此新实现的基本区别在于，当设置利率时，使用函数fraction立即将利率转换为分数。因此，在此新实现中，私有成员函数fraction用于构造函数的定义，但在成员函数update的定义中不需要它，因为成员变量interest_rate中的值已经转换为分数。在旧实现中（如显示10.5和显示10.6所示），情况正好相反。在旧实现中，私有成员函数fraction未用于构造函数的定义，但用于update的定义。

公共接口未更改

尽管我们更改了类BankAccount的私有成员，但类定义的公共部分没有任何更改。公共成员函数具有相同的函数声明，并且其行为与显示10.6中给出的旧版ADT类完全相同。例如，尽管此新实现将4.7%这样的百分比存储为分数0.047，但成员函数get_rate仍然返回值4.7，就像旧实现（如显示10.5所示）一样。同样，成员函数get_balance返回一个double类型的单个值，以带小数点的数字形式给出余额，就像旧实现（如显示10.5所示）一样。即使余额现在存储在两个int类型的成员变量中，而不是存储在一个double类型的成员变量中（如旧版本所示），这也是成立的。

## 显示10.7 BankAccount类的替代实现

```
1 //Demonstrates an alternative implementation of the class BankAccount.
2 #include <iostream>
3 #include <cmath>
4 using namespace std;
5 //Class for a bank account:
6 class BankAccount
7 {
8 public:
9 BankAccount(int dollars, int cents, double rate);
10 //Initializes the account balance to $dollars.cents and
11 //initializes the interest rate to rate percent.
12 BankAccount(int dollars, double rate);
13 //Initializes the account balance to $dollars.00 and
14 //initializes the interest rate to rate percent.
15 BankAccount( );
16 //Initializes the account balance to $0.00 and the
17 //interest rate to 0.0%.
18 void set(int dollars, int cents, double rate);
19 //Postcondition: The account balance has been set to $dollars.cents;
20 //The interest rate has been set to rate percent.
21 void set(int dollars, double rate);
22 //Postcondition: The account balance has been set to $dollars.00.
23 //The interest rate has been set to rate percent.
24 void update( );
25 //Postcondition: One year of simple interest has been
26 //added to the account balance.
27 double get_balance( );
28 //Returns the current account balance.
29 double get_rate( );
30 //Returns the current account interest rate as a percentage.
31 void output(ostream& outs);
32 //Precondition: If outs is a file output stream, then
33 //outs has already been connected to a file.
34 //Postcondition: Account balance and interest rate
35 //have been written to the stream outs.
36 private:
37 int dollars_part;
38 int cents_part;
39 double interest_rate;
40 //Expressed as a fraction, for example, 0.057 for 5.7%
41   double fraction(double percent);
42   //Converts a percentage to a fraction. For example, fraction(50.3)
43   //returns 0.503.
44   double percent(double fraction_value);
45   //Converts a fraction to a percentage. For example, percent(0.503)
46   //returns 50.3.
47   };
48  
49   int main()
50   {
51     BankAccount account1(100, 2.3), account2;
52     cout << "account1 initialized as follows:\n";
53     account1.output(cout);
54     cout << "account2 initialized as follows:\n";
55     account2.output(cout);
56  
57   account1 = BankAccount(999, 99, 5.5);
58   cout << "account1 reset to the following:\n";
59   account1.output(cout);
60   return 0;
61   }
62  
63   BankAccount::BankAccount(int dollars, int cents, double rate)
64   {
65     if ((dollars < 0) || (cents < 0) || (rate < 0))
66     {
67       cout << "Illegal values for money or interest rate.\n";
68       exit(1);
69     }
70     dollars_part = dollars;
71     cents_part = cents;
72     interest_rate = fraction(rate);
73   }
74  
75   BankAccount::BankAccount(int dollars, double rate)
76   {
77     if ((dollars < 0) || (rate < 0))
78     {
79       cout << "Illegal values for money or interest rate.\n";
80       exit(1);
81   }
82   dollars_part = dollars;
83   cents_part = 0;
84   interest_rate = fraction(rate);
85   BankAccount::BankAccount() : dollars_part(0), cents_part(0), interest_rate(0.0)
```

请注意，BankAccount的公共成员的外观和行为与显示10.6中完全相同

新增

由于main的主体与显示10.6中的相同，屏幕输出也与显示10.6中的相同

在此ADT的旧实现中，私有成员函数fraction用于update的定义。在此实现中，fraction改为用于构造函数的定义和set函数中。

```
86 {
87     //Body intentionally empty.
88 }
89 
90 double BankAccount::fraction(double percent_value)
91 {
92     return (percent_value/100.0);
93 }
94 
95 //Uses cmath:
96 void BankAccount::update( )
97 {
98     double balance = get_balance( );
99     balance = balance + interest_rate * balance;
100   dollars_part = static_cast<int>(floor(balance));
101   cents_part = static_cast<int>(floor((balance - dollars_part)*100));
102 }
103 
104 double BankAccount::get_balance( )
105 {
106    return (dollars_part + 0.01 * cents_part);
107 }
108 
109 double BankAccount::percent(double fraction_value)
110 {
111   return (fraction_value * 100);
112 }
113 
114 double BankAccount::get_rate( )
115 {
116   return percent(interest_rate);
117 }
118 
119 //Uses iostream:
120 void BankAccount::output(ostream& outs)
121 {
122   outs.setf(ios::fixed);
123   outs.setf(ios::showpoint);
124   outs.precision(2);
125   outs << "Account balance $" << get_balance( ) << endl;
126   outs << "Interest rate " << get_rate( ) << "%" << endl;
127 }
```

> get_balance和get_rate的新定义确保输出仍将使用正确的单位。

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

### 更改私有成员函数

请注意，处理公共成员函数和处理私有成员函数之间存在重要区别。如果你希望保留ADT类的接口，以便任何使用它的程序都不需要更改（除了更改类及其成员函数的定义外），那么你必须保持公共成员函数声明不变。然而，你可以自由添加、删除或更改任何私有成员函数。在此示例中，我们添加了一个名为percent的额外私有函数，它是函数fraction的逆函数。函数fraction将百分比转换为分数，而函数percent将分数转换回百分比。例如，fraction(4.7)返回0.047，而percent(0.047)返回4.7。

### 信息隐藏

我们在第3章介绍函数时讨论了信息隐藏。我们说，应用于函数时，**信息隐藏**意味着你应该编写函数，使其可以作为黑盒使用，也就是说，使用该函数的程序员不需要知道函数实现的任何细节。这一原则意味着，使用函数的程序员只需要知道函数声明和解释如何使用该函数的随附注释。在抽象数据类型的定义中使用私有成员变量和私有成员函数是实现信息隐藏的另一种方式，但现在我们将该原则应用于数据值以及函数。

