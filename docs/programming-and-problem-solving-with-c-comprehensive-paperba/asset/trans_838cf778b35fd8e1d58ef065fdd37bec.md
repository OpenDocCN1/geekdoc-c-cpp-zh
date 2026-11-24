

## 问题解决案例研究

我们将文件标记为 In/out。虽然我们只从输入文件读取，但它必须标记为 In/out，因为读取过程中文件中的读取指针会发生变化。同样，我们只向输出文件写入，但文件本身是模块的输入，模块会更改文件的内容。

```
Print "Enter the name of the input file."
Read inFileName
Open inFile with inFileName
Print "Enter the name of the output file."
Read outFileName
Open outFile with outFileName
Write on outFile "Billing for clients on file " inFileName
```

### GetHourlyRate(输出: hourlyRate)

```
Print "Enter hourly rate."
Read hourlyRate
```

### ProcessClients(输入/输出: inFile, outFile; 输入: hourlyRate)

模块 ProcessClients 读取并处理所有账单。循环是文件结束循环，因此我们需要在循环前进行一次预读。我们在循环前读取名称，并在每次循环迭代结束时再次读取。然后我们将名称作为循环体中的第一步打印。我们不需要保持费用的运行总计，因为可以根据总时间和每小时费率计算它。但是，我们需要保持客户数量的计数，以便计算平均值。

```
Set totalTime to 0
Set numberOfBills to 0
Get name
WHILE inFile
    Write name
    ProcessAClient
    Increment numberOfBills
    Get name
Print results
```

在继续分解之前，我们需要更多地思考打印账单的问题。客户的姓名在文件中以 姓, 名, 中间名 格式写入。是否可以按此格式打印账单？如果可以，姓名可以简单地保留为字符串；不必将其拆分为名、姓和中间部分。说明中没有任何内容告诉我们账单上姓名的格式应该是什么，所以我们给客户打了电话。她说输出的任何格式都可以。因此，模块 GetName 和 WriteName 不需要进一步分解。

### ProcessAClient(输入/输出: inFile, outFile, totalTime; 输入: hourlyRate)

## 问题解决案例研究

作业数量紧跟在客户地址之后。此值可用于控制循环，以读取并求和小时和分钟。为了计算目的，我们希望将时间以可乘以每小时费率的形式表示。我们可以将时间转换为 `float`，表示小时和小时的分数，或转换为 `int`，表示分钟。对于计算单个费用，时间表示方式没有区别。但是，在求和总时间时，将一系列 `int` 值相加比 `float` 值更准确。如在第 5 章中所述，`float` 值在其最低有效位上可能存在小错误。我们添加的越多，总误差就越大。因此，我们将时间更改为分钟，除以 3600（一小时的分钟数），并将该值乘以每小时费率。我们还将总时间保留为分钟。在打印最终摘要之前，我们可以将分钟转换回小时和分钟。

```
Set time to 0
Read numberOfJobs
Write "Number of jobs: " numberOfJobs
Get Address
Print Address
FOR count going from 1 through numberOfJobs
    Read hours
    Read minutes
    Set time to hours * 60 + minutes + time
Write "Job ", count, " ", hours, " and ", minutes, " minutes "
Set cost to totalTime / 60 * hourlyRate
Write "Amount of bill: $ " cost
Set totalTime to totalTime + time
```

地址在文件中的格式与账单上应有的格式相同，因此地址可以在读取时直接写入输出文件。因此，GetAddress 和 WriteAddress 应合并为一个模块。

```
GetAndPrintAddress(输入/输出: inFile, outFile) 第 3 级
Read street line
Write street line
Read city line
Write city line
```

```
PrintResults(输入: numberOfBills, totalMinutes) 第 2 级
Print "Total amount billed this month is " totalMinutes / 60 * hourlyRate
Print "Average amount worked per job is " totalMinutes / numberOfBills / 60
Print "Average customer bill is " totalMinutes / 60 * hourlyRate / numberOfBills
```

