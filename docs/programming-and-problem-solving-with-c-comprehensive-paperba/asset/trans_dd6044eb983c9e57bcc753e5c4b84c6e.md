

## 问题解决案例研究

INPUT: 一个文件，其名称从键盘输入，包含测试成绩。

OUTPUT: 一个文件，其名称从键盘输入，显示以下适当标记的统计信息：

- 成绩数量
- 平均成绩
- 最低成绩
- 最高成绩
- 高于平均成绩的成绩数量
- 低于平均成绩的成绩数量

DATA STRUCTURE: 成绩数组和要计算的值应绑定在一起形成一个记录。

```
struct GradeStatistics
{
    int numGrades;        // Number of grades
    float average;        // Average grade
    int highest;          // Highest grade
    int lowest;           // Lowest grade
    int aboveAverage;     // Number of grades above the average
    int belowAverage;     // Number of grades below the average
    int grades[101];      // Array of grades
};
```

## 主程序

- 打开文件
- 计算统计信息
- 打印结果
- 关闭文件

我们可以使用在几个其他程序中使用过的相同“打开文件”函数。但是，打印在输出上的标题需要更改。

## 计算统计信息

此函数必须输入成绩并计算统计信息。它需要输入文件名和类型为 GradeStatistics 的记录。让我们将此参数称为 statistics。我们将其传递给所有模块，让每个模块决定访问哪些值。

## CalculateStatistics(in/out: inData, statistics)

- 输入成绩
- 计算平均值
- 计算最高分
- 计算最低分
- 计算高于平均值的数量
- 计算低于平均值的数量

### 输入成绩

此函数必须将文件名和数组作为参数。程序需要知道成绩的数量。如我们所说，此值可以在读取成绩时计算，也可以在将成绩相加以求平均值时计算。让我们在此处计算它，并将其作为参数传递给计算平均值的函数。

```
InputGrades(in/out: statistics, inData)
Set numGrades to 0
Read grade
WHILE NOT eof
  increment statistics.grades[grade]
  increment statistics.numGrades
  Read grade
```

```
CalculateAverage(in/out: statistics)
Set sum to 0
FOR index going from 0 through 100
  Set sum to sum + statistics.grades[index] * index;
Set statistics.average to float(sum) / float(statistics.numGrades)
```

```
CalculateHighest(in/out: statistics)
Set highGrade to 100;
WHILE statistics.grades[highGrade] equal to 0
  Decrement highGrade
Set statistics.highest to highGrade
```

```
CalculateLowest(in/out: statistics)
Set lowGrade to 0
WHILE statistics.grades[lowGrade] equal to 0
  Increment lowGrade
Set statistics.lowest to lowGrade
```

```
CalculateAboveAverage(in/out: statistics)
Set averagePlus to int(statistics.average) + 1
Set number to zero
FOR index going from averagePlus to 100
  Set number to number + statistics.grades[index]
Set statistics.aboveAverage to number
```

## CalculateBelowAverage(in/out: statistics)

```
Set truncatedAverage to (int) statistics.average
Set number to zero
FOR index going from 0 to truncatedAverage
    Set number to number + statistics.grades[index]
Set statistics.belowAverage to number
```

## PrintResults(in/out: outData; In: statistics)

```
Print on outData "The average grade is " statistics.average
Print on outData "The highest grade is " statistics.highest
Print on outData "The lowest grade is " statistics.lowest
Print on outData "The number of grades above the average is " statistics.aboveAverage
Print on outData "The number of grades below the average is " statistics.belowAverage
```

## 模块结构图

![](img/072322c3be4443731901ac3fb2a79d1a_596_0.png)

