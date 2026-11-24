

## 桩函数与驱动程序

假设你得到了一个模块的代码，而你的工作是对其进行测试。你会如何独立测试单个模块？首先，它必须被某个东西调用（除非它是 main）。其次，它可能会调用你无法使用的其他模块。要测试该模块，你必须填补这些缺失的环节。

当模块包含对其他模块的调用时，我们可以编写称为桩函数的虚拟函数来满足这些调用。

桩函数 协助测试程序部分的虚拟函数。桩函数与被测试程序部分实际会调用的函数具有相同的名称和接口，但功能通常简单得多。

驱动程序 用于调用被测试函数的简单 main 函数。使用驱动程序可以直接控制测试过程。

桩函数通常由一条输出语句组成，用于打印诸如“函数某某某刚刚被调用”之类的消息。尽管桩函数是虚拟的，但它允许我们确定该函数是否在 main 或其他函数中被正确调用。

桩函数还可以用于打印传递给它的一组值；此输出告诉我们被测试模块是否提供了正确的信息。有时，桩函数会为其引用参数赋予新值，以模拟读取数据或计算结果，从而为调用模块提供继续工作所需的内容。因为我们可以选择桩函数返回的值，所以我们可以更好地控制测试运行的条件。

下面是一个桩函数，它通过返回任意选择的字符串来模拟 Profile 程序中的 Name 函数：

```
string Name()
// Stub for Name function in the Profile program
{
   cout << "Name was called here. Returning \"John J. Smith\"."
        << endl;
   return "John J. Smith";
}
```

这个桩函数比它模拟的函数更简单，这很典型，因为使用桩函数的目的是为测试模块提供一个简单、可预测的环境。

除了为模块内的每个调用提供桩函数外，你还必须提供一个虚拟程序——驱动程序——来调用模块本身。驱动程序包含调用被测试模块所需的最少代码。

通过用驱动程序和桩函数包围模块，你可以完全控制其执行条件。这使我们能够测试可能揭示错误的不同情况和组合。你为模块编写测试计划，然后驱动程序实现该测试计划。

下面是 Profile 程序中 EvaluateCholesterol 函数的测试计划和驱动程序。此测试计划基于编写该函数时使用的解释准则。每个类别只取一次。案例研究后续练习 1 要求你确定此测试计划是否充分。

### EvaluateCholesterol 函数的测试计划

| 测试原因 | 输入 | 预期输出 | 观察 |
| :--- | :--- | :--- | :--- |
| HDL 过低 | 39, 99 | HDL 过低<br>LDL 最佳<br>HDL 与 LDL 的比率良好 | |
| HDL 正常 | 59, 99 | HDL 正常<br>LDL 最佳<br>HDL 与 LDL 的比率良好 | |
| HDL 优秀 | 69, 99 | HDL 优秀<br>LDL 最佳<br>HDL 与 LDL 的比率良好 | |
| LDL 最佳 | 39, 99 | HDL 过低<br>LDL 最佳<br>HDL 与 LDL 的比率良好 | |
| LDL 接近最佳 | 39, 129 | HDL 过低<br>LDL 接近最佳<br>HDL 与 LDL 的比率良好 | |
| LDL 临界高 | 39, 159 | HDL 过低<br>LDL 临界高<br>HDL 与 LDL 的比率不佳 | |
| LDL 高 | 39, 189 | HDL 过低<br>LDL 高<br>HDL 与 LDL 的比率不佳 | |
| LDL 很高 | 39, 195 | HDL 过低<br>LDL 很高<br>HDL 与 LDL 的比率不佳 | |

```
********************************************************************
// This program provides an environment for testing the
// EvaluateCholesterol function in isolation from program Profile.
//********************************************************************
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;
void EvaluateCholesterol(ofstream&, string);

int main()
{
    ofstream healthProfile;
    healthProfile.open("Profile");
    string name = "John J. Smith";
    for (int test = 1; test < 8; test++)
        EvaluateCholesterol(healthProfile, name);
    healthProfile.close();
    return 0;
}
```

