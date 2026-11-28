

## 程序 4-31（续）

## 带有用户输入（以粗体显示）的示例运行

```
I am a fortune teller. Look into my crystal screen
and enter 3 careers you would like to have. For example,

chef
astronaut
CIA agent

Then I will predict what you will be.
Career choice 1: radio announcer[Enter]
Career choice 2: sky diving instructor[Enter]
Career choice 3: circus clown[Enter]

You will be a radio announcer.
```

## 复习问题与练习

### 填空题与简答题

- 1. 使用大于、小于、大于等于、小于等于、等于或不等于运算符的表达式称为 ________ 表达式。
- 2. 如果关系表达式为 ________，其值为 0；如果为 ________，其值为 1。
- 3. if 语句将值为 0 的表达式视为 ________，将非零值的表达式视为 ________。
- 4. 要使 if 语句有条件地执行一组语句，这些语句必须用一组 ________ 括起来。
- 5. 在 if/else 语句中，如果表达式为 ________，if 部分执行其语句；如果表达式为 ________，else 部分执行其语句。
- 6. if/else if 语句中的尾随 else 与 switch 语句的 ________ 部分的目的相似。
- 7. 如果 && 逻辑运算符左侧的子表达式为 ________，则不检查右侧子表达式。
- 8. 如果 || 逻辑运算符左侧的子表达式为 ________，则不检查右侧子表达式。
- 9. ________ 逻辑运算符的优先级高于其他逻辑运算符。
- 10. 逻辑运算符的优先级 ________ 关系运算符。
- 11. ________ 逻辑运算符最适合用于测试一个数字以确定它是否在某个范围内。
- 12. ________ 逻辑运算符最适合用于测试一个数字以确定它是否在某个范围之外。
- 13. 具有 ________ 作用域的变量仅在程序执行包含变量定义的块时可见。

- 14. switch 语句测试的表达式必须具有 ______ 值。

- 15. 如果缺少 ______ 语句，程序将“穿透”到以下 case 部分。

- 16. 执行以下每条语句后，变量 t 中将存储什么值？

  - A) t = (12 > 1); ______
  - B) t = (2 < 0); ______
  - C) t = (5 == (3 * 2)); ______
  - D) t = (5 == 5); ______

- 17. 编写一个 if 语句，当 y 等于 0 时将 100 赋值给 x。

- 18. 编写一个 if/else 语句，当 y 等于 10 时将 0 赋值给 x。否则应将 1 赋值给 x。

- 19. 编写一个 if/else 语句，当 score 为 90 或更高时打印“Excellent”，当 score 在 80 到 89 之间时打印“Good”，当 score 小于 80 时打印“Try Harder”。

- 20. 编写一个 if 语句，当标志变量 minimum 设置为 true 时，将变量 hours 设置为 10。

- 21. 将以下条件表达式转换为 if/else 语句。

```
q = (x < y) ? (a + b) : (x * 2);
```

- 22. 将以下 if/else if 语句转换为 switch 语句：

```
if (choice == 1)
    cout << fixed << showpoint << setprecision(2);
else if ((choice == 2) || (choice == 3))
    cout << fixed << showpoint << setprecision(4);
else if (choice == 4)
    cout << fixed << showpoint << setprecision(6);
else
    cout << fixed << showpoint << setprecision(8);
```

- 23. 假设变量 x = 5, y = 6, z = 8。指出以下每个条件是真还是假：

  - A) (x == 5) || (y > 3)
  - B) (7 <= x) && (z > 4)
  - C) (2 != y) && (z != 4)

- 24. 假设变量 x = 5, y = 6, z = 8。指出以下每个条件是真还是假：

  - A) (x >= 0) || (x <= y)
  - B) (z - y) > y
  - C) !((z - y) > x)

### 算法工作台

- 25. 编写一条 C++ 语句，如果变量 grade 在 0 到 100 的范围内，则打印消息“The number is valid.”。

- 26. 编写一条 C++ 语句，如果变量 temperature 在 –50 到 150 的范围内，则打印消息“The number is valid.”。

- 27. 编写一条 C++ 语句，如果变量 hours 在 0 到 80 的范围之外，则打印消息“The number is not valid.”。

- 28. 编写一条 C++ 语句，按字母顺序显示字符串对象 book1 和 book2 中存储的标题。

- 29. 使用以下图表，编写一条 C++ 语句，根据 sales 中的值将 .10、.15 或 .20 赋值给 commission。

| 销售额 | 佣金率 |
|---|---|
| 高达 $10,000 | 10% |
| $10,000 到 $15,000 | 15% |
| 超过 $15,000 | 20% |

