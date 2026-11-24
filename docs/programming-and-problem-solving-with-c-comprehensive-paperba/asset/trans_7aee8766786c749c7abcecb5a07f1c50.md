

```
case 'O': cout << "Oak";
case 'M': cout << "Maple";
default: cout << "Error";
}
```

12. 如果 month 包含 8，以下代码段输出什么？

```
switch (month)
{
case 1: cout << "January"; break;
case 2: cout << "February"; break;
case 3: cout << "March"; break;
case 4: cout << "April"; break;
case 5: cout << "May"; break;
case 6: cout << "June"; break;
case 7: cout << "July"; break;
case 8: cout << "August"; break;
case 9: cout << "September"; break;
case 10: cout << "October"; break;
case 11: cout << "November"; break;
case 12: cout << "December"; break;
default: cout << "Error";
}
```

13. 以下代码段输出什么？

```
outCount = -1;
do
{
inCount = 3;
do
{
cout << outCount + inCount << endl;
inCount--;
} while (inCount > 0);
outCount++;
} while (outCount < 2);
```

14. 以下代码段输出什么？

```
for (int outCount = -1; outCount < 2; outCount++)
for (int inCount = 3; inCount > 0; inCount--)
cout << outCount + inCount << endl;
```

15. 使用 While 循环重写练习 14 中的代码段。

16. 以下代码段打印什么？

```
for (int count = 1; count <= 4; count++)
switch (count)
{
case 4: cout << " cow"; break;
case 2: cout << " now"; break;
case 1: cout << "How"; break;
case 3: cout << " brown"; break;
}
```

17. 编写一条简单语句，使其对 cout 的效果与练习 16 中的代码段相同。

18. 以下代码段（编写风格不佳）输出什么？

```
count = 1;
for ( ; ; count++)
    if (count < 3)
        cout << count;
    else
        break;
```

19. 赋值表达式与赋值语句的区别在于分号。正确还是错误？

20. `sizeof` 运算符可用于确定机器的 `int` 类型是 32 位还是 64 位长。正确还是错误？

21. C++ 运算符的哪一组具有最低的优先级？

22. 编写 count++ 与 ++count 的效果有什么不同？

23. 在什么情况下需要使用前缀表示法进行强制类型转换，而不是函数表示法？

## 编程热身练习

- 1. 编写一个 Switch 语句，根据 day 中的 int 值（范围为 0 到 6，0 表示星期日）向 cout 输出星期几。

- 2. 扩展练习 1 中的 Switch 语句，使其在 day 的值不在 0 到 6 范围内时输出 "Error"。

- 3. 编写一个 For 循环，输出一周的每一天，每天占一行，从星期六开始倒序到星期日。

- 4. 修改练习 3 中的 For 循环，使其按正序输出一周的每一天，从星期三开始，经过星期二结束。

- 5. 编写一个 Do-While 循环，提示并输入用户输入的 "Y" 或 "N"。如果用户未输入正确值，循环输出错误消息，然后重复请求用户输入该值。

- 6. 编写一个代码段，从 1 开始累加正整数，直到总和等于或超过从键盘读取的值，然后打印加到总和中的最后一个整数。使用 Do-While 循环进行求和。

- 7. 编写一个嵌套 For 循环，打印 1 到 10 整数的乘法表。

- 8. 编写一个嵌套 For 循环，打印一个填充的直角星形三角形，第一行一颗星，下一行两颗，依此类推，直到第十行有十颗星。

- 9. 使用 Do-While 循环重写练习 8 中的嵌套循环。

- 10. 使用 While 循环重写练习 8 中的嵌套循环。

- 11. 编写一个代码段，使用 For 循环，打印一个空心星形矩形，其宽度和高度由从键盘读取的两个值指定。矩形的顶部和底部是一整行星号，顶部和底部之间的每一行由一个星号、然后 width - 2 个空格、以及另一个星号组成。

- 12. 编写一个嵌套 For 循环，输出从 3:15 到 7:30 期间的小时和分钟。

- 13. 扩展练习 12 中的循环，同时输出秒。

- 14. 练习 12 和 13 中的循环输出多少行？

- 15. 编写执行以下操作的赋值表达式语句：
a. 向变量 days 加 7
b. 将变量 radius 中的值乘以 6.2831853
c. 从变量 workhours 减去 40
d. 用变量 average 除以变量 count

- 16. 编写一个表达式，其结果为 long 类型值的位数。

- 17. 使用 C++ 优先级规则，从以下表达式中删除任何不必要的括号：
a. ((a + b) + (c + d))
b. ((a + b) / (c / d))
c. ((a + b) + ((c / (d + e)) + f))
d. (((a + b) / (c + d)) * (e + f))
e. (((-a + b) <= (c - d)) && ((a + b) >= (c - d)))

