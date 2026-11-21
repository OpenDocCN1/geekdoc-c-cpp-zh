

```cpp
// Fig. 7.23: GradeBook.cpp
// Member-function definitions for class GradeBook that
// uses a two-dimensional array to store grades.
#include <iostream>
#include <iomanip> // parameterized stream manipulators
using namespace std;

// include definition of class GradeBook from GradeBook.h
#include "GradeBook.h" // GradeBook class definition

// two-dimensional constructor initializes courseName and grades array
GradeBook::GradeBook( const string &name,
std::array< std::array< int, tests >, students > &gradesArray )
: courseName( name ), grades( gradesArray )
{
} // end two-argument GradeBook constructor

// function to set the course name
void GradeBook::setCourseName( const string &name )
{
courseName = name; // store the course name
} // end function setCourseName

// function to retrieve the course name
string GradeBook::getCourseName() const
{
return courseName;
} // end function getCourseName

// display a welcome message to the GradeBook user
void GradeBook::displayMessage() const
{
// this statement calls getCourseName to get the
// name of the course this GradeBook represents
cout << "Welcome to the grade book for\n" << getCourseName()
<< "!" << endl;
} // end function displayMessage

// perform various operations on the data
void GradeBook::processGrades() const
{
// output grades array
outputGrades();

// call functions getMinimum and getMaximum
cout << "\n\nLowest grade in the grade book is " << getMinimum()
<< "\nHighest grade in the grade book is " << getMaximum() << endl;

// output grade distribution chart of all grades on all tests
outputBarChart();
} // end function processGrades
```

图 7.23 | 用于存储成绩的二维数组的 GradeBook 类成员函数定义。（第 1 部分，共 4 部分。）

```cpp
52 // find minimum grade in the entire gradebook
53 int GradeBook::getMinimum() const
54 {
55 int lowGrade = 100; // assume lowest grade is 100
56
57 // loop through rows of grades array
58 for ( auto const &student : grades )
59 {
60 // loop through columns of current row
61 for ( auto const &grade : student )
62 {
63 // if current grade less than lowGrade, assign it to lowGrade
64 if ( grade < lowGrade )
65 {
66 lowGrade = grade; // new lowest grade
67 } // end inner for
68 } // end outer for
69
70 return lowGrade; // return lowest grade
71 } // end function getMinimum
72
73 // find maximum grade in the entire gradebook
74 int GradeBook::getMaximum() const
75 {
76 int highGrade = 0; // assume highest grade is 0
77
78 // loop through rows of grades array
79 for ( auto const &student : grades )
80 {
81 // loop through columns of current row
82 for ( auto const &grade : student )
83 {
84 // if current grade greater than highGrade, assign to highGrade
85 if ( grade > highGrade )
86 {
87 highGrade = grade; // new highest grade
88 } // end inner for
89 } // end outer for
90
91 return highGrade; // return highest grade
92 } // end function getMaximum
93
94 // determine average grade for particular set of grades
95 double GradeBook::getAverage( const array< int, tests > &setOfGrades ) const
96 {
97 int total = 0; // initialize total
98
99 // sum grades in array
100 for ( int grade : setOfGrades )
101 total += grade;
```

图 7.23 | 用于存储成绩的二维数组的 GradeBook 类成员函数定义。（第 2 部分，共 4 部分。）

```cpp
102 // return average of grades
103 return static_cast< double >( total ) / setOfGrades.size();
104 // end function getAverage
105
106 // output bar chart displaying grade distribution
107 void GradeBook::outputBarChart() const
108 {
109 cout << "\nOverall grade distribution:\n" << endl;
110
111 // stores frequency of grades in each range of 10 grades
112 const size_t frequencySize = 11;
113 array< unsigned int, frequencySize > frequency = {}; // init to 0s
114
115 // for each grade, increment the appropriate frequency
116 for ( auto const &student : grades )
117 for ( auto const &test : student )
118 ++frequency[ test / 10 ];
119
120 // for each grade frequency, print bar in chart
121 for ( size_t count = 0; count < frequencySize; ++count )
122 {
123 // output bar label ("0-9:", ..., "90-99:", "100:" )
124 if ( count == 0 )
125 cout << " 0-9: ";
126 else if ( count == 10 )
127 cout << " 100: ";
128 else
129 cout << count * 10 << "-" << ( count * 10 ) + 9 << ": ";
130
131 // print bar of asterisks
132 for ( unsigned int stars = 0; stars < frequency[ count ]; ++stars )
133 cout << '* ';
134
135 cout << endl; // start a new line of output
136 } // end outer for
137 } // end function outputBarChart
138
139 // output the contents of the grades array
140 void GradeBook::outputGrades() const
141 {
142 cout << "\nThe grades are:\n\n";
143 cout << " "; // align column heads
144
145 // create a column heading for each of the tests
146 for ( size_t test = 0; test < tests; ++test )
147 cout << "Test " << test + 1 << " ";
148
149 cout << "Average" << endl; // student average column heading
```

图 7.23 | 用于存储成绩的二维数组的 GradeBook 类成员函数定义。（第 3 部分，共 4 部分。）

