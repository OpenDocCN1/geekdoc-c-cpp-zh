
放置在函数 `main` 之前或函数 `main` 内部。如果命名常量要在整个程序中使用，则通常将其放置在函数 `main` 之前。我们将在第 6 章进一步讨论在程序中放置命名常量的位置，届时我们将讨论用户定义的函数。在此之前，通常，我们将把命名常量放置在函数 `main` 之前，以便它们可以在整个程序中使用。

此程序只有一个函数，即函数 `main`，其函数体将包含所有编程指令。此外，程序需要变量来操作数据，这些变量将在函数 `main` 的函数体中声明。在函数 `main` 的函数体中声明变量的原因在第 6 章中有解释。函数 `main` 的函数体还将包含实现算法的 C++ 语句。因此，函数 `main` 的函数体具有以下形式：

```
int main()
{
   declare variables
   statements
   return 0;
}
```

要编写完整的长度转换程序，请遵循以下步骤：

- 1. 以文档注释开始程序。
- 2. 包含头文件（如果程序中使用了任何头文件）。
- 3. 声明命名常量。
- 4. 编写函数 `main` 的定义。

## 完整程序清单

```
//********************************************************************
// Author: D. S. Malik
//
// Program Convert Measurements: This program converts
// measurements in feet and inches into centimeters using
// the formula that 1 inch is equal to 2.54 centimeters.
//********************************************************************
//Header file
#include <iostream>
using namespace std;
//Named constants
const double CENTIMETERS_PER_INCH = 2.54;
const int INCHES_PER_FOOT = 12;

int main ()
{
    //Declare variables
    int feet, inches;
    int totalInches;
    double centimeters;

    //Statements: Step 1 - Step 7
    cout << "Enter two integers, one for feet and "
         << "one for inches. ";
    cin >> feet >> inches;
    cout << endl;
    cout << "The numbers you entered are " << feet
         << " for feet and " << inches
         << " for inches. " << endl;

    totalInches = INCHES_PER_FOOT * feet + inches;

    cout << "The total number of inches = "
         << totalInches << endl;

    centimeters = CENTIMETERS_PER_INCH * totalInches;

    cout << "The number of centimeters = "
         << centimeters << endl;

    return 0;
}
```

示例运行：在此示例运行中，用户输入被遮阴。

Enter two integers, one for feet, one for inches: 15 7

The numbers you entered are 15 for feet and 7 for inches.
The total number of inches = 187
The number of centimeters = 474.98

## 编程示例：找零

编写一个程序，以美分为单位输入任意零钱。然后，它应计算要返回的半美元、25美分硬币、10美分硬币、5美分硬币和1美分硬币的数量，尽可能多地返回半美元，然后按顺序返回25美分硬币、10美分硬币、5美分硬币和1美分硬币。例如，483美分应作为9个半美元、1个25美分硬币、1个5美分硬币和3个1美分硬币返回。

| 输入 | 以美分表示的零钱。 |
| 输出 | 等值的半美元、25美分硬币、10美分硬币、5美分硬币和1美分硬币的零钱。 |

## 问题分析与算法设计

假设给定的零钱为646美分。要计算半美元的数量，将646除以半美元的面值50，得到商12和余数46。商12即为半美元的数量，余数46即为剩余的零钱。

接下来，将剩余的零钱除以25以计算25美分硬币的数量。由于剩余零钱为46，除以25得到商1（即25美分硬币的数量）和余数21（即剩余的零钱）。此过程对10美分硬币和5美分硬币也适用。在整数除法中计算余数，使用取模运算符 %。

将此讨论应用于646美分，得到以下计算：

- 1. 零钱 = 646
- 2. 半美元数量 = 646 / 50 = 12
- 3. 剩余零钱 = 646 % 50 = 46
- 4. 25美分硬币数量 = 46 / 25 = 1
- 5. 剩余零钱 = 46 % 25 = 21
- 6. 10美分硬币数量 = 21 / 10 = 2
- 7. 剩余零钱 = 21 % 10 = 1
- 8. 5美分硬币数量 = 1 / 5 = 0
- 9. 1美分硬币数量 = 剩余零钱 = 1 % 5 = 1

