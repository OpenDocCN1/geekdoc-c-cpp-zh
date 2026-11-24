

## 打印状态消息

问题并未确切说明消息应是什么，除了报告状态之外。何不打印一条适当的消息来稍微美化一下输出，并附带状态呢。

| 状态 | 消息 |
| :--- | :--- |
| 体重不足 | 喝杯奶昔。 |
| 正常 | 喝杯牛奶。 |
| 超重 | 喝杯冰红茶。 |
| 肥胖 | 请咨询医生。 |

```
Print "Your body mass index is", bodyMassIndex, ". "
Print "Interpretation and instructions."
IF bodyMassIndex <20
Print "Underweight: Have a milk shake."
ELSE IF bodyMassIndex <= 25
Print "Normal: Have a glass of milk."
ELSE IF bodyMassIndex <= 30
Print "Overweight: Have a glass of iced tea."
ELSE
Print "Obese: See your doctor."
```

## 模块结构图

![](img/bd41361c8cd4e736eeb035c1237fbe0f_320_0.png)

```cpp
// ****** Program
// BMI Program
// This program calculates the body mass index (BMI) given a weight
// in pounds and a height in inches and prints a health message
// based on the BMI. Input in English measures.
// ****************************************************************

#include <iostream>
using namespace std;

int main()
{
   const int BMI_CONSTANT = 703; // Constant in nonmetric formula
   float weight;                 // Weight in pounds
   float height;                 // Height in inches
   float bodyMassIndex;          // Appropriate BMI
   bool dataAreOK;               // True if data are nonnegative

   // Prompt for and input weight and height
   cout << " Enter your weight in pounds. " << endl;
   cin >> weight;
   cout << " Enter your height in inches. " << endl;
   cin >> height;

   // Test data
   if (weight < 0 || height < 0)
      dataAreOK = false;
   else
      dataAreOK = true;

   if (dataAreOK)
   {
      // Calculate body mass index
      bodyMassIndex = weight * BMI_CONSTANT / (height * height);

      // Print message indicating status
      cout << " Your body mass index is " << bodyMassIndex
           << ". " << endl;
      cout << " Interpretation and instructions. " << endl;

      if (bodyMassIndex < 20)
         cout << " Underweight: Have a milk shake." << endl;
      else if (bodyMassIndex < 25)
         cout << " Normal: Have a glass of milk." << endl;
      else if (bodyMassIndex < 30)
         cout << " Overweight: Have a glass of iced tea." << endl;
      else
         cout << " Obese: See your doctor." << endl;
   }
   else
      cout << " Invalid data; weight and height must be positive."
           << endl;

   return 0;
}
```

```
Enter your weight in pounds.
132
Enter your height in inches.
63
Your body mass index is 23.3802.
Interpretation and instructions.
Normal: Have a glass of milk.
```

以下是使用不同身高和体重以及好坏数据运行的输出示例。

```
Enter your weight in pounds.
145
Enter your height in inches.
63
Your body mass index is 25.6828.
Interpretation and instructions.
Overweight: Have a glass of iced tea.
```

```
Enter your weight in pounds.
175
Enter your height in inches.
63
Your body mass index is 30.9965.
Interpretation and instructions.
Obese: See your doctor.
```

```
Enter your weight in pounds.
175
Enter your height in inches.
63
Your body mass index is 26.6058.
Interpretation and instructions.
Overweight: Have a glass of iced tea.
```

```
Enter your weight in pounds.
-100
Enter your height in inches.
64
Invalid data; weight and height must be positive.
```

![](img/bd41361c8cd4e736eeb035c1237fbe0f_323_0.png)

在本程序中，我们使用了易于理解但略显低效的嵌套 If 结构。我们在一条语句中为 dataAreOK 赋值，然后在下一条语句中对其进行测试。我们可以通过编写 dataAreOK = !(weight < 0 || height < 0) 来减少代码；根据德摩根定律，我们也可以将此语句写为

```
dataAreOK = (weight >= 0 && height >= 0);
```

事实上，我们可以通过消除变量 dataAreOK 并使用

