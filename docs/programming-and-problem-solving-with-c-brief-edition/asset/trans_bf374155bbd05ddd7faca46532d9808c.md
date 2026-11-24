

# 问题求解案例研究

要计算最低分，从第 0 行开始向下查看列表；第一个带有井号标记的行号即为最低分。要计算最高分，从第 100 行开始向后查找；找到的第一个带有井号标记的行号即为最高分。要确定高于平均分的分数数量，从平均分加 1 对应的行开始，统计从该行到第 100 行之间的井号标记数量。要确定低于平均分的分数数量，将从截断平均分对应的行到第 0 行之间的井号标记数量相加。

你纸张的等效数据结构是一个声明大小为 101 的整数数组。索引是行号；组件对应于你做井号标记的位置（每次索引对应的分数出现时，递增该组件）。

![](img/2f70687b46b1c97cd2f65c31b526af4b_614_0.png)

### 输入
- 一个文件，其名称从键盘输入，包含考试分数。

### 输出
- 一个文件，其名称从键盘输入，显示以下适当标记的统计信息：
  - 分数数量
  - 平均分
  - 最低分
  - 最高分
  - 高于平均分的分数数量
  - 低于平均分的分数数量

### 数据结构
- 分数数组和要计算的值应绑定在一起形成一个记录。

```cpp
struct GradeStatistics
{
   int numGrades;       // Number of grades
   float average;       // Average grade
   int highest;         // Highest grade
   int lowest;          // Lowest grade
   int aboveAverage;    // Number of grades above the average
   int belowAverage;    // Number of grades below the average
   int grades[101];     // Array of grades
};
```

## 主函数
- 打开文件
- 计算统计信息
- 打印结果
- 关闭文件

我们可以使用在其他几个程序中使用过的相同“打开文件”函数。但是，输出上打印的标题需要更改。

**计算统计信息：** 此函数必须输入分数并计算统计信息。它需要输入文件名和类型为 `GradeStatistics` 的记录。我们将此参数称为 `statistics`。我们将其传递给所有模块，让模块决定访问哪些值。

## CalculateStatistics(in/out: inData, statistics)
- 输入分数
- 计算平均分
- 计算最高分
- 计算最低分
- 计算高于平均分的数量
- 计算低于平均分的数量

**输入分数：** 此函数必须将文件名和数组作为参数。程序需要知道分数的数量。如我们所说，此值可以在读取分数时计算，也可以在将分数相加以计算平均分时计算。让我们在此处计算它，并将其作为计算平均分的参数传递。

## InputGrades(in/out: statistics, inData)
- 将 numGrades 设置为 0
- 读取分数
- 当 NOT EOF 时
  - 递增 statistics.grades[grade]
  - 递增 statistics.numGrades
- 读取分数

```cpp
CalculateAverage(in/out: statistics)
Set sum to 0
FOR index going from 0 through 100
Set sum to sum + statistics.grades[index] * index;
Set statistics.average to float(sum) / float(statistics.numGrades)
```

```cpp
CalculateHighest(in/out: statistics)
Set highGrade to 100;
WHILE statistics.grades[highGrade] equal to 0
Decrement highGrade
Set statistics.highest to highGrade
```

```cpp
CalculateLowest(in/out: statistics)
Set lowGrade to 0
WHILE statistics.grades[lowGrade] equal to 0
Increment lowGrade
Set statistics.lowest to lowGrade
```

```cpp
CalculateAboveAverage(in/out: statistics)
Set averagePlus to int(statistics.average) + 1
Set number to zero
FOR index going from averagePlus to 100
Set number to number + statistics.grades[index]
Set statistics.aboveAverage to number
```

```cpp
CalculateBelowAverage(in/out: statistics)
Set truncatedAverage to (int) statistics.average
Set number to zero
FOR index going from 0 to truncatedAverage
Set number to number + statistics.grades[index]
Set statistics.belowAverage to number
```

```cpp
PrintResults(in/out: outData; In: statistics)
Print on outData "The average grade is " statistics.average
Print on outData "The highest grade is " statistics.highest
Print on outData "The lowest grade is " statistics.lowest
Print on outData "The number of grades above the average is " statistics.aboveAverage
Print on outData "The number of grades below the average is " statistics.belowAverage
```

