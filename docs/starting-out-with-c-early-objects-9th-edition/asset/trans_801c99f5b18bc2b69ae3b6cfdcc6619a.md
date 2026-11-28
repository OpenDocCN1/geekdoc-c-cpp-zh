

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main()
{
   double volume, radius, height;
   cout << "This program will tell you the volume of\n";
   cout << "a cylinder-shaped fuel tank.\n";
   cout << "How tall is the tank? ";
   cin >> height;
   cout << "What is the radius of the tank? ";
   cin >> radius;
   volume = 3.14159 * pow(radius, 2.0) * height;
   cout << "The volume of the tank is " << volume << endl;
   return 0;
}
```

- A) 2      B) 17.0     C) 2.0      D) 2.4      E) 2.4
- F) 2.4    G) 4        H) 27       I) 30       J) 27.0

大写字母的 ASCII 值为 65 - 90
小写字母的 ASCII 值为 97 - 122
输入一个字母，我将告诉你它的 ASCII 码：B
B 的 ASCII 码为 66

- 9
- 9.5
- 9

```cpp
const double E = 2.71828;
const double MIN_PER_YEAR = 5.256E5;
const double GRAV_ACC_FT_PER_SEC = 32.2;
const double GRAV_ACC_M_PER_SEC = 9.8;
const int METERS_PER_MILE = 1609;
```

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

### 3.19
total = subtotal = tax = shipping = 0;

### 3.20
- A) x += 6;
- B) amount -= 4;
- C) y *= 4;
- D) total /= 27;
- E) x %= 7;
- F) x += (y * 5);
- G) total -= (discount * 4);
- H) increase *= (salesRep * 5);
- I) profit /= (shares - 1000);

### 3.21
- 3
- 11
- 1

### 3.22
- A) cout << fixed << setprecision(2);
   cout << setw(9) << 34.789;
- B) cout << fixed << showpoint
   << setprecision(3);
   cout << setw(5) << 7.0;
- C) cout << fixed << setw(5) << 5.789e12;
- D) cout << left << setw(7) << 67;

### 3.23
```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const double PI = 3.14159;
   double degrees, radians;
   cout << "Enter an angle in degrees and I will convert it\n";
   cout << "to radians for you: ";
   cin >> degrees;
   radians = degrees * PI / 180;
   cout << degrees << " degrees is equal to ";
   cout << fixed << showpoint << setprecision(4);
   cout << left << setw(7) << radians << " radians.\n ";
   return 0;
}
```

### 3.24
不。第五个字符需要一个空间，以容纳空终止符。

### 3.25
- A) 合法（虽然无法输入嵌入空格）
- B) 非法（这仅适用于 C 字符串）
- C) 合法
- D) 合法

### 3.26
- A) 合法（虽然无法输入嵌入空格）
- B) 合法
- C) 合法
- D) 非法（数组不能这样赋值给变量。请使用 strcpy()。）

### 3.27
cout << round(inches);

### 3.28
x = sin(angle1) + cos(angle2);

### 3.29
y = pow(x, 0.2); // 0.2 is equal to 1/5

### 3.30
luckyNumber = rand() % 100 + 1;

## 第 4 章

### 4.1
七个全部为真。

### 4.2
A) 错误 B) 错误 C) 正确

### 4.3
A) 是 B) 否 C) 否

### 4.4
0 0 1 0

```cpp
if (price > 500)
   discountRate = 0.2;
```

```cpp
if (hours > 40)
   payRate = payRate * 1.5;
```

```cpp
if (sales > 50000)
{
   commissionRate = 0.25;
   bonus = 250;
}
```

### 4.8
假

```cpp
if (ticketsSold == 200)
   soldOut = true;
```

```cpp
if (soldOut) // Same as if (soldOut == true)
   cout << "The performance is sold out! \n";
```

### 4.11
A) 错误：if 测试条件后有一个分号。
结果：即使 hours 不大于 40，cout 语句也会执行。
输出：12 小时符合加班条件。

B) 错误：if 测试条件使用赋值运算符（=）而不是相等性测试（==）。
结果：interestRate 将被赋值为 .07，且 cout 语句会执行，即使不应该执行。
输出：此账户正在获得最高利率。

C) 错误：本应包含在 if 语句体中的 2 条语句未用花括号括起来。
结果：只有 cout 语句在 if 体中。对 balance 的 10 美元加法将始终执行，即使 interestRate 不大于 .07。
输出：无

```cpp
if (sales >= 50000.00)
   commission = 0.20;
