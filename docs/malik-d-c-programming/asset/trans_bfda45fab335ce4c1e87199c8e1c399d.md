

## 编程清单

```cpp
//********************************************************
// Author: D. S. Malik
//
// class courseType
// This class specifies the members to implement a course's
// information.
//********************************************************

#ifndef H_courseType
#define H_courseType

#include <fstream>
#include <string>

using namespace std;

//The definition of the class courseType goes here.
.
.
.
#endif
```

```cpp
//********************************************************
// Author: D. S. Malik
//
// Implementation file courseTypeImp.cpp
// This file contains the definitions of the functions to
// implement the operations of the class courseType.
//********************************************************

#include <iostream>
#include <fstream>
#include <string>
#include <iomanip>
#include "courseType.h"

using namespace std;

//The definitions of the member functions of the class
//courseType go here.
.
.
.
```

```cpp
//********************************************************************
// Author: D.S. Malik
//
// class personType
// This class specifies the members to implement a person's
// first name and last name.
//********************************************************************

#ifndef H_personType
#define H_personType

#include <string>

using namespace std;

//The definition of the class personType goes here.
.
.
#endif
```

```cpp
//********************************************************************
// Author: D.S. Malik
//
// Implementation file personTypeImp.cpp
// This file contains the definitions of the functions to
// implement the operations of the class personType.
//********************************************************************

#include <iostream>
#include <string>
#include "personType.h"

using namespace std;

//The definitions of the member functions of the class
//personType go here.
.
.
```

```cpp
//********************************************************************
// Author: D.S. Malik
//
// class studentType
// This class specifies the members to implement a student's
// information.
//********************************************************************
```

```cpp
#ifndef H_studentType
#define H_studentType

#include <fstream>
#include <string>
#include "personType.h"
#include "courseType.h"

using namespace std;

// The definition of the class studentType goes here.
.
.
.

#endif
```

```cpp
//**********************************************************************
// Author: D. S. Malik
//
// Implementation file studentTypeImp.cpp
// This file contains the definitions of the functions to
// implement the operations of the class studentType.
//**********************************************************************
```

```cpp
#include <iostream>
#include <iomanip>
#include <fstream>
#include <string>
#include "personType.h"
#include "courseType.h"
#include "studentType.h"

using namespace std;

// The definitions of the member functions of the class
// studentType go here.
.
.
.
```

```cpp
//**********************************************************************
// Author: D. S. Malik
//
// This program reads students' data from a file and outputs
// the grades. If student has not paid the tuition, the
// grades are not shown, and an appropriate message is
// output. The output is stored in a file.
//**********************************************************************
```

```cpp
#include <iostream>
#include <fstream>
#include <string>
#include "studentType.h"

using namespace std;

const int MAX_NO_OF_STUDENTS = 10;

void getStudentData(ifstream& infile,
                    studentType studentList[],
                    int numberOfStudents);

void printGradeReports(ofstream& outfile,
                       studentType studentList[],
                       int numberOfStudents,
                       double tuitionRate);

int main()
{
    studentType studentList[MAX_NO_OF_STUDENTS];

    int noOfStudents;
    double tuitionRate;
    ifstream infile;
    ofstream outfile;

    infile.open("stData.txt");

    if (!infile)
    {
        cout << "The input file does not exist. "
             << "Program terminates." << endl;
        return 1;
    }

    outfile.open("sDataOut.txt");

    infile >> noOfStudents; //get the number of students
    infile >> tuitionRate; //get the tuition rate

    getStudentData(infile, studentList, noOfStudents);
    printGradeReports(outfile, studentList, noOfStudents,
                      noOfStudents, tuitionRate);

    return 0;
}

//Place the definitions of the functions getStudentData and
//printGradeReports here.
```

## 示例运行：

Student Name: Lisa Miller  
Student ID: 890238  
Number of courses enrolled: 4  

| Course No | Course Name | Credits | Grade |
|---|---|---|---|
| CSC478 | 计算机科学 | 3 | B |
| HIS356 | 历史 | 3 | A |
| MTH345 | 数学 | 4 | A |
| PHY357 | 物理 | 3 | B |

Total number of credit hours: 13  
Mid-Semester GPA: 3.54  

*******************************

