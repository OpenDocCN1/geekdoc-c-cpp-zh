

## EvaluateCholesterol 函数的测试计划

```cpp
string Name()
// Stub for Name function in the Profile program
{
    cout << "Name was called here. Returning \"John J. Smith\"." << endl;
    return "John J. Smith";
}
```

这个存根比它所模拟的函数更简单，这很典型，因为使用存根的目的是为测试模块提供一个简单、可预测的环境。

除了为模块中的每个调用提供存根外，还必须提供一个虚拟程序——驱动程序——来调用模块本身。驱动程序包含调用被测试模块所需的最少代码。

通过用驱动程序和存根包围模块，您可以完全控制其执行条件。这样可以测试可能揭示错误的不同情况和组合。您为模块编写测试计划，然后由驱动程序实现该测试计划。

以下是 **Profile** 程序中 **EvaluateCholesterol** 函数的测试计划和驱动程序。此测试计划基于编写函数时使用的解释指南。每个类别只取一次。案例研究后续练习 1 要求您确定此测试计划是否充足。

| 测试原因 | 输入 | 预期输出 | 观察结果 |
|---|---|---|---|
| HDL 过低 | 39, 99 | HDL 过低<br>LDL 最佳<br>HDL 与 LDL 的比率良好 | |
| HDL 正常 | 59, 99 | HDL 正常<br>LDL 最佳<br>HDL 与 LDL 的比率良好 | |
| HDL 优秀 | 69, 99 | HDL 优秀<br>LDL 最佳<br>HDL 与 LDL 的比率良好 | |
| LDL 最佳 | 39, 99 | HDL 过低<br>LDL 最佳<br>HDL 与 LDL 的比率良好 | |
| LDL 接近最佳 | 39, 129 | HDL 过低<br>LDL 接近最佳<br>HDL 与 LDL 的比率良好 | |
| LDL 临界高 | 39, 159 | HDL 过低<br>LDL 临界高<br>HDL 与 LDL 的比率不佳 | |
| LDL 过高 | 39, 189 | HDL 过低<br>LDL 过高<br>HDL 与 LDL 的比率不佳 | |
| LDL 非常高 | 39, 195 | HDL 过低<br>LDL 非常高<br>HDL 与 LDL 的比率不佳 | |

```cpp
// *****************************************************
// This program provides an environment for testing the
// EvaluateCholesterol function in isolation from program Profile.
// *****************************************************
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;
void EvaluateCholesterol(ofstream&, string);

int main()
{
    ofstream healthProfile;
    healthProfile.open("Profile:");
    string name = "John J. Smith";
    for (int test = 1; test < 8; test++)
        EvaluateCholesterol(healthProfile, name);
    healthProfile.close();
    return 0;
}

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

驱动程序调用该函数八次，从而执行 if 语句中的各个分支。以下是此代码的输入和输出：

### 输入

```
Enter HDL for John J. Smith: 39
Enter LDL for John J. Smith: 99
Enter HDL for John J. Smith: 59
Enter LDL for John J. Smith: 99
Enter HDL for John J. Smith: 69
Enter LDL for John J. Smith: 99
Enter HDL for John J. Smith: 39
Enter LDL for John J. Smith: 99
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

存根和驱动程序是团队编程环境中的重要工具。采用这种方法，程序员开发总体设计和模块之间的接口。然后，每位程序员设计并编码一个或多个模块，并使用驱动程序和存根来测试代码。当所有模块都已编码和测试后，它们会被组装成一个应该可以正常运行的程序。

要使团队编程成功，必须明确定义所有模块接口，并且编码的模块必须严格遵守这些接口的规范。显然，在团队编程中必须小心避免全局变量引用，因为不可能让每个人都知道团队中其他人正在如何使用每个变量。

## 测试和调试提示

- 1. 确保用作函数参数的变量在进行函数调用的块中声明。
- 2. 仔细定义前置条件、后置条件和参数列表以消除副作用。仅在函数中使用的变量应声明为局部变量。不要在程序中使用全局变量。（例外：全局引用 `cin` 和 `cout` 是可以接受的。）
- 3. 如果编译器显示诸如 UNDECLARED IDENTIFIER 之类的消息，请检查标识符是否拼写错误（以及它是否确实已声明）、标识符是否在被引用之前声明，以及标识符的作用域是否包含对它的引用。
- 4. 如果打算使用与非本地名称相同的本地名称，请注意局部声明中的拼写错误会造成严重后果。C++ 编译器不会报错，但会导致对本地名称的每个引用都指向非本地名称。
- 5. 请记住，同一标识符不能同时用于函数的参数列表和最外层的局部声明中。
- 6. 对于带返回值的函数，请确保函数头和原型以正确的函数返回值数据类型开头。
- 7. 对于带返回值的函数，不要忘记使用语句

```
return Expression;
```

来返回函数值。确保表达式的类型正确，否则将发生隐式类型强制转换。
- 8. 请记住，对带返回值的函数的调用是表达式的一部分，而对 void 函数的调用是一条独立的语句。（不过，C++ 通过允许您像调用 void 函数一样调用带返回值的函数并忽略返回值，弱化了这一区别。在此处要小心。）
- 9. 一般来说，不要在带返回值的函数的参数列表中使用引用参数。但是，当 I/O 流对象作为参数传递时，必须使用引用参数。
- 10. 如有必要，请使用系统的调试器（或使用调试输出语句）来确定何时调用函数以及函数是否正在正确执行。可以在函数调用前立即显示参数的值（以显示传入的值）和函数调用后立即显示