- 30. 编写一条或多条 C++ 语句，根据这里描述的逻辑为 discount 赋予正确的值：
- 如果 dept 等于 5 且 price 为 $100 或更多，则将 .20 赋值给 discount。
- 如果 dept 是其他任何值且 price 为 $100 或更多，则将 .15 赋值给 discount。
- 如果 dept 等于 5 且 price 小于 $100，则将 .10 赋值给 discount。
- 如果 dept 是其他任何值且 price 小于 $100，则将 .05 赋值给 discount。

- 31. 以下语句应确定 x 是否不大于 20。它有什么问题？
- if (!x > 20)

- 32. 以下语句应确定 count 是否在 0 到 100 的范围内。它有什么问题？
- if (count >= 0 || count <= 100)

- 33. 以下语句应确定 count 是否在 0 到 100 的范围之外。它有什么问题？
- if (count < 0 && count > 100)

- 34. 以下语句应确定 x 的值是否不是 1 或 2。它有什么问题？
- if (x != 1 || x != 2)

### 查找错误

- 35. 以下每个程序段都有错误。尽可能多地找出错误。

```
A) cout << "Enter your 3 test scores and I will ";
    << "average them.";
int score1, score2, score3;
cin >> score1 >> score2 >> score3;
double average = (score1 + score2 + score3) / 3.0;
if (average = 100);
    perfectScore = true; // Set the flag variable
cout << "Your average is " << average << endl;
bool perfectScore;
if (perfectScore)
    cout << "Congratulations!\n";
    cout << "That's a perfect score.\n";
    cout << "You deserve a pat on the back!\n";
```

```
B) double num1, num2, quotient;
cout << "Enter a number: ";
cin >> num1;
cout << "Enter another number: ";
cin >> num2;
if (num2 == 0)
    cout << "Division by zero is not possible.\n";
    cout << "Please run the program again ";
    cout << "and enter a number besides zero.\n";
else
    quotient = num1 / num2;
    cout << "The quotient of " << num1 <<
    cout << " divided by " << num2 << " is ";
    cout << quotient << endl;
```

```
C) int testScore;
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
else if (testScore <= 100)
    cout << "Your grade is A.\n";
```

```
D) double testScore;
cout << "Enter your test score and I will tell you\n";
cout << "the letter grade you earned: ";
cin >> testScore;
switch (testScore)
{ case (testScore < 60.0):
    cout << "Your grade is F.\n";
case (testScore < 70.0):
    cout << "Your grade is D.\n";
case (testScore < 80.0):
    cout << "Your grade is C.\n";
case (testScore < 90.0):
    cout << "Your grade is B.\n";
case (testScore <= 100.0):
    cout << "Your grade is A.\n";
default: cout << "That score isn't valid\n"; }
```

## 软技能

程序员需要能够审视解决问题的替代方法以及实现解决方案的不同方式，权衡每种方法的优缺点。此外，他们需要能够清晰地向他人阐述为何推荐或选择某个特定解决方案。请为上课做好准备，讨论以下内容：

- 36. 有时，switch 语句或 if/else if 语句都可以用于实现需要分支到不同程序代码块的逻辑。但两者不能互换。

  - A) 在什么情况下，if/else if 语句比 switch 语句更合适？

  - B) 在什么情况下，switch 语句比 if/else if 语句更合适？

  - C) 在什么情况下，嵌套 if/else 语句组比其他两种结构更合适？

尝试为每种情况想出至少一个示例，其中该方法是实现所需分支逻辑的最佳方式。

## 编程挑战

### 1. 最小值/最大值

编写一个程序，提示用户输入两个数字。程序应使用条件运算符确定哪个数字较小，哪个数字较大。

### 2. 罗马数字转换器

编写一个程序，提示用户输入 1 到 10 之间的数字。使用 switch 语句显示该数字的罗马数字版本。

*输入验证：决定程序应如何处理小于 1 或大于 10 的输入。*

### 3. 神奇日期

1960 年 6 月 10 日是一个特殊的日期，因为当我们按以下格式书写时，月份乘以日期等于年份。

```
6/10/60
```

编写一个程序，提示用户输入一个月份（数字形式）、一个日期和一个两位数的年份。程序应确定月份乘以日期是否等于年份。如果是，应显示一条消息，说明该日期是神奇的。否则，应显示一条消息，说明该日期不是神奇的。

*输入验证：考虑程序应接受的月份和日期的合法值。*

### 4. 矩形面积

矩形的面积是矩形的长乘以宽。编写一个程序，询问两个矩形的长和宽。程序应告诉用户哪个矩形的面积更大，或者面积是否相同。

