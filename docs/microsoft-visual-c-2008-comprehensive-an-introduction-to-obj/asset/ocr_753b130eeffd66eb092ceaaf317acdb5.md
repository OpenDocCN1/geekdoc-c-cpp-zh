+   4. Add the following `set` accessor in the property for the `gradePointAverage` field. It sets limits on the value assigned, assigning 0 if the value is out of range.

```
public double GradePointAverage
{
    get
    {
        return gradePointAverage;
    }
    set
    {
        if(value >= LOWEST_GPA && value <= HIGHEST_GPA)
            gradePointAverage = value;
        else
            gradePointAverage = LOWEST_GPA;
    }
}
```

+   5. Add a closing curly brace for the class. Save the file as **Student.cs**.

+   6. Open a new file in your text editor and begin a program that creates two `Student` objects, assigns some values, and displays the `Student`s.

```
using System;
public class CreateStudents
{
```

+   7. Add a `Main()` method that declares two `Student`s. Assign field values, including one “illegal” value—a grade point average that is too high.

```
public static void Main()
{
    Student first = new Student();
    Student second = new Student();
    first.IdNumber = 123;
    first.LastName = "Anderson";
    first.GradePointAverage = 3.5;
    second.IdNumber = 789;
    second.LastName = "Daniels";
    second.GradePointAverage = 4.1;
```

+   8. Instead of creating similar `WriteLine()` statements to display the two `Student`s, call a method with each `Student`. You will create the method to accept a `Student` argument in the next step. Add a closing curly brace for the `Main()` method.

```
Display(first);
Display(second);
}
```