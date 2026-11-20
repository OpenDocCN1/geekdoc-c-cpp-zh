

```java
System.out.println("Values in array1 by row are");
outputArray(array1); // displays array1 by row

System.out.printf("%nValues in array2 by row are%n");
outputArray(array2); // displays array2 by row
}

// output rows and columns of a two-dimensional array
public static void outputArray(int[][] array) {
// loop through array's rows
for (int row = 0; row < array.length; row++) {
// loop through columns of current row
for (int column = 0; column < array[row].length; column++) {
System.out.printf("%d ", array[row][column]);
}

System.out.println();
}
}
}
```

```
Values in array1 by row are
1 2 3
4 5 6

Values in array2 by row are
1 2
3 4
5 6
```

图 7.17 | 初始化二维数组。（第 2 部分，共 2 部分）。
第 11 行和第 14 行分别调用方法 outputArray（第 18–28 行）来输出 array1 和 array2 的元素；方法 outputArray 的参数——int[][] array——表示该方法接收一个二维数组。嵌套 for 语句（第 20–27 行）输出二维数组的行。在外部 for 语句的循环继续条件中，表达式 array.length 确定数组的行数。在内部 for 语句中，表达式 array[row].length 确定数组当前行的列数。内部 for 语句的条件使循环能够确定每行的精确列数。我们在图 7.18 中演示嵌套增强型 for 语句。

## 7.11.5 使用 for 语句执行的常见多维数组操作

许多常见的数组操作都使用 for 语句。例如，下面的 for 语句将图 7.16 中数组 a 的第 2 行的所有元素设置为零：

```java
for (int column = 0; column < a[2].length; column++) {
a[2][column] = 0;
}
```

我们指定了第 2 行；因此，我们知道第一个索引始终是 2（0 是第一行，1 是第二行）。此循环仅更改第二个索引（即列索引）。如果数组 a 的第 2 行包含四个元素，则前面的 for 语句等效于以下赋值语句：

```java
a[2][0] = 0;
a[2][1] = 0;
a[2][2] = 0;
a[2][3] = 0;
```

下面的嵌套 for 语句计算数组 a 中所有元素的总和：

```java
int total = 0;
for (int row = 0; row < a.length; row++) {
    for (int column = 0; column < a[row].length; column++) {
        total += a[row][column];
    }
}
```

这些嵌套 for 语句一次一行地计算数组元素的总和。外部 for 语句首先将行索引设置为 0，以便内部 for 语句可以计算第一行的元素。然后外部 for 将 row 递增到 1，以便可以计算第二行。接着，外部 for 将 row 递增到 2，以便可以计算第三行。当外部 for 语句终止时，可以显示变量 total。在下一个示例中，我们展示如何使用嵌套增强型 for 语句以类似方式处理二维数组。

## 7.12 案例研究：使用二维数组的 GradeBook 类

在第 7.10 节中，我们介绍了 GradeBook 类（图 7.14），该类使用一维数组存储单次考试的成绩。在大多数学期中，学生需要参加多次考试。教授可能希望分析整个学期的成绩，既包括单个学生，也包括整个班级。

### 在 GradeBook 类中使用二维数组存储学生成绩

图 7.18 包含一个 GradeBook 类，该类使用二维数组存储多名学生在多次考试中的成绩。数组的每一行代表单个学生整个课程的成绩，每一列代表参加特定考试的所有学生的成绩。类 GradeBookTest（图 7.19）将数组作为参数传递给 GradeBook 构造函数。在本示例中，我们使用一个十乘三的数组来存储十名学生在三次考试中的成绩。五个方法执行数组操作来处理成绩。每个方法都与早期一维版本的 GradeBook（图 7.14）中的对应方法类似。方法 getMinimum（图 7.18 的第 39–55 行）确定学期中任何学生的最低成绩。方法 getMaximum（第 58–74 行）确定学期中任何学生的最高成绩。方法 getAverage（第 77–87 行）确定特定学生的学期平均成绩。方法 outputBarChart（第 90–121 行）输出整个学期学生成绩的成绩条形图。方法 outputGrades（第 124–148 行）以表格形式输出数组，并附上每个学生的学期平均成绩。

