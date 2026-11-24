

```cpp
cout << "Go for a walk." << endl;
else
cout << "Read a good book." << endl;
cout <<
case 1 : cout << " and it is raining." << endl;
if (temperature > 60)
cout << "Go to a movie." << endl;
else
cout << "Read a good book." << endl;
break;
}
return 0;
}
```

当该程序运行四次时，它产生了以下输出。你很容易就能相信，这个程序在功能上与另一个程序等价。

![](img/072322c3be4443731901ac3fb2a79d1a_335_0.png)

## 让我们来介绍 Grace Murray Hopper 女将

![](img/072322c3be4443731901ac3fb2a79d1a_336_0.png)

从1943年直到1992年元旦去世，Grace Murray Hopper 女将始终深度参与计算领域。1991年，她获得国家技术奖，授奖词是“表彰她在开发计算机编程语言方面的开创性成就，这些成就简化了计算机技术，并为大量用户敞开了大门。”

Grace Hopper 女将于1906年12月9日出生在纽约市，原名 Grace Brewster Murray。她就读于瓦萨学院，并获得耶鲁大学数学博士学位。接下来的十年里，她在瓦萨学院任教数学。

1943年，Grace Hopper 女将加入美国海军，被派往哈佛大学的军械局计算项目，担任 Mark I 的程序员。战后，她继续留在哈佛担任教职，并继续从事海军 Mark I 和 Mark II 计算机的工作。在那里期间，她喜欢讲述第一个计算机“虫”的发现故事——一只飞蛾被困在硬件中。1949年，她加入 Eckert-Mauchly 计算机公司，参与 UNIVAC I 的工作。

Grace Hopper 女将在1952年就拥有一个可工作的编译器，而当时的普遍观点是计算机只能进行算术运算。虽然她不是设计计算机语言 COBOL 的委员会成员，但她积极参与其设计、实现和应用。COBOL（Common Business-Oriented Language，公共商业导向语言）开发于20世纪60年代初，至今仍广泛用于商业数据处理。

Grace Hopper 女将于1966年退役，但一年内又被召回，全职现役服役。她的任务是监督海军在编程语言统一性方面的努力。人们常说，正如 Hyman Rickover 女将是核海军之父，Rear Admiral Hopper 女将则是海军计算机化数据自动化之母。她在海军数据自动化司令部服役，直到1986年以准将军衔再次退役。去世时，她是数字设备公司的高级顾问。

生前，Grace Hopper 女将获得了40多所大学和学院的荣誉学位。她多次受到同行表彰，包括数据处理管理协会颁发的首届“计算机科学年度人物”奖，以及 ACM（计算机协会）计算机科学教育专业兴趣小组颁发的“计算机科学教育贡献奖”。

Grace Hopper 女将喜爱年轻人，喜欢在大学校园里演讲。她经常分发彩色电线，她称之为“纳秒”，因为这些电线被剪成大约一英尺长——即光在一纳秒（十亿分之一秒）内行进的距离。她对年轻人的建议是：“你管理事物；你领导人们。我们过分强调管理，却忘记了领导。”

当被问及她在众多成就中最为自豪的是哪一项时，她回答说：“多年来我培养的所有年轻人。”

- 7.1.1 Switch 语句专门针对哪种类型的分支设计？(第 304 页)
- 7.1.2 break 语句的作用是什么？(第 304 页)
- 7.1.3 Switch 语句中的表达式必须是什么类型？(第 304–305 页)
- 7.1.4 描述 Switch 语句遵循的控制流程。(第 305 页)
- 7.1.5 在将 If-Then-Else-if 多路分支结构转换为 Switch 语句时，Switch 的哪一部分对应最终的 Else 分支？(第 304–307 页)

## 7.2 Do-While 语句

Do-While 语句是一种循环控制结构，循环条件在循环的末尾（底部）进行测试。这种格式保证循环体至少执行一次。以下是 Do-While 的语法模板：

```
DoWhileStatement
do
    Statement
while ( Expression );
```

与 C++ 中的惯例一样，Statement 可以是单条语句或一个代码块。另外，请注意 Do-While 以分号结尾。下面的语句

```
do
{
    Statement1;
    Statement2;
    :
    StatementN;
} while ( Expression );
```

意思是“只要 Expression 在循环结束时仍为 true，就执行 `do` 和 `while` 之间的语句。”

让我们比较一下执行相同任务的 While 循环和 Do-While 循环：它们在数据文件中查找第一个句点。假设文件中至少有一个句点。

### While 解决方案

```
dataFile >> inputChar;
while (inputChar != '.')
    dataFile >> inputChar;
```

### Do-While 解决方案

```
do
    dataFile >> inputChar;
while (inputChar != '.');
```

While 解决方案需要预读，以便在进入循环前 `inputChar` 有一个值。Do-While 解决方案不需要这样做，因为循环内的输入语句在循环条件求值之前执行。

让我们看另一个例子。假设一个程序需要交互式地读取一个人的年龄。程序要求年龄必须为正数。以下循环确保在程序继续之前，输入值为正数。

### While 解决方案

```cpp
cout << "Enter your age: ";
cin >> age;
while (age < 0)
{
    cout << "Your age must be positive." << endl;
    cout << "Enter your age: ";
    cin >> age;
}
```

### Do-While 解决方案

```cpp
do
{
    cout << "Enter your age: ";
    cin >> age;
    if (age == 0)
        cout << "Your age must be positive." << endl;
} while (age == 0);
```

请注意，Do-While 解决方案不需要提示和输入步骤出现两次（一次在循环前，一次在循环内），但它确实会对输入值进行两次测试。

如果我们事先知道循环体应始终至少执行一次，也可以使用 Do-While 来实现计数器控制的循环。以下是两个从 1 累加到 n 的循环版本。

### While 解决方案

```cpp
sum = 0;
counter = 1;
while (counter <= n)
{
    sum = sum + counter;
    counter++;
}
```

### Do-While 解决方案

```cpp
sum = 0;
counter = 1;
do
{
    sum = sum + counter;
    counter++;
} while (counter < n);
```

如果 n 是正数，这两个版本是等价的。但如果 n 是 0 或负数，两个循环的结果不同。在 While 版本中，sum 的最终值为 0，因为循环体从未被进入。在 Do-While 版本中，sum 的最终值为 1，因为循环体执行了一次，之后才进行循环测试。

由于 While 语句在执行循环体之前测试条件，因此称为前测试循环。Do-While 语句则相反，因此称为后测试循环。图 7.1 比较了 While 和 Do-While 循环的控制流。

![](img/072322c3be4443731901ac3fb2a79d1a_339_0.png)

### 图 7.1 While 和 Do-While 循环

在介绍一些其他循环结构后，我们将提供关于何时使用每种循环类型的指导。

以下是一个将活动消息代码封装在 Do-While 语句中的程序：

```cpp
// ****************
// Activity program
// This program outputs an appropriate activity
// for a given temperature.
// ****************
#include <iostream>
#include <string>
using namespace std;

int main()
{
   int temperature; // The outside temperature
   int raining;
   char signal; // Repeat while signal is 'c'
   do
   {
      // Read and echo temperature
      cout << "Enter the outside temperature: " << endl;
      cin >> temperature;
      cout << "Enter 1 if it is raining and 0 if it is not." << endl;
      cin >> raining;
      cout << "The current temperature is " << temperature;
      switch (raining)
      {
         case 0 : cout << " and it is not raining." << endl;
            if (temperature > 60)
               cout << " Go for a walk." << endl;
            else
               cout << "Read a good book." << endl;
            break;
      }
```

