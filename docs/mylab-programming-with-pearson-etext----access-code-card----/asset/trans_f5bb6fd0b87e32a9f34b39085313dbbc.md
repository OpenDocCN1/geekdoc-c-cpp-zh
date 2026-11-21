

```cpp
23     double getAverage() const; // determine the average grade for the test
24     void outputBarChart() const; // output bar chart of grade distribution
25     void outputGrades() const; // output the contents of the grades array
26
27    private:
28     std::string courseName; // course name for this grade book
29     int students; // array of student grades
30 }; // end class GradeBook
```

图 7.15 | 使用数组存储测试成绩的类 GradeBook 的定义。（第 2 部分，共 2 部分。）

```cpp
1 // Fig. 7.16: GradeBook.cpp
2 // GradeBook class member functions manipulating
3 // an array of grades.
4
5 #include <iostream>
6 #include <iomanip>
7 #include "GradeBook.h" // GradeBook class definition
8
9 using namespace std;
10
11 // constructor initializes courseName and grades array
12 GradeBook::GradeBook( const string &name,
13    const int gradesArray[] ) // grades ( gradesArray )
14    : courseName( name ), grades( gradesArray )
15 {
16 // end GradeBook constructor

18 // function to set the course name
19 void GradeBook::setCourseName( const string &name )
20 {
21 courseName = name; // store the course name
22 // end function setCourseName

24 // function to retrieve the course name
25 string GradeBook::getCourseName() const
26 {
27 return courseName;
28 // end function getCourseName

30 // display a welcome message to the GradeBook user
31 void GradeBook::displayMessage() const
32 {
33 // this statement calls getCourseName to get the
34 // name of the course this GradeBook represents
35 cout << "Welcome to the grade book for\n" << getCourseName()
36 << "!" << endl;
37 // end function displayMessage

39 // perform various operations on the data
40 void GradeBook::processGrades() const
41 {
42 // output grades array
43 outputGrades();
```

图 7.16 | 操作成绩数组的类 GradeBook 成员函数。（第 1 部分，共 3 部分。）

```cpp
// call function getAverage to calculate the average grade
cout << setprecision( 2 ) << fixed;
cout << "\nClass average is " << getAverage() << endl;

// call functions getMinimum and getMaximum
cout << "\nLowest grade is " << getMinimum()
<< "\nHighest grade is "
<< getMaximum() << endl;

// call function outputBarChart to print grade distribution chart
outputBarChart();
} // end function processGrades

// find minimum grade
int GradeBook::getMinimum() const
{
   int lowGrade = 100; // assume lowest grade is 100

   // loop through grades array
   for ( int grade : grades )
   {
      // if current grade lower than lowGrade, assign it to lowGrade
      if ( grade < lowGrade )
      lowGrade = grade; // new lowest grade
   } // end for

   return lowGrade; // return lowest grade
} // end function getMinimum

// find maximum grade
int GradeBook::getMaximum() const
{
   int highGrade = 0; // assume highest grade is 0

   // loop through grades array
   for ( int grade : grades )
   {
      // if current grade higher than highGrade, assign it to highGrade
      if ( grade > highGrade )
      highGrade = grade; // new highest grade
   } // end for

   return highGrade; // return highest grade
} // end function getMaximum

// determine average grade for test
double GradeBook::getAverage() const
{
   int total = 0; // initialize total

   // sum grades in array
   for ( int grade : grades )
   total += grade;

   // return average of grades
   return static_cast< double >( total ) / grades.size();
} // end function getAverage

// output bar chart displaying grade distribution
void GradeBook::outputBarChart() const
{
   cout << "\nGrade distribution:\n" << endl;

   // stores frequency of grades in each range of 10 grades
   const size_t frequencySize = 11;
   array< unsigned int, frequencySize > frequency = {}; // init to 0s

   // for each grade, increment the appropriate frequency
   for ( int grade : grades )
      ++frequency[ grade / 10 ];

   // for each grade frequency, print bar in chart
   for ( size_t count = 0; count < frequencySize; ++count )
   {
      // output bar labels ("0-9:", ..., "90-99:", "100:" )
      if ( 0 == count )
         cout << " 0-9: ";
      else if ( 10 == count )
         cout << " 100: ";
      else
         cout << count * 10 << "-" << ( count * 10 ) + 9 << ": ";

      // print bar of asterisks
      for ( unsigned int stars = 0; stars < frequency[ count ]; ++stars )
         cout << '*';

      cout << endl; // start a new line of output
   } // end outer for

} // end function outputBarChart

// output the contents of the grades array
void GradeBook::outputGrades() const
{
   cout << "\nThe grades are:\n\n";

   // output each student's grade
   for ( size_t student = 0; student < grades.size(); ++student )
      cout << "Student " << setw( 2 ) << student + 1 << ": " << setw( 3 )
         << grades[ student ] << endl;

} // end function outputGrades
```

