

与它相关的有三个数据：账户余额、账户利率以及期限，即距离到期的月数。前两个项目可以表示为 double 类型的值，月数可以表示为 int 类型的值。显示 10.1 展示了名为 CDAccount 的结构体定义，可用于此类账户。该定义嵌入在一个完整程序中，用于演示这种结构体类型定义。从示例对话中可以看出，这家银行专门经营短期定期存单，因此期限始终为 12 个月或更少。让我们来看看这个示例结构体是如何定义和使用的。

结构体定义如下：

```
struct CDAccount
{
    double balance;
    double interest_rate;
    int term; //months until maturity
};
```

关键字 struct 宣布这是一个结构体类型定义。标识符 CDAccount 是结构体类型的名称。结构体类型的名称称为结构体标签。标签可以是任何合法标识符（但不能是关键字）。虽然 C++ 语言不要求遵循此约定，但结构体标签通常使用大小写混合的拼写，并以大写字母开头。在花括号 { } 内声明的标识符称为成员名称。如本示例所示，结构体类型定义以右花括号 } 和分号结束。

结构体定义通常放在任何函数定义之外（就像全局定义的常量声明放在所有函数定义之外一样）。随后，结构体类型可供结构体定义之后的所有代码使用。

### 结构体定义的位置

一旦给出了结构体类型定义，该结构体类型就可以像预定义类型 int、char 等一样使用。例如，以下代码将声明两个名为 my_account 和 your_account 的变量，两者均为 CDAccount 类型：

```
CDAccount my_account, your_account;
```

结构体变量可以像任何其他变量一样存储值。结构体值是一组称为成员值的较小值的集合。结构体定义中声明的每个成员名称对应一个成员值。例如，CDAccount 类型的值是三个成员值的集合：两个 double 类型和一个 int 类型。共同构成结构体值的成员值存储在成员变量中，我们将在下一节讨论。

每个结构体类型都指定一个成员名称列表。在显示 10.1 中，结构体 CDAccount 有三个成员名称：balance、interest_rate、

### DISPLAY 10.1 A Structure Definition (part 1 of 2)

```
1 //Program to demonstrate the CDAccount structure type.
2 #include <iostream>
3 
4 using namespace std;
5 
6 //Structure for a bank certificate of deposit:
7 struct CDAccount
8 {
9    double balance;
10   double interest_rate;
11  int term; //months until maturity
12 };
13 
14 void get_data(CDAccount& the_account);
15 //Postcondition: the_account.balance and the_account.interest_rate
16 //have been given values that the user entered at the keyboard.
17 
18 int main( )
19 {
20    CDAccount account;
21    get_data(account);
22 
23    double rate_fraction, interest;
24    rate_fraction = account.interest_rate / 100.0;
25    interest = account.balance * rate_fraction * 
26              (account.term / 12.0);
27    account.balance = account.balance + interest;
28 
29    cout.setf(ios::fixed);
30    cout.setf(ios::showpoint);
31    cout.precision(2);
32    cout << "When your CD matures in "
33         << account.term << " months,\n"
34         << "It will have a balance of $"
35         << account.balance << endl;
36    return 0;
37 }
38 
39 //Uses iostream:
40 void get_data(CDAccount& the_account)
41 {
42    cout << "Enter account balance: $";
43    cin >> the_account.balance;
44    cout << "Enter account interest rate: ";
45    cin >> the_account.interest_rate;
46    cout << "Enter the number of months until maturity\n"
47         << "(must be 12 or fewer months): ";
48    cin >> the_account.term;
49 }
```

和 term。这些成员名称中的每一个都可以用来选出一个较小的变量，它是较大结构体变量的一部分。这些较小的变量称为成员变量。成员变量的指定方式是：先给出结构体变量名，后跟一个点号（即句号），然后是成员名称。例如，如果 account 是 CDAccount 类型的结构体变量（如在显示 10.1 中声明），那么结构体变量 account 拥有以下三个成员变量：

- account.balance
- account.interest_rate
- account.term

前两个成员变量为 double 类型，最后一个为 int 类型。这些成员变量可以像其他任何相同类型的变量一样使用。例如，可以使用以下三个赋值语句为上述成员变量赋值：

- account.balance = 1000.00;
- account.interest_rate = 4.7;
- account.term = 11;

这三条语句的结果在显示 10.2 中图示。成员变量可以以普通变量的所有方式使用。例如，显示 10.1 程序中的以下行将把成员变量 account.balance 中的值与普通变量 interest 中的值相加，然后将结果放入成员变量 account.balance 中：

```
account.balance = account.balance + interest;
```

请注意，为结构体变量指定成员变量时，使用点运算符的方式与第 6 章中使用点运算符指定类的成员函数的方式相同。唯一的区别是，对于结构体，成员是变量而不是函数。

### Sample Dialogue

```
Enter account balance: $100.00
Enter account interest rate: 10.0
Enter the number of months until maturity
(must be 12 or fewer months): 6
When your CD matures in 6 months,
it will have a balance of $105.00
```

### DISPLAY 10.2 Member Values

```
struct CDAccount
{
    double balance;
    double interest_rate;
    int term; //months until maturity
};
int main()
{
    CDAccount account;
    ...
    account.balance = 1000.00;
    account.interest_rate = 4.7;
    account.term = 11;
```

### Reusing member names

两个或多个结构体类型可以使用相同的成员名称。例如，在同一个程序中拥有以下两个类型定义是完全合法的：

```
struct FertilizerStock
{
    double quantity;
    double nitrogen_content;
};
```

and

```
struct CropYield
{
    int quantity;
    double size;
};
```

这种名称的巧合不会产生任何问题。例如，如果你声明以下两个结构体变量：

```
FertilizerStock super_grow;
CropYield apples;
```

那么 super_grow 肥料的数量存储在成员变量 super_grow.quantity 中，生产的苹果数量存储在成员变量 apples.quantity 中。点运算符和结构体变量指定每个实例中所指的数量。

结构体值可以看作是一组成员值。以这种方式看，结构体值是许多不同的值。结构体值也可以看作是一个单一的（复杂的）值（恰好由成员值组成）。由于结构体值可以看作是一个单一值，因此结构体值和结构体变量可以像使用 int 等预定义类型的简单值和简单变量一样使用。特别是，你可以使用等号赋予结构体值。例如，如果 apples 和 oranges 是先前定义的 CropYield 类型的结构体变量，那么以下是完全合法的：

```
apples = oranges;
```

此赋值语句等效于：

```
apples.quantity = oranges.quantity;
apples.size = oranges.size;
```

### PITFALL Forgetting a Semicolon in a Structure Definition

当你在结构体定义中添加最后的右花括号 } 时，感觉结构体定义已经完成，但实际上并未完成。你还必须在该右花括号后放置一个分号。这样做是有原因的，尽管这个原因是一个我们暂时用不到的特性。结构体定义不仅仅是一个定义。它还可以用于声明结构体变量。你可以在该右花括号和最终分号之间列出结构体变量名。例如，以下代码定义了一个名为 WeatherData 的结构体，并声明了两个名为 data_point1 和 data_point2 的结构体变量，两者均为 WeatherData 类型：

```
struct WeatherData
{
    double temperature;
    double wind_velocity;
} data_point1, data_point2;
```

然而，如我们所说，我们将始终将结构体定义与该结构体类型的变量声明分开，因此我们的结构体定义将始终在最后一个右花括号后立即放置一个分号。

> Structure variables in assignment statements