```
if (weight >= 0 && height >= 0)
```

来替换

```
if (dataAreOK)
```

要让自己相信这三种变体都有效，请用一些测试数据手动尝试一下。如果所有这些语句的作用相同，你该如何选择使用哪一种？如果你的目标是效率，那么最后一种变体——主 If 语句中的复合条件——是最佳选择。如果你试图尽可能清晰地表达代码的功能，那么程序中展示的较长形式可能是最佳选择。其他变体介于两者之间。（有些人会发现主 If 语句中的复合条件不仅效率最高，而且最容易理解。）这里没有绝对的规则可循，但一般准则是力求清晰，即使需要牺牲一点效率。

## 测试与调试

在第 1 章中，我们讨论了计算机编程的问题求解阶段和实现阶段。测试是这两个阶段不可或缺的一部分。在这里，我们测试开发 BMI 程序所用过程的两个阶段。问题求解阶段的测试是在解决方案开发完成后、实施之前进行的。在实现阶段，我们在算法被翻译成程序后进行测试，并在程序成功编译后再次进行测试。编译本身构成了另一个自动执行的测试阶段。

## 问题求解阶段的测试：算法走查

## 确定前置条件和后置条件

要在问题求解阶段进行测试，我们需要对算法进行走查。对于功能分解中的每个模块，我们建立一个称为前置条件的断言和另一个称为后置条件的断言。前置条件是指在模块正确执行之前必须为真的断言。后置条件是指如果模块正确完成了其工作，则在模块执行后应为真的断言。要测试一个模块，我们“走查”算法步骤，以确认在给定的前置条件下，这些步骤能产生所需的后置条件。

**前置条件** 模块开始执行之前必须为真的断言。
**后置条件** 模块执行后应为真的断言。

我们的算法有五个模块：**main** 模块、获取数据、测试数据、计算 BMI 和打印状态消息。通常，**main** 模块没有前置条件。我们的 **main** 模块的后置条件是：在给定正确输入的情况下，它输出正确的结果。更具体地说，**main** 模块的后置条件如下：计算机已将两个实数值输入到 weight 和 height 中。

- 如果输入无效，则已打印错误消息；否则，已计算体重指数，并根据结果打印了适当的消息。

因为 获取数据 是算法中首先执行的模块，并且它不假设即将操作的变量中的内容，所以它没有前置条件。它的后置条件是已将两个实数值输入到 weight 和 height 中。

模块 测试数据 的前置条件是 weight 和 height 已被赋予有意义的值。它的后置条件是：如果 weight 和 height 中的值为非负数，则 dataAreOK 包含 true；否则，dataAreOK 包含 false。

模块 计算 BMI 的前置条件是 weight 和 height 包含有意义的值。它的后置条件是名为 dataAreOK 的变量包含 BMI 公式（weight * 703 / (height * height)）的计算结果。

模块 打印状态消息 的前置条件是 dataAreOK 包含 BMI 公式计算的结果。它的后置条件是：已打印适当的文档和 dataAreOK 中的值，并附带以下消息：如果 BMI 值小于 20，则为“Underweight: Have a milk shake.”；如果值小于或等于 26，则为“Normal: Have a glass of milk.”；如果值小于或等于 30，则为“Overweight: Have a glass of iced tea.”；如果值大于 30，则为“Obese: See your doctor.”。

下表总结了模块的前置条件和后置条件。在表中，我们在断言中使用 AND 及其通常含义——即逻辑 AND 运算。此外，“someVariable is assigned”这样的短语是断言 someVariable 已被赋予有意义值的简写方式。

| 模块 | 前置条件 | 后置条件 |
| :--- | :--- | :--- |
| 主模块 | | 已输入两个浮点数值，并且如果输入有效，则计算 BMI 公式并将值与适当消息一起打印；否则，已打印错误消息。 |
| 获取数据 | | 已输入 weight 和 height。 |
| 测试数据 | weight 和 height 已被赋值。 | 如果 weight 和 height 为非负数，则 dataAreOK 包含 true；否则，dataAreOK 包含 false。 |
| | weight 和 | |

