

73.5 分贝。

“扫描列表”在我们的手工算法中转化为一个循环。既然我们理解了这个过程，让我们使用清单来设计循环算法。

- 1. 结束循环的条件是什么？因为一组读数中恰好有 12 个值，我们使用计数器来控制循环。当它超过 12 时，循环退出。

- 2. 条件应如何初始化？第一个值将在循环之前输入，因为它是一个特例——它是用于从所有其他值中减去以获得其相对值的值。此外，其相对值自动为 0.0。因此，循环的第一次迭代获取第二个值，所以计数器将从 2 开始。

- 3. 条件应如何更新？计数器应在每次迭代结束时递增。

- 4. 重复的过程是什么？该过程读取一个值，回显打印它，从新值中减去第一个值，打印结果，并检查新值是否应替换当前的高值或低值。

- 5. 过程应如何初始化？必须读入第一个数字。其相对值自动打印为 0.0。它是初始高值和低值，并且也被保存为基准读数。高值和低值的序列号都将设置为 1，它们的相对值将为 0.0。

- 6. 过程应如何更新？在每次迭代中，输入一个新的当前读数。如果当前读数大于 high，它替换当前高值。如果当前读数低于当前低值，那么它成为新的低值。我们还必须保存最高值和最低值的读数编号，以及它们的相对值。

- 7. 退出循环时程序的状态是什么？已输入并回显打印了 12 个读数，连同 12 个相对值。循环控制变量等于 13。**high** 包含读取的最大值，**highNumber** 是该值的编号，**highRelative** 是该读数的相对值，**low** 包含最小值，**lowNumber** 保存该读数的编号，**lowRelative** 有相应的相对值。

ASSUMPTIONS: 将输入至少 12 个实数，且所有数值都在适当范围内。

| 主模块 | 第 0 层 |
| --- | --- |
| 初始化过程 | |
| 初始化循环结束条件 | |
| WHILE readingNumber <= 12 DO | |
| 更新过程 | |
| 更新结束条件 | |
| 打印高值和低值读数 | |
| 关闭文件 | |

| 初始化过程 | 第 1 层 |
| --- | --- |
| | |

打开输入文件
如果未成功打开
写入错误消息
返回 1
打印输出标题
获取 baseValue
打印 readingNumber 1, baseValue, relativeValue 0.0
将 high 设置为 baseValue
将 highNumber 设置为 1
将 highRelative 设置为 0.0
将 low 设置为 baseValue
将 lowNumber 设置为 1
将 lowRelative 设置为 0.0

## 初始化循环结束条件

将 readingNumber 设置为 2

## 更新过程

获取 current
将 relative 设置为 current - baseValue
打印 readingNumber, current, relative
检查新高值
检查新低值

## 更新循环结束条件

递增 readingNumber

## 打印高值和低值读数

```
Print 'Highest reading number is', highNumber
Print 'Highest reading is', high
Print 'Highest relative value is', highRelative
Print 'Lowest reading number is', lowNumber
Print 'Lowest reading is', low
Print 'Lowest relative value is', lowRelative
```

## 检查新高值

```
IF current > high
    Set high to current
    Set highNumber to readingNumber
    Set highRelative to relative
```

## 检查新低值

```
IF current < low
    Set low to current
    Set lowNumber to readingNumber
    Set lowRelative to relative
```

## 模块结构图

![](img/bd41361c8cd4e736eeb035c1237fbe0f_398_0.png)

以下是程序：

```
///////////////////////////////////////////////
// Acoustic program
// This program inputs 12 sound-level readings, taken in a room
// at different frequencies. The first reading is used as a
// base value. For each reading, a value relative to the base is
// calculated and printed. The program ends by printing the
// highest reading and the lowest reading.
///////////////////////////////////////////////

#include <iostream>
#include <fstream>
#include <iomanip>

using namespace std;

int main()
{
    // Declare variables
    float baseValue;        // First reading
    float current;          // Input during each iteration
    float relative;         // Current minus base value
    float high;             // Highest value input
    float highRelative;     // High minus base value
    float low;              // Lowest value input
    float lowRelative;      // Low minus base value
    int highNumber;         // Sequence number of high
    int lowNumber;          // Sequence number of low
    int readingNumber;      // Sequence number of current reading

    // Declare and open input file
    ifstream inData;        // Input file of readings
    inData.open("acoustic.dat");
    if ( !inData )          // Did input file open correctly?
    {
        // no
        cout << "Can't open input file." << endl;
        return 1;           // Terminate program
    }

    // Initialize variables and output
    readingNumber = 1;
    relative = 0.0;
    cout << setw(14) << "Reading Number" << setw(15)
         << "Actual Reading" << setw(18) << "Relative Reading"
         << endl;

    inData >> baseValue;    // Input base value

    // Write first line of output
    cout << fixed << setprecision(2) << setw(7)
         << readingNumber << setw(19) << baseValue << setw(15)
         << relative << endl;

    // Initialize process
    high = baseValue;
    highNumber = 1;
    highRelative = 0.0;
    low = baseValue;
    lowNumber = 1;
    lowRelative = 0.0;
    readingNumber = 2;    // Initialize loop ending

    while (readingNumber <= 12)
    {
        inData >> current;    // Input new reading
        relative = current - baseValue;    // Calculate new relative
        cout << setw(7) << readingNumber << setw(19) << current
             << setw(15) << relative << endl;

        if (current > high)    // Check for new high
        {
            high = current;
            highNumber = readingNumber;
            highRelative = relative;
        }

        if (current < low)    // Check for new low
        {
            low = current;
            lowNumber = readingNumber;
            lowRelative = relative;
        }

        readingNumber++;    // Increment reading number
    }

    // Print high and low readings
    cout << endl;
    cout << "Highest reading number is " << highNumber << endl;
    cout << "Highest reading is " << high << endl;
    cout << "Highest relative value is " << highRelative << endl;
    cout << endl;
    cout << "Lowest reading number is " << lowNumber << endl;
    cout << "Lowest reading is " << low << endl;
    cout << "Lowest relative value is " << lowRelative << endl;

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
| 7 | 80.10 | -5.90 |
| 8 | 84.00 | -2.00 |
| 9 | 86.70 | 0.70 |
| 10 | 79.30 | -6.70 |
| 11 | 74.00 | -12.00 |
| 12 | 73.50 | -12.50 |

最高读数编号是 6
最高读数是 89.60
最高相对值是 3.60
最低读数编号是 12
最低读数是 73.50
最低相对值是 -12.50

既然你已经编写了程序，你就给咨询公司的总裁打电话并传真给她结果。在研究结果后，她沉默了片刻。“哦，对了。对不起，”她说，“但我告诉你跟踪错了数值。我们不关心最低值，而是关心读数中的最低下降值。你看，最后一个值几乎总是最低的，因为它是最低音调，而且我们知道大多数房间对低音反应很差。对此我们无能为力。但是，读数中的最低下降值通常伴随着较高的音调，那通常是我们可以修复的问题的迹象。你能修改程序以输出最低下降值吗？”你确认，一个下降值是后面跟着一个更高读数的读数。

现在你必须想出如何在读数中识别一个下降值。你在图上画一些随机的曲线，并手动挑出最低的下降值。然后你编造一些会生成这些图表的数据集。你发现，一个下降值通常是一系列递减值后跟递增值。但它也可能只是一系列相等值后跟更大的值。下降值的底部仅仅是值开始增加之前的最低值。你知道如何跟踪最低值，但如何判断它后面是否跟着一个更大的值？

