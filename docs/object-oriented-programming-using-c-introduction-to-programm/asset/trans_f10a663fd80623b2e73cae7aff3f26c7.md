

图 14-9 中所示的 Employee 类 convertBitsToInt() 函数使用二进制系统列值从单独的位字段构造一个整数。

```cpp
#include<iostream>
using namespace std;
int main()
{
    const int NUM_EMPS = 3;
    const unsigned int DENTAL_LIFE_AND_BONDS = 44;
    Employee emps[NUM_EMPS];
    int x;
    unsigned codes;
    for(x = 0; x < NUM_EMPS; ++x)
        emps[x].setFields();
    cout << endl << "Employee summary:" << endl;
    for(x = 0; x < NUM_EMPS; ++x)
    {
        emps[x].showEmployee();
        codes = emps[x].convertBitsToInt();
        cout << " " << codes << endl;
        // 44 is the code for dental insurance, life
        // insurance, and savings bonds only
        if(codes == DENTAL_LIFE_AND_BONDS)
            cout << " Special combination!" << endl;
    }
    return 0;
}
```

图 14-9 使用 Employee 类的 main() 函数

图 14-9 包含一个使用 Employee 类的 main() 函数。声明了一个 Employee 对象数组，并在 for 循环中从键盘为每个 Employee 赋值。第二个 for 循环显示每个 Employee 从键盘输入的值，包括计算出的代码值。该程序查找已选择牙科保险、人寿保险和储蓄债券选项（且未选择其他选项）的 Employee，将每个 Employee 的计算代码与值 44 进行比较，并为相应的 Employee 显示一条消息。图 14-10 显示了程序的典型执行。从输出可以看出，每个 Employee 的位字段值对应一个十进制数字，并且任何位字段值等于 44 的 Employee（仅示例执行中的第一个 Employee）都会收到“Special combination!”消息。

```
C:\Windows\system32\cmd.exe
Enter ID number 312
Enter 1 or 0 for yes or no to each of the following questions.
Is Employee full time? 0
Medical insurance? 0
Dental insurance? 1
Life insurance? 1
Union? 0
Vacation days? 1
Retirement plan? 0
Charitable contribution? 0
Enter ID number 425
Enter 1 or 0 for yes or no to each of the following questions.
Is Employee full time? 1
Medical insurance? 1
Dental insurance? 1
Life insurance? 1
Union? 1
Vacation days? 1
Retirement plan? 1
Charitable contribution? 1
Enter ID number 581
Enter 1 or 0 for yes or no to each of the following questions.
Is Employee full time? 0
Medical insurance? 0
Dental insurance? 1
Life insurance? 1
Union? 0
Savings bond? 0
Retirement plan? 0
Charitable contribution? 0
ID #312 00101100 44
ID #425 11111111 255
ID #581 00001110 12
Press any key to continue.
```

图 14-10 图 14-9 中程序的典型执行

## 两真一假：将一组位字段转换为整数值

- 1. 当在对象的位字段中存储 0 和 1 时，可以将它们视为单个字段，也可以视为一个整体。
- 2. 两个位被置位的无符号整数的十进制值为 2。
- 3. 使用位组合的十进制值进行比较通常比测试单个位更容易编写，尽管更晦涩难懂。

错误的陈述是 #2。两个位被置位或清除的无符号整数的十进制值可能因位的位置而异。例如，二进制值 00001001 的值为 9，而 00000110 的值为 6。

## 使用掩码的按位与运算符

将对象的位字段与十进制值进行比较，在查找具有特定存储模式的对象时很高效。但是，当要选择具有多种可能模式的对象时，工作会变得更加困难。例如，假设你想查找携带任何类型保险（医疗、牙科或人寿）的所有 Employee。具有这三项扣款且无其他扣款的 Employee 的位值如图 14-11 所示。这样的 Employee 具有组合位值，等于十进制数 14。但是，如果你想查找所有为任何类型保险扣款的 Employee，则不能只将 Employee 的代码值与 14 进行比较。许多其他 Employee 组合也包含三种保险类型中至少一种的“置位”位，但还包含其他位。例如，全职且为三种保险类型扣款但不扣除其他款项的 Employee 由 00001111（即 15）表示。另一个不是全职但扣除每种可能款项（包括所有三种保险扣款）的 Employee 由 11111110（即 254）表示。此外，有些 Employee 选择医疗保险选项，但不选择牙科或人寿保险。有些人只选择人寿保险，等等。有许多数字组合，其中三个保险字段至少有一个是 1，如果要将 Employee 与包含三个保险字段中至少一个的每个可能有效组合进行比较，需要许多 if 语句。

| 字段 | 位值 | 列值 |
|------|------|------|
| isFullTime | 0 | 128 |
| deductMedicalInsurance | 0 | 64 |
| deductDentalInsurance | 0 | 32 |
| deductLifeInsurance | 0 | 16 |
| deductUnionDues | 1 | 8 |
| deductSavingBonds | 1 | 4 |
| deductRetirementBonds | 1 | 2 |
| deductCharitableContribution | 0 | 1 |

8 + 4 + 2 = 14

图 14-11 拥有三种保险但无其他扣款的 Employee 表示

C++ 为你提供了一组特殊的运算符，称为按位运算符，可用于刚才描述的这类情况。按位运算符允许你操作整数或字符值的单个位。其中一个运算符是按位与运算符，写作单个与符号 (&)。你已经通过在两个布尔表达式之间放置两个与符号使用过逻辑与运算符（有时简称为与运算符，不带逻辑形容词）。例如，以下 C++ 语句在两个条件都为真时显示一条消息——gradePoint 至少为 3.0，且 creditsEarned 至少为 30。

```cpp
if (gradePoint >= 3.0 && creditsEarned >=30)
    cout << "Eligible for honor society";
```

按位与运算符不比较变量值。相反，它比较其两个操作数的单个位，并根据位值生成结果。结果值在两个按位与操作数都包含 1 的任何列位置中包含 1；结果值在所有其他位位置中包含 0。例如，假设 value1 包含位模式 10101010，value2 包含位模式 00001111。图 14-12 显示表达式 result = value1 & value2; 如何求值。

| value1 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
|--------|---|---|---|---|---|---|---|---|
| value2 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| result | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 |

图 14-12 对两个值使用按位与运算符

> **注意** 在 C++ 中，与符号是多态的，因为它在两个操作数之间使用时具有一种含义（按位与运算符），而在变量左侧使用时具有另一种含义（地址运算符）。换句话说，& 是一个重载运算符。

图 14-12 显示，value1 的最右列包含 0，value2 的最右列包含 1。因为两个操作数 value1 和 value2 在最右列都不包含 1，所以结果的最右位是 0。（换句话说，false AND true 结果为 false。）图 14-12 还显示，value1 和 value2 在倒数第二列都包含 1。因此，结果字段在其对应列中也包含 1。换句话说，如果两个操作数在某列中都包含 1，则结果也包含 1；如果任一或两个操作数在某列中包含 0，则结果也包含 0。

按位运算符的常见用途是创建掩码。掩码是一种用于从其他变量中过滤值的值。图 14-13 显示了三个可能的 Employee 对象，以及使用设置为 00001110 的 ALLINSURANCE 掩码对其位值进行掩码处理后的结果。图 14-13 中显示的前两个 Employee 对象至少携带一种保险。尽管这两个 Employee 的按位与运算结果不同，但两种运算都产生非零值。图 14-13 中表示的第三个 Employee 不携带任何保险。当此 Employee 的位值与 ALLINSURANCE 进行按位与比较时，结果为零，因为没有位字段使得 Employee 和掩码在同一位置都持有 1。

