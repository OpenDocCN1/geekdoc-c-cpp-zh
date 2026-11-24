```
//*******************************************************************
void CalculateLowest(GradeStatistics& statistics)
{
    // Index of first nonzero grade from the bottom is the low grade
    int lowGrade = 0;
    while (statistics.grades[lowGrade] == 0)
    {
        lowGrade++;
    }
    statistics.lowest = lowGrade;
}
//*******************************************************************
void CalculateHighest(GradeStatistics& statistics)
{
    // Index of first nonzero grade from the top is the high grade
    int highGrade = 100;
    while (statistics.grades[highGrade] == 0)
    {
        highGrade--;
    }
    statistics.highest = highGrade;
}
//*******************************************************************
void CalculateAboveAverage(GradeStatistics& statistics)
{
    int averagePlus = (int) (statistics.average) + 1;
    int index;
    int number = 0;
    // Sum number of grades above average
    for (index = averagePlus; index <= 100; index++)
    {
        number = number + statistics.grades[index];
    }
    statistics.aboveAverage = number;
}
//*******************************************************************
void CalculateBelowAverage(GradeStatistics& statistics)
{
    int truncatedAverage = (int) (statistics.average);
    int index;
    int number = 0;
    // Sum number of grades at or below average
    for (index = 0; index <= truncatedAverage; index++)
    {
        number = number + statistics.grades[index];
    }
    statistics.belowAverage = number;
}
//*******************************************************************
void CalculateStatistics(GradeStatistics& statistics,
    ifstream& inData)
```