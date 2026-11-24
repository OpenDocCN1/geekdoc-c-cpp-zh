

```
{
// Read and process grades
InputGrades(statistics, inData);
CalculateAverage(statistics);
CalculateHighest(statistics);
CalculateLowest(statistics);
CalculateAboveAverage(statistics);
CalculateBelowAverage(statistics);
}
////////////////////////////////////////////////////////////////
```

```
void PrintResults(GradeStatistics statistics, ofstream& outData)
{
    outData << "The number of grades is " << statistics.numGrades
            << endl;
    outData << fixed << setprecision(2);
    outData << "The average grade is " << statistics.average << endl;
    outData << "The highest grade is " << statistics.highest << endl;
    outData << "The lowest grade is " << statistics.lowest << endl;
    outData << "The number of grades above the average is "
            << statistics.aboveAverage << endl;
    outData << "The number of grades below the average is "
            << statistics.belowAverage << endl;
}
```

测试：测试此程序时，决定测试用例的是成绩的值——而不是文件的大小。我们必须包括 MinGrade、MaxGrade 以及介于两者之间的值。以下数据集符合此标准。为节省空间，它以下列形式显示。

| 88 | 75 | 99 |
| 87 | 75 | 87 |
| 88 | 78 | 44 |
| 66 | 80 | 34 |
| 55 | 80 | 0 |
| 56 | 90 | 100 |

以下是输出：

![](img/072322c3be4443731901ac3fb2a79d1a_600_0.png)

## 最爱摇滚乐队

### 问题
在一所小型学院中，四个校园摇滚乐队组织了一个筹款项目，各乐队之间将进行季后赛。每个学生可以投票给自己最喜欢的乐队。将颁发两个奖项。最佳乐队将获得一个奖项，参与度最高的年级将获得一个奖项。

### 输入
文件 `voteFile` 中包含任意数量的投票，每个投票表示为一对数字：一个年级号（1 到 4）和一个摇滚乐队号（1 到 4）；乐队名称从键盘输入（用于打印输出）。

### 输出
将以下三项写入文件 `reportfile`：一个表格报告，显示每个摇滚乐队在每个年级中获得的票数、每个摇滚乐队的总票数，以及每个年级投出的总票数。

### 讨论
数据由每个投票的一对数字组成。第一个数字是年级号；第二个数字是摇滚乐队号。如果我们要手动进行分析，第一项任务就是浏览数据，统计每个年级中有多少人投票给每个乐队。我们可能会创建一个表格，年级在侧面，摇滚乐队在顶部。每个投票都将作为适当行和列中的计数标记（参见 图 11.18）。记录完所有投票后，每列的总和告诉我们每个乐队获得了多少票。每行的总和告诉我们每个年级中有多少人投票了。和往常一样，我们可以直接在程序中使用这种手动算法。我们可以创建一个二维数组，其中每个组件都是每个年级中特定乐队票数的计数器；例如，索引为 [2] [1] 的值将是年级 2（大二）中乐队 1 的票数计数器。嗯，不完全是。C++ 数组从 0 开始索引，因此正确的数组组件应索引为 [1] [0]。当我们输入年级号和乐队号时，必须记住在将值用作数组索引之前，对每个值减去 1。同样，在打印表示年级号或乐队号的数组索引之前，必须加上 1。

### 数据结构
(1) 名为 `votes` 的二维数组，其中行表示年级，列表示乐队。(2) 包含乐队名称的一维字符串数组，用于打印（参见 图 11.19）。在我们的讨论中，我们使用“class”一词来表示大一、大二、大三或大四。但是，我们需要小心。我们不能在程序中使用“class”一词，因为它是保留字（如下一章所示）。让我们在此切换，改用“level”一词。在以下设计中，我们使用命名常量 `NUM_LEVELS` 和 `NUM_ROCK_GROUPS` 来代替字面常量 4 和 4。

