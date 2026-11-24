

```
Divide the year by 100
IF the remainder is 0
then the year is not a leap year
Divide the year by 400
IF the remainder is 0
then the year is a leap year
```

这些步骤单独来看令人困惑。当年份能被400整除时，它也能被100整除，因此我们有一个测试说它是闰年，另一个测试说它不是。我们需要做的是将步骤视为构建块并将它们组合起来。在这样的情况下，我们可以使用的一种操作是检查条件是否不存在。例如，如果年份能被4整除但不能被100整除，那么它必须是闰年。如果它能被100整除但不能被400整除，那么它肯定不是闰年。因此，第三步（检查年份能被4整除时的异常情况）扩展为以下三个测试：

### Checking for exceptions revised

```
IF the year is not divisible by 100
then it is a leap year
IF the year is divisible by 100 but not by 400
then it is not a leap year
IF the year is divisible by 400
then it is a leap year
```

我们可以简化第二个测试，因为检查是否能被100整除只是第一个测试的相反情况——如果子算法在第一个测试中确定年份不是闰年，它可以返回到主算法，传达这一事实。只有当年份确实能被100整除时，才会执行第二个测试。同样，最后一个测试实际上只是第二个测试的“否则”情况。如果第二个测试没有返回，那么我们知道年份必须能被400整除。一旦我们将这些简化的测试转换为四年级学生知道如何执行的步骤，我们就可以编写子算法，如果年份是闰年则返回true，否则返回false。让我们将这个子算法命名为IsLeapYear，并在名称旁边的括号中放入要测试的年份。

### IsLeapYear(year)

```
Divide the year by 4
IF the remainder isn't 0
RETURN with false       (We know the year is not a leap year)
```

| 将年份除以100 | (要到达此步骤，年份必须能被4整除) |
| 如果余数不是0 | (我们知道年份是闰年) |
| 返回 true | |
| 将年份除以400 | (要到达此步骤，年份必须能被100整除) |
| 如果余数不是0 | (我们知道年份不是能被400整除的闰年) |
| 返回 false | |
| 返回 true | (要到达此点，年份能被400整除) |
| | (年份是能被400整除的闰年) |

剩下的唯一部分是写出结果。如果IsLeapYear返回true，那么我们写出年份是闰年；否则，我们写出它不是闰年。现在我们可以为这个问题编写完整的算法了。

### Main Algorithm

```
Prompt the user to enter a four-digit year
Read the year
If IsLeapYear(year)
Write year is a leap year
ELSE
Write year is not a leap year
```

这个算法不仅清晰、简洁、易于遵循，而且当你学完接下来的几章后，你会发现它很容易翻译成C++程序。我们在此展示该程序，以便你可以将其与算法进行比较。你不需要知道如何读取C++程序就能开始看到相似之处。请注意，符号%是C++用来计算余数的，而//和行尾之间出现的任何内容都是编译器忽略的注释。

```
// LeapYear program
// This program inputs a year and prints whether the year
// is a leap year
//************************************************************
#include <iostream>        // Access output stream
using namespace std;
bool IsLeapYear( int year ); // Prototype for subalgorithm
int main()
{
   int year;               // Year to be tested
   cout << "Enter a year AD, for example, 1997." // Prompt for input
        << endl;
   cin >> year;            // Read year
   if (IsLeapYear(year))   // Test for leap year
      cout << year << " is a leap year." << endl;
   else
      cout << year << " is not a leap year." << endl;
   return 0;               // Indicate successful completion
}
//************************************************************
bool IsLeapYear( int year )
// IsLeapYear returns true if year is a leap year and
// false otherwise.
{
   if (year % 4 != 0)      // Is year not divisible by 4?
      return false;        // If so, can't be a leap year
   if (year % 100 != 0)    // Must be divisible by 4 at this point
      return true;         // Is year not a multiple of 100?
   if (year % 400 != 0)    // Is year not a multiple of 400?
      return false;        // If so, is not a leap year
   return true;            // Is a leap year
}
```

以下是测试运行的输入和输出：

![](img/bd41361c8cd4e736eeb035c1237fbe0f_83_0.png)

## Summary

我们打开电视坐下来观看，觉得理所当然。电视是我们用来丰富生活的一种通信工具。计算机正变得和电视一样普遍，只是我们生活中正常的一部分。和电视一样，计算机基于复杂的原理，但设计用于易于使用。

计算机很“笨”；必须告诉它该做什么。真正的计算机错误极为罕见（通常是由于组件故障或电气故障引起的）。因为我们告诉计算机该做什么，所以计算机生成的输出中的大多数错误实际上是人为错误。

计算机编程是为计算机规划一系列步骤遵循的过程。它涉及问题解决阶段和实现阶段。分析问题后，我们开发并测试一个通用解决方案（算法）。当我们用高级编程语言编写它时，这个通用解决方案就变成了具体的解决方案——我们的程序。构成我们程序的指令序列随后被编译成机器码，即计算机使用的语言。在测试期间纠正出现的任何错误（“bugs”）后，我们的程序即可使用。

一旦我们开始使用程序，它就进入了维护阶段。维护涉及纠正程序使用过程中发现的任何错误，并更改程序以反映用户需求的变化。

在电子计算机中，数据和指令被表示为二进制数（仅由1和0组成的数字）。将数据和指令转换为计算机可用形式的过程称为编码。

编程语言反映了计算机可以执行的操作范围。编程语言中的基本控制结构——顺序、选择、循环和子程序——都基于这些基本操作。在本教材中，你将学习使用名为C++的高级编程语言编写程序。

计算机由六个基本部分组成：存储器、算术/逻辑单元、控制单元、输入和输出设备以及辅助存储设备。算术/逻辑单元和控制单元合称为中央处理器。计算机的物理部件称为硬件。由计算机执行的程序称为软件。

系统软件是一组旨在简化用户/计算机界面的程序。它包括编译器、操作系统和编辑器。

计算机专业人员遵循一套职业道德，就像其他行业的成员一样。只有在获得许可的情况下复制软件、在使用他人代码时向其他程序员致谢、保护机密数据的隐私、只有在获得许可的情况下使用计算机资源，以及仔细设计我们的程序以确保其正确运行，都是我们的责任之一。

问题解决是编程过程不可或缺的一部分。虽然你可能很少有编程计算机的经验，但你有大量解决问题的经验。关键是停下来思考你使用哪些策略来解决问题，然后利用这些策略制定可行的算法。这些策略包括提问、寻找熟悉的事物、通过类比求解、应用目标-手段分析、将问题分解为子问题、使用小问题的现有解决方案来解决较大问题（分解为子问题）、合并解决方案，以及改写问题以克服思维定势。

当今，计算机在科学、工程、商业、政府、医学、消费品和艺术领域广泛应用。学习用C++编程可以帮助你有效地使用这个强大的工具。

## Quick Check Answers

快速检查旨在帮助你判断是否已实现每章开头设定的目标。如果你理解了本章内容，每个问题的答案应该都很明显。读完一个问题后，将你的回答与章末列出的答案进行核对。如果你不知道答案或不理解提供的答案，请转到问题末尾列出的页面复习材料。

- 1.1.1 一个计算机程序。
- 1.1.2 不，计算机并不智能。人类必须分析问题并创建一系列用于解决问题的指令。计算机可以一遍又一遍地重复该指令序列。
- 1.1.3 算法可以用任何语言编写，以便由