此讨论转化为以下算法：

- 1. 获取以美分表示的零钱。
- 2. 计算半美元的数量。
- 3. 计算剩余的零钱。
- 4. 计算25美分硬币的数量。
- 5. 计算剩余的零钱。
- 6. 计算10美分硬币的数量。
- 7. 计算剩余的零钱。
- 8. 计算5美分硬币的数量。
- 9. 计算剩余的零钱，即为1美分硬币的数量。

## 变量

根据前面的讨论和算法，程序似乎需要变量来存储半美元、25美分硬币等的数量。然而，半美元、25美分硬币等的数量不会在后续计算中使用，因此程序可以直接输出这些值，而无需将每个值保存在变量中。唯一不断变化的是零钱，因此程序实际上只需要一个变量：

```
int change;
```

## 命名常量

为了计算等值零钱，程序使用半美元（50）、25美分硬币（25）、10美分硬币（10）和5美分硬币（5）的值进行计算。由于这些数据是特殊的，并且程序多次使用这些值，因此将它们声明为命名常量是合理的。使用命名常量也简化了程序的后续修改：

```
const int HALF_DOLLAR = 50;
const int QUARTER = 25;
const int DIME = 10;
const int NICKEL = 5;
```

## 主算法

根据前面的讨论，我们可以按如下方式设计主算法。在编写主算法步骤时，我们使用前面指定的变量和命名常量，并给出相应的 C++ 语句。

| 算法 | 相应的 C++ 语句 |
|---|---|
| 1. 提示用户输入。 | `cout << "Enter change in cents: ";` |
| 2. 获取输入。 | `cin >> change;` |
| 3. 通过在屏幕上显示输入的零钱来回显输入。 | `cout << "The change you entered is " << change << endl;` |
| 4. 计算并打印要返回的半美元数量。 | `cout << "The number of half-dollars to be returned " << "is " << change / HALF_DOLLAR << endl;` |
| 5. 计算剩余的零钱。 | `change = change % HALF_DOLLAR;` |
| 6. 计算并打印要返回的25美分硬币数量。 | `cout << "The number of quarters to be returned is " << change / QUARTER << endl;` |
| 7. 计算剩余的零钱。 | `change = change % QUARTER;` |
| 8. 计算并打印要返回的10美分硬币数量。 | `cout << "The number of dimes to be returned is " << change / DIME << endl;` |
| 9. 计算剩余的零钱。 | `change = change % DIME;` |
| 10. 计算并打印要返回的5美分硬币数量。 | `cout << "The number of nickels to be returned is " << change / NICKEL << endl;` |
| 11. 计算剩余的零钱。 | `change = change % NICKEL;` |
| 12. 打印剩余的零钱。 | `cout << "The number of pennies to be returned is " << change << endl;` |

## 完整程序清单

```
/* ***************
// Author: D. S. Malik
//
// Program Make Change: Given any amount of change expressed
// in cents, this program computes the number of half-dollars,
// quarters, dimes, nickels, and pennies to be returned,
// returning as many half-dollars as possible, then quarters,
// dimes, nickels, and pennies in that order.
// ***************************************************************
//Header file
#include <iostream>
using namespace std;
//Named constants
const int HALF_DOLLAR = 50;
const int QUARTER = 25;
const int DIME = 10;
const int NICKEL = 5;
int main()
{
    //Declare variable
    int change;
    //Statements: Step 1 - Step 12
    cout << "Enter change in cents: "; //Step 1
    cin >> change; //Step 2
    cout << endl;
    cout << "The change you entered is " << change
    << endl; //Step 3
    cout << "The number of half-dollars to be returned "
    << "is " << change / HALF_DOLLAR
    << endl; //Step 4
```