Student Name: Bill Wilton  
Student ID: 798324  
Number of courses enrolled: 5  

| Course No | Course Name | Credits | Grade |
|---|---|---|---|
| BIO234 | 生物学 | 4 | *** |
| CHM256 | 化学 | 4 | *** |
| ENG378 | 英语 | 3 | *** |
| MTH346 | 数学 | 3 | *** |
| PHL534 | 哲学 | 3 | *** |

Total number of credit hours: 17  
*** 因未缴纳学费，成绩被暂扣。***  
Amount Due: $5865.00  

*******************************

Student Name: 丹迪·戈特  
Student ID: 746333  
Number of courses enrolled: 6  

| Course No | Course Name | Credits | Grade |
|---|---|---|---|
| BUS128 | 商务 | 3 | C |
| CHM348 | 化学 | 4 | B |
| CSC201 | 计算机科学 | 3 | B |
| ENG328 | 英语 | 3 | B |
| HIS101 | 历史 | 3 | A |
| MTH137 | 数学 | 3 | A |

Total number of credit hours: 19  
Mid-Semester GPA: 3.16  

*******************************

## 输入文件：

3 345  
丽莎·米勒 990238 Y 4  
数学 MTH3345 4 A  
物理 PHY357 3 B  
计算机科学 CSC3478 3 B  
历史 HIS3536 4 A  

比尔·威尔顿 798324 N 5  
英语 ENG378 3 B  
哲学 PHL534 3 A  
化学 CHM256 4 C  
生物学 BIO243 4 A  
数学 MTH346 3 C  

丹迪·戈特 746333 Y 6  
历史 HIS101 3 A  
英语 ENG328 3 B  
数学 MTH137 3 A  
化学 CHM348 4 B  
计算机科学 CSC201 3 B  
商务 BUS128 3 C  

## 快速复习

- 1. 继承和组合（聚合）是关联两个或多个类的有意义方式。
- 2. 继承是一种“是一种”关系。
- 3. 组合（聚合）是一种“有一个”关系。
- 4. 在单继承中，派生类仅从一个称为基类的现有类派生。
- 5. 在多重继承中，派生类从多个基类派生。
- 6. 基类的私有成员仅对基类私有。派生类不能直接访问它们。
- 7. 基类的公有成员可以由派生类以公有或私有方式继承。
- 8. 派生类可以重定义基类的成员函数，但此重定义仅适用于派生类的对象。
- 9. 对基类构造函数（带参数）的调用在派生类构造函数定义的头部指定。
- 10. 如果在派生类构造函数定义的头部未指定对基类构造函数（带参数）的调用，则在派生类对象的声明和初始化期间，将执行基类的默认构造函数（如果有）。
- 11. 初始化派生类对象时，首先执行基类的构造函数。
- 12. 复习本章中给出的继承规则。
- 13. 在组合（聚合）中，一个类的成员是另一个类的对象。
- 14. 在组合（聚合）中，对成员对象构造函数的调用在类构造函数定义的头部指定。
- 15. OOD 的三个基本原则是封装、继承和多态。
- 16. 识别类、对象和操作的一个简单方法是用英语描述问题，然后识别所有名词和动词。从名词列表中选择类（对象），从动词列表中选择操作。

## 练习

练习末尾括号中的数字指的是章节开头列出的学习目标。

- 1. 将以下语句标记为真或假。
- a. 在单继承中，基类只能创建一个派生类。（1）
- b. 基类的公有成员只能在派生类中作为公有成员继承。（2）
- c. 要在派生类中重定义（或覆盖）基类的成员函数，相应的成员函数必须具有相同的名称、参数个数和参数类型。（3）
- d. 如果派生类未覆盖基类的公有成员函数，可以使用函数名和相应的参数列表来指定对该公有成员函数的调用。（3）
- e. 派生类的构造函数可以在函数定义的头部指定对基类构造函数的调用。（4）
- f. 派生类的构造函数可以使用类名来指定对基类构造函数的调用。（4）
- g. 假设 x 和 y 是类，x 的一个成员变量是类型 y 的对象，且两个类都有构造函数。x 的构造函数通过使用类型 y 的对象名来指定对 y 构造函数的调用。（4）
- h. 当派生类的析构函数执行时，它会自动调用基类的析构函数。（5）

