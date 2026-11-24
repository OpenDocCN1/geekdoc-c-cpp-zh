# # Problem-Solving Case Study

# ## Input Grades

This function must have the file name and the array as parameters. The program needs to know the number of grades. As we said, this value can be calculated either as the grades are read or as the grades are summed to get the average. Let’s calculate it here and pass it as an argument to the function that computes the average.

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