| | 乐队 1 | 乐队 2 | 乐队 3 | 乐队 4 |
|---|---|---|---|---|
| 年级 1 | |||| | || | |||| |||| | |||| |
| 年级 2 | |||| | || | |||| | || |
| 年级 3 | | | |||| | |||| |||| |||| | || |
| 年级 4 | |||| | |||| || | |||| |||| | | |

图 11.18 票数统计表

![](img/072322c3be4443731901ac3fb2a79d1a_602_0.png)

```
Main                                      Level 0

Get group names
Set votes array to 0
Read level, group from voteFile
WHILE NOT EOF on voteFile
   Increment votes[level-1][group-1] by 1
   Read level, rockGroup from voteFile
Write report to reportFile
Write totals per group to reportFile
Write totals per level to reportFile
```

```
Get RockGroup Names (Out: name)           Level 1

Print "Enter the names of the rock groups, one per line,
in the order they appear on the ballot."
FOR rockGroup going from 0 through NUM_ROCK_GROUPS - 1
   Read name[rockGroup]
```

（请注意，每个摇滚乐队的名称都存储在名称数组中与其乐队编号减 1 对应的位置。打印总计时，这些名称很有用。）

```
Set Votes to Zero (Out: votes)

FOR each level
   FOR each group
      Set votes[level][group] to 0
```

## 问题解决案例研究

### 编写报告 (In: votes, name; In/out: reportFile)

```
FOR each rockGroup // Set up headings
    Write name[rockGroup] to reportFile
    FOR each level // Print array by row
        FOR each rockGroup
            Write votes[level][rockGroup] to reportFile
```

### 编写每个摇滚乐队的总计 (In: votes, name; In/out: reportFile)

```
FOR each rockGroup
    Set total = 0
    FOR each level // Compute column sum
        Add votes[level][rockGroup] to total
    Write "Total votes for", name[rockGroup], total to reportFile
```

### 编写每个年级的总计 (In: votes; In/out: reportFile)

```
FOR each level
    Set total = 0
    FOR each rockGroup // Compute row sum
        Add votes[level][rockGroup] to total
    Write "Total votes for level", level, ": " total to reportFile
```

## 模块结构图

![](img/072322c3be4443731901ac3fb2a79d1a_603_0.png)

```
////////////////////////////////////////////////////////////
// Favorite Rock Group program
// This program reads votes represented by level number and
// rock group number from a data file, calculates the sums per
// level and per rock group, and writes all totals to an
// output file
////////////////////////////////////////////////////////////
```

## 问题解决案例研究

```
#include <iostream>
#include <iomanip> // For setw()
#include <fstream> // For file I/O
#include <string> // For string type

using namespace std;

const int NUM_LEVELS = 4;
const int NUM_ROCK_GROUPS = 4;
typedef int VoteArray[NUM_LEVELS][NUM_ROCK_GROUPS];

void GetNames(string names[]);
// Rock group names have been prompted for and read
void OpenFiles(ifstream& voteFile, ofstream& reportFile);
// File names have been prompted for and read
void WritePerRockGroup(const VoteArray votes,
const string name[], ofstream& reportFile);
// The name of each rock group followed by the number of
// votes the group received have been written on reportFile
void WritePerLevel(const VoteArray votes, ofstream& reportFile);
// The level and the total number of votes cast by the level
// have been written on reportFile
void WriteReport(const VoteArray votes, const string name[],
ofstream& reportFile);
// The array of votes has been written in tabular form on
reportFile
void ZeroVotes(VoteArray votes);
// The array of votes has been set to all zeros

int main()
{
    string name[NUM_ROCK_GROUPS]; // Array of rockGroup names
    VoteArray votes; // Totals for level vs. rockGroups
    int rockGroup; // Group number from votefile
    int level; // Level number input from voteFile
    ifstream voteFile; // Input file of level, rockGroups
    ofstream reportFile; // Output file receiving summaries

    OpenFiles(voteFile, reportFile);
    if (!voteFile || !reportFile)
    {
        cout << "Files did not open successfully." << endl;
        return 1;
    }

    GetNames(name);
    ZeroVotes(votes);

    // Read and tally votes
    voteFile >> level >> rockGroup;
    while (voteFile)
```