```
/*
* This program calculates the average, high score, low score,
* number above the average, and number below the average for
* a file of test scores.
* Assumption: File contains at least one nonzero value
***********************************************************/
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
   int aboveAverage;     // Number of grades above the average
   int belowAverage;     // Number of grades below the average
   int grades[ 101 ];    // Array of grades
};

// Declare function prototypes
void CalculateStatistics( GradeStatistics& statistics,
   ifstream& inData );

// Post: Data has been read and statistics calculated
void OpenFiles( ifstream& inData, ofstream& outData );

// Post: File names have been prompted for and files are opened
void InputFileName( ... );

// Pre: Input file name has been written on output file
void ProcessGrades( GradeStatistics& statistics, ifstream& inData );

// Post: Grades are assigned and read from inData.
// Post: numGrades is the number of grades in inData
void CalculateAverage( GradeStatistics& statistics );

// Post: Average grade has been calculated
void CalculateHighest( GradeStatistics& statistics );

// Post: Highest grade has been calculated
void CalculateLowest( GradeStatistics& statistics );

// Post: Return value is the lowest grade
void CalculateAboveAverage( GradeStatistics& statistics );

// Post: Number of grades above the average has been calculated
void CalculateBelowAverage( GradeStatistics& statistics );

// Post: Number of grades below the average has been calculated
void PrintResults( GradeStatistics statistics, ofstream& outData );

// Pre: outData has been opened
// Post: Output has been written on outData

int main()
{
   GradeStatistics statistics;

   // Declare and open files
   ifstream inData;
   ofstream outData;
   OpenFiles( inData, outData );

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
```

```
//**********************************************************
void OpenFiles(ifstream& text, ofstream& outFile )
{
string inFileName;
string outFileName;
cout << "Enter the name of the file to be processed" << endl;
cin >> inFileName;
text.open(inFileName.c_str());
cout << "Enter the name of the output file" << endl;
cin >> outFileName;
outFile.open(outFileName.c_str());
outFile << "Analysis of exams on file " << inFileName << endl << endl;
}
```

```
//**********************************************************
void CalculateAverage(GradeStatistics& statistics )
{
int sum = 0;
// Sum number of grades for each index times the index
for (int index = 0; index <= 100; index++)
    sum = sum + statistics.grades[index] * index;
statistics.average = static_cast<float>(sum) /
    static_cast<float>(statistics.numGrades);
}
```

```
//**********************************************************
void InputGrades(GradeStatistics& statistics, ifstream& inData)
{
int grade;
// Zero out the array of counters
for (int index = 0; index <= 100; index++)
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

## 问题解决案例研究

```
////////////////////////////////////////////////////////////////
void CalculateLowest(GradeStatistics& statistics)
{
    // Index of first nonzero grade from the bottom is the low grade
    int lowGrade = 0;
    while (statistics.grades[lowGrade] == 0)
        lowGrade++;
    statistics.lowest = lowGrade;
}
```

```
////////////////////////////////////////////////////////////////
void CalculateHighest(GradeStatistics& statistics)
{
    // Index of first nonzero grade from the top is the high grade
    int highGrade = 100;
    while (statistics.grades[highGrade] == 0)
        highGrade--;
    statistics.highest = highGrade;
}
```

```
////////////////////////////////////////////////////////////////
void CalculateAboveAverage(GradeStatistics& statistics)
{
    int averagePlus = (int)(statistics.average) + 1;
    int index;
    int number = 0;
    // Sum number of grades above average
    for (index = averagePlus; index <= 100; index++)
        number = number + statistics.grades[index];
    statistics.aboveAverage = number;
}
```

```
////////////////////////////////////////////////////////////////
void CalculateBelowAverage(GradeStatistics& statistics)
{
    int truncatedAverage = (int)(statistics.average);
    int index;
    int number = 0;
    // Sum number of grades at or below average
    for (index = 0; index <= truncatedAverage; index++)
        number = number + statistics.grades[index];
    statistics.belowAverage = number;
}
```

```
////////////////////////////////////////////////////////////////
void CalculateStatistics(GradeStatistics& statistics,
    ifstream& inData)
```
