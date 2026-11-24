

## 健康档案

**问题：** 你的祖母刚从医生办公室回来，对用于评估她健康的所有数字感到困惑。护士给她称了体重，量了血压，记录了她化验单上的胆固醇水平，并让她坐下，因为医生马上就会来看她。半小时后医生进来，看了看你祖母的病历，微笑着说她没事。在查看给你祖母的报告时，你意识到可能有一个向患者解释这些信息的程序市场。你的软件工程课程有一个要交的项目，所以你决定编写一个正好做这件事的程序。

在说明该程序的输入和输出之前，你需要上网进行一些研究。你发现有两种重要的胆固醇：高密度脂蛋白（HDL：好）和低密度脂蛋白（LDL：坏）。两者的比率也很重要。你找到几个参考资料，为一系列HDL和LDL数值提供了解释。

你体重的解释取决于你的体重与体型的比率，即体重指数（BMI）。太好了！你已经有一个计算BMI的程序了。

血压由两个数值组成：收缩压和舒张压。谈到血压时，读数通常表示为“某值”除以“某值”，例如120/80。第一个数值是收缩压，第二个数值是舒张压。

现在，你有足够的信息来确定输入了。

**输入：** 患者姓名、HDL、LDL、体重（磅）、身高（英寸）、收缩压和舒张压。

**输出：** 患者姓名、每个输入值，以及胆固醇、体重和血压读数的解释将写入文件“Profile”。

**讨论：** 将此问题分解为任务非常简单直接。数据值被提示、输入和评估。唯一的问题是是一次性输入所有数据并进行评估，还是让每个评估模块输入其自己的数据。信息隐藏原则建议我们将数据收集过程嵌入到评估数据的模块中。

以下是你在网上关于胆固醇找到的解释：

| HDL | 解释 |
| --- | --- |
| < 40 | 过低 |
| ≥ 40 且 < 60 | 尚可 |
| ≥ 60 | 优秀 |

| LDL | 解释 |
| --- | --- |
| < 100 | 最佳 |
| ≥ 100 且 < 130 | 接近最佳 |
| ≥ 130 且 < 160 | 临界高 |
| ≥ 160 且 < 190 | 高 |
| ≥ 190 | 很高 |

## 问题解决案例研究

| HDL/LDL 比率 | 解释 |
| --- | --- |
| > 0.3 | 比率良好 |
| <= 0.3 | 比率不良 |

幸运的是，你已经有一个BMI计算器，只需去掉食物建议就可以将其转换为一个函数。那血压读数呢？同样，以下是你在网上关于血压读数找到的内容：

| 收缩压 | 解释 |
| --- | --- |
| < 120 | 最佳 |
| < 130 | 正常 |
| < 140 | 高正常 |
| < 160 | 1期高血压 |
| < 180 | 2期高血压 |
| >= 180 | 3期高血压 |

| 舒张压 | 解释 |
| --- | --- |
| < 80 | 最佳 |
| < 85 | 正常 |
| < 90 | 高正常 |
| < 100 | 1期高血压 |
| < 110 | 2期高血压 |
| >= 110 | 3期高血压 |

```
Main
Open output file
If output file not opened okay
    Write error message
    Return 1
Get name
Evaluate cholesterol
Evaluate BMI
Evaluate blood pressure
Close output file
```

```
Get Name (Out: String function value)
Prompt for first name
Get first name
Prompt for last name
Get last name
Prompt for middle initial
Get middle initial
return first + "." + middle + "." + last
```

### 评估胆固醇 (输入/输出: healthProfile; 输入: name)

- 提示输入姓名
- 获取数据
- 打印数据
- 根据图表评估输入
- 打印消息

姓名已添加到参数列表中，以便用户可以提示特定患者的数据。前两行可以直接翻译为C++。我们可以在评估时打印，因此这两项任务一起实现。

### 评估输入和打印 (输入: HDL, LDL)

```
IF (HDL < 40)
    Print on healthProfile " HDL is too low"
ELSE IF (HDL < 60)
    Print on healthProfile " HDL is okay"
ELSE
    Print on healthProfile " HDL is excellent"
IF (LDL < 100)
    Print on healthProfile " LDL is optimal"
ELSE IF (LDL < 130)
    Print on healthProfile " LDL is near optimal"
ELSE IF (LDL < 160)
    Print on healthProfile " LDL is borderline high"
ELSE IF (LDL < 190)
    Print on healthProfile " LDL is high"
ELSE
    Print on healthProfile " LDL is very high"
IF (ratio > 0.3)
    Print on healthProfile " Ratio of HDL to LDL is good" ;
ELSE
    Print on healthProfile " Ratio of HDL to LDL is not good"
```

评估BMI的算法在第5章中讨论过。我们可以在这里使用它，只需更改输出即可。评估血压的形式相同，因此我们将其开发留给你作为案例研究后续练习3。

哪些模块应该是函数，哪些应该内联编码？GetName 应该是一个带返回值的函数；评估胆固醇、评估 BMI 和评估血压应该是 void 函数。问题是评估输入和打印模块是否应该编码为单独的函数。如果我们使用一种允许在函数内嵌套函数的语言来编码此问题，良好的风格会建议我们将评估输入和打印模块作为单独的函数。但是，C++ 不允许。这些模块必须与调用它们的函数处于同一级别进行编码。因此它们将被内联编码。这样做的另一个原因是，评估胆固醇、评估 BMI 和评估血压是紧密耦合的函数，具有明确的目的和接口。

![](img/2f70687b46b1c97cd2f65c31b526af4b_470_0.png)

```
// *******************************************************
// Profile Program
// This program inputs a name, weight, height, blood pressure
// readings, and cholesterol values. Appropriate health messages
// are written for each of the input values on file healthProfile.
// *******************************************************

#include <fstream>
#include <iostream>
#include <string>
#include <iomanip>

using namespace std;

// Function prototypes
string Name();
// This function inputs a name and returns it in first,
// middle initial, and last order

void EvaluateCholesterol(ofstream& healthProfile, string name);
// This function inputs HDL (good cholesterol) and LDL (bad
// cholesterol) and prints out a health message based on their
// values on file healthProfile.
// Pre: Input file has been successfully opened

void EvaluateBMI(ofstream& healthProfile, string name);
// This function inputs weight in pounds and height in inches and
// calculates the body mass index (BMI), then prints a health message
// based on the BMI. Input is in English weights.
// Pre: Input file has been successfully opened
void EvaluateBloodPressure(ofstream& healthProfile, string name);
// This function gets blood pressure readings (systolic/diastolic)
// and prints out a health message based on those values
// on file healthProfile.
// Pre: Input file has been successfully opened
int main()
{
// Declare and open the output file
ofstream healthProfile;
healthProfile.open("Profile");
string name;
name = Name();
// Write Patient's name on output file
healthProfile << "Patient's name " << name << endl;
// Evaluate the patient's statistics
EvaluateCholesterol(healthProfile, name);
EvaluateBMI(healthProfile, name);
EvaluateBloodPressure(healthProfile, name);
healthProfile << endl;
healthProfile.close();
return 0;
}
```

```
string Name()
// This function inputs a name and returns it in first,
// middle initial, and last order
{
// Declare the patient's name
string firstName;
string lastName;
char middleInitial;
// Prompt for and enter the patient's name
cout << "Enter the patient's first name: ";
cin >> firstName;
cout << "Enter the patient's last name: ";
cin >> lastName;
cout << "Enter the patient's middle initial: ";
cin >> middleInitial;
return firstName + " " + middleInitial + ". " + lastName;
}

