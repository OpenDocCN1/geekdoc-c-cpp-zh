

14. switch 语句后面的表达式必须具有整型值。

15. 如果缺少 ________ 语句，程序将“穿透”到下一个 case 部分。

16. 以下每条语句执行后，变量 c 中将存储什么值？
A) t = (12 > 1);
B) t = (2 < 0);
C) t = (5 == (3 * 2));
D) t = (5 == 5);

17. 编写一个 if 语句，当 y 等于 0 时将 100 赋值给 x。

18. 编写一个 if/else 语句，当 y 等于 10 时将 0 赋值给 x，否则将 1 赋值给 x。

19. 编写一个 if/else 语句，当 score 大于等于 90 时打印“优秀”，当 score 在 80 到 89 之间时打印“良好”，当 score 小于 80 时打印“再努力”。

20. 编写一个 if 语句，当标志变量 minimum 被设置时，将变量 hours 设置为 10。

21. 将以下条件表达式转换为 if/else 语句。
q = (x < y) ? a : b;

22. 将以下 if/else if 语句转换为 switch 语句：

```cpp
if (choice == 1)
{
    cout << "Enter a temperature in Celsius: ";
    cin >> celsius;
}
else if (choice == 2) // (choice == 3)
{
    cout << "Enter a temperature in Celsius: ";
    cin >> celsius;
}
else if (choice == 4)
{
    cout << "Enter a temperature in Celsius: ";
    cin >> celsius;
}
else
{
    cout << "Enter a temperature in Celsius: ";
    cin >> celsius;
}
```

23. 假设变量 x = 5、y = 6、z = 8。指出以下每个条件是真还是假：
A) (x == 5) || (y > 2)
B) (7 != x) && (x > 4)
C) (2 != y) && (z != 4)

24. 假设变量 x = 5、y = 6、z = 8。指出以下每个条件是真还是假：
A) (x > 0) || (x < 0)
B) (x > y) > y
C) (x - y) > x

## 算法工作台

25. 编写一条 C++ 语句，如果变量 grade 在 0 到 100 的范围内，则打印消息“数字有效。”

26. 编写一条 C++ 语句，如果变量 temperature 在 -50 到 150 的范围内，则打印消息“数字有效。”

27. 编写一条 C++ 语句，如果变量 hours 不在 0 到 80 的范围内，则打印消息“数字无效。”

28. 编写一条 C++ 语句，按字母顺序显示字符串 title1 和 title2。

29. 使用以下图表，编写一条 C++ 语句，根据 sales 的值将 .10、.15 或 .20 赋值给 commission。

| 销售额 | 佣金费率 |
| :--- | :--- |
| 不超过 $10,000 | 10% |
| $10,000 到 $15,000 | 15% |
| 超过 $15,000 | 20% |

30. 编写一条或多条 C++ 语句，根据此处描述的逻辑将正确值赋给 discount：

- 如果 dept 等于 5 且 price 大于等于 $100，则将 .20 赋给 discount。
- 如果 dept 是其他值且 price 大于等于 $100，则将 .15 赋给 discount。
- 如果 dept 等于 5 且 price 小于 $100，则将 .10 赋给 discount。
- 如果 dept 是其他值且 price 小于 $100，则将 .05 赋给 discount。

31. 以下语句应判断 x 是否不大于 20。它有什么问题？

```cpp
if (x >= 20)
```

32. 以下语句应判断 count 是否在 0 到 100 的范围内。它有什么问题？

if (count >= 0) count <= 100;

33. 以下语句应判断 count 是否不在 0 到 100 的范围内。它有什么问题？

if (count < 0 || count > 100);

34. 以下语句应判断 x 的值是否不是 1 或 2。它有什么问题？

if (x == 1 || x == 2)

## 查找错误

35. 以下每个程序段都有错误。尽可能多地找出错误。

```
A)
cout << "Enter your first test score and it will ";
cout << "average them.";
cin >> test1;
cin >> test2 >> test3;
double average = test1 + test2 + test3 / 3.0;
if (average = 100)
    cout << "Perfect";
else
    cout << "You did not get a perfect score.";
perfections:
cout << "That's a perfect score.";
cout << "You didn't get a perfect score.";
```

