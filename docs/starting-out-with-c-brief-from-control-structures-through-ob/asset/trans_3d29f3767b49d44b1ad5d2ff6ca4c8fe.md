

```
cin >> num2;
if (num2 == 0)
    cout << "Division by zero is not possible.\n";
    cout << "Please run the program again ";
    cout << "and enter a number besides zero.\n";
else
    quotient = num1 / num2;
    cout << "The quotient of " << num1 << " divided by " << num2 << " is ";
    cout << quotient << endl;
    return 0;
}
```

```
60. // This program uses an if/else if statement to assign a
// letter grade (A, B, C, D, or F) to a numeric test score.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    int testScore;

    cout << "Enter your test score and I will tell you\n";
    cout << "the letter grade you earned: ";
    cin >> testScore;
    if (testScore < 60)
        cout << "Your grade is F.\n";
    else if (testScore < 70)
        cout << "Your grade is D.\n";
    else if (testScore < 80)
        cout << "Your grade is C.\n";
    else if (testScore < 90)
        cout << "Your grade is B.\n";
    else
        cout << "That is not a valid score.\n";
    else if (testScore < 100)
        cout << "Your grade is A.\n";
    return 0;
}
```

```
61. // This program tests two strings for equality.
#include <iostream>
using namespace std;

int main()
{
    const int SIZE = 40;
    char string1[SIZE], string2[SIZE];

    cout << "Enter a string: ";
    cin.getline(string1, 80);
    cout << "Enter another string: ";
    cin.getline(string2, 80);
    if (string1 == string2)
        cout << "The strings are the same.\n";
    else
        cout << "The strings are not the same.\n";
    return 0;
}
```

```
// This program uses a switch-case statement to assign a
// letter grade (A, B, C, D, or F) to a numeric test score.
#include <iostream>
using namespace std;

int main()
{
    double testScore;

    cout << "Enter your test score and I will tell you\n";
    cout << "the letter grade you earned: ";
    cin >> testScore;

    switch (testScore)
    {
        case (testScore < 60.0):
            cout << "Your grade is F.\n";
            break;
        case (testScore < 70.0):
            cout << "Your grade is D.\n";
            break;
        case (testScore < 80.0):
            cout << "Your grade is C.\n";
            break;
        case (testScore < 90.0):
            cout << "Your grade is B.\n";
            break;
        case (testScore <= 100.0):
            cout << "Your grade is A.\n";
            break;

        default:
            cout << "That score isn't valid\n";
    }
    return 0;
}
```

63. 以下语句应判断 x 是否不大于 20。它有什么问题？
if (x > 20)

64. 以下语句应判断 count 是否在 0 到 100 的范围内。它有什么问题？
if (count >= 0 || count <= 100)

65. 以下语句应判断 count 是否在 0 到 100 的范围之外。它有什么问题？
if (count < 0 && count > 100)

66. 以下语句应在 a 小于 10 时将 0 赋值给 z，否则将 7 赋值给 z。它有什么问题？
z = (a < 10) ? 0 : 7;

## 编程挑战

### 1. 最小值/最大值

编写一个程序，提示用户输入两个数字。程序应使用条件运算符来确定哪个数字较小，哪个数字较大。

### 2. 罗马数字转换器

编写一个程序，提示用户输入 1 到 10 范围内的数字。使用 switch 语句显示该数字的罗马数字版本。

输入验证：不接受小于 1 或大于 10 的数字。

### 3. 魔术日期

1960 年 6 月 10 日是一个特殊的日期，因为当我们用以下格式书写时，月份乘以日期等于年份。

```
6/10/60
```

编写一个程序，提示用户输入月份（数字形式）、日期和两位数的年份。程序应判断月份乘以日期是否等于年份。如果是，应显示消息说明该日期是魔术日期。否则，应显示消息说明该日期不是魔术日期。

### 4. 矩形面积

矩形的面积等于矩形的长乘以宽。编写一个程序，提示输入两个矩形的长和宽。程序应告知用户哪个矩形面积更大，或者面积是否相同。

### 5. 身体质量指数

编写一个程序，计算并显示一个人的身体质量指数（BMI）。BMI 常用于判断久坐不动的人是否超重或体重过轻。一个人的 BMI 使用以下公式计算：

