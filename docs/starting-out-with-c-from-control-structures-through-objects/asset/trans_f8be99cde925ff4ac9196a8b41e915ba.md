
## 程序 15-7（续）

```cpp
// Display the grade data.
cout << fixed << setprecision(2);
cout << "The raw score is "
     << exam.getRawScore() << endl;
cout << "The curved score is "
     << exam.getScore() << endl;
cout << "The curved grade is "
     << exam.getLetterGrade() << endl;

return 0;
}
```

### 程序输出，示例输入以粗体显示

Enter the student's raw numeric score: **87 [Enter]**
Enter the curve percentage for this student: **1.06 [Enter]**
The raw score is 87.00
The curved score is 92.22
The curved grade is A

需要注意的是，即使派生类可能重新定义基类中的函数，定义为基类类型的对象仍然调用基类版本的函数。程序 15-8 演示了这一点。

## 程序 15-8

```cpp
// This program demonstrates that when a derived class function
// overrides a base class function, objects of the base class
// still call the base class version of the function.
#include <iostream>
using namespace std;

class BaseClass
{
   public:
      void showMessage()
         { cout << "This is the Base class.\n"; }
};

class DerivedClass : public BaseClass
{
   public:
      void showMessage()
         { cout << "This is the Derived class.\n"; }
};

int main()
{
   BaseClass b;
   DerivedClass d;
   b.showMessage();
   d.showMessage();

   return 0;
}
```

> **程序输出**
> 这是基类。
> 这是派生类。

在程序 15-8 中，声明了一个名为 BaseClass 的类，带有一个名为 showMessage 的成员函数。然后声明了一个名为 DerivedClass 的类，也带有一个 showMessage 成员函数。顾名思义，DerivedClass 派生自 BaseClass。在 main 函数中定义了两个对象 b 和 d。对象 b 是 BaseClass 对象，d 是 DerivedClass 对象。当使用 b 调用 showMessage 函数时，执行的是 BaseClass 版本。同样，当使用 d 调用 showMessage 时，使用的是 DerivedClass 版本。

## 15.5 类层次结构

**概念：** 基类也可以派生自另一个类。

有时，建立一个类层次结构是可取的，其中一个类继承自第二个类，第二个类又继承自第三个类，如图 15-4 所示。在某些情况下，类继承会持续多层。

### 图 15-4

![](img/cb50af9c16179642c9b2f83307a76847_928_0.png)

在图 15-4 中，类 C 继承 ClassB 的成员，包括 ClassB 从 ClassA 继承的成员。让我们看看这样的继承链示例。考虑以下 PassFailActivity 类，它继承自 GradedActivity 类。该类旨在确定通过的字母等级 'P' 或不通过的字母等级 'F'。（此文件存储在学生源代码文件夹 Chapter 15\PassFailActivity 中。）

### PassFailActivity.h 的内容

```
1 #ifndef PASSFAILACTIVITY_H
2 #define PASSFAILACTIVITY_H
3 #include "GradedActivity.h"
4 
5 class PassFailActivity : public GradedActivity
6 {
7 protected:
8 double minPassingScore; // Minimum passing score.
9 public:
10 // Default constructor
11 PassFailActivity() : GradedActivity()
12 { minPassingScore = 0.0; }
13 
14 // Constructor
15 PassFailActivity(double mps) : GradedActivity()
16 { minPassingScore = mps; }
17 
18 // Mutator
19 void setMinPassingScore(double mps)
20 { minPassingScore = mps; }
21 
22 // Accessors
23 double getMinPassingScore() const
24 { return minPassingScore; }
25 
26 char getLetterGrade() const;
27 };
28 #endif
```

PassFailActivity 类有一个名为 minPassingScore 的私有成员变量。该变量保存活动的最低及格分数。第 11 到 12 行的默认构造函数将 minPassingScore 设置为 0.0。第 15 到 16 行的重载构造函数接受一个 double 参数，即活动的最低及格分数。该值存储在 minPassingScore 变量中。getLetterGrade 成员函数在以下 PassFailActivity.cpp 文件中定义。（此文件也存储在学生源代码文件夹 Chapter 15\PassFailActivity 中。）

### PassFailActivity.cpp 的内容

```
1 #include "PassFailActivity.h"
2 
3 //***************************************************************
4 // Member function PassFailActivity::getLetterGrade *
5 // This function returns 'P' if the score is passing, *
6 // otherwise it returns 'F'. *
7 //***************************************************************
char PassFailActivity::getLetterGrade() const
{
   char letterGrade;

   if (score >= minPassingScore)
      letterGrade = 'P';
   else
      letterGrade = 'F';

   return letterGrade;
}
```

这个 getLetterGrade 成员函数重新定义了 PassFailActivity 类的 getLetterGrade。这个版本的函数如果数值分数大于或等于 minPassingScore，则返回等级 'P'。否则，函数返回等级 'F'。

PassFailActivity 类表示学生及格/不及格活动的一般特征。然而，可能有多种类型的及格/不及格活动。假设我们需要一个更专门的类，例如用于确定学生及格/不及格考试成绩的类。以下 PassFailExam 类是一个示例。该类派生自 PassFailActivity 类。它继承 PassFailActivity 的所有成员，包括 PassFailActivity 从 GradedActivity 继承的成员。PassFailExam 类计算考试中每个问题的分值，以及学生的数值分数。（这些文件存储在学生源代码文件夹 Chapter 15\PassFailActivity 中。）

### PassFailExam.h 的内容

```
#ifndef PASSFAILEXAM_H
#define PASSFAILEXAM_H
#include "PassFailActivity.h"

class PassFailExam : public PassFailActivity
{
private:
   int numQuestions;    // Number of questions
   double pointsEach;   // Points for each question
   int numMissed;       // Number of questions missed
public:
      // Default constructor
   PassFailExam() : PassFailActivity()
   {
      numQuestions = 0;
      pointsEach = 0.0;
      numMissed = 0;
   }
      // Constructor
   PassFailExam(int questions, int missed, double mps) :
      PassFailActivity(mps)
   { set(questions, missed); }

// Mutator function
void set(int, int); // Defined in PassFailExam.cpp

// Accessor functions
double getNumQuestions() const
{
    return numQuestions;
}
double getPointsEach() const
{
    return pointsEach;
}
int getNumMissed() const
{
    return numMissed;
};
#endif
```

### PassFailExam.cpp 的内容

```
#include "PassFailExam.h"

//***************************************************************
// set function
// The parameters are the number of questions and the *
// number of questions missed. *
//***************************************************************

void PassFailExam::set(int questions, int missed)
{
    double numericScore; // To hold the numeric score

    // Set the number of questions and number missed.
    numQuestions = questions;
    numMissed = missed;

    // Calculate the points for each question.
    pointsEach = 100.0 / numQuestions;

    // Calculate the numeric score for this exam.
    numericScore = 100.0 - (missed * pointsEach);

    // Call the inherited setScore function to set
    // the numeric score.
    setScore(numericScore);
}
```

PassFailExam 类继承 PassFailActivity 类的所有成员，包括 PassFailActivity 从 GradedActivity 继承的成员。因为使用了公有基类访问说明，PassFailActivity 的所有受保护成员都成为 PassFailExam 的受保护成员，PassFailActivity 的所有公有成员都成为 PassFailExam 的公有成员。表 15-2 列出了 PassFailExam 类的所有成员变量，表 15-3 列出了所有成员函数。这些包括从基类继承的成员。
