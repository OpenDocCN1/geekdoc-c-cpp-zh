
# Problem-Solving Case Study

To calculate the lowest grade, start at line 0 and look down the list; the number of the first line with a hash mark is the lowest grade. To calculate the highest grade, start looking backward from line 100; the line number where you find the first hash mark is the highest grade. To determine how many grades are above average, start at the line whose number is the average grade plus 1 and count the hash marks on the lines from there through line 100. To determine how many grades are below the average, sum the hash marks from the line whose number is the truncated average through line 0.

The data structure equivalent of your sheet of paper is an integer array declared to be of size 101. The index is the line number; the component corresponds to where you make hash marks (increment the component) each time the grade corresponding to the index occurs.

![](img/2f70687b46b1c97cd2f65c31b526af4b_614_0.png)

### INPUT
- A file, whose name is input from the keyboard, containing test grades.

### OUTPUT
- A file, whose name is input from the keyboard, showing the following statistics properly labeled:
  - Number of grades
  - Average grade
  - Lowest grade
  - Highest grade
  - Number of grades above the average
  - Number of grades below the average

### DATA STRUCTURE
- The array of grades and the values to be calculated should be bound together into a record.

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

## Main

- Open files
- Calculate statistics
- Print results
- Close files

We can use the same "open files" function we have used in several other programs. However, the heading that is printed on the output needs to be changed.

**CALCULATE STATISTICS:** This function must input the grades and calculate the statistics. It needs the input file name and the record of type `GradeStatistics`. Let's call this parameter `statistics`. We pass it to all of the modules, letting the module decide which of the values to access.

## CalculateStatistics(in/out: inData, statistics)

- Input grades
- Calculate average
- Calculate highest
- Calculate lowest
- Calculate number above average
- Calculate number below average

**INPUT GRADES:** This function must have the file name and the array as parameters. The program needs to know the number of grades. As we said, this value can be calculated as the grades are read or calculated as the grades are summed to get the average. Let's calculate it here and pass it as an argument that computes the average.

## InputGrades(in/out: statistics, inData)

- Set numGrades to 0
- Read grade
- WHILE NOT EOF
  - Increment statistics.grades[grade]
  - Increment statistics.numGrades
- Read grade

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

## MODULE STRUCTURE CHART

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
