```
else if (average >= 70)
{
    letterGrade = "C";
}
else if (average >= 60)
{
    letterGrade = "D";
}
else
{
    letterGrade = "F";
}

return letterGrade;
}
}
}
```

Fig. 5.5 | Student class that stores a student name and average. (Part 2 of 2)

# Class StudentTest

To demonstrate the nested if statements and nested if...else statements in class Student's Average and LetterGrade properties, respectively, method Main (Fig. 5.6) creates two Student objects (lines 9–10). Next, lines 12–15 display each Student's name, average and letter grade by accessing the objects' Name, Average and LetterGrade properties, respectively.

```
// Fig. 5.6: StudentTest.cs
// Create and test Student objects.
using System;

class StudentTest
{
    static void Main()
    {
        Student student1 = new Student("Jane Green", 93);
        Student student2 = new Student("John Blue", 72);

        Console.WriteLine($"{student1.Name}'s letter grade equivalent of ");
        Console.WriteLine($"student1.Average} is {student1.LetterGrade}");
        Console.WriteLine($"{student2.Name}'s letter grade equivalent of ");
        Console.WriteLine($"student2.Average} is {student2.LetterGrade}");
    }
}
```

```
Jane Green's letter grade equivalent of 93 is A
John Blue's letter grade equivalent of 72 is C
```

Fig. 5.6 | Create and test Student objects.