## 问题解决案例研究

![](img/072322c3be4443731901ac3fb2a79d1a_407_0.png)

唯一足够简单可以直接编码的模块是 GetHourlyRate。所有其他模块都应编码为函数。但是，在开始编码这些函数之前，我们需要考虑从伪代码到 C++ 的翻译过程中是否可能出现任何问题。错误经常潜伏的两个流行位置是复杂输入和混合模式算术；两者都在这里发生。

让我们先看看输入，它跨越多个模块。下表显示了按读取顺序排列的变量、发生读取的函数、要使用的输入语句类型以及读取后文件指针的位置。请记住，流输入运算符 (>>) 不能与可能包含空格的字符串一起使用。

| 变量 | 模块 | 使用的运算符 | 读取指针的位置 |
| :--- | :--- | :--- | :--- |
| hourlyRate | Main | >> | 仅从键盘读取的项目 |
| name | ProcessClients | getline | 指针留在下一行 |
| address (两行) | GetAndPrintAddress | getline | 指针留在地址后的下一行 |
| numberOfJobs | ProcessAClient | >> | 指针留在同一行 |
| hours, minutes | ProcessAClient | >> | 指针留在同一行 |
| name | ProcessClients | getline | 指针留在下一行 |

我们从键盘输入 hourlyRate，其余输入来自文件。读取姓名和地址（两行）后，文件指针位于地址后的下一行开头，准备读取整数 numberOfJobs。读取三个整数值（numberOfJobs、hours 和 minutes），跳过可能存在的任何额外空格或行。但是，存在一个问题。查看最后一次数值读取后输入运算符将文件指针留在的位置：在结束数值读取的空格或行尾（eoln）处。因此，应该读取姓名的输入语句会读取 eoln 并将其存储到 name 中。我们如何绕过这个问题？我们在读取完 minutes 后立即发出一个 getline 命令。这将文件指针移动到下一行开头。

混合模式算术呢？让我们检查变量、它们的类型以及它们出现的表达式。下表列出了变量、声明位置和数据类型。

| 变量 | 声明位置 | 类型 |
|---|---|---|
| hourlyRate | main | float |
| totalTime | ProcessClients | int |
| time | ProcessAClient | int |
| hours | ProcessAClient | int |
| minutes | ProcessAClient | int |
| cost | ProcessAClient | float |
| numberOfJobs | ProcessAClient | int |

现在让我们看看变量在使用它们的表达式中的类型。我们将每个表达式重写为注释，其中将变量名替换为它们的类型。这是 ProcessAClient：

```cpp
ProcessAClient( ... totalTime, hourlyRate)
    time = hours * 60 + minutes + time;    // int+int+int+int
    cost = time / 60 + hourlyRate;         // float+int/int+float
    totalTime = totalTime + time;          // int+int/int
```

time 和 totalTime 的计算是可以的，但 cost 的计算会给出错误答案。第一个 int 值（time）必须转换为 float，计算才能准确。我们还应将 int 常量 60 更改为 float 常量 60.0。接下来我们看 PrintResults：

```cpp
PrintResults(numberOfBills, totalMinutes, hourlyRate)
    cout << "Total amount billed this month is "
         << totalMinutes / 60 * hourlyRate << endl;
         // int/int*float
    cout << "Average time worked per job is "
         << totalMinutes / numberOfBills / 60 << endl;
         // int/int/int
    cout << "Average customer bill is "
         << totalMinutes / 60 * hourlyRate / numberOfBills
         // int/int/float/int
    << endl;
```

这三个表达式都有问题。首先，totalMinutes 是一个 int 参数。函数中的第一条语句应声明一个局部 float 变量，并将其设置为转换为 float 的参数。所有表达式都应使用此局部变量编写。我们还应使用 60.0 而不是 60，并显式将 numberOfBills 转换为 float。