else
   commission = 0.10;
```

```cpp
if (y == 100)
x = 1;
else
x = 0;
```

```cpp
if (prepaid)
 discount = 0.10; // Same as if (prepaid == true)
 else
 discount = 0.0;
```

真。

不是。当 x 等于 y 时，两个独立的 if 语句不会显示任何内容，但 if/else 语句会显示 2。

5 5

| 如果客户购买的书籍数量为... | 赠送的优惠券数量 |
|---|---|
| 1 | 1 |
| 2 | 1 |
| 3 | 2 |
| 4 | 2 |
| 5 | 3 |
| 10 | 3 |

```cpp
if (quantityOnHand == 0)
 cout << "Out of stock \n";
 else if (quantityOnHand < 10)
 cout << "Reorder \n";
```

```cpp
if (quantityOnHand == 0)
 cout << "Out of stock \n";
 else if (quantityOnHand < 10)
 cout << "Reorder \n";
 else
 cout << "Quantity OK \n";
```

A) 零 B) 零 十 C) 零 十 二十 D) 无

- A) 祝你在其余比赛中好运。
- B) 你们是冠军。
- C) 你赢得的比赛超过 50%。

| 逻辑表达式 | 结果（真或假） |
|---|---|
| true && false | 假 |
| true && true | 真 |
| false && false | 假 |
| true || false | 真 |
| true || true | 真 |
| false || false | 假 |
| !true | 假 |
| !false | 真 |

### 4.24
A) 真       D) 真
     B) 假      E) 真
     C) 真

### 4.25
真（&& 先于 || 执行）

### 4.26
if (!activeEmployee)

### 4.27
if (speed >= 0 && speed <= 200)
cout << "The number is valid. \n";

### 4.28
if (speed < 0 || speed > 200)
cout << "The number is not valid.";

### 4.29
变量 length、width 和 area 应在使用前定义。
没有针对 width 的提示。
最终输出字符串中没有空格来分隔“The area is”与显示的结果。

### 4.30
A) 真       D) 假
     B) 假      E) 假
     C) 真       F) 真

### 4.31
A) 假      E) 假
     B) 假      F) 假
     C) 真       G) 真
     D) 假      H) 假

### 4.32
if (str1 == str2)
cout << "Both strings have the value" << str1 << endl;
else if (str1 < str2)
cout << str1 << endl << str2 << endl;
else
cout << str2 << endl << str1 << endl;

### 4.33
A) 真       E) 真
     B) 真       F) 假
     C) 假      G) 真
     D) 假      H) 假

### 4.34
A) z = (x > y) ? 1 : 20;
B) population = (temp > 45) ? (base * 10) : (base * 2);
C) wages *= (hours > 40) ? 1.5 : 1;
D) cout << ((result >= 0) ? ("The result is positive\n") :
    ("The result is negative.\n"));

### 4.35
A) if (k > 90)
    j = 57;
  else
    j = 12;
B) if (x >= 10)
    factor = y * 22;
  else
    factor = y * 35;

```cpp
C) if (count == 1)
    total += sales;
else
    total += count * sales;
D) if (num % 2)
    cout << "Even\n";
else
    cout << "Odd\n";
```

### 4.36
2 2

### 4.37
因为 if/else 语句测试几个不同的条件，由不同的变量组成，并且它使用不等于以外的关系运算符来测试值。

### 4.38
case 语句后必须跟一个整数常量，而不是关系表达式。

### 4.39
这很严重。

### 4.40
```cpp
switch (userNum)
{
    case 1 : cout << "One";
    break;
    case 2 : cout << "Two";
    break;
    case 3 : cout << "Three";
    break;
    default: cout << "You must enter 1, 2, or 3.\n";
}
```

### 4.41
以下是程序段中转换后的 if/else if 语句。switch (selection)

```cpp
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
```

### 4.42
enum 必须是小写。不应有 = 符号。枚举列表中的符号名称不应加引号。语句应以分号结尾。

### 4.43
```cpp
if (color <= yellow)
    cout "primary color \n";
else
    cout "mixed color \n";
```

