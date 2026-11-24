

## 问题解决案例研究

作业数量跟随客户地址。此值可用于控制读取并累加小时和分钟的循环。为了计算方便，我们希望时间采用可以与每小时费率相乘的格式。我们可以将时间转换为 float，表示小时及小时的小数部分，或 int，表示分钟。计算单项费用时，无论以哪种方式表示时间都无所谓。然而，在累加总时间时，将一系列 int 值相加比 float 值更准确。如第 5 章所述，float 值在其最低有效位可能存在微小误差。累加的越多，总误差越大。因此，我们将时间改为分钟，除以 60（一小时的分钟数），再将该值乘以每小时费率。我们还将 totalTime 保持为分钟。在打印最终摘要前，可以将分钟转换回小时和分钟。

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
Write "Job ", count, ": ", hours, " and ", minutes, " minutes "
Set cost to totalTime / 60 * hourlyRate
Write "Amount of bill: $", cost
Set totalTime to totalTime + time
```

### GetAndPrintAddress(输入/输出: inFile, outFile)

```
Read street line
Write street line
Read city line
Write city line
```

### PrintResults(输入: numberOfBills, totalMinutes)

```
Print "Total amount billed this month is " totalMinutes/60 * hourlyRate
Print "Average time worked per job is " totalMinutes / numberOfBills / 60
Print "Average customer bill is " totalMinutes/60 * hourlyRate / numberOfBills
```

![](img/2f70687b46b1c97cd2f65c31b526af4b_411_0.png)

唯一足够简单可以直接编码的模块是 GetHourlyRate。其他所有模块都应编码为函数。然而，在开始编码这些函数之前，我们需要考虑从伪代码到 C++ 的翻译过程中是否可能出现任何问题。错误经常潜伏的两个常见地方是复杂输入和混合模式算术；两者在此都出现。

让我们先看看输入，它跨越多个模块。下表显示了变量按读取顺序、读取发生的函数、要使用的输入语句类型以及读取后文件指针的位置。请记住，流输入运算符 (>>) 不能用于可能包含空格的字符串。

| 变量 | 模块 | 使用的运算符 | 读取指针位置 |
| :--- | :--- | :--- | :--- |
| hourlyRate | Main | >> | 仅从键盘读取的项目 |
| name | ProcessClients | getline | 指针留在下一行 |
| address (两行) | GetAndPrintAddress | getline | 指针留在地址之后的行 |
| numberOfJobs | ProcessAClient | >> | 指针留在同一行 |
| hours, minutes | ProcessAClient | >> | 指针留在同一行 |
| name | ProcessClients | getline | 指针留在下一行 |

我们从键盘输入 hourlyRate，其余输入来自文件。读取姓名和地址（两行），将文件指针定位在地址之后行的开头，准备读取整数 numberOfJobs。读取三个整数值（numberOfJobs、hours 和 minutes），跳过可能存在的任何额外空格或行。然而，存在一个问题。查看输入运算符在最后一次数值读取后将文件指针留在的位置：在结束数值读取的空格或行尾（eoln）处。因此，本应读取姓名的输入语句读取了 eoln 并将其存储到 name 中。我们如何绕过这个问题？我们在读取 minutes 后立即发出 getline 命令。这将文件指针移动到下一行的开头。

混合模式算术呢？让我们检查变量、它们的类型以及它们出现的表达式。这里是一个列出变量、声明位置和数据类型的表格。

| 变量 | 声明位置 | 类型 |
|---|---|---|
| hourlyRate | main | float |
| totalTime | ProcessClients | int |
| time | ProcessAClient | int |
| hours | ProcessAClient | int |
| minutes | ProcessAClient | int |
| cost | ProcessAClient | float |
| numberOfJobs | ProcessAClient | int |

现在让我们看看变量在其使用的表达式上下文中的类型。我们将每个表达式重写为注释，其中将变量名替换为它们的类型。

这里是 ProcessAClient：

```
ProcessAClient(...totalTime, hourlyRate)
    time = hours * 60 + minutes + time;        // int=int*int+int+int
    cost = time / 60 * hourlyRate;             // float=int/int*float
    totalTime = totalTime + time;              // int=int+int
```

time 和 totalTime 的计算没问题，但 cost 的计算会给出错误答案。第一个 int 值(time)必须强制转换为 float，计算才准确。我们还应将 int 常量 60 改为 float 常量 60.0。

接下来让我们看看 PrintResults：

```
PrintResults(numberOfBills, totalMinutes, hourlyRate)
    cout << "Total amount billed this month is "
         << totalMinutes / 60 * hourlyRate << endl;
    // int/int/float
    cout << "Average time worked per job is "
         << totalMinutes / numberOfJobs / 60 << endl;
    // int/int/int/int
    cout << "Average customer bill is "
         << totalMinutes / 60 * hourlyRate / numberOfBills
         // int/int/float/int
         << endl;
```

这三个表达式都有问题。首先，totalMinutes 是一个 int 参数。函数中的第一条语句应声明一个局部 float 变量，并将其设置为强制转换为 float 的参数。所有表达式都应使用此局部变量编写。我们还应使用 60.0 而不是 60，并显式将 numberOfBills 强制转换为 float。

## 问题解决案例研究

现在可以将模块转换为 C++ 并测试程序。如果我们事先没有检查这两个可能的问题区域，我们将花费大量时间试图弄清楚输出为什么错误。这是代码：

```
// Program LawnCare calculates and writes the bills for a lawn care
// service company. The names of the input and output files are
// prompted for and read from the keyboard.
//*******************************************************************
#include <iostream>
#include <fstream>
#include <string>
#include <iomanip>
using namespace std;

// Function prototypes
void OpenFiles(ifstream& inFile, ofstream& outFile);
// OpenFiles reads in the names of the input file and the
// output file and opens them for processing
void ProcessClients(ifstream& inFile, ofstream& outFile,
//                    float hourlyRate);
// ProcessClients writes on outFile for all of the clients
// whose records are on inFile
void ProcessAClient(ifstream& inFile, ofstream& outFile,
int& totalTime, float hourlyRate);
// ProcessAClient writes the bill for one client
// GetAndPrintAddress(ifstream& inFile, ofstream& outFile);
// GetAndPrintAddress reads the address from inFile and
// prints it on outFile
void PrintResults(int numberOfBills, int totalMinutes,
float hourlyRate);
// PrintResults prints total billed, average time per job,
// average bill

int main ()
{
   float hourlyRate;
   ifstream inFile;
   ofstream outFile;
   OpenFiles(inFile, outFile);
   if (!inFile || !outFile)
   {
      cout << "Error opening files " << endl;
      return 1;
   }
   cout << "Enter hourly rate." << endl;
   cin >> hourlyRate;
   ProcessClients(inFile, outFile, hourlyRate);
   inFile.close();
   outFile.close();
   return 0;
}