## 编程问题

- 1. 第 5 章的编程问题 3 要求你编写一个程序，输入一个字母并输出国际民用航空组织字母表中的对应单词。扩展该程序，使其输入一个字符串并输出拼写该字符串所使用的一系列 ICAO 单词。例如：

```
Enter string: program
Phonetic version is: Papa Romeo Oscar Golf Romeo Alpha Mike
```

编写该程序，使其使用 Switch 语句而不是 If 结构来确定指定字母对应的单词。为方便参考，ICAO 字母表再次列出如下：

- A Alpha
- B Bravo
- C Charlie
- D Delta
- E Echo
- F Foxtrot
- G Golf
- H Hotel
- I India
- J Juliet
- K Kilo
- L Lima
- M Mike
- N November
- O Oscar
- P Papa
- Q Quebec
- R Romeo
- S Sierra
- T Tango
- U Uniform
- V Victor
- W Whiskey
- X X-ray
- Y Yankee
- Z Zulu

请确保在代码中使用正确的格式和适当的注释。向用户提供适当的提示。输出应清晰标记且格式整齐。

- 2. 第 5 章的编程问题 4 要求你编写一个 C++ 程序，询问用户体重和行星名称。程序随后应输出用户在该行星上的体重。重写该程序，使计算体重时所用系数的选择使用 Switch 语句而不是 If 语句。

为方便参考，原问题的信息再次列出如下。下表给出了每个行星必须乘以的系数。如果用户没有输入正确的行星名称，程序应输出错误消息。提示和错误消息应使用户清楚如何输入行星名称。请确保在代码中使用正确的格式和适当的注释。输出应清晰标记且格式整齐。

| 产品 | 系数 |
| --- | --- |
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

- 3. 你正在为一家有外勤销售人员的公司工作。销售人员将销售情况电话告知订单处理台，所有销售都录入到一个文件中。每笔销售记录为文件 sales.dat 中的一行，包含销售人员 ID 号、物品号和数量，三项均以空格分隔。共有 10 名销售人员，ID 为 1 到 10。公司销售八种不同产品，ID 为 7 到 14（一些旧产品已停产）。产品单价如下：

| 产品编号 | 单价 |
| --- | --- |
| 7 | 345.00 |
| 8 | 853.00 |
| 9 | 471.00 |
| 10 | 933.00 |
| 11 | 721.00 |
| 12 | 663.00 |
| 13 | 507.00 |
| 14 | 259.00 |

你被要求编写一个程序，读取销售文件，并为每个销售人员生成一个仅包含其个人销售的单独文件。销售文件中的每一行都复制到相应的销售人员文件（salespers1.dat 到 salespers10.dat），省略销售人员 ID。销售总额（数量乘以单价）附加到记录中。处理结束时，应向 cout 输出每个销售人员的总销售额，并附带信息性标签。使用功能分解来设计程序。确保程序处理无效 ID 号。如果销售人员 ID 无效，将错误消息写入 cout。如果产品号无效，将错误消息写入销售人员的文件，并且不计算该笔销售的总额。此应用程序应有大量机会使用 Switch 语句和带返回值的函数。

- 4. 编写一个猜数字游戏，计算机在 0 到 100 的范围内选择一个随机数，用户最多有 20 次机会猜中它。每局游戏结束时，应告知用户是赢还是输，然后询问是否想再玩一次。当用户退出时，程序应输出总赢局数和总输局数。为了使游戏更有趣，程序应更改针对获胜、失败和询问再玩一次而输出的消息措辞。为每种情况创建多达 10 条不同的消息，并使用随机数在其中进行选择。有关 C++ 随机数生成器函数的信息，请参见附录 C.7。此应用程序应为你提供使用 Do-While 语句和 Switch 语句的良好机会。使用功能分解来解决问题，使用良好的风格和文档注释编写 C++ 代码，并享受构思会让用户惊讶的消息的乐趣。

- 5. 编写功能分解和一个 C++ 程序，读取数字形式的时间并以英文打印。时间以小时和分钟输入，中间用空格分隔。小时采用 24 小时制指定（15 是下午 3 点），但输出应采用 12 小时 A.M./P.M. 形式。请注意，正午和午夜是特殊情况。以下是一些示例：

```
Enter time: 12 00
Noon

Enter time: 0 00
Midnight

Enter time: 6 44
Six forty four AM

Enter time: 18 11
Six eleven PM
```

使用良好的风格和文档注释编写 C++ 代码。此应用程序应为你提供大量使用 Switch 语句的机会。

