

```cpp
if (grade == 'A' || grade == 'B')
    cout << "Good Work";
else if (grade == 'C')
    cout << "Average Work";
else if (grade == 'D' || grade == 'F')
{
    cout << "Poor Work";
    numberInTrouble++;
}
else
    cout << grade << " is not a valid letter grade.";
```

这两个版本中有哪个更好？这个问题没有绝对的答案。对于这个特定示例，Switch 语句因其二维表格式的形式似乎更易于理解——但有些人可能会发现 If-Then-Else-If 版本更易于阅读。在实现多路分支结构时，我们的建议是同时编写 Switch 和 If-Then-Else-If 版本，然后比较两者的可读性。请记住，C++ 提供 Switch 语句是出于方便考虑。不要觉得有义务为每个多路分支都使用 Switch 语句。

```cpp
switch (grade)       // Wrong version
{
    case 'A' : cout << "Good Work";
    case 'B' : cout << "Average Work";
    case 'C' : cout << "Average Work";
    case 'D' : cout << "Poor Work";
               numberInTrouble++;
    case 'F' : cout << grade << " is not a valid letter grade.";
}
```

如果 grade 碰巧是 'H'，控制将分支到默认标签处的语句，输出为 H is not a valid letter grade。

不幸的是，只有这一个 case 分支能正确工作。如果 grade 是 'A'，输出结果如下：Good WorkAverage WorkPoor WorkA is not a valid letter grade。

请记住——在分支进入特定的 case 标签后，控制将顺序执行，直到遇到 Break 语句或 Switch 语句结束为止。在 case 分支中忘记编写 Break 语句是 C++ 程序中非常常见的错误来源。

在第 5 章第 210 页中，我们展示了一个程序清单，该程序根据温度和是否下雨打印消息。下面是使用 Switch 语句而非布尔赋值语句和 If 语句的同一程序。

```cpp
// Activity program
// This program outputs an appropriate activity
// for a given temperature
#include <iostream>
#include <string>
using namespace std;

int main()
{
    int temperature; // The outside temperature
    int raining;

    // Read and echo temperature
    cout << "Enter the outside temperature: " << endl;
    cin >> temperature;
    cout << "Enter 1 if it is raining and 0 if it is not. " << endl;
    cin >> raining;
    cout << "The current temperature is " << temperature;
    switch (raining)
    {
        case 0 : cout << " and it is not raining." << endl;
            if (temperature > 60)
            cout << " Go for a walk." << endl;
            else
            cout << " Read a good book." << endl;
            break;
        case 1 : cout << " and it is raining." << endl;
            if (temperature > 60)
            cout << " Go to a movie." << endl;
            else
            cout << " Read a good book." << endl;
            break;
    }
    return 0;
}
```

运行该程序四次后，产生了以下输出。你应该很容易相信，这个程序与另一个程序在功能上是等价的。

```
Enter the outside temperature:
65
Enter 1 if it is raining and 0 if it is not.
1
The current temperature is 65 and it is raining.
Go to a movie.

Enter the outside temperature:
65
Enter 1 if it is raining and 0 if it is not.
0
The current temperature is 65 and it is not raining.
Go for a walk.

Enter the outside temperature:
55
Enter 1 if it is raining and 0 if it is not.
0
The current temperature is 55 and it is not raining.
Read a good book.

Enter the outside temperature:
55
Enter 1 if it is raining and 0 if it is not.
1
The current temperature is 55 and it is raining.
Read a good book.
```

## 让我们来介绍 Grace Murray Hopper 上将

![](img/bd41361c8cd4e736eeb035c1237fbe0f_429_0.png)

从 1943 年直到 1992 年元旦去世，Grace Murray Hopper 上将一直深度参与计算领域。1991 年，她获得了国家技术奖，表彰她“在开发简化计算机技术并为大量用户敞开大门的计算机编程语言方面的开创性成就”。

