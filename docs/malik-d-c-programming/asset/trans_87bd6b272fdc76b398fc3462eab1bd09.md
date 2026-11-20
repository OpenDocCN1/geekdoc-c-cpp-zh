

15000 345
studentName studentID isTuitionPaid numberOfCourses
courseName courseNumber creditHours grade
courseName courseNumber creditHours grade
.
.
.
studentName studentID isTuitionPaid numberOfCourses
courseName courseNumber creditHours grade
courseName courseNumber creditHours grade
.
.

第一行指示已注册学生人数和每学分学费。此后给出学生数据。

示例输入文件如下：

```
3 345
Lisa Miller 890238 Y 4
Mathematics MTH345 4 A
Physics PHY357 3 B
ComputerSci CSC478 3 B
History HIS356 3 A
.
.
.
```

第一行指示输入文件包含三名学生的数据，学费为每学分345美元。接下来给出学生Lisa Miller的课程数据：Lisa Miller的ID是890238，她已缴纳学费，正在修读四门课程。她修读的数学课程编号是MTH345，该课程有四个学分，她的期中成绩是A，以此类推。

每个学生的期望输出形式如下：

```
Student Name: Lisa Miller
Student ID: 890238
Number of courses enrolled: 4

Course No Course Name Credits Grade
CSC478 ComputerSci 3 B
HIS356 History 3 A
MTH345 Mathematics 4 A
PHY357 Physics 3 B

Total number of credits: 13
Mid-Semester GPA: 3.54
```

| 课程编号 | 课程名称 | 学分 | 成绩 |
|-----------|-------------|---------|-------|
| CSC478 | ComputerSci | 3 | B |
| HIS356 | History | 3 | A |
| MTH345 | Mathematics | 4 | A |
| PHY357 | Physics | 3 | B |

## 问题分析与算法设计

从该输出可以清楚地看出，课程必须按照课程编号排序。计算GPA时，我们假设成绩A相当于4分，B相当于3分，C相当于2分，D相当于1分，F相当于0分。

### 输入

一个包含先前给定形式数据的文件。为方便引用，我们假设输入文件名为stData.txt。

### 输出

一个包含先前给定形式输出的文件。

我们必须首先识别程序的主要组成部分。大学有学生，每个学生都修读课程。因此，两个主要组件是学生和课程。

让我们先描述课程组件。

### 课程

课程的主要特征是课程名称、课程编号和学分数。

需要对课程类型对象执行的一些基本操作如下：

- 1. 设置课程信息。
- 2. 打印课程信息。
- 3. 显示学分数。
- 4. 显示课程编号。

以下类将课程定义为ADT：

```cpp
class courseType
{
public:
    void setCourseInfo(string cName, string cNo, int credits);
    //Function to set the course information.
    //The course information is set according to the
    //parameters.
    //Postcondition: courseName = cName; courseNo = cNo;
    //               courseCredits = credits;

    void print(ostream& outF);
    //Function to print the course information.
    //This function sends the course information to the
    //output device specified by the parameter outF. If the
    //actual parameter to this function is the object cout,
    //then the output is shown on the standard output device.
    //If the actual parameter is an ofstream variable, say,
    //outFile, then the output goes to the file specified by
    //outFile.

    int getCredits();
    //Function to return the credit hours.
    //Postcondition: The value of courseCredits is returned.

    string getCourseNumber();
    //Function to return the course number.
    //Postcondition: The value of courseNo is returned.

    string getCourseName();
    //Function to return the course name.
    //Postcondition: The value of courseName is returned.

    courseType(string cName = "", string cNo = "",
               int credits = 0);
    //Constructor
    //The object is initialized according to the parameters.
    //Postcondition: courseName = cName; courseNo = cNo;
    //              courseCredits = credits;

private:
    string courseName; //variable to store the course name
    string courseNo;   //variable to store the course number
    int courseCredits; //variable to store the credit hours
};
```

图11-9显示了类courseType的UML类图。

![](img/aa84ba351d82a9d82a66bc1df372151c_828_0.png)

图11-9 类courseType的UML类图

实现类courseType操作的函数定义非常直接，易于遵循。

函数setCourseInfo根据参数值设置私有成员变量的值。其定义如下：

```cpp
void courseType::setCourseInfo(string cName, string cNo,
                               int credits)
{
    courseName = cName;
    courseNo = cNo;
    courseCredits = credits;
} //end setCourseInfo
```

函数print打印课程信息。参数outF指定输出设备。此外，我们将课程名称和课程编号左对齐打印，而不是右对齐（默认）。因此，我们需要设置左对齐操纵符。在打印学分数之前，将操纵符设置为右对齐。以下步骤描述了该函数：

- 1. 设置左对齐操纵符。
- 2. 打印课程编号。
- 3. 打印课程名称。
- 4. 设置右对齐操纵符。
- 5. 打印学分数。

函数print的定义如下：

```cpp
void courseType::print(ostream& outF)
{
    outF << left;                       //Step 1
    outF << setw(8) << courseNo << " "; //Step 2
    outF << setw(15) << courseName;     //Step 3
    outF << right;                      //Step 4
    outF << setw(3) << courseCredits << " "; //Step 5
} //end print
```

构造函数声明了默认值。如果在声明courseType对象时未指定值，构造函数使用默认值初始化对象，如下所示：courseNo设为空白，courseName设为空白，courseCredits设为0。否则，使用对象声明中指定的值来初始化对象。其定义如下：

```cpp
courseType::courseType(string cName, string cNo, int credits)
{
    courseName = cName;
    courseNo = cNo;
    courseCredits = credits;
} //end default constructor
```

其余函数的定义如下：

```cpp
int courseType::getCredits()
{
    return courseCredits;
} //end getCredits
```

```cpp
string courseType::getCourseNumber()
{
    return courseNo;
} //end getCourseNumber
```

```cpp
string courseType::getCourseName()
{
    return courseName;
} //end getCourseName
```

接下来，我们讨论学生组件。

> 请注意，在类courseType的定义中，print和getCredits等成员函数是访问器函数。该类还有其他访问器函数。如第10章所述，我们通常在函数头的末尾使用关键字const来定义访问器函数。我们将重新定义此类作为练习留给你，使访问器函数声明为常量函数。（参见本章末尾的编程练习12。）

### 学生

学生的主要特征包括学生姓名、学生ID、已注册课程数、已注册课程以及每门课程的成绩。因为每个学生都要缴纳学费，我们还包含一个成员来指示学生是否已缴纳学费。

每个学生都是一个人，每个学生都修读课程。我们已经设计了类personType来处理人的姓和名。我们还设计了一个类来处理课程信息。因此，我们可以从类personType派生类studentType来跟踪学生信息，并且该类的一个成员是courseType类型。我们可以根据需要添加更多成员。

对studentType类型对象执行的基本操作如下：

- 1. 设置学生信息。
- 2. 打印学生信息。

