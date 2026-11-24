

![](img/072322c3be4443731901ac3fb2a79d1a_312_0.png)

答案是，你在输入下一个值后检查此条件。也就是说，当你读入一个新值时，检查前一个值是否较低。如果是，则检查它是否是迄今为止输入的最低值。你已经见过跟踪前一个值的算法了——现在你只需将其添加到程序中。

现在我们可以回到检查清单，看看需要更改什么。循环控制保持不变；只有过程发生变化。因此我们可以跳过前三个问题。

- 4. 正在重复的过程是什么？它与之前相同，只是在检查最低值的地方不同。相反，我们首先检查前一个值是否小于当前值。如果是，则检查前一个值是否应替换迄今为止的最低值。在替换最低值时，我们必须将 readingNumber 减一赋值给 lowNumber，因为下降出现在前一次读数中。我们也可以跟踪 readingNumber 的前一个值，但直接计算它更容易。

- 5. 过程应如何初始化？此处的变化是我们必须初始化 preceding。可以将其设置为等于第一个值。我们还必须将 precedingRelative 值初始化为 0.0。

- 6. 过程应如何更新？我们在循环末尾添加步骤，将 preceding 设置为等于 current，并将 Relative 保存在 precedingRelative 中以供下一次迭代使用。

- 7. 退出循环时程序的状态是什么？此时，preceding 保存最后输入的值，precedingRelative 保存最后计算的相对值。low 保存最低下降的值，lowNumber 包含最低下降的读数编号，lowRelative 是最低下降与第一个值之间的差值。

## 问题解决案例研究

现在让我们看看有哪些模块发生了变化。我们将使用高亮显示来指示不同的步骤：

### 初始化过程

- 打开输入文件
- 如果未成功打开
- 写入错误消息
- 返回 1
- 打印输出标题
- 获取 baseValue
- 打印 readingNumber 1, baseValue, relativeValue 0.0
- 将 preceding 设置为 baseValue
- 将 precedingRelative 设置为 0.0
- 将 high 设置为 baseValue
- 将 highNumber 设置为 1
- 将 highRelative 设置为 0.0
- 将 low 设置为 baseValue
- 将 lowNumber 设置为 1
- 将 lowRelative 设置为 0.0

### 更新过程

- 提示输入 current
- 获取 current
- 将 relative 设置为 current – baseValue
- 打印 readingNumber, current, relative
- 检查新高
- 检查新低
- 将 preceding 设置为 current
- 将 precedingRelative 设置为 relative

### 打印高读数和低读数

- Print '最高读数编号是 ', highNumber
- Print '最高读数是 ', high
- Print '最高相对值是 ', highRelative
- Print '最低下降编号是 ', lowNumber
- Print '最低下降读数是 ', low
- Print '最低相对下降是 ', lowRelative

## 问题解决案例研究

### 检查新低

```
If current > preceding
If preceding > low
Set low to preceding
Set lowNumber to readingNumber - 1
Set lowRelative to precedingRelative
```

这是程序的新版本：

```cpp
/* ************** */
// Acoustic program
// This program inputs 12 sound-level readings, taken in a room
// at different frequencies. The first reading is used as a base
// value. For each reading, a value relative to the base is
// calculated and printed. The program ends by printing the
// lowest dip in the readings, where a dip is defined as a reading
// followed by a higher reading.
/* **************************************************************** */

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
    float relative; // Value relative to base value
    float high; // Highest value input
    float highRelative; // High minus base value
    float low; // Lowest dip in the readings
    float lowRelative; // Relative value of low
    int highNumber; // Sequence number of high
    int lowNumber; // Sequence number of lowest dip
    int readingNumber; // Sequence number of current reading

    // Declare and open input file
    ifstream inData; // Input file of readings
    inData.open("acoustic.dat"); // Did input file open correctly?
    if (!inData)
    {
        cout << "Can't open input file." << endl;
        return 1; // Terminate program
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

readingNumber = 2; // Initialize loop end
while (readingNumber <= 12)
{
    inData >> current; // Input new reading
    relative = current - baseValue; // Calculate new relative
    cout << setw(7) << readingNumber << setw(19) << current
         << setw(15) << relative << endl;

    if (current > high) // Check for new high
    {
        high = current;
        highNumber = readingNumber;
        highRelative = relative;
    }

    if (current > preceding) // Check for new low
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
cout << "Highest relative value is " << highRelative << endl;
cout << endl;
cout << "Lowest dip is number " << lowNumber << endl;
cout << "Lowest dip reading is " << low << endl;
cout << "Lowest relative dip is " << lowRelative << endl;

inData.close();
return 0;
}
```

这是输出：

| 读数编号 | 实际读数 | 相对读数 |
|---|---|---|
| 1 | 86.00 | 0.00 |
| 2 | 86.50 | 0.50 |
| 3 | 88.00 | 2.00 |
| 4 | 85.50 | -2.50 |
| 5 | 88.50 | 2.50 |
| 6 | 89.60 | 3.60 |
| 7 | 80.10 | -5.90 |
| 8 | 84.00 | -2.00 |
| 9 | 86.70 | 0.70 |
| 10 | 79.30 | -6.70 |
| 11 | 74.00 | -12.00 |
| 12 | 73.50 | -12.50 |

最高读数编号是 6
最高读数是 89.60
最高相对值是 3.60
最低下降是编号 7
最低下降读数是 80.10
最低相对下降是 -5.90

## 测试与调试

### 循环测试策略

即使循环已得到正确设计和验证，对其进行严格测试仍然很重要：实现阶段出错的可能性始终存在。因为循环允许我们在一次运行中输入许多数据集，并且每次迭代可能受前一次迭代的影响，所以循环程序的测试数据通常比仅具有顺序或分支语句的程序更为广泛。要彻底测试循环，我们必须检查单次迭代和多次迭代的正确执行情况。

请记住，循环有七个部分（对应我们检查清单中的七个问题）。测试策略必须测试每个部分。虽然并非每个循环中的所有七个部分都单独实现，但检查清单提醒我们，某些循环操作服务于多个目的，每个目的都应该进行测试。例如，计数控制循环中的递增语句可能同时更新过程和结束条件，因此验证它相对于循环其余部分是否正确执行这两个操作非常重要。

要测试循环，我们尝试设计可能导致变量超出范围或使文件处于不正确状态的数据集，这些状态违反循环后条件（循环退出后必须为真的断言）或包含循环的模块的后条件。

测试循环的四种特殊情况也是良好做法：(1) 循环被完全跳过时，(2) 循环体仅执行一次时，(3) 循环执行正常次数时，(4) 循环无法退出时。

循环后的语句通常依赖于其处理结果。如果循环可以被跳过，这些语句可能无法正确执行。如果可以执行单次循环迭代，结果可以显示主体在没有前一次迭代影响的情况下是否正确执行；在尝试隔离错误源时，此策略非常有帮助。显然，在正常条件下使用各种输入测试循环很重要。如果可能，除了使用模拟数据集外，还应使用真实数据测试循环。应测试计数控制循环以确认它们执行正确的次数。最后，如果循环可能永远不会退出，测试数据应尝试使这种情况发生。

测试程序可能与编写程序一样具有挑战性。要测试程序，你需要后退一步，以全新的眼光审视你所写的内容，然后以各种可能的方式攻击它以使其失败。这并不总是容易做到，但如果你的程序要可靠，这是必要的。（可靠程序是指无论输入数据是有效还是无效，都能始终如一且无错误地工作的程序。）

### 涉及循环的测试计划

在第5章中，我们介绍了正式测试计划并讨论了分支测试。这些指南仍然适用于带有循环的程序，但这里我们提供一些特定于循环的额外指南。

不幸的是，当循环嵌入到较大的程序中时，仅使用测试数据和输出可能难以控制和观察循环执行的条件。在某些情况下，我们必须使用间接测试。例如，如果循环从文件中读取浮点值并打印它们的平均值而不回显打印这些值，你无法直接判断循环是否处理了所有数据——如果文件中的数据值都相同，那么只要处理了其中一个值，平均值看起来就是正确的。你必须