```java
// Fig. 7.18: GradeBook.java
// GradeBook class using a two-dimensional array to store grades.

public class GradeBook {
   private String courseName; // name of course this grade book represents
   private int[][] grades; // two-dimensional array of student grades

   // two-argument constructor initializes courseName and grades array
   public GradeBook(String courseName, int[][] grades) {
      this.courseName = courseName;
      this.grades = grades;
   }

   // method to set the course name
   public void setCourseName(String courseName) {
      this.courseName = courseName;
   }

   // method to retrieve the course name
   public String getCourseName() {
      return courseName;
   }

   // perform various operations on the data
   public void processGrades() {
      // output grades array
      outputGrades();

      // call methods getMinimum and getMaximum
      System.out.printf("%s%s %d\n%s %d\n\n",
         "Lowest grade in the grade book is", getMinimum(),
         "Highest grade in the grade book is", getMaximum());

      // output grade distribution chart of all grades on all tests
      outputBarChart();
   }

   // find minimum grade
   public int getMinimum() {
      // assume first element of grades array is smallest
      int lowGrade = grades[0][0];

      // loop through rows of grades array
      for (int[] studentGrades : grades) { // for each student's grades
         // loop through columns of current row
         for (int grade : studentGrades) { // for each grade
            // if grade less than lowGrade, assign it to lowGrade
            if (grade < lowGrade)
               lowGrade = grade;
         } // end inner for
      } // end outer for
   } // end method getMinimum
```

图 7.18 | 使用二维数组存储成绩的 GradeBook 类。（第 1 部分，共 3 部分。）

```java
return lowGrade;
}
// find maximum grade
public int getMaximum() {
// assume first element of grades array is largest
int highGrade = grades[0][0];
// loop through rows of grades array
for (int[] studentGrades : grades) {
// loop through columns of current row
for (int grade : studentGrades) {
// if grade greater than highGrade, assign it to highGrade
if (grade > highGrade) {
highGrade = grade;
}
}
}
}
return highGrade;
}
// determine average grade for particular set of grades
public double getAverage(int[] setOfGrades) {
int total = 0;
// sum grades for one student
for (int grade : setOfGrades) {
total += grade;
}
// return average of grades
return (double) total / setOfGrades.length;
}
// output bar chart displaying overall grade distribution
public void outputBarChart() {
System.out.println("Overall grade distribution:");
// stores frequency of grades in each range of 10 grades
int[] frequency = new int[11];
// for each grade in GradeBook, increment the appropriate frequency
for (int[] studentGrades : grades) {
for (int grade : studentGrades) {
++frequency[grade / 10];
}
}
}
```

图 7.18 | 使用二维数组存储成绩的 GradeBook 类。（第 2 部分，共 3 部分。）

```java
// for each grade frequency, print bar in chart
for (int count = 0; count < frequency.length; count++) {
   // output bar label ("00-09: ", ..., "90-99: ", "100: ")
   if (count == 10) {
      System.out.printf("%5d: ", 100);
   }
   else {
      System.out.printf("%02d-%02d: ",
         count * 10, count * 10 + 9);
   }

   // print bar of asterisks
   for (int stars = 0; stars < frequency[count]; stars++) {
      System.out.print("*");
   }

   System.out.println();
}
}

// output the contents of the grades array
public void outputGrades() {
   System.out.printf("The grades are:%n%n");
   System.out.print(" "); // align column heads

   // create a column heading for each of the tests
   for (int test = 0; test < grades[0].length; test++) {
      System.out.printf("Test %d ", test + 1);
   }

   System.out.println("Average"); // student average column heading

   // create rows/columns of text representing array grades
   for (int student = 0; student < grades.length; student++) {
      System.out.printf("Student %2d", student + 1);

      for (int test : grades[student]) { // output student's grades
         System.out.printf("%8d", test);
      }

      // call method getAverage to calculate student's average grade;
      // pass row of grades as the argument to getAverage
      double average = getAverage(grades[student]);
      System.out.printf("%9.2f%n", average);
   }
}
}
```

图 7.18 | 使用二维数组存储成绩的 GradeBook 类。（第 3 部分，共 3 部分。）

### 方法 getMinimum 和 getMaximum

方法 getMinimum、getMaximum、outputBarChart 和 outputGrades 都通过使用嵌套 for 语句遍历数组 grades——例如，方法 getMinimum 声明中的嵌套增强型 for 语句（第 44–52 行）。外部 en-

