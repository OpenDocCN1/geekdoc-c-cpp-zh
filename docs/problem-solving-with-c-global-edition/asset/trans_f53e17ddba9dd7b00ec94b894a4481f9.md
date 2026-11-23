

```
{
cout << "Enter velocity for "
     << i << " numbered data point: ";
cin >> data_point[i].velocity;
cout << "Enter direction for that data point"
     << " (N, S, E, or W): ";
cin >> data_point[i].direction;
}
```

读取诸如 data_point[i].velocity 这样的表达式的方式是从左到右，并且非常仔细。首先，data_point 是一个数组。因此，data_point[i] 是该数组的第 i 个索引变量。该数组的索引变量类型为 WindInfo，它是一个包含名为 velocity 和 direction 的两个成员变量的结构。因此，data_point[i].velocity 是第 i 个数组元素的名为 velocity 的成员变量。不太正式地说，data_point[i].velocity 是第 i 个数据点的风速。同样，data_point[i].direction 是第 i 个数据点的风向。

数组 data_point 中的十个数据点可以使用以下 for 循环写入屏幕：

```
for (i = 0; i < 10; i++)
    cout << "Wind data point number " << i << ": \n"
        << data_point[i].velocity
        << " miles per hour\n"
        << "direction: " << data_point[i].direction
        << endl;
```

显示 11.9 包含名为 Money 的类的定义。Money 类的对象用于表示美元金额。该类的成员函数、成员运算和友元函数的定义可以在显示 11.3 至 11.8 以及自测练习 13 的答案中找到。你可以拥有基类型为 Money 类型的数组。显示 11.9 给出了一个简单示例。该程序读取五个金额列表，并计算每个金额与这五个金额中最大值的差异。请注意，基类型为类的数组基本上与其他任何数组处理方式相同。事实上，显示 11.9 中的程序与显示 11.7 中的程序非常相似，只是在显示 11.9 中基类型是一个类。

当声明类数组时，会调用默认构造函数来初始化索引变量，因此为任何将作为数组基类型的类提供默认构造函数非常重要。类数组的操作方式与基类型为 int 或 double 等简单类型的数组完全相同。例如，每个金额与最大金额之间的差值存储在名为 difference 的数组中，如下所示：

```
Money difference[5];
for (i = 0; i < 5; i++)
    difference[i] = max - amount[i];
```

## 显示 11.9 使用 Money 对象数组的程序（第 1 部分，共 2 部分）

```
//This is the definition for the class Money.
//Values of this type are amounts of money in U.S. currency.
#include <iostream>
using namespace std;

class Money
{
public:
    friend Money operator +(const Money& amount1, const Money& amount2);
    //Returns the sum of the values of amount1 and amount2.
    friend Money operator -(const Money& amount1, const Money& amount2);
    //Returns amount1 minus amount2.
    friend Money operator -(const Money& amount);
    //Returns the negative of the value of amount.
    friend bool operator ==(const Money& amount1, const Money& amount2);
    //Returns true if amount1 and amount2 have the same value; false otherwise.
    friend bool operator <(const Money& amount1, const Money& amount2);
    //Returns true if amount1 is less than amount2; false otherwise.
    Money(long dollars, int cents);
    //Initializes the object so its value represents an amount with
    //the dollars and cents given by the arguments. If the amount
    //is negative, then both dollars and cents should be negative.
    Money(long dollars);
    //Initializes the object so its value represents $dollars.00.
    Money( );
    //Initializes the object so its value represents $0.00.
    double get_value( ) const;
    //Returns the amount of money recorded in the data portion of the calling
    //object.
    friend istream& operator >>(istream& ins, Money& amount);
    //Overloads the >> operator so it can be used to input values of type
    //Money. Notation for inputting negative amounts is as in -$100.00.
    //Precondition: If ins is a file input stream, then ins has already been
    //connected to a file.
    friend ostream& operator <<(ostream& outs, const Money& amount);
    //Overloads the << operator so it can be used to output values of type
    //Money. Precedes each output value of type Money with a dollar sign.
    //Precondition: If outs is a file output stream, then outs has already been
    //connected to a file.
private:
    long all_cents;
};
```

## 显示 11.9 使用 Money 对象数组的程序（第 2 部分，共 2 部分）

```
<The definitions of the member functions and the overloaded operators goes here.>
44 //Reads in 5 amounts of money and shows how much each
45 //amount differs from the largest amount.
46 int main( )
47 {
48 Money amount[5], max;
49 int i;
50 cout << "Enter 5 amounts of money:\n";
51 cin >> amount[0];
52 max = amount[0];
53 for (i = 1; i < 5; i++)
54 {
55 cin >> amount[i];
56 if (max < amount[i])
57 max = amount[i];
58 //max is the largest of amount[0], ... , amount[i].
59 }
60 Money difference[5];
61 for (i = 0; i < 5; i++)
62 difference[i] = max - amount[i];
63 cout << "The highest amount is " << max << endl;
64 cout << "The amounts and their\n"
65 << "differences from the largest are:\n";
66 for (i = 0; i < 5; i++)
67     cout << amount[i] << " off by "
68         << difference[i] << endl;
69     return 0;
70 }
```

