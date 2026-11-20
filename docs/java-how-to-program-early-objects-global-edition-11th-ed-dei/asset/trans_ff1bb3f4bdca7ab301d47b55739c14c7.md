
当按引用传递参数时，被调用方法可以直接访问调用者中的参数值，并在必要时修改该数据。按引用传递通过消除复制可能大量数据的需求来提高性能。

与其他一些语言不同，Java 不允许你选择按值传递或按引用传递——所有参数均按值传递。方法调用可以向方法传递两种类型的值——基本类型值的副本（例如 int 和 double 类型的值）以及对象引用的副本。对象本身不能传递给方法。当方法修改基本类型参数时，对参数的更改不会影响调用方法中原始参数值。例如，当图 7.13 中 main 的第 30 行将 array[3] 传递给方法 modifyElement 时，第 44 行中将参数 element 值加倍的语句对 main 中 array[3] 的值没有影响。这对于引用类型参数也成立。如果你修改引用类型参数使其指向另一个对象，则只有该参数指向新对象——调用者变量中存储的引用仍指向原始对象。

虽然对象的引用是按值传递的，但方法仍可以通过使用对象引用的副本调用其公共方法来与被引用对象交互。由于参数中存储的引用是作为参数传递的引用的副本，被调用方法中的参数和调用方法中的参数引用内存中的同一个对象。例如，在图 7.13 中，方法 modifyArray 中的参数 array2 和 main 中的变量 array 引用内存中的同一个数组对象。使用参数 array2 所做的任何更改都在调用方法中 array 引用的对象上执行。在图 7.13 中，使用 array2 对 modifyArray 所做的更改会影响 main 中 array 引用的数组对象的内容。因此，有了对象的引用，被调用方法可以直接操作调用者的对象。

> **性能提示 7.1**
> 出于性能考虑，传递数组引用而不是数组对象本身是合理的。由于 Java 参数按值传递，如果传递数组对象，则会传递每个元素的副本。对于大型数组，这将浪费时间并为元素副本消耗大量存储空间。

## 7.10 案例研究：使用数组存储成绩的 GradeBook 类

我们现在介绍案例研究的第一部分，开发一个 GradeBook 类，教师可以使用它来维护学生在考试中的成绩，并显示包含成绩、班级平均分、最低分、最高分和成绩分布柱状图的成绩报告。本节介绍的 GradeBook 类版本将一次考试的成绩存储在一维数组中。在第 7.12 节中，我们将介绍使用二维数组存储学生多次考试成绩的 GradeBook 类版本。

## 在 GradeBook 类中使用数组存储学生成绩

GradeBook 类（图 7.14）使用 int 数组来存储多个学生在单次考试中的成绩。数组 grades 被声明为实例变量（第 6 行），因此每个 GradeBook 对象维护自己的成绩集。构造函数（第 9–12 行）有两个参数——课程名称和一个成绩数组。当应用程序（例如图 7.15 中的类 GradeBookTest）创建 GradeBook 对象时，应用程序将现有的 int 数组传递给构造函数，构造函数将数组的引用赋给实例变量 grades（第 11 行）。grades 数组的大小由构造函数数组参数的 length 实例变量决定。因此，GradeBook 对象可以处理可变数量的成绩。参数中的成绩值可能来自用户输入、从磁盘文件读取（如第 15 章所述）或来自各种其他来源。在类 GradeBookTest 中，我们用成绩值初始化一个数组（图 7.15，第 7 行）。一旦成绩存储在 GradeBook 类的实例变量 grades 中，该类的所有方法都可以访问 grades 的元素。

```java
// Fig. 7.14: GradeBook.java
// GradeBook class using an array to store test grades.

public class GradeBook {
 private String courseName; // name of course this GradeBook represents
 private int[] grades; // array of student grades

 // constructor
 public GradeBook(String courseName, int[] grades) {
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

 // call method getAverage to calculate the average grade
 System.out.printf("%sClass average is %.2f%n", getAverage());

 // call methods getMinimum and getMaximum
 System.out.printf("%sLowest grade is %d%nHighest grade is %d%n%n",
 getMinimum(), getMaximum());

 // call outputBarChart to print grade distribution chart
 outputBarChart();
 }

 // find minimum grade
 public int getMinimum() {
 int lowGrade = grades[0]; // assume grades[0] is smallest

 // loop through grades array
 for (int grade : grades) {
 // if grade lower than lowGrade, assign it to lowGrade
 if (grade < lowGrade) {
 lowGrade = grade; // new lowest grade
 }
 }
 return lowGrade;
 }

 // find maximum grade
 public int getMaximum() {
 int highGrade = grades[0]; // assume grades[0] is largest
 // loop through grades array
 for (int grade : grades) {
 // if grade greater than highGrade, assign it to highGrade
 if (grade > highGrade) {
 highGrade = grade; // new highest grade
 }
 }
 return highGrade;
 }

 // determine average grade for test
 public double getAverage() {
 int total = 0;
 // sum grades for one student
 for (int grade : grades) {
 total += grade;
 }
 // return average of grades
 return (double) total / grades.length;
 }

 // output bar chart displaying grade distribution
 public void outputBarChart() {
 System.out.print("\nGrade distribution:");
 // stores frequency of grades in each range of 10 grades
 int[] frequency = new int[11];
 // for each grade, increment the appropriate frequency
 for (int grade : grades) {
 ++frequency[grade / 10];
 }

 // for each grade frequency, print bar in chart
 for (int count = 0; count < frequency.length; count++) {
 // output bar label ("00-09: ", ..., "90-99: ", "100: ")
 if (count == 10) {
 System.out.printf("%5d: ", 100);
 }
 else {
 System.out.printf("%02d-%02d: ", count * 10, count * 10 + 9);
 }
 // print bar of asterisks
 for (int stars = 0; stars < frequency[count]; stars++) {
 System.out.print("*");
 }
 System.out.println();
 }
 // output the contents of the grades array
 public void outputGrades() {
 System.out.printf("The grades are:%n%n");
 // output each student's grade
 for (int student = 0; student < grades.length; student++) {
 System.out.printf("Student %2d: %3d%n",
 student + 1, grades[student]);
 }
 }
}
}
```

图 7.14 | 用于存储测试成绩的 GradeBook 类。（第 3 部分，共 3 部分。）

方法 processGrades（第 25–38 行）包含一系列方法调用，用于输出汇总成绩的报告。第 27 行调用方法 outputGrades 以打印数组 grades 的内容。方法 outputGrades 中的第 119–122 行输出学生的成绩。在这种情况下，必须使用计数器控制语句，因为第 120–121 行使用计数器变量 student 的值将每个成绩输出到特定的学生编号（参见图 7.15 中的输出）。虽然数组索引从 0 开始，但教授通常可能从 1 开始编号学生。因此，第 120–121 行将 student + 1 输出为学生编号，以生成成绩标签“Student 1:”、“Student 2:”等等。

方法 processGrades 接下来调用方法 getAverage（第 30 行）以获取数组中成绩的平均值。方法 getAverage（第 71–81 行）使用增强 for 语句在计算平均值之前对数组 grades 中的值求和。增强 for 头部中的参数（例如 int grade）表示每次迭代时，int 变量 grade 都会获取数组 grades 中的一个值。第 80 行中的平均值计算使用 grades.length 来确定正在求平均的成绩数量。

方法 processGrades 中的第 33–34 行分别调用方法 getMinimum 和 getMaximum 以确定考试中任何学生的最低分和最高分。这些方法中的每一个都使用增强 for 语句遍历数组 grades。方法 getMinimum 中的第 45–50 行遍历数组。第 47–49 行将每个成绩与
