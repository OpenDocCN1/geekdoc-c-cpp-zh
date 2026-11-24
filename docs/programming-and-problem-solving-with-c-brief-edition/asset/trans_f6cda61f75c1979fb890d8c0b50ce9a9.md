

## 问题求解案例研究

### 检查新低点

如果 current > preceding
如果 preceding < low
将 low 设置为 preceding
将 lowNumber 设置为 readingNumber - 1
将 lowRelative 设置为 precedingRelative

以下是程序的新版本：

```cpp
// Acoustic program
//
// Acoustic program
// This program inputs 12 sound-level readings, taken in a room
// at different frequencies. The first reading is used as a base
// value. For each reading, a value relative to the base is
// calculated and printed. The program ends by printing the
// lowest dip in the readings, where a dip is defined as a reading
// followed by a higher reading
//****************************************************************
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;
int main()
{
// Declare variables
float baseValue; // First reading
float preceding; // Reading preceding current
float precedingRelative; // Relative preceding current
float current; // Input during each iteration
float relative; // Current relative base value
float high; // Highest value input
float highRelative; // High minus base value
float low; // Lowest dip in the readings
float lowRelative; // Relative value of low
int highNumber; // Sequence number of high
int lowNumber; // Sequence number of lowest dip
int readingNumber; // Sequence number of current reading
// Declare and open input file
ifstream inData; // Input file of readings
inData.open("acoustic.dat");

if ( !inData )        // Did input file open correctly?
{
    // no
    cout << "Can't open input file." << endl;
    return 1;         // Terminate program
}

// Initialize variables and output
cout << setw(14) << "Reading Number" << setw(15)
     << "Actual Reading" << setw(18) << "Relative Reading"
     << endl;

inData >> baseValue;
preceding = baseValue;
precedingRelative = 0.0;
highNumber = 1;
lowNumber = 1;
high = baseValue;
low = baseValue;
highRelative = 0.0;
lowRelative = 0.0;
readingNumber = 1;
relative = 0.0;

// Write first line of output
cout << fixed << showpoint << setprecision(2) << setw(7)
     << readingNumber << setw(19)
     << baseValue << setw(15) << relative << endl;

readingNumber = 2;          // Initialize loop end
while (readingNumber <= 12)
{
    inData >> current;      // Input new reading
    relative = baseValue;   // Calculate new relative
    cout << setw(7) << readingNumber << setw(19)
         << setw(15) << relative << endl;

    if (current > high)     // Check for new high
    {
        high = current;
        highNumber = readingNumber;
        highRelative = relative;
    }

    if (current > preceding)  // Check for new low
    {
        if (preceding < low)
        {
            low = preceding;
            lowNumber = readingNumber - 1;
            lowRelative = precedingRelative;
        }
    }
    preceding = current;
    precedingRelative = relative;
    readingNumber++;
}

// Print high and low readings
cout << endl;
cout << "Highest reading number is " << highNumber << endl;
cout << "Highest reading is " << high << endl;
cout << "Highest relative value is " << highRelative
<< endl;
cout << endl;

cout << "Lowest dip is number " << lowNumber << endl;
cout << "Lowest dip reading is " << low << endl;
cout << "Lowest relative dip is " << lowRelative << endl;

inData.close();
return 0;
}
```

以下是输出：

| 读数编号 | 实际读数 | 相对读数 |
|---|---|---|
| 1 | 86.00 | 0.00 |
| 2 | 86.50 | 0.50 |
| 3 | 88.00 | 2.00 |
| 4 | 83.50 | -2.50 |
| 5 | 88.30 | 2.30 |
| 6 | 89.60 | 3.60 |
| 7 | 84.10 | -5.90 |
| 8 | 84.10 | -5.90 |
| 9 | 86.70 | 0.70 |
| 10 | 79.30 | -6.70 |
| 11 | 74.00 | -12.00 |
| 12 | 73.50 | -12.50 |

最高读数编号是 6
最高读数是 89.60
最高相对值是 3.60

最低波谷是编号 7
最低波谷读数是 80.10
最低相对波谷是 -5.90

## 循环测试策略

即使循环设计得当并经过验证，仍然需要对其进行严格测试：实现阶段总有错误混入的可能。因为循环允许我们在一次运行中输入许多数据集，并且每次迭代可能受前一次迭代的影响，所以循环程序的测试数据通常比仅包含顺序或分支语句的程序更为广泛。要彻底测试一个循环，我们必须检查单次迭代和多次迭代的正确执行情况。

