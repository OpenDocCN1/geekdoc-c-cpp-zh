

```cpp
#define E 2.71828
#define YEAR_SECS 5.26e5
#define GRAV_ACC_FT_PER_PER_SEC 32.2
#define GRAV_ACC_M_PER_PER_SEC 9.8
#define METERS_PER_MILE 1609
```

此程序计算售出的糖果块数。
您售出了多少罐糖果？6[Enter]
售出的块数：1160
您作为佣金获得的糖果块数：2232

```cpp
#include <iostream>
using namespace std;

int main()
{
    const double CONVERSION = 1.467;
    double milesPerHour, feetPerSecond;

    cout << "This program converts miles-per-hour to\n";
    cout << "feet-per-second.\n";
    cout << "Enter a speed in MPH: ";
    cin >> milesPerHour;
    feetPerSecond = milesPerHour * CONVERSION;
    cout << "That is " << feetPerSecond
         << " feet-per-second.\n";
    return 0;
}
```

```cpp
total = subtotal = tax = shipping = 0;
```

- A) x += 6;
- B) amount -= 4;
- C) y *= 4;
- D) total /= 27;
- E) x %= 7;
- F) x &= (y * 5);
- G) total -= (discount * 4);
- H) increase = (salesRep * 5);
- I) profit /= (shares - 1000);

3
11
1

- A) cout << fixed << setprecision(2);
   cout << setw(9) << 34.789;
- B) cout << fixed << showpoint
   << setprecision(3);
   cout << setw(5) << 7.0;
- C) cout << fixed << 5.789e12;
- D) cout << left << setw(7) << 67;

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    const double PI = 3.14159;
    double degrees, radians;
    cout << "Enter an angle in degrees and I will convert it\n";
    cout << " to radians for you: ";
    cin >> degrees;
    radians = degrees * PI / 180;
    cout << fixed << " degrees is equal to ";
    cout << setprecision(4);
    cout << left << setw(7) << radians << " radians.\n";
    return 0;
}
```

不。需要为第五个字符留出空间，以存放空终止符。

- A) 合法（虽然无法输入嵌入空格）
- B) 非法（这仅适用于 C 字符串）
- C) 合法
- D) 合法

- A) 合法（虽然无法输入嵌入空格）
- B) 合法
- C) 合法
- D) 非法（数组不能这样赋值给变量。请使用 strcpy()。）

x = sin(angle1) + cos(angle2);

y = pow(x, 0.2); // 0.2 等于 1/5

luckyNumber = rand() % 100 + 1;

## 第 4 章

- T, T, T, T, T, T, T

- A) 错误
- B) 错误
- C) 正确

- A) 是
- B) 否
- C) 否

- 0 0 1 0

if (price > 500)
    discountRate = 0.2;

if (hours > 40)
    payRate = payRate * 1.5;

if (sales > 50000)
{
    commissionRate = 0.25;
    bonus = 250;
}

false

if (ticketsSold == 200)
    soldOut = true;

if (soldOut)
    cout << "The performance is sold out! \\n"; // 与 if (soldOut == true) 相同

A) 错误：if 测试条件后有一个分号。
结果：即使 hours 不大于 40，cout 语句也会执行。
输出：12 小时符合加班条件。

B) 错误：if 测试条件使用赋值运算符（=）而不是相等性测试（==）。
结果：interestRate 将被赋值为 .07，并且即使不应该，cout 语句也会执行。
输出：此账户正在获得最高利率。

C) 错误：应该包含在 if 语句体中的 2 条语句未用花括号括起来。
结果：只有 cout 语句在 if 体中。对 balance 的 $10 加法始终会执行，即使 interestRate 不大于 .07。
输出：无

if (sales >= 50000.00)
    commission = 0.20;
else
    commission = 0.10;

if (y == 100)
    x = 1;
else
    x = 0;

if (prepaid) // 与 if (prepaid == true) 相同
    discount = 0.10;
else
    discount = 0.0;

true

不。当 x 等于 y 时，两个独立的 if 语句不会显示任何内容，但 if/else 语句会显示一个 2。

5 5

| 此数量的书... | 发放的优惠券数量 |
| :--- | :--- |
| 1 | 1 |
| 2 | 1 |
| 3 | 2 |
| 4 | 2 |
| 5 | 3 |
| 10 | 3 |

if (quantityOnHand == 0)
    cout << "Out of stock \n";
else if (quantityOnHand < 10)
    cout << "Reorder \n";

if (quantityOnHand == 0)
    cout << "Out of stock \n";
else if (quantityOnHand < 10)
    cout << "Reorder \n";
else
    cout << "Quantity OK \n";

- A) 零
- B) 零 十
- C) 零 十 二十
- D) 没有显示任何内容。

- A) 祝你其余的比赛好运。
- B) 你们是冠军。
- C) 你赢得了超过 50% 的比赛。

| 逻辑表达式 | 结果（真或假） |
| :--- | :--- |
| true && false | false |
| true && true | true |
| false && false | false |
| true || false | true |
| true || true | true |
| false || false | false |
| !true | false |
| !false | true |

T, F, T, T, T

真（&& 在 || 之前执行）

if (!activeEmployee)

if (speed >= 0 && speed <= 200)
    cout << "The number is valid. \n";

if (speed < 0 || speed > 200)
    cout << "The number is not valid.";

变量 length、width 和 area 应在使用前定义。
没有 width 的提示。

- A) 真
- D) 假
- B) 假
- E) 假
- C) 真
- F) 真

- A) 假
- E) 假
- B) 假
- F) 假
- C) 真
- G) 真
- D) 假
- H) 假

if (str1 == str2)
    cout << "Both strings have the value" << str1 << endl;
else if (str1 > str2)
    cout << str1 << endl << str2 << endl;
else
    cout << str2 << endl << str1 << endl;

- A) 真
- E) 真
- B) 真
- F) 假
- C) 假
- G) 真
- D) 假
- H) 假

- A) z = (x > y) ? 1 : 20;
- B) population = (temp > 45) ? (base * 10) : (base * 2);
- C) wages = (hours > 40) ? 1.5 : 1;
- D) cout << ((result >= 0) ? ("The result is positive\\n") :
   ("The result is negative.\\n"));

- A) if (k > 90)
    j = 57;
   else
    j = 12;
- B) if (x >= 10)
    factor = y * 22;
   else
    factor = y * 35;
- C) if (count == 1)
    total += sales;
   else
    total += count * sales;
- D) if (num % 2)
    cout << "Even\\n";
   else
    cout << "Odd\\n";

2 2

因为 if/else 语句测试几个不同的条件，由不同的变量组成，并且它使用不等于以外的关系运算符来测试值。

case 语句后面必须跟一个整数常量，而不是关系表达式。

这很严重。

```cpp
switch (userNum)
{
    case 1 : cout << "One";
    break;
    case 2 : cout << "Two";
    break;
    case 3 : cout << "Three";
    break;
    default: cout << "Enter 1, 2, or 3 please.\n";
}
```

这里是程序段中找到的转换后的 if/else if 语句。
switch (selection)
{
    case 1 : cout << "Pi times radius squared\n";
    break;
    case 2 : cout << "length times width\n";
    break;
    case 3 : cout << "Pi times radius squared times height\n";
    break;
    case 4 : cout << "Well okay then, good bye!\n";
    break;
    default : cout << "Not good with numbers, eh?\n";
}

enum 必须是小写。不应该有 = 号。枚举列表中的符号名称不应加引号。它应以分号结尾。

```cpp
if (color <= yellow)
    cout << "primary color \n";