```
B)
double num1, num2, quotient;
cout << "Enter a number: ";
cin >> num1;
cout << "Enter another number: ";
cin >> num2;
if (num2 != 0)
    quotient = num1 / num2;
    cout << "Division by zero is not possible.";
    cout << "The quotient is ";
    cout << quotient << endl;
else
    cout << "Enter another number to divide into ";
quotient = num1 / num2;
```

```
cout << "The quotient of " << num1 << " and "
cout << num2 << " is " << quotient << endl;
cout << " divided by " << num << " is " << r
cout << quotient << endl;
```

```
case "C":
    // nested testscore
    cout << "Enter your test score and I will tell
    you your grade." << endl;
    cin >> testscore;
    // "the letter grade you earned: "
    if (testscore >= 90)
        cout << "Your grade is A." << endl;
    else if (testscore >= 80)
        cout << "Your grade is B." << endl;
    else if (testscore >= 70)
        cout << "Your grade is C." << endl;
    else if (testscore >= 60)
        cout << "Your grade is D." << endl;
    else
        cout << "Your grade is F." << endl;
    break;
```

```
double testscore;
cout << "Enter your test score and I will tell
you your grade." << endl;
cin >> testscore;
switch (testscore)
{
    case (testscore >= 90):
        cout << "Your grade is A." << endl;
        break;
    case (testscore >= 80):
        cout << "Your grade is B." << endl;
        break;
    case (testscore >= 70):
        cout << "Your grade is C." << endl;
        break;
    case (testscore >= 60):
        cout << "Your grade is D." << endl;
        break;
    case (testscore < 60):
        cout << "Your grade is F." << endl;
        break;
    default:
        cout << "This score isn't valid!" << endl;
}
```

## 软技能

程序员需要能够审视解决问题的替代方法以及实现解决方案的不同方式，权衡各自的优缺点。此外，他们需要能够向他人清晰阐述为何推荐或选择某个特定解决方案。请为课堂讨论以下内容做好准备：

36. 有时，switch 语句或 if/else if 语句都可以用于实现需要分支到不同程序代码块的逻辑。但两者不能互换。

A) 在什么情况下，if/else if 语句比 switch 语句更合适？

B) 在什么情况下，switch 语句比 if/else if 语句更合适？

C) 在什么情况下，嵌套 if/else 语句组比其他两种结构更合适？

尝试为每种情况至少想出一个示例，其中该方式是实现所需分支逻辑的最佳方法。

## 编程挑战

### 1. 最小值/最大值

编写一个程序，提示用户输入两个数字。程序应使用条件运算符来确定哪个数字较小，哪个数字较大。

### 2. 罗马数字转换器

编写一个程序，提示用户输入 1 到 10 范围内的数字。使用 switch 语句显示该数字的罗马数字版本。

输入验证：不接受小于 1 或大于 10 的数字。

### 3. 魔术日期

6 月 10 日 1960 年是一个特殊的日期，因为当我们按以下格式书写时，月份乘以日期等于年份。

6/10/60

编写一个程序，提示用户输入月份（数字形式）、日期和两位年份。程序应判断月份乘以日期是否等于年份。如果是，应显示一条消息，说明该日期是魔术日期。否则，应显示一条消息，说明该日期不是魔术日期。

### 4. 矩形面积

矩形的面积等于其长乘以宽。编写一个程序，询问两个矩形的长和宽。程序应告诉用户哪个矩形面积更大，或者面积是否相同。

### 5. 读书俱乐部积分

一个在线读书俱乐部根据客户每月购买的图书数量授予积分。积分授予规则如下：

| 购买图书数量 | 获得积分 |
|---|---|
| 0 | 0 |
| 1 | 5 |
| 2 | 15 |
| 3 | 30 |
| 4 或更多 | 60 |

编写一个程序，提示用户输入本月购买的图书数量，然后

