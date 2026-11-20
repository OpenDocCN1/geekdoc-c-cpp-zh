

## 22. 假设 `score` 是一个 `int` 变量。考虑以下 `if` 语句：(3)

i. `if (score == 70)`
   `cout << "Grade is C." << endl;`

ii. `if (score < 70)`
    `cout << "Grade is C." << endl;`

回答以下问题：

- a. 如果 `score` 的值为 70，(i) 和 (ii) 的输出是什么？`if` 语句执行后 `score` 的值是多少？
- b. 如果 `score` 的值为 80，(i) 和 (ii) 的输出是什么？`if` 语句执行后 `score` 的值是多少？

## 23. 使用条件运算符重写以下表达式。（假设所有变量均已正确声明。）(9)

- a. `if (x > y)`
   `z = x - y;`
   `else`
   `z = y - x;`

- b. `if (hours >= 40.0)`
   `wages = 40 * 7.50 + 1.5 * 7.5 * (hours - 40);`
   `else`
   `wages = hours * 7.50;`

- c. `if (score >= 60)`
   `str = "Pass";`
   `else`
   `str = "Fail";`

## 24. 使用 `if...else` 语句重写以下表达式。（假设所有变量均已正确声明。）(9)

- a. `(x < 5) ? y = 10 : y = 20;`

- b. `(fuel >= 10) ? drive = 150 : drive = 30;`

- c. `(booksBought >= 3) ? discount = 0.15 : discount = 0.0;`

## 25. 假设你有以下条件表达式。（假设所有变量均已正确声明。）(9)

`(0 < backyard && backyard < 5000) ? fertilizingCharges = 40.00`
`: fertilizingCharges = 40.00 + (backyard - 5000) * 0.01;`

- a. 如果 `backyard` 的值为 3000，`fertilizingCharges` 的值是多少？
- b. 如果 `backyard` 的值为 5000，`fertilizingCharges` 的值是多少？
- c. 如果 `backyard` 的值为 6500，`fertilizingCharges` 的值是多少？

## 26. 判断以下 `switch` 语句是否有效。如果无效，请说明原因。假设 `n` 和 `digit` 是 `int` 变量。(11)

```cpp
switch (n <= 2)
{
    case 0:
        cout << "Draw." << endl;
        break;
    case 1:
        cout << "Win." << endl;
        break;
    case 2:
        cout << "Lose." << endl;
        break;
}
```

```cpp
switch (digit / 4)
{
    case 0:
    case 1:
        cout << "low." << endl;
        break;
    case 2:
    case 2:
        cout << "middle." << endl;
        break;
    case 3:
        cout << "high." << endl;
}
```

```cpp
switch (n % 6)
{
    case 1:
    case 2:
    case 3:
    case 4:
    case 5:
        cout << n;
        break;
    case 6:
        cout << endl;
        break;
}
```

```cpp
switch (n % 10)
{
    case 2:
    case 4:
    case 6:
    case 8:
        cout << "Even";
        break;
    case 1:
    case 3:
    case 5:
    case 7:
        cout << "Odd";
        break;
}
```

## 27. 假设 `score` 是一个 `int` 变量。考虑以下 C++ 代码：(3, 11)

```cpp
int score;
cin >> score;
switch (score % 7)
{
    case 0:
        score = score / 2 - 1;
        break;
    case 1: case 3:
        score = 3 * score + 1;
        break;
    case 2:
    case 4:
    case 5:
        ++score;
        break;
    case 6:
        score = score % 3;
        break;
    default:
        score = score / 2;
}
cout << score << endl;
```

- a. 如果输入是 12，输出是什么？
- b. 如果输入是 4，输出是什么？
- c. 如果输入是 3，输出是什么？
- d. 如果输入是 25，输出是什么？

## 28. 假设 `beta` 是一个 `int` 变量。考虑以下 C++ 代码：(11)

```cpp
cin >> beta;
switch (beta % 8)
{
    case 0:
    case 1:
        beta = beta + beta;
        break;
    case 2:
        beta--;
        break;
    case 3:
    case 7:
        beta = static_cast<int>(sqrt(beta * 1.0));
        beta = beta / 3;
        break;
    case 4:
        beta = beta * beta;
    case 5:
    case 6:
        beta = 11 - beta;
        break;
    default:
        beta = -5;
}
cout << beta << endl;
```

- a. 如果输入是 3，输出是什么？
- b. 如果输入是 12，输出是什么？
- c. 如果输入是 15，输出是什么？
- d. 如果输入是 28，输出是什么？

## 29. 假设 `num` 是一个 `int` 变量。考虑以下 C++ 代码：(3, 11)

```cpp
cin >> num;
if (num > 0)
    switch (num)
    {
    case 0:
        num = static_cast<int>(pow(num, 3.0));
        break;
    case 2:
        num = ++num;
        break;
    case 4:
        num = num - 4;
        break;
    case 5:
        num = num * 4;
    case 6:
        num = num / 6;
        break;
    case 10:
        num--;
        break;
    default:
        num = -20;
    }
else
    num = num + 10;
cout << num << endl;
```

