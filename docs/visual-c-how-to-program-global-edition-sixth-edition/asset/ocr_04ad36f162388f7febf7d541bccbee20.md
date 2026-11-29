```
```csharp
// if grade greater than highGrade, assign it to highGrade
if (grade > highGrade)
{
    highGrade = grade;
}
}

return highGrade; // return highest grade
}

// determine average grade for particular student
public double GetAverage(int student)
{
    // get the number of grades for per student
    var gradeCount = grades.GetLength(1);
    var total = 0.0; // initialize total

    // sum grades for one student
    for (var exam = 0; exam < gradeCount; ++exam)
        total += grades[student, exam];
}

// return average of grades
return total / gradeCount;
}

// output bar chart displaying overall grade distribution
public void OutputBarChart()
{
    Console.WriteLine("Overall grade distribution:");

    // stores frequency of grades in each range of 10 grades
    var frequency = new int[11];

    // for each grade in GradeBook, increment the appropriate frequency
    foreach (var grade in grades)
        ++frequency[grade / 10];
}

// for each grade frequency, display bar in chart
for (var count = 0; count < frequency.Length; ++count)
{
    // output bar label ("00-09: ", ..., "90-99: ", "100: ")
    if (count == 10)
        Console.Write("100: ");
}
else
{
    Console.Write($"{count * 10:D2}-{count * 10 + 9:D2}: ");
}
}
```
```