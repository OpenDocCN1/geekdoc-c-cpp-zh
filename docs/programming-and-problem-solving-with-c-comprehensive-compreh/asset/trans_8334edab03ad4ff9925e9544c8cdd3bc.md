

if (fabs(float1 - 3.14) < 0.0000001)
{
    cout << "The area of the circle of radius 6.0 "
         << "is approximately:" << endl;
    cout << 6.0 * 6.0 * float1;
}

## 13. 为什么下面的 if 语句无论 someInt 的值如何，总是输出 "false"?

```
someInt?
if (someInt = 0)
    cout << "true";
else
    cout << "false";
```

## 14. 当 score 的值为 85 时，以下代码段输出什么?

```
if (score < 50)
    cout << "Failing";
else if (score < 60)
    cout << "Below average";
else if (score < 70)
    cout << "Average";
else if (score < 80)
    cout << "Above average";
else if (score < 90)
    cout << "Very good";
else cout << "Excellent";
```

## 15. 当 score 的值为 85 时，以下代码段输出什么?

```
if (score < 50)
    cout << "Failing";
if (score < 60)
    cout << "Below average";
if (score < 70)
    cout << "Average";
if (score < 80)
    cout << "Above average";
if (score < 90)
    cout << "Very good";
if (score < 100)
    cout << "Excellent";
```

## 16. 如何修复带有悬挂 else 的嵌套 if 语句?

## 17. 如果你希望当文件 inData 处于 fail 状态时执行 if 语句的 then 子句，应该在 if 语句中如何编写布尔表达式?

## 18. 我们嵌套 if 语句的深度有限制吗?

## 编程热身练习

- 1. 编写一个布尔表达式，当布尔变量 moon 的值为 "blue" 或 "Blue" 时为真。

- 2. 编写一个布尔表达式，当 inFile1 和 inFile2 都处于 fail 状态时为真。

- 3. 编写一个分支语句，如果名为 inFile 的文件不处于 fail 状态，则从该文件读入一个名为 someString 的字符串变量。

- 4. 编写一个分支语句，用于测试一个日期是否在另一个日期之前。日期存储为表示月、日、年的整数。两个日期的变量分别名为 month1、day1、year1、month2、day2 和 year2。该语句应根据测试结果输出适当的消息。例如：12/21/01 在 1/27/05 之前，或 7/14/04 不在 7/14/04 之前。

- 5. 修改你为练习 4 编写的分支语句，使得当第一个日期不在第二个日期之前时，除了打印消息外，还将第一个日期设置为等于第二个日期。

- 6. 编写一个布尔表达式，当布尔变量 bool1 或 bool2 中任一为真时为真，但当两者都为真或两者都为假时为假。

- 7. 编写一个分支语句，用于测试 score 是否在 0 到 100 的范围内，如果不在该范围内，则输出错误消息。

- 8. 修改你为练习 7 编写的分支语句，使得当 score 在正确范围内时，将 score 加到名为 scoreTotal 的累计总变量中，并使名为 scoreCount 的计数器递增。

- 9. 编写一个代码段，从两个文件 infile1 和 infile2 中各读取一个 int 值。如果两个文件都不处于 fail 状态，则程序将两者中较小的值写入名为 outfile 的文件，并从具有较小值的文件中读取另一个值。如果其中一个文件处于 fail 状态，则将不处于 fail 状态的文件中的值写入 outfile。如果两个文件都处于 fail 状态，则向 cout 输出错误消息。int 值可以输入到变量 value1 和 value2 中。

- 10. 将以下一系列 If-Then 语句更改为嵌套 If-Else-If 结构。

```
if (score > 100)
    cout << "Duffer.";
if (score >= 100 && score > 80)
    cout << "Weekend regular.";
if (score >= 80 && score > 72)
    cout << "Competitive player.";
if (score >= 72 && score > 68)
    cout << "Turn pro!";
if (score >= 68)
    cout << "Time to go on tour!";
```

- 11. 编写一个 If 结构，输出三个值 count1、count2 和 count3 中的最小值。如果多个变量具有相同的最小值，则输出该值的次数等于它在这些变量中出现的次数。

- 12. 以下程序段本不应打印任何内容，但它却输出了第一条错误消息 "Error in maximum: 100"。哪里出了问题，你将如何纠正？为什么代码不输出两条错误消息?

```
maximum = 75;
minimum = 25;
if (maximum = 100)
    cout << "Error in maximum: " << maximum << endl;
if (minimum = 0)
    cout << "Error in minimum: " << minimum << endl;
```

