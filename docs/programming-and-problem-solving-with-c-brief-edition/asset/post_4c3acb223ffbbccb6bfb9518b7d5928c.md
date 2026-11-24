
## Problem-Solving Case Study

```
while (statistics.grades[highGrade] == 0)
   highGrade--;
statistics.highest = highGrade;
}
```

```
//**************************************************
```

```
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
//**************************************************
```

```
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
//**************************************************
```

```
void CalculateStatistics(GradeStatistics& statistics,
   ifstream& inData)
{
   // Read and process grades
   InputGrades(statistics, inData);
   CalculateAverage(statistics);
   CalculateHighest(statistics);
   CalculateLowest(statistics);
   CalculateAboveAverage(statistics);
   CalculateBelowAverage(statistics);
}
```

```
//**************************************************
```

## Problem-Solving Case Study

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

TESTING: When testing this program, it is the values of grades—not the size of the file—that determines the test cases. We must include values of MinGrade, MaxGrade, and values in between. Here is a sample data set that meets this criterion (shown in columns to save space):

| 88 | 75 | 99 |
|---|---|---|
| 87 | 75 | 87 |
| 88 | 78 | 44 |
| 66 | 80 | 34 |
| 55 | 80 | 0 |
| 56 | 90 | 100 |

Here is the output:

```
Analysis of exams on file stat.data
The number of grades is 18
The average grade is 71.22
The highest grade is 100
The lowest grade is 0
The number of grades above the average is 12
The number of grades below the average is 6
```

## Favorite Rock Group

PROBLEM: At a small college, four campus rock groups have organized a fundraising project, which will feature a play-off among the groups. Each student gets to vote for his or her favorite band, and there are two prizes: The best group gets a prize and the class with the best participation rate gets a prize.

INPUT: An arbitrary number of votes in a file voteFile, with each vote represented as a pair of numbers: a class number (1 through 4) and a rock group number (1 through 4); group names, entered from the keyboard (to be used for printing the output).

OUTPUT: The following three items, written to a file reportFile: a tabular report showing how many votes each rock group received in each class, the total number of votes for each rock group, and the total number of votes cast by each class.

DISCUSSION: The data consists of a pair of numbers for each vote. The first number is the class number; the second number is the rock group number.

If we were doing the analysis by hand, our first task would be to go through the data, counting how many people in each class voted for each group. We would probably create a table with classes down the side and rock groups across the top. Each vote would be recorded as a hash mark in the appropriate row and column (see FIGURE 11.22).

When all of the votes have been recorded, a sum of each column tells us how many votes each group received. A sum of each row tells us how many people voted in each class.

As is so often the case, we can use this by-hand algorithm directly in our program. We can create a two-dimensional array in which each component is a counter for the number of votes for a particular group in each class; for example, the value indexed by [2] [1] would be the counter for the votes in class 2 (sophomore) for group 1. Well, not quite: C++ arrays are indexed beginning at 0, so the correct array component would be indexed by [1] [0]. When we input a class number and a group number, we must remember to subtract 1 from each value before indexing into the array. Likewise, we must add 1 to an array index that represents a class number or group number before printing it out.

DATA STRUCTURES: A two-dimensional array named votes, where the rows represent classes and the columns represent rock groups.

A one-dimensional array of strings containing the names of the groups, to be used for printing (see FIGURE 11.23).

In our discussion, we have used the word “class” to represent a status of freshman, sophomore, junior, or senior. Now we need to be careful. We cannot use the word “class” in our program because it is a reserved word (as we see in the next chapter). Let’s make the switch here and use the word “level” instead. In the design that follows, we use the named constants NUM_LEVELS and NUM_ROCK_GROUPS in place of the literal constants 4 and 4, respectively.

| | Group 1 | Group 2 | Group 3 | Group 4 |
|---|---|---|---|---|
| Class 1 | |||| / | // | |||| |||| / | |||| / |
| Class 2 | |||| |||| / | // | |||| / | // |
| Class 3 | / | |||| |||| | |||| |||| |||| / | // |
| Class 4 | |||| / | |||| |||| | |||| |||| |||| / | // |

**FIGURE 11.22 Vote-Counting Table**

## Problem-Solving Case Study

![](img/2f70687b46b1c97cd2f65c31b526af4b_623_0.png)

**FIGURE 11.23 Data Structures for Favorite Rock Group Program**

```
Main Level 0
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
Get RockGroup Names (Out: name) Level 1
Print "Enter the names of the rock groups, one per line,
in the order they appear on the ballot."
FOR rockGroup going from 0 through NUM_ROCK_GROUPS - 1
    Read name[rockGroup]
```

Note that each rock group's name is stored in the slot in the name array corresponding to its group number (minus 1). These names are useful when the totals are printed.

```
Set Votes to Zero (Out: votes)
FOR each level
    FOR each group
        Set votes[level][group] to 0
```

## Problem-Solving Case Study

```
Write Report (in: votes, name; in/out: reportFile)
FOR each rockGroup   // Set up headings
    Write name[rockGroup] to reportFile
FOR each level       // Print array by row
    FOR each rockGroup
        Write votes[level][rockGroup] to reportFile
```

```
Write Totals per RockGroup (in: votes, name; in/out: reportFile)
FOR each rockGroup
    Set total = 0
FOR each level       // Compute column sum
    Add votes[level][rockGroup] to total
Write "Total votes for", name[rockGroup], total to reportFile
```

```
Write Totals per Level (in: votes; in/out: reportFile)
FOR each level
    Set total = 0
    FOR each rockGroup   // Compute row sum
        Add votes[level][rockGroup] to total
    Write "Total votes for level", level, ": ", total to reportFile
```

## MODULE STRUCTURE CHART

![](img/2f70687b46b1c97cd2f65c31b526af4b_624_0.png)

```
// Favorite Rock Group program
// This program reads votes represented by level number and
// rock group number from a data file, calculates the sums per
// level and per rock group, and writes all totals to an
// output file.
/////////////////////////////////////////////////////////////////
#include <iostream>
#include <iomanip> // For setw()
#include <fstream> // For file I/O
#include <string> // For string type

using namespace std;

const int NUM_LEVELS = 4;
const int NUM_ROCK_GROUPS = 4;
typedef int VoteArray[NUM_LEVELS][NUM_ROCK_GROUPS];

void GetNames(string name[]);
// Rock group names have been prompted for and read
void OpenFiles(fstream& voteFile, ofstream& reportFile);
// File names have been prompted for and read
void WritePerRockGroup(const VoteArray votes, const string name[],
// The name of each rock group and the number of
// votes the group received have been written on reportFile
void WritePerLevel(const VoteArray votes, fstream& reportFile);
// The level and the number of votes cast by the level
// have been written on reportFile
void WriteReport(const VoteArray votes, const string name[],
ofstream& reportFile);
// The array of votes has been written in tabular form on
// reportFile
void ZeroVotes(VoteArray votes);
// The array of votes has been set to all zeros

int main()
{
string name[NUM_ROCK_GROUPS]; // Array of rockGroup names
VoteArray votes; // Totals for level vs. rockGroup
int rockGroup; // Group number from voteFile
int level; // Level number input from voteFile
fstream voteFile; // Input file of level, rockGroup
ofstream reportFile; // Output file receiving summaries

OpenFiles(voteFile, reportFile);
if (!voteFile || !reportFile)
{
cout << "Files did not open successfully." << endl;
return 1;
}
```
