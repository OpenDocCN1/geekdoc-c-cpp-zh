
第 13 行和第 16 行分别调用方法 outputArray（第 20–31 行）来输出 array1 和 array2 的元素。方法 outputArray 的参数—int [][] array—表示该方法接收一个二维数组。该语句（第 23–30 行）输出二维数组的行。在外部 for 语句的循环延续条件中，表达式 a.length 决定数组的行数。在内部 for 语句中，表达式 a[ row ].length 决定数组当前行的列数。内部 for 语句的条件使循环能够确定每行的确切列数。

## 使用 for 语句执行的常见多维数组操作

许多常见的数组操作都使用 for 语句。例如，下面的 for 语句将图 7.16 中数组 a 的第 2 行的所有元素设置为零：

```
for ( int column = 0; column < a[ 2 ].length; column++ )
a[ 2 ][ column ] = 0;
```

我们指定了第 2 行；因此，我们知道第一个索引始终是 2（0 是第一行，1 是第二行）。这个 for 循环只改变第二个索引（即列索引）。如果数组 a 的第 2 行包含四个元素，那么前面的语句等价于以下赋值语句：

```
a[ 2 ][ 0 ] = 0;
a[ 2 ][ 1 ] = 0;
a[ 2 ][ 2 ] = 0;
a[ 2 ][ 3 ] = 0;
```

下面的嵌套 for 语句计算数组 a 中所有元素的总和：

```
int total = 0;
for ( int row = 0; row < a.length; row++ )
for ( int column = 0; column < a[ row ].length; column++ )
total += a[ row ][ column ];
} // end outer for
```

这些嵌套 for 语句一次一行地对数组元素求和。外部 for 语句首先将行索引设置为 0，以便内部 for 语句可以对第一行的元素求和。然后外部 for 将 row 递增到 1，以便可以对第二行求和。接着，外部 for 将 row 递增到 2，以便可以对第三行求和。当外部 for 语句终止时，可以显示变量 total。在下一个示例中，我们展示了如何使用嵌套增强 for 语句以类似方式处理二维数组。

## 7.10 案例研究：使用二维数组的 GradeBook 类

在第 7.8 节中，我们介绍了 GradeBook 类（图 7.14），该类使用一维数组存储学生在单次考试中的成绩。在大多数学期中，学生需要参加多次考试。教授可能希望分析整个学期的成绩，既包括单个学生，也包括整个班级。

### 在 GradeBook 类中使用二维数组存储学生成绩

图 7.18 包含一个 GradeBook 类，该类使用二维数组 grades 存储多名学生在多次考试中的成绩。数组的每一行代表单个学生整个课程的成绩，每一列代表参加特定考试的所有学生的成绩。类 GradeBookTest（图 7.19）将数组作为参数传递给 GradeBook 构造函数。在本示例中，我们使用一个十行三列的数组来存储十名学生在三次考试中的成绩。五个方法执行数组操作来处理成绩。每个方法都与早期一维数组版本的 GradeBook（图 7.14）中的对应方法类似。方法 getMinimum（第 52–70 行）确定学期中任何学生的最低成绩。方法 getMaximum（第 73–91 行）确定学期中任何学生的最高成绩。方法 getAverage（第 94–104 行）确定特定学生的学期平均成绩。方法 outputBarChart（第 107–137 行）输出整个学期学生成绩的等级条形图。方法 outputGrades（第 140–164 行）以表格形式输出数组，并附上每个学生的学期平均成绩。

```
1 // Fig. 7.18: GradeBook.java
2 // GradeBook class using a two-dimensional array to store grades.
3
4 public class GradeBook
5 {
6 private String courseName; // name of course this grade book represents
7 private int[][] grades; // two-dimensional array of student grades
8
9 // two-argument constructor initializes courseName and grades array
10 public GradeBook( String name, int[][] gradesArray )
11 {
12 courseName = name; // initialize courseName
13 grades = gradesArray; // store grades
14 }
15
16 // end two-argument GradeBook constructor
17
18 // method to set the course name
19 public void setCourseName( String name )
20 {
21 courseName = name; // store the course name
22 } // end method setCourseName
23
24 // method to retrieve the course name
25 public String getCourseName()
26 {
27 return courseName;
28 } // end method getCourseName
29
30 // display a welcome message to the GradeBook user
31 public void displayMessage()
32 {
33 // getCourseName gets the name of the course
34 System.out.printf( "Welcome to the grade book for\n%s\n\n",
35 getCourseName() );
36 } // end method displayMessage
```

图 7.18 | 使用二维数组存储成绩的 GradeBook 类。（第 1 部分，共 4 部分。）

```
// perform various operations on the data
public void processGrades()
{
   // output grades array
   outputGrades();

   // call methods getMinimum and getMaximum
   System.out.printf( "%s\n%s\n\n%s\n",
      "Lowest grade in the grade book is", getMinimum(),
      "Highest grade in the grade book is", getMaximum() );
   // output grade distribution chart of all grades on all tests
   outputBarChart();
} // end method processGrades

// find minimum grade

public int getMinimum()
{
   // assume first element of grades array is smallest
   int lowGrade = grades[ 0 ][ 0 ];

   // loop through rows of grades array
   for ( int[] studentGrades : grades )
   {
      // loop through columns of current row
      for ( int grade : studentGrades )
      {
         // if grade less than lowGrade, assign it to lowGrade
         if ( grade < lowGrade )
            lowGrade = grade; // lowGrade = grade;
      } // end inner for
   } // end outer for

   return lowGrade; // return lowest grade
} // end method getMinimum

// find maximum grade

public int getMaximum()
{
   // assume first element of grades array is largest
   int highGrade = grades[ 0 ][ 0 ];

   // loop through rows of grades array
   for ( int[] studentGrades : grades )
   {
      // loop through columns of current row
      for ( int grade : studentGrades )
      {
         // if grade greater than highGrade, assign it to highGrade
         if ( grade > highGrade )
            highGrade = grade; // highGrade = grade;
      } // end inner for
   } // end outer for

   return highGrade; // return highest grade
} // end method getMaximum

// determine average grade for particular set of grades
public double getAverage( int[] setOfGrades )
{
int total = 0; // initialize total

// sum grades for one student
for ( int grade : setOfGrades )
total += grade;

// return average of grades
return (double) total / setOfGrades.length;
} // end method getAverage

// output bar chart displaying overall grade distribution
public void outputBarChart()
{
System.out.println( "Overall grade distribution:" );

// stores frequency of grades in each range of 10 grades
int[] frequency = new int[ 11 ];

// for each grade in GradeBook, increment the appropriate frequency
for ( int studentGrades : grades )
{
for ( int grade : studentGrades )
++frequency[ grade / 10 ];
} // end outer for

// for each grade frequency, print bar in chart
for ( int count = 0; count < frequency.length; count++ )
{
// output bar label ("00-09: ", ..., "90-99: ", "100: ")
if ( count == 10 )
System.out.printf( "%5d: ", 100 );
else
System.out.printf( "%02d-%02d: ",
count * 10, count * 10 + 9 );

// print bar of asterisks
for ( int stars = 0; stars < frequency[ count ]; stars++ )
System.out.print( "*" );
System.out.println(); // start a new line of output
} // end outer for
} // end method outputBarChart

// output the contents of the grades array
public void outputGrades()
{
```

图 7.18 | 使用二维数组存储成绩的 GradeBook 类。（第 3 部分，共 4 部分。）