- 13. 编写一个 If 语句，仅在变量 area 的值为非负时才对其开平方根。否则，该语句应将 area 设置为其绝对值，然后对新值开平方根。结果应赋给变量 root。

- 14. 为以下分支结构编写测试计划。

```
cout << "The water is a ";
if (temp >= 212)
    cout << "gas.";
else if (temp > 32)
    cout << "liquid";
else
    cout << "solid.";
```

- 15. 为以下分支结构编写测试计划。（注意，此处给出的闰年测试不包括世纪年的特殊规则。）

```
if (month == 2 && day > 28)
    if (year%4 == 0)
        cout << "Date error. Not a leap year."
    else
        if (day > 29)
            cout << "Date error. Improper day for February."
```

## 编程问题

- 1. 编写一个 C++ 程序，根据学生的得分和总分计算其作业的百分比成绩。最终得分应使用 <cmath> 头文件中的 ceil 函数向上取整到最近的整数值。你还应显示最多 5 位小数的浮点结果。程序的输入必须来自一个文件，该文件包含一行，其中得分和总分由空格分隔。此外，如果成绩大于 90，则在控制台打印 “Excellent”；如果成绩大于 80，则打印 “Well Done”；如果成绩大于 70，则打印 “Good”；如果成绩大于或等于 60，则打印 “Need Improvement”；如果成绩小于 50，则打印 “Fail”。

- 2. ROT13（旋转 13 位）是一种简单的字母替换密码，是古罗马开发且尤利乌斯·凯撒在私人通信中使用的凯撒密码的一个实例。ROT13 用字母表中后面 13 个字母的字母替换一个字母。下表演示了 ROT13 的转换：

| A | ~ | N |
|---|---|---|
| B | ~ | O |
| C | ~ | P |
| D | ~ | Q |
| E | ~ | R |
| F | ~ | S |
| G | ~ | T |
| H | ~ | U |
| I | ~ | V |
| J | ~ | W |
| K | ~ | X |
| L | ~ | Y |
| M | ~ | Z |

因此，使用 ROT13 对单词 JULIUS 进行转换将得到 WHYVHF。编写一个 C++ 程序，输入一个字母并使用上述 ROT13 编码方案输出相应的字母。你的输出应类似于 G → T。

- 3. 使用功能分解编写一个 C++ 程序，输入一个字母并输出相应的国际民航组织字母表单词（这些是飞行员在需要通过嘈杂无线电频道拼写单词时使用的单词）。字母表如下：

| Letter | Word |
| :--- | :--- |
| A | Alpha |
| B | Bravo |
| C | Charlie |
| D | Delta |
| E | Echo |
| F | Foxtrot |
| G | Golf |
| H | Hotel |
| I | India |
| J | Juliet |
| K | Kilo |
| L | Lima |
| M | Mike |
| N | November |
| O | Oscar |
| P | Papa |
| Q | Quebec |
| R | Romeo |
| S | Sierra |
| T | Tango |
| U | Uniform |
| V | Victor |
| W | Whiskey |
| X | X-ray |
| Y | Yankee |
| Z | Zulu |

请务必在代码中使用正确的格式和适当的注释。向用户提供适当的提示。输出应清晰标记并格式整齐。

- 4. 使用功能分解编写一个 C++ 程序，提示用户输入其体重和行星名称。程序随后输出用户在该行星上的体重。下表给出了每个行星必须乘以的系数。如果用户没有输入正确的行星名称，程序应输出错误消息。提示和错误消息应明确告知用户如何输入行星名称。请务必在代码中使用正确的格式和适当的注释。输出应清晰标记并格式整齐。

| Planet | Factor |
|--------|--------|
| Mercury | 0.4155 |
| Venus | 0.8975 |
| Earth | 1.0 |
| Moon | 0.166 |
| Mars | 0.3507 |
| Jupiter | 2.5374 |
| Saturn | 1.0677 |
| Uranus | 0.8947 |
| Neptune | 1.1794 |
| Pluto | 0.0899 |

- 5. 使用功能分解编写一个 C++ 程序，输入 1 到 12 范围内的数字，并输出相应的月份，其中 1 为一月，以此类推。如果输入的数字不在所需范围内，程序应输出错误消息。提示和错误消息应明确告知用户如何输入月份数字。请务必在代码中使用正确的格式和适当的注释。输出应清晰标记并格式整齐。

- 6. 使用功能分解编写一个 C++ 程序，输入 0 到 6 范围内的一个数字和 1 到 366 范围内的第二个数字。第一个数字表示年份开始的星期几，其中 0 为星期日，以此类推。第二个数字表示一年中的第几天。程序随后输出相应的星期几的名称。