请记住，循环有七个部分（对应我们检查清单中的七个问题）。测试策略必须测试每个部分。虽然并非每个循环中的所有七个部分都单独实现，但检查清单提醒我们，某些循环操作服务于多个目的，每个目的都应该进行测试。例如，计数器控制循环中的递增语句可能同时更新处理过程和结束条件，因此验证它相对于循环其余部分是否正确执行这两个操作非常重要。

要测试一个循环，我们尝试设计可能导致变量超出范围或使文件处于不当状态的数据集，这些状态违反循环后条件（循环退出后必须为真的断言）或包含循环的模块的后条件。

测试循环的四个特殊情况也是良好做法：(1) 循环被完全跳过时，(2) 循环体仅执行一次时，(3) 循环执行正常次数时，以及 (4) 循环无法退出时。

循环后面的语句通常依赖于其处理结果。如果循环可以被跳过，这些语句可能无法正确执行。可以执行循环的单次迭代，结果可以显示循环体在没有前次迭代影响的情况下是否正确执行；当你试图隔离错误来源时，这种策略非常有帮助。显然，在正常条件下使用各种输入测试循环很重要。如果可能，除了使用模拟数据集外，还应该使用真实数据测试循环。计数控制循环应测试以确认它们执行恰好正确的次数。最后，如果循环可能永不退出，你的测试数据应该尝试使这种情况发生。

测试程序可能和编写程序一样具有挑战性。要测试程序，你需要退后一步，以全新的眼光审视你所写的内容，然后以各种可能的方式攻击它，使其失败。这并不总是容易做到，但如果你的程序要可靠，这是必要的。（可靠程序是指无论输入数据是有效还是无效，都能始终如一且无错误地工作的程序。）

### 涉及循环的测试计划

在第 5 章中，我们介绍了正式测试计划并讨论了分支的测试。这些指南仍然适用于带有循环的程序，但这里我们提供一些特定于循环的额外指南。

不幸的是，当循环嵌入到较大的程序中时，可能难以仅使用测试数据和输出来控制和观察循环执行的条件。在某些情况下，我们必须使用间接测试。例如，如果循环从文件中读取浮点值并打印它们的平均值而不回显打印这些值，你无法直接判断循环是否处理了所有数据——如果文件中的数据值都相同，那么只要处理其中一个值，平均值看起来就是正确的。你必须构造输入文件，使得平均值是一个唯一值，只能通过处理所有数据才能得出。

为了简化对这类循环的测试，我们希望在每次迭代开始时观察与循环相关的变量的值。如何在程序运行时观察变量的值？两种常见技术是使用系统的调试器程序，以及包含仅为调试目的而设计的额外输出语句。我们将在“测试和调试提示”部分讨论这些技术。

现在让我们看看一些特定于本章中所见不同类型循环的测试用例。

### 计数控制循环

当循环是计数控制时，你应该包括一个指定所有迭代输出的测试用例。在测试计划中添加一个列出迭代编号的额外列可能会有所帮助。如果循环读取数据并输出结果，那么每个输入值都应该产生不同的输出，以便更容易发现错误。例如，在一个应该读取并打印 100 个数据值的循环中，当值为 1、2、3、...、100 时，比当它们都相同时，更容易判断循环是否执行了正确的迭代次数。

如果程序为循环输入迭代次数，你需要测试输入无效次数（例如负数，应输出错误消息并跳过循环）、输入 0 次（循环应被跳过）、输入 1 次（循环应执行一次）以及输入某些典型迭代次数（循环应执行指定次数）的情况。

### 事件控制循环

在事件控制循环中，你应该测试事件在循环之前、第一次迭代中以及在典型次数迭代中发生的情况。例如，如果事件是 EOF 发生，那么尝试由空文件、包含一个数据集的文件以及包含多个数据集的另一个文件组成的测试数据。如果你的测试涉及从测试文件中读取，你应该将文件的打印副本附加到测试计划中，并以某种方式识别每个文件，以便计划可以引用它们。在测试计划的输入和预期输出列中标识每次迭代开始的位置也有所帮助。

当事件是输出哨兵值时，你需要以下测试用例：哨兵是唯一的数据集，哨兵跟在一个数据集之后，以及哨兵跟在典型数量的数据集之后。鉴于哨兵控制循环涉及预读，因此尤其重要的一点是验证第一个和最后一个数据集是否都被正确处理。

### 测试和调试提示

- 仔细规划测试数据以测试程序的所有部分。
- 警惕无限循环，即 while 语句中的表达式永远不会变为假。症状：程序不停止。如果你在监控程序执行时间的系统上，可能会看到诸如“TIME LIMIT EXCEEDED”之类的消息。

如果你创建了一个无限循环，请检查你的逻辑和循环的语法。确保 while 条件的右括号后面没有立即出现分号：

```
while (Expression); // Wrong
Statement
```