## 示例对话

```
Enter 5 amounts of money:
$5.00 $10.00 $19.99 $20.00 $12.79
The highest amount is $20.00
The amounts and their
differences from the largest are:
$5.00 off by $15.00
$10.00 off by $10.00
$19.99 off by $0.01
$20.00 off by $0.00
$12.79 off by $7.21
```

## 自测练习

- 19. 为名为 Score 的结构提供类型定义，该结构有两个名为 home_team 和 opponent 的成员变量。两个成员变量均为 int 类型。声明一个名为 game 的数组，该数组包含十个 Score 类型的元素。game 数组可用于记录体育队伍十场比赛各自的得分。

- 20. 编写一个程序，读取五个金额，将每个金额加倍，然后将加倍后的值写入屏幕。使用一个以 Money 为基类型的数组。（提示：以显示 11.9 为指南，但此程序将比显示 11.9 中的程序更简单。）

## 数组作为类成员

你可以拥有一个结构或类，其中包含一个作为成员变量的数组。例如，假设你是一名速度游泳运动员，想要一个程序来记录各种距离的练习时间。你可以使用下面给出的 Data 类型的结构 my_best 来记录距离（以米为单位）以及游该距离的十次练习尝试的时间（以秒为单位）：

```
struct Data
{
    double time[10];
    int distance;
};
Data my_best;
```

上面声明的结构 my_best 有两个成员变量：一个名为 distance，是 int 类型的变量（用于记录距离）；另一个名为 time，是十个 double 类型值的数组（用于保存指定距离十次练习尝试的时间）。要将距离设置为 20（米），可以使用以下代码：

```
my_best.distance = 20;
```

你可以按如下方式从键盘设置十个数组元素的值：

```
cout << "Enter ten times (in seconds):\n";
for (int i = 0; i < 10; ++i)
    cin >> my_best.time[i];
```

表达式 my_best.time[i] 从左到右读取：my_best 是一个结构；my_best.time 是名为 time 的成员变量。由于 my_best.time 是一个数组，添加索引是合理的。因此，表达式 my_best.time[i] 是数组 my_best.time 的第 i 个索引变量。如果使用类而不是结构类型，则可以使用成员函数进行所有数组操作，避免此类令人困惑的表达式。以下编程示例对此进行了说明。

## 编程示例 用于部分填充数组的类

显示 11.10 展示了名为 TemperatureList 的类的定义，其对象是温度列表。你可能会在进行天气分析的程序中使用 TemperatureList 类型的对象。温度列表保存在名为 list 的成员变量中，该变量是一个数组。由于该数组通常只会部分填充，因此使用第二个成员变量（名为 size）来跟踪数组被使用了多少。size 的值是数组 list 中正在用于存储值的索引变量的数量。

TemperatureList 类型的对象的声明方式与其他任何类型的对象相同。例如，以下代码将 my_data 声明为 TemperatureList 类型的对象：

```
TemperatureList my_data;
```

此声明为新对象 my_data 调用默认构造函数，因此对象 my_data 被初始化，使成员变量 size 的值为 0，表示空列表。

声明了 my_data 这样的对象后，可以通过调用成员函数 add_temperature 将项目添加到温度列表（即成员数组 list）中，如下所示：

```
my_data.add_temperature(77);
```

事实上，这是你向列表 my_data 添加温度的唯一方法，因为数组 list 是私有成员变量。请注意，当你通过调用成员函数 add_temperature 添加项目时，函数调用首先测试数组 list 是否已满，只有在数组未满时才添加该值。

类 TemperatureList 非常专业。你可以对 TemperatureList 类的对象执行的操作只有：初始化列表使其为空、向列表添加项目、检查列表是否已满以及输出列表。要输出对象 my_data（如前面声明）中存储的温度，调用方式如下：

```
cout << my_data;
```

使用 TemperatureList 类，你无法从温度列表（数组）中删除温度。但是，你可以通过调用默认构造函数来擦除整个列表并从空列表重新开始，如下所示：

```
my_data = TemperatureList();
```

类型 TemperatureList 几乎不使用温度的任何属性。你可以为压力列表、距离列表或任何其他以 double 类型值表示的数据定义类似的类。为了避免定义所有这些不同类的麻烦，你可以定义一个单一类，它表示任意 double 类型值的列表，而不指定这些值代表什么。