Hopper 上将于 1906 年 12 月 9 日出生在纽约市，原名 Grace Brewster Murray。她就读于瓦萨学院，并获得耶鲁大学数学博士学位。接下来的十年里，她在瓦萨学院教授数学。

1943 年，Hopper 上将加入美国海军，被派往哈佛大学的军械局计算项目，担任 Mark I 的程序员。战后，她继续以教职人员身份留在哈佛大学，参与海军 Mark II 和 Mark III 计算机的工作。在那里期间，她喜欢讲述第一个计算机“虫”的发现故事——一只飞蛾被困在硬件中。1949 年，她加入 Eckert-Mauchly 计算机公司，参与 UNIVAC I 的工作。

Hopper 上将在 1952 年就拥有一个可用的编译器，而当时的普遍观点是计算机只能进行算术运算。尽管她不在设计计算机语言 COBOL 的委员会中，但她积极参与了 COBOL 的设计、实现和使用。COBOL（Common Business-Oriented Language，面向通用商业的语言）在 20 世纪 60 年代初开发，至今仍广泛用于商业数据处理。

Hopper 上将于 1966 年退役，但一年内又被召回，全职现役。她的任务是监督海军在编程语言保持统一性方面的工作。人们常说，就像 Hyman Rickover 上将是核海军之父一样，Rear Admiral Hopper 上将是海军计算机化数据自动化之母。她在海军数据自动化司令部服役，直到 1986 年以少将军衔再次退役。去世时，她是数字设备公司的高级顾问。

生前，Hopper 上将获得了 40 多所大学和学院授予的荣誉学位。她在特殊场合受到同行表彰，包括数据处理管理协会颁发的首届计算机科学年度人物奖，以及 ACM（计算机协会）计算机科学教育专业兴趣小组颁发的计算机科学教育贡献奖。

Hopper 上将喜爱年轻人，喜欢在大学校园里演讲。她经常分发彩色电线，称之为“纳秒”，因为这些电线被剪成大约一英尺长——即光在一纳秒（十亿分之一秒）内行进的距离。她对年轻人的建议是：“你管理事物；你领导人们。我们过分强调管理，却忘记了领导。”

当被问及她最为自豪的众多成就中哪一项时，她回答：“多年来我培养的所有年轻人。”

## 快速检查

![](img/bd41361c8cd4e736eeb035c1237fbe0f_430_0.png)

- 7.1.1 Switch 语句专门针对哪种类型的分支设计？(第 304 页)
- 7.1.2 **break** 语句有什么作用？(第 304 页)
- 7.1.3 Switch 语句中的表达式必须是什么类型？(第 304–305 页)
- 7.1.4 描述 Switch 语句遵循的控制流程。(第 305 页)
- 7.1.5 在将 If-Then-Else-If 多路分支结构转换为 Switch 语句时，Switch 的哪个部分对应最终的 Else 分支？(第 304–307 页)

## 7.2 Do-While 语句

Do-While 语句是一种循环控制结构，循环条件在循环末尾（底部）进行测试。这种格式保证循环体至少执行一次。以下是 Do-While 的语法模板：

```
do
    Statement
while ( Expression );
```

与 C++ 中的惯例一样，Statement 可以是单条语句或一个语句块。另外，请注意 Do-While 以分号结束。

下面的语句

```
do
{
Statement1;
Statement2;
:
StatementN;
} while ( Expression );
```

的意思是：“只要 Expression 在循环结束时仍为 **true** 值，就执行 **do** 和 **while** 之间的语句。”

让我们比较一下完成相同任务的 While 循环和 Do-While 循环：它们在数据文件中查找第一个句点。假设文件中至少有一个句点。

```
While Solution
dataFile >> inputChar;
while (inputChar != '.')
    dataFile >> inputChar;

Do-While Solution
do
    dataFile >> inputChar;
while (inputChar != '.');
```

