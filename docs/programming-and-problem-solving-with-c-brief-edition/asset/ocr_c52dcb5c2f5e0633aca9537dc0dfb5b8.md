# Problem-Solving Case Study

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

```
CalculateBelowAverage(in/out: statistics)
Set truncatedAverage to (int) statistics.average
Set number to zero
FOR index going from 0 to truncatedAverage
Set number to number + statistics.grades[index]
Set statistics.belowAverage to number
```

```
PrintResults(in/out: outData; In: statistics)
Print on outData "The average grade is " statistics.average
Print on outData "The highest grade is " statistics.highest
Print on outData "The lowest grade is " statistics.lowest
Print on outData "The number of grades above the average is " statistics.aboveAverage
Print on outData "The number of grades below the average is " statistics.belowAverage
```