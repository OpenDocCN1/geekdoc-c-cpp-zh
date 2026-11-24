

## 问题解决案例研究

检查年份是否能被4整除时的异常情况可以进一步分为两部分：检查年份是否也能被100整除以及是否还能被400整除。鉴于我们完成了第一步，这很容易：

### 检查异常情况

```
Divide the year by 100
If the remainder is 0
then the year is not a leap year
Divide the year by 400
If the remainder is 0
then the year is a leap year
```

这些步骤本身就令人困惑。当年份能被400整除时，它也能被100整除，因此我们有一个测试说它是闰年，另一个测试说它不是。我们需要做的是将步骤视为构建块并组合它们。在这样的情况下，我们可以使用的操作之一是检查条件不存在时的情况。例如，如果年份能被4整除但不能被100整除，那么它一定是闰年。如果它能被100整除但不能被400整除，那么它肯定不是闰年。因此，第三步（检查年份能被4整除时的异常情况）扩展为以下三个测试：

### 修订后的异常检查

```
If the year is not divisible by 100
then it is a leap year
If the year is divisible by 100 but not by 400
then it is not a leap year
If the year is divisible by 400
then it is a leap year
```

我们可以简化第二个测试，因为检查是否能被100整除只是第一个测试的相反情况——如果子算法在第一个测试中确定年份不是闰年，它可以返回主算法，传达这一事实。第二个测试只有在年份确实能被100整除时才会执行。同样，最后一个测试实际上只是第二个测试的“否则”情况。如果第二个测试没有返回，那么我们知道年份必须能被400整除。一旦我们将这些简化的测试转换为四年级学生知道如何执行的步骤，我们就可以编写子算法，如果年份是闰年则返回true，否则返回false。让我们称这个子算法为IsLeapYear，并在名称旁边的括号中放置要测试的年份。

### IsLeapYear(year)

```
Divide the year by 4
If the remainder isn't 0
RETURN with false (We know the year is not a leap year)
Divide the year by 100 (To get to this step, the year must be divisible by 4)
If the remainder isn't 0
RETURN true
(We know the year is a leap year)

Divide the year by 400
If the remainder isn't 0
RETURN false
(We know the year is not a divisible-by-400 leap year)
(To get to this point, the year is divisible by 400)
RETURN true
(The year is a divisible-by-400 leap year)
```

剩下的唯一部分是编写结果。如果IsLeapYear返回true，那么我们写年份是闰年；否则，我们写它不是闰年。现在我们可以为这个问题编写完整的算法了。

### 主算法

- 提示用户输入一个四位年份
- 读取年份
- 如果 IsLeapYear(year)
- 写年份是闰年
- 否则
- 写年份不是闰年

这个算法不仅清晰、简洁、易于遵循，而且当你读完接下来的几章后，你会发现它很容易翻译成C++程序。我们在此呈现该程序，以便你可以将其与算法进行比较。你不需要知道如何读取C++程序就可以开始看到相似之处。请注意，符号%是C++用来计算余数的，//和行尾之间出现的任何内容都是编译器忽略的注释。

```
// LeapYear program
// This program inputs a year and prints whether the year
// is a leap year
////////////////////////////////////////////////////////
#include <iostream> // Access output stream
using namespace std;
bool IsLeapYear( int year ); // Prototype for subalgorithm
int main()
{
int year; // Year to be tested
cout << "Enter a year AD, for example, 1997."
<< endl; // Prompt for input
cin >> year;             // Read year

if (IsLeapYear(year))    // Test for leap year
    cout << year << " is a leap year." << endl;
else
    cout << year << " is not a leap year." << endl;

return 0;                // Indicate successful completion
}
```

```
//******************************************
bool IsLeapYear( int year )
// IsLeapYear returns true if year is a leap year and
// false otherwise.
{
    if (year % 4 != 0)    // Is year not divisible by 4?
        return false;     // If so, can't be a leap year
                         // Must be divisible by 4 at this point
    if (year % 100 != 0)  // Is year not a multiple of 100?
        return true;      // If so, is a leap year
                         // Must be divisible by 100 at this point
    if (year % 400 != 0)  // Is year not a multiple of 400?
        return false;     // If so, is not a leap year
                         // Must be divisible by 400 at this point
    return true;          // Is a leap year
}
```

以下是测试运行的输入和输出：

![](img/072322c3be4443731901ac3fb2a79d1a_63_0.png)

## 摘要

打开电视坐下来观看，我们觉得理所当然。电视是我们用来丰富生活的一种通信工具。计算机正变得和电视一样普遍，只是我们生活中正常的一部分。和电视一样，计算机基于复杂的原理，但设计用于易于使用。

计算机很“笨”；必须告诉它该做什么。真正的计算机错误极为罕见（通常是由于组件故障或电气故障引起的）。因为我们告诉计算机该做什么，计算机生成的输出中的大多数错误实际上是人为错误。

计算机编程是为计算机规划一系列步骤的过程。它涉及问题解决阶段和实现阶段。分析问题后，我们开发并测试一个通用解决方案（算法）。当我们用高级编程语言编写它时，这个通用解决方案就变成了具体的解决方案——我们的程序。构成我们程序的指令序列随后被编译成机器码，即计算机使用的语言。在测试期间纠正出现的任何错误（“bug”）后，我们的程序即可使用。

一旦我们开始使用程序，它就进入了维护阶段。维护涉及纠正程序使用过程中发现的任何错误，并更改程序以反映用户要求的变化。

在电子计算机中，数据和指令表示为二进制数（仅由1和0组成的数字）。将数据和指令转换为计算机可用形式的过程称为编码。

编程语言反映了计算机可以执行的操作范围。编程语言中的基本控制结构——顺序、选择、循环和子程序——基于这些基本操作。在本教材中，你将学习使用名为C++的高级编程语言编写程序。

计算机由六个基本部分组成：存储器、算术/逻辑单元、控制单元、输入和输出设备以及辅助存储设备。算术/逻辑单元和控制单元合称为中央处理器。计算机的物理部件称为硬件。由计算机执行的程序称为软件。

系统软件是一组旨在简化用户/计算机界面的程序。它包括编译器、操作系统和编辑器。

计算机专业人员遵循一套职业道德，就像其他职业的成员一样。只有在获得许可的情况下复制软件、在使用他人代码时向其他程序员致谢、保护机密数据的隐私、只有在获得许可的情况下使用计算机资源，以及仔细设计我们的程序以使其正确运行，都是我们的责任之一。

问题解决是编程过程不可或缺的一部分。虽然你可能很少有编程计算机的经验，但你有大量解决问题的经验。关键是停下来思考你使用哪些策略来解决问题，然后使用这些策略来制定可行的算法。这些策略包括提问、寻找熟悉的事物、通过类比解决问题、应用手段-目的分析、将问题分解为子问题、使用小问题的现有解决方案来解决较大的问题、合并解决方案，以及改写问题以克服思维定势。

当今计算机在科学、工程、商业、政府、医学、消费品和艺术领域得到广泛应用。学习使用C++编程可以帮助你有效地使用这个强大的工具。

## 快速检查答案

快速检查旨在帮助你判断是否已实现每章开头设定的目标。如果你理解本章内容，每个问题的答案应该相当明显。阅读问题后，将你的回答与章末列出的答案进行核对。如果你不知道答案或不理解提供的答案，请转到问题末尾列出的页面复习材料。