else
    cout << "mixed color \n";
```

## 第 5 章

- A) 4
- B) 0
- C) 0。注意 while 测试表达式后的分号。这会导致一个不打印任何内容的无限循环。
- D) 注意缺少花括号。这意味着递增 count 的行不在循环中，因此 count 始终小于 5，导致无限循环。cout 语句会反复执行，直到用户停止程序。

```cpp
int num = 1;
while (num <= 15)
{
    cout << num << endl;
    num += 2;
}
```

- 5.3 A) 3 2
- B) 3 3
- C) 2 3
- D) 3 4
- E) 这是真的！
- F) 这是真的！

- 5.4 A) Hello World
- B) 5 5 5 5 5 5 5 ...（无限循环）
- C) 8 4

```cpp
5.5 do
{
    cout << "Enter an integer: ";
    cin >> num;
    if (num % 2 == 0)
        cout << "That integer is even.\n";
    else
        cout << "That integer is odd.\n";
    cout << "Do you want to test another number (y/n)? ";
    cin >> reply;
} while (reply == 'y' || reply == 'Y');
```

5.6 将最后一行更改为：
while(toupper(reply) == 'Y')

5.7 初始化表达式、测试表达式和更新表达式

- 5.8 A) count = 1
- B) count <= 50
- C) count++
- D) for (count = 1; count <= 50; count++)
    cout << "I love to program.\n";

- 5.9 A) 0 2 4 6 8 10
- B) -5 -4 -3 -2 -1 0 1 2 3 4
- C) 3 6 9 12

```cpp
5.10 for (int count = 1; count <= 10; count++)
    cout << "Put your name here.\n";
```

```cpp
5.11 for (int num = 1; num < 50; num += 2)
    cout << num << endl;
```

```cpp
5.12 for (int num = 0; num <= 100; num += 5)
    cout << num << endl;
```

5.13 x 是计数器，y 是累加器。

```cpp
5.14 int sum = 0;
for (int num = 1; num <= 10; num++)
    sum += num;
cout << "The sum of the squares of the integers \n"
    << "from 1 through 10 is " << sum << endl;
```