```
BMI = weight x 703 / height^2
```

其中 weight 以磅为单位，height 以英寸为单位。程序应显示消息，指示该人的体重是否理想、体重过轻还是超重。如果久坐不动的人的 BMI 在 18.5 到 25 之间，则其体重被认为是理想的。如果 BMI 小于 18.5，则该人被认为体重过轻。如果 BMI 值大于 25，则该人被认为超重。

### 6. 质量和重量

科学家用千克测量物体的质量，用牛顿测量其重量。如果知道物体的质量，可以使用以下公式计算其重量（牛顿）：

```
Weight = mass x 9.8
```

编写一个程序，提示用户输入物体的质量，然后计算并显示其重量。如果物体重量超过 1,000 牛顿，显示消息指示其太重。如果物体重量小于 10 牛顿，显示消息指示该物体太轻。

### 7. 时间计算器

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_260_0.png)

编写一个程序，提示用户输入秒数。

- 1 分钟有 60 秒。如果用户输入的秒数大于或等于 60，程序应显示该秒数包含多少分钟。
- 1 小时有 3,600 秒。如果用户输入的秒数大于或等于 3,600，程序应显示该秒数包含多少小时。
- 1 天有 86,400 秒。如果用户输入的秒数大于或等于 86,400，程序应显示该秒数包含多少天。

### 8. 排序后的姓名

编写一个程序，提示用户输入三个姓名，然后按字母顺序显示这些姓名。假设没有相同的姓名。例如，如果用户输入了“Charlie”、“Leslie”和“Andy”，程序将显示：

```
Andy
Charlie
Leslie
```

### 9. 数学家教

这是第 3 章编程挑战 15 的修改版。编写一个可用作年轻学生数学家教的程序。程序应显示两个随机数字，用于相加，例如：

```
247
+ 129
```

程序应等待学生输入答案。如果答案正确，应打印祝贺消息。如果答案错误，应打印显示正确答案的消息。

### 10. 软件销售

一家软件公司销售一份零售价为 99 美元的软件包。数量折扣根据以下表格给出。

| 数量 | 折扣 |
|---|---|
| 10–19 | 20% |
| 20–49 | 30% |
| 50–99 | 40% |
| 100 或更多 | 50% |

编写一个程序，询问售出的单位数量并计算购买的总成本。

*输入验证：确保单位数量大于 0。*

### 11. 读书俱乐部积分

Serendipity Booksellers 有一个读书俱乐部，根据客户每月购买的书籍数量向其授予积分。积分授予方式如下：

- 如果客户购买 0 本书，他或她获得 0 积分。
- 如果客户购买 1 本书，他或她获得 5 积分。
- 如果客户购买 2 本书，他或她获得 15 积分。
- 如果客户购买 3 本书，他或她获得 30 积分。
- 如果客户购买 4 本或更多书，他或她获得 60 积分。

编写一个程序，提示用户输入他或她本月购买的书籍数量，然后显示授予的积分数量。

### 12. 银行费用

一家银行每月收取 10 美元，外加商业支票账户的以下支票费用：

- 少于 20 张支票，每张 0.10 美元
- 20–39 张支票，每张 0.08 美元
- 40–59 张支票，每张 0.06 美元
- 60 张或更多支票，每张 0.04 美元

如果账户余额低于 400 美元（在应用任何支票费用之前），银行还会额外收取 15 美元。编写一个程序，询问期初余额和签写的支票数量。计算并显示当月的银行服务费。

*输入验证：不接受签写支票数量为负值。如果期初余额为负值，显示紧急消息指示账户透支。*

### 13. 运费

Fast Freight Shipping Company 收取以下费率：

| 包裹重量（千克） | 每运输 500 英里的费率 |
|---|---|
| 2 千克或以下 | $1.10 |
| 超过 2 千克但不超过 6 千克 | $2.20 |
| 超过 6 千克但不超过 10 千克 | $3.70 |
| 超过 10 千克但不超过 20 千克 | $4.80 |

编写一个程序，询问包裹重量和运输距离，然后显示费用。

*输入验证：不接受包裹重量为 0 或以下的值。不接受超过 20 千克的重量（这是公司可运输的最大重量）。不接受少于 10 英里或超过 3,000 英里的距离。这些是公司的最小和最大运输距离。*