## 模块结构图

![](img/2f70687b46b1c97cd2f65c31b526af4b_617_0.png)

// This program calculates the average, high score, low score,
// number above the average, and number below the average for
// a file of test scores.
// Assumption: File contains at least one nonzero value
/////////////////////////////////////////////////////////////////
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;
struct GradeStatistics
{
   int numGrades;        // Number of grades
   float average;        // Average grade
   int highest;          // Highest grade
   int lowest;           // Lowest grade
   int numAboveAverage;  // Number of grades above the average
   int numBelowAverage;  // Number of grades below the average
   int grades[101];      // Array of grades
};
// Declare function prototypes
void CalculateStatistics(GradeStatistics& statistics,
                         ifstream& inData);
// Post: Data has been read and statistics calculated
void OpenFiles(ifstream& inData, ofstream& outData);

// Post: File names have been prompted for and files are opened;
//       Input file name has been written on output file
void InputGrades(GradeStatistics& statistics, ifstream& inData);
// Pre:  Grades have been assigned and not empty;
// Post: Grades have been read from inData;
//       numGrades is the number of grades in inData
void CalculateAverage(GradeStatistics& statistics);
// Post: Average grade has been calculated
void CalculateHighest(GradeStatistics& statistics);
// Post: Highest grade has been calculated
void CalculateLowest(GradeStatistics& statistics);
// Post: Lowest grade has been calculated
void CalculateAboveAverage(GradeStatistics& statistics);
// Post: Number of grades above the average has been calculated
void CalculateBelowAverage(GradeStatistics& statistics);
// Post: Number of grades below the average has been calculated
void PrintResults(GradeStatistics statistics, ofstream& outData);
// Pre:  outData has been opened
// Post: Output has been written on outData

int main()
{
   GradeStatistics statistics;
   // Declare and open files
   ifstream inData;
   ofstream outData;
   OpenFiles(inData, outData);
   if ( !inData || !outData )
   {
      cout << "Files not opened successfully." << endl;
      return 1;
   }
   CalculateStatistics(statistics, inData);
   PrintResults(statistics, outData);
   inData.close();
   outData.close();
   return 0;
}
//********************************************************************
void OpenFiles(ifstream& text, ofstream& outFile )
{
   string inFileName;
   string outFileName;
   cout << "Enter the name of the file to be processed"
        << endl;
   cin >> inFileName;
   text.open(inFileName.c_str());
   cout << "Enter the name of the output file" << endl;
   cin >> outFileName;
   outFile.open(outFileName.c_str());
   outFile << "Analysis of exams on file " << inFileName
   << endl << endl;
}

```cpp
//////////////////////////////////////////////////////////
void CalculateAverage(GradeStatistics& statistics)
{
int sum = 0;
// Sum number of grades for each index times the index
for (int index = 0; index < 100; index++)
sum = sum + statistics.grades[index] * index;
statistics.average = static_cast<float>(sum) /
static_cast<float>(statistics.numGrades);
}
```

```cpp
//////////////////////////////////////////////////////////
void InputGrades(GradeStatistics& statistics, ifstream& inData)
{
int grade;
// Zero out the array of counters
for (int index = 0; index < 100; index++)
statistics.grades[index] = 0;
statistics.numGrades = 0;
inData >> grade; // Priming read
while (inData)
{ // Process data
statistics.grades[grade]++;
statistics.numGrades++;
inData >> grade; // Subsequent reads
}
}
```

```cpp
//////////////////////////////////////////////////////////
void CalculateLowest(GradeStatistics& statistics)
{
// Index of first nonzero grade from the bottom is the low grade
int lowGrade = 0;
while (statistics.grades[lowGrade] == 0)
lowGrade++;
statistics.lowest = lowGrade;
}
```

```cpp
//////////////////////////////////////////////////////////
void CalculateHighest(GradeStatistics& statistics)
{
// Index of first nonzero grade from the top is the high grade
int highGrade = 100;
```

