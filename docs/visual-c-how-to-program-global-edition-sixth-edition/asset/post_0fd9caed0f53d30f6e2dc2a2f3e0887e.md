
```csharp
// loop through each element in current row
foreach (var element in row)
{
    Console.Write("{0} ", element);
}
Console.WriteLine(); // start new line of output
```

Values in the rectangular array by row are
1 2 3
4 5 6
Values in the jagged array by row are
1 2
3
4 5 6

Fig. 8.19 | Initializing jagged and rectangular arrays. (Part 2 of 2.)

### Overloaded Method OutputArray

Method OutputArray is overloaded. The first version (lines 27–42) specifies the array parameter as int[,] array to indicate that it takes a rectangular array. The second version (lines 45–60) takes a jagged array, because its array parameter is listed as int[][] array.

### Method OutputArray for Rectangular Arrays

Line 21 invokes method OutputArray with argument rectangular, so the version of OutputArray at lines 27–42 is called. The nested for statement (lines 32–41) outputs the rows of a rectangular array. The loop-continuation condition for each statement (lines 32 and 35) uses the rectangular array's GetLength method to obtain the length of each dimension. Dimensions are numbered starting from 0, so the method call GetLength(0) on array returns the size of the first dimension of the array (the number of rows), and the call GetLength(1) returns the size of the second dimension (the number of columns). A foreach statement also can iterate through all the elements in a rectangular array. In this case, foreach iterates through all the rows and all the columns starting from row 0, as if the elements were in a one-dimensional array.

### Method OutputArray for Jagged Arrays

Line 23 invokes method OutputArray with argument jagged, so OutputArray at lines 45–60 is called. The nested foreach statement (lines 50–59) outputs the rows of a jagged array. The inner foreach loop (lines 53–56) iterates through each element in the current row. This allows the loop to determine the exact number of columns in each row. Since the jagged array is created as an array of arrays, we can use nested foreach statements to output the elements in the console window. The outer loop iterates through the elements of array, which are references to one-dimensional arrays of int values that represent each row. The inner loop iterates through the elements of the current row.

### Common Multidimensional-Array Manipulations Performed with for Statements

Many common array manipulations use for statements. As an example, the following for statement sets all the elements in row 2 of rectangular array a in Fig. 8.17 to 0:

```csharp
for ( int column = 0; column < a.GetLength( 1 ); ++column )
{
   a[ 2, column ] = 0;
}
```

We specified row 2; therefore, we know that the first index is always 2 (0 is the first row, and 1 is the second row). This for loop varies only the second index (i.e., the column index). The preceding for statement is equivalent to the assignment statements

```csharp
a[ 2, 0 ] = 0;
a[ 2, 1 ] = 0;
a[ 2, 2 ] = 0;
a[ 2, 3 ] = 0;
```

The following nested for statement totals the values of all the elements in array a:

```csharp
int total = 0;

for ( int row = 0; row < a.GetLength( 0 ); ++row )
{
   for ( int column = 0; column < a.GetLength( 1 ); ++column )
   {
      total += a[ row, column ];
   }
}
```

These nested for statements total the array elements one row at a time. The outer for statement begins by setting the row index to 0 so that row 0's elements can be totaled by the inner for statement. The outer for then increments row to 1 so that row 1's elements can be totaled. Then the outer for increments row to 2 so that row 2's elements can be totaled. The variable total can be displayed when the outer for statement terminates. In the next example, we show how to process a rectangular array in a more concise manner using foreach statements.

## 8.10 Case Study: GradeBook Using a Rectangular Array

In Section 8.8, we presented class GradeBook (Fig. 8.15), which used a one-dimensional array to store student grades on a single exam. In most courses, students take several exams. Instructors are likely to want to analyze grades across the entire course, both for a single student and for the class as a whole.

### Storing Student Grades in a Rectangular Array in Class GradeBook

Figure 8.20 shows the output that summarizes 10 students' grades on three exams. Figure 8.21 contains a version of class GradeBook that uses a rectangular array grades to store the grades of a number of students on multiple exams. Each row of the array represents a single student's grades for the entire course, and each column represents the grades for the whole class on one of the exams the students took during the course. An app such as GradeBookTest (Fig. 8.22) passes the array as an argument to the GradeBook constructor. In this example, we use a 10-by-3 array containing 10 students' grades on three exams.

