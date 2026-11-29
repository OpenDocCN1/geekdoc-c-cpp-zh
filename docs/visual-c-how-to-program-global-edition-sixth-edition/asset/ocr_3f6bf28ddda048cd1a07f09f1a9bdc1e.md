Welcome to the grade book for
CS101 Introduction to C# Programming!

The grades are:

Student 1: 87
Student 2: 68
Student 3: 94
Student 4: 100
Student 5: 83
Student 6: 78
Student 7: 85
Student 8: 91
Student 9: 76
Student 10: 87

Class average is 84.90
Lowest grade is 68
Highest grade is 100

Grade distribution:
00-09:
10-19:
20-29:
30-39:
40-49:
50-59:
60-69: *
70-79: ***
80-89: ****
90-99: *
100: *

Fig. 8.14 | Output of the GradeBook example that stores one exam's grades in an array.

```
// Fig. 8.15: GradeBook.cs

// Grade book using an array to store test grades.
using System;

class GradeBook
{
   private int[] grades; // array of student grades

   // getter-only auto-implemented property CourseName
   public string CourseName { get; }

   // two-parameter constructor initializes
   // auto-implemented property CourseName and grades array
   public GradeBook(string name, int[] gradesArray)
   {
      CourseName = name; // set CourseName to name
      grades = gradesArray; // initialize grades array
   }
```

Fig. 8.15 | Grade book using an array to store test grades. (Part 1 of 4).