```cpp
// create rows/columns of text representing array grades
for ( size_t student = 0; student < grades.size(); ++student )
{
   cout << "Student " << setw( 2 ) << student + 1;

   // output student's grades
   for ( size_t test = 0; test < grades[ student ].size(); ++test )
      cout << setw( 8 ) << grades[ student ][ test ];

   // call member function getAverage to calculate student's average;
   // pass row of grades as the argument
   double average = getAverage( grades[ student ] );
   cout << setw( 9 ) << setprecision( 2 ) << fixed << average << endl;
} // end outer for
} // end function outputGrades
```

图 7.23 | 用于存储成绩的二维数组的 GradeBook 类成员函数定义。（第 4 部分，共 4 部分。）

## 类 GradeBook 的函数概览

五个成员函数（在图 7.22 的第 24–28 行中声明）执行数组操作来处理成绩。这些成员函数中的每一个都与早期一维数组版本的类 GradeBook（图 7.15–7.16）中的对应函数相似。成员函数 getMinimum（在图 7.23 的第 54–71 行中定义）确定学期内所有学生的最低成绩。成员函数 getMaximum（在图 7.23 的第 74–91 行中定义）确定学期内所有学生的最高成绩。成员函数 getAverage（图 7.23 的第 94–104 行）确定特定学生的学期平均成绩。成员函数 outputBarChart（图 7.23 的第 107–137 行）输出学期内所有学生成绩分布的柱状图。成员函数 outputGrades（图 7.23 的第 140–165 行）以表格形式输出二维数组，并附带每个学生的学期平均成绩。

## 函数 getMinimum 和 getMaximum

成员函数 getMinimum、getMaximum、outputBarChart 和 outputGrades 各自通过使用嵌套的基于范围的 for 语句或计数器控制的 for 语句来遍历数组 grades。例如，考虑成员函数 getMinimum 中的嵌套 for 语句（第 59–68 行）。外部 for 语句遍历代表每个学生的行，内部 for 遍历给定学生的成绩。内部 for 语句体中的每个成绩都与变量 lowGrade 进行比较。如果成绩小于 lowGrade，则将 lowGrade 设置为该成绩。此过程重复，直到遍历完 grades 的所有行和列。当嵌套语句执行完成后，lowGrade 包含二维数组中的最小成绩。成员函数 getMaximum 的工作方式与成员函数 getMinimum 相似。

## 函数 outputBarChart

图 7.23 中的成员函数 outputBarChart 与图 7.16 中的几乎相同。但是，为了输出整个学期的总体成绩分布，该函数使用嵌套 for 语句（第 116–118 行）根据二维数组中的所有成绩来递增一维数组 frequency 的元素。两个 outputBarChart 成员函数中显示图表的其余代码是相同的。

## 函数 outputGrades

成员函数 outputGrades（第 140–165 行）使用嵌套的计数器控制 for 语句来输出数组 grades 的值，以及每个学生的学期平均成绩。图 7.21 中的输出显示了结果，其格式类似于教授的实体成绩簿的表格格式。第 146–147 行打印每个测试的列标题。我们使用计数器控制的 for 语句，以便可以用数字标识每个测试。同样，第 152–164 行中的 for 语句首先使用计数器变量输出行标签以标识每个学生（第 154 行）。虽然数组索引从 0 开始，但第 149 行和第 154 行分别输出 test + 1 和 student + 1，以生成从 1 开始的测试和学生编号（参见图 7.21）。第 157–158 行中的内部 for 语句使用外部 for 语句的计数器变量 student 来遍历数组 grades 的特定行，并输出每个学生的测试成绩。最后，第 162 行通过将当前行的成绩（即 grades[student]）传递给成员函数 getAverage 来获取每个学生的学期平均成绩。

## 函数 getAverage

成员函数 getAverage（第 94–104 行）将特定学生的测试结果的一维数组作为参数。当第 162 行调用 getAverage 时，第一个参数是 grades[student]，它指定应将二维数组 grades 的特定行传递给 getAverage。例如，基于图 7.24 中创建的数组，参数 grades[1] 表示存储在二维数组 grades 第 1 行中的三个值（成绩的一维数组）。二维数组的元素是一维数组。成员函数 getAverage 计算数组元素的总和，将总数除以测试结果的数量，并将浮点结果作为 double 值返回（第 103 行）。

## 测试类 GradeBook

图 7.24 中的程序使用名为 grades 的二维 int 数组（在第 11–21 行中声明并初始化）创建类 GradeBook 的一个对象（图 7.22–7.23）。第 11 行访问类 GradeBook 的静态常量 students 和 tests 以指示数组 grades 每个维度的大小。第 23–24 行将课程名称和成绩传递给 GradeBook 构造函数。第 25–26 行随后调用 myGradeBook 的 displayMessage 和 processGrades 成员函数，分别显示欢迎消息并获取总结学期学生成绩的报告。

```cpp
// Fig. 7.24: fig07_24.cpp
// Creates a GradeBook object using a two-dimensional array of grades.
#include <array>
#include "GradeBook.h" // GradeBook class definition
using namespace std;
```

图 7.24 | 使用二维成绩数组创建 GradeBook 对象，然后调用成员函数 processGrades 来分析它们。（第 1 部分，共 2 部分。）