```
// *********************************************************
// EvaluateCholesterol(ofstream& healthProfile, string name)
// This function inputs HDL (good cholesterol) and LDL (bad
// cholesterol) and prints out a health message based on their
// values on file healthProfile.
// Pre: Input file has been successfully opened
{
    int HDL;
    int LDL;
    // Prompt for and enter HDL and LDL
    cout << "Enter HDL for " << name << ": ";
    cin >> HDL;
    cout << "Enter LDL for " << name << ": ";
    cin >> LDL;
    float ratio = static_cast<float>(HDL) /
                  static_cast<float>(LDL); // Calculate HDL to LDL ratio

    healthProfile << "Cholesterol Profile " << endl
                  << " HDL: " << HDL << " LDL: " << LDL << endl
                  << " Ratio: " << fixed << setprecision(4)
                  << ratio << endl;

    // Print message based on HDL value
    if (HDL < 40)
        healthProfile << " HDL is too low" << endl;
    else if (HDL > 60)
        healthProfile << " HDL is okay" << endl;
    else
        healthProfile << " HDL is excellent" << endl;

    // Print message based on LDL value
    if (LDL < 100)
        healthProfile << " LDL is optimal" << endl;
    else if (LDL < 130)
        healthProfile << " LDL is near optimal" << endl;
    else if (LDL < 160)
        healthProfile << " LDL is borderline high" << endl;
    else if (LDL < 190)
        healthProfile << " LDL is high" << endl;
    else
        healthProfile << " LDL is very high" << endl;

    if (ratio > 0.3)
        healthProfile << " Ratio of HDL to LDL is good"
                    << endl;
    else
        healthProfile << " Ratio of HDL to LDL is not good"
                    << endl;
}
```

驱动程序调用该函数八次，从而执行 if 语句中的各个点。以下是此代码的输入和输出：

### 输入

```
Enter HDL for John J. Smith: 39
Enter LDL for John J. Smith: 99
Enter HDL for John J. Smith: 59
Enter LDL for John J. Smith: 99
Enter HDL for John J. Smith: 69
Enter LDL for John J. Smith: 99
Enter HDL for John J. Smith: 39
Enter LDL for John J. Smith: 39
Enter HDL for John J. Smith: 39
Enter LDL for John J. Smith: 39
Enter HDL for John J. Smith: 129
Enter LDL for John J. Smith: 39
Enter HDL for John J. Smith: 159
Enter LDL for John J. Smith: 39
Enter HDL for John J. Smith: 189
Enter LDL for John J. Smith: 39
Enter HDL for John J. Smith: 195
```

### 输出

```
Cholesterol Profile
HDL: 39 LDL: 99
Ratio: 0.3939
HDL is too low
LDL is optimal
Ratio of HDL to LDL is good

Cholesterol Profile
HDL: 59 LDL: 99
Ratio: 0.5960
HDL is okay
LDL is optimal
Ratio of HDL to LDL is good

Cholesterol Profile
HDL: 69 LDL: 99
Ratio: 0.6970
HDL is excellent
LDL is optimal
Ratio of HDL to LDL is good

Cholesterol Profile
HDL: 39 LDL: 99
Ratio: 0.3939
HDL is too low
LDL is optimal
Ratio of HDL to LDL is good

Cholesterol Profile
HDL: 39 LDL: 129
Ratio: 0.3023
HDL is too low
LDL is near optimal
Ratio of HDL to LDL is good

Cholesterol Profile
HDL: 39 LDL: 159
Ratio: 0.2453
HDL is too low
LDL is borderline high
Ratio of HDL to LDL is not good

Cholesterol Profile
HDL: 39 LDL: 189
Ratio: 0.2063
HDL is too low
LDL is high
Ratio of HDL to LDL is not good

Cholesterol Profile
HDL: 39 LDL: 195
Ratio: 0.2000
HDL is too low
LDL is very high
Ratio of HDL to LDL is not good
```

桩函数和驱动程序是团队编程环境中的重要工具。采用这种方法，程序员开发总体设计以及模块之间的接口。然后，每位程序员设计并编写一个或多个模块，并使用驱动程序和桩函数来测试代码。当所有模块都已编写和测试后，它们将被组装成一个应该可以正常运行的程序。

要使团队编程取得成功，必须明确定义所有模块接口，并且编写的模块必须严格遵守这些接口的规范。显然，在团队编程情况下，必须小心避免全局变量引用，因为不可能让每个人都知道团队中其他人正在如何使用每个变量。

## 测试和调试提示

- 1. 确保用作函数参数的变量在进行函数调用的块中声明。
- 2. 仔细定义前置条件、后置条件和参数列表以消除副作用。仅在函数中使用的变量应声明为局部变量。不要在程序中使用全局变量。（例外：可以全局引用 cin 和 cout。）

