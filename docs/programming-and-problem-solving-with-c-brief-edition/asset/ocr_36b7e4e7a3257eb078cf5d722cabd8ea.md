# Problem-Solving Case Study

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