- a. 如果输入是 5，输出是什么？
- b. 如果输入是 26，输出是什么？
- c. 如果输入是 2，输出是什么？
- d. 如果输入是 -5，输出是什么？

## 30. 在以下代码中，纠正任何会阻止程序编译或运行的错误：(3, 11)

```cpp
#include <iostream>

int main()
{
    int num1, num2;
    bool found;

    cout << "Enter two integers: ";
    cin >> num1 >> num2;
    cout << endl;

    if ((num1 >= num2) && num2 > 0)
    switch (num1 % num2)
    {
    case 1:
        found = (num1 / num2) >= 6;
        break;
    case 2: case 3:
        num1 = num2 / 2;
        break;
    default:
        num2 = num1 * num2;
    }

    else
    {
        found = (2 * num2 < num1);
        if (found)
        {
            cin >> num2;
            num1 = num2 - num1;
        }
        temp = (num1 + num2) / 10;
        if (num2)
        {
            num1 = num2;
            num2 = temp;
        }
    }

    cout << num1 << " " << num2 << endl;
}
```

- a. 如果输入是 10 8，输出是什么？
- b. 如果输入是 4 9，输出是什么？

## 31. 以下程序包含错误。纠正它们，使程序能够运行并输出 w = 21：(3, 11)

```cpp
#include <iostream>

using namespace std;

const int SECRET = 5;

int main()
{
    int x, y, w, z;
    z = 9;

    if (z > 10)
        x = 12; y = 5; w = x + y + SECRET;
    else
        x = 12; y = 4; w = x + y + SECRET;

    cout << "w = " << w << endl;
}
```

## 32. 编写以下程序中缺失的语句，使其提示用户输入两个数字。如果其中一个数字是 0 或负数，程序输出两个数字都必须为正数。如果两个数字相等，输出两数之和；如果第一个数字小于或等于 2 且两个数字不相等，输出第二个数字的第一个数字次幂；否则，输出两数之积。(3)

```cpp
#include <iostream>
// Include additional header files, if necessary
using namespace std;

int main()
{
    double firstNum, secondNum;

    cout << "Enter two nonzero numbers: ";
    cin >> firstNum >> secondNum;
    cout << endl;

    // Missing statements

    return 0;
}
```

## 33. 假设 `classStanding` 是一个 `char` 变量，`gpa` 和 `dues` 是 `double` 变量。编写一个 `switch` 表达式来分配 `dues`，规则如下：如果 `classStanding` 是 'f'，则 `dues` 为 $150.00；如果 `classStanding` 是 's'（如果 `gpa` 至少为 3.75，则 `dues` 为 $75.00；否则 `dues` 为 120.00）；如果 `classStanding` 是 'j'（如果 `gpa` 至少为 3.75，则 `dues` 为 $50.00；否则 `dues` 为 $100.00）；如果 `classStanding` 是 'n'（如果 `gpa` 至少为 3.75，则 `dues` 为 $25.00；否则 `dues` 为 $75.00）。（注意，代码 'f' 代表一年级学生，代码 's' 代表二年级学生，代码 'j' 代表大三学生，代码 'n' 代表大四学生。）(3)

假设 `billingAmount` 是一个 `double` 变量，表示你需要支付给百货商店的金额。如果你支付全额，则可获得 $10.00 或 `billingAmount` 的 1%（以较小者为准）作为下一张账单的信用额度；如果你支付至少 `billingAmount` 的 50%，则罚金为余额的 5%；如果你支付至少 `billingAmount` 的 20% 且少于 `billingAmount` 的 50%，则罚金为余额的 10%；否则，罚金为余额的 20%。设计一个算法，提示用户输入账单金额和期望支付金额。然后算法计算并输出信用额度或剩余余额。如果未全额支付，算法还应输出罚金金额。(3)

## 编程练习

- 编写一个程序，提示用户输入一个数字。程序应输出该数字以及一条消息，说明该数字是正数、负数还是零。

- 编写一个程序，提示用户输入三个数字。程序应按升序输出这些数字。

- 编写一个程序，提示用户输入 0 到 35 之间的整数。如果数字小于或等于 9，程序应输出该数字；否则，10 输出 A，11 输出 B，12 输出 C …… 35 输出 Z。（提示：对于 >= 10 的数字，使用强制转换运算符 `static_cast<char>`。）

- 以下程序中的语句顺序不正确。重新排列这些语句，使其提示用户输入形状类型（矩形、圆形或圆柱）以及形状的相应尺寸。然后程序输出关于形状的以下信息：对于矩形，输出面积和周长；对于圆形，输出面积和周长；对于圆柱，输出体积和表面积。重新排列语句后，程序应正确缩进。

```cpp
using namespace std;
#include <iostream>
int main()
{
    string shape;
    double height;
    #include <string>
    cout << "Enter the shape type: (rectangle, circle, cylinder) ";
    cin >> shape;
    cout << endl;
```