Welcome to the grade book for
CS101 Introduction to C# Programming!

The grades are:

| Student | Test 1 | Test 2 | Test 3 | Average |
|---|---|---|---|---|
| Student 1 | 87 | 96 | 70 | 84.33 |
| Student 2 | 68 | 87 | 90 | 81.67 |
| Student 3 | 94 | 100 | 90 | 94.67 |
| Student 4 | 100 | 81 | 82 | 87.67 |
| Student 5 | 83 | 65 | 85 | 77.67 |
| Student 6 | 78 | 87 | 65 | 76.67 |
| Student 7 | 85 | 75 | 83 | 81.00 |
| Student 8 | 91 | 94 | 100 | 95.00 |
| Student 9 | 76 | 72 | 84 | 77.33 |
| Student 10 | 87 | 93 | 73 | 84.33 |

Lowest grade in the grade book is 65
Highest grade in the grade book is 100

Overall grade distribution:
00-09:
10-19:
20-29:
30-39:
40-49:
50-59:
60-69: ***
70-79: *********
80-89: *****************
90-99: *********
100: ***

Fig. 8.20 | Output of GradeBook that uses two-dimensional arrays.

```csharp
// Fig. 8.21: GradeBook.cs
// Grade book using a rectangular array to store grades.
// using System;

class GradeBook
{
   private int[,] grades; // rectangular array of student grades

   // auto-implemented property CourseName
   public string CourseName { get; }

   // two-parameter constructor initializes
   // auto-implemented property CourseName and grades array
   public GradeBook(string name, int[,] gradesArray)
   {
      CourseName = name; // set CourseName to name
      grades = gradesArray; // initialize grades array
   }
}
```

Fig. 8.21 | Grade book using a rectangular array to store grades. (Part 1 of 4.)

```csharp
// display a welcome message to the GradeBook user

public void DisplayMessage()
{
   // auto-implemented property CourseName gets the name of course
   Console.WriteLine(
      $"Welcome to the grade book for\n{CourseName}\n");
}

// perform various operations on the data
public void ProcessGrades()
{
   // output grades array
   OutputGrades();

   // call methods GetMinimum and GetMaximum
   Console.WriteLine(
      $"\nLowest grade in the grade book is {GetMinimum()}" +
      $"\nHighest grade in the grade book is {GetMaximum()}\n");

   // output grade distribution chart of all grades on all tests
   OutputBarChart();
}

// find minimum grade
public int GetMinimum()
{
   // assume first element of grades array is smallest
   var lowGrade = grades[0, 0];

   // loop through elements of rectangular grades array
   foreach (var grade in grades)
   {
      // if grade less than lowGrade, assign it to lowGrade
      if (grade < lowGrade)
         lowGrade = grade;
   }

   return lowGrade; // return lowest grade
}

// find maximum grade
public int GetMaximum()
{
   // assume first element of grades array is largest
   var highGrade = grades[0, 0];

   // loop through elements of rectangular grades array
   foreach (var grade in grades)
   {
      // if grade greater than highGrade, assign it to highGrade
      if (grade > highGrade)
      {
          highGrade = grade;
      }
   }

   return highGrade; // return highest grade
}
```

Fig. 8.21 | Grade book using a rectangular array to store grades. (Part 2 of 4.)

```csharp
// determine average grade for particular student
public double GetAverage(int student)
{
    // get the number of grades for per student
    var gradeCount = grades.GetLength(1);
    var total = 0.0; // initialize total

    // sum grades for one student
    for (var exam = 0; exam < gradeCount; ++exam)
        total += grades[student, exam];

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

    // for each grade frequency, display bar in chart
    for (var count = 0; count < frequency.Length; ++count)
    {
        // output bar label ("00-09: ", ..., "90-99: ", "100: ")
        if (count == 10)
            Console.Write("100: ");
        else
        {
            Console.Write($"{count * 10:D2}-{count * 10 + 9:D2}: ");
        }
    }
}
```