图 7.16 | 操作成绩数组的类 GradeBook 成员函数。（第 3 部分，共 3 部分。）

图 7.15 第 28 行中数组的大小由公共静态常量数据成员 students（在第 12 行声明）指定，它是公共的，以便类的客户端可以访问。我们很快将看到使用此常量的客户端程序示例。使用 const 限定符声明 students 表示该数据成员是常量——其值在初始化后不能更改。变量声明中的关键字 static 表示该数据成员由类的所有对象共享——因此，在类 GradeBook 的此特定实现中，所有 GradeBook 对象都存储相同数量学生的成绩。回顾第 3.4 节，当类的每个对象维护属性的自己的副本时，表示该属性的变量称为数据成员——类的每个对象（实例）在内存中都有该变量的单独副本。有些变量，类的每个对象并没有单独的副本。静态数据成员（也称为类变量）就是这种情况。当创建包含静态数据成员的类的对象时，所有对象共享类的静态数据成员的一个副本。静态数据成员可以在类定义和成员函数定义中像任何其他数据成员一样访问。如您很快将看到，公共静态数据成员也可以在类外部访问，即使类不存在任何对象，只需使用类名后跟作用域解析运算符 (::) 和数据成员的名称即可。您将在第 9 章了解更多关于静态数据成员的内容。

## 构造函数

类的构造函数（在图 7.15 第 15 行声明，在图 7.16 第 10–14 行定义）有两个参数——课程名称和成绩数组的引用。当程序创建 GradeBook 对象时（例如，图 7.17 第 15 行），程序会将现有的 int 数组传递给构造函数，构造函数将数组的值复制到数据成员 grades（图 7.16 第 12 行）。传递数组中的成绩值可能来自用户输入或从磁盘文件读取（如第 14 章“文件处理”中所述）。在我们的测试程序中，我们只是用一组值初始化一个数组（图 7.17，第 11–12 行）。一旦成绩存储在类 GradeBook 的数据成员 grades 中，类的所有成员函数都可根据需要访问成绩数组以执行各种计算。请注意，构造函数通过引用接收字符串和数组——这比接收原始字符串和数组的副本更高效。构造函数不需要修改原始字符串或数组，因此我们还将每个参数声明为 const，以确保构造函数不会意外修改调用者中的原始数据。我们还修改了函数 setCourseName，使其通过引用接收其字符串参数。

## 成员函数 processGrades

成员函数 processGrades（在图 7.15 第 20 行声明，在图 7.16 第 38–53 行定义）包含一系列成员函数调用，用于输出汇总成绩的报告。第 41 行调用成员函数 outputGrades 以打印数组 grades 的内容。成员函数 outputGrades 中的第 138–140 行使用 for 语句输出每个学生的成绩。虽然数组索引从 0 开始，但教授通常会从 1 开始给学生编号。因此，第 139–140 行将 student + 1 输出为学生编号，以生成成绩标签“学生 1:”、“学生 2:”等等。

## 成员函数 getAverage

成员函数 processGrades 接着调用成员函数 getAverage（第 45 行）以获取成绩的平均值。成员函数 getAverage（在图 7.15 第 23 行声明，在图 7.16 第 88–98 行定义）在计算平均值之前对数组 grades 中的值求和。第 97 行中的平均值计算使用 grades.size() 来确定正在求平均值的成绩数量。

