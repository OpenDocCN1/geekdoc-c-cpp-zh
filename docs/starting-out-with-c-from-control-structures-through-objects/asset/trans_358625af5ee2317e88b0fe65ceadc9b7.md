

## 第15章 继承、多态和虚函数

- 15.1 什么是继承？
- 15.2 受保护成员和类访问
- 15.3 基类和派生类中的构造函数和析构函数
- 15.4 重定义基类函数
- 15.5 类层次结构
- 15.6 多态和虚成员函数
- 15.7 抽象基类和纯虚函数
- 15.8 多重继承

### 15.1 什么是继承？

**概念：** 继承允许一个新类基于现有类。新类继承其所基于的类的所有成员变量和函数（构造函数和析构函数除外）。

#### 泛化与特化

在现实世界中，你可以找到许多对象，它们是其他更通用对象的特化版本。例如，“昆虫”一词描述了一种非常通用的生物，具有众多特征。因为蚱蜢和大黄蜂是昆虫，所以它们具有昆虫的所有一般特征。此外，它们还有自己特有的特征。例如，蚱蜢有跳跃能力，大黄蜂有螫针。蚱蜢和大黄蜂是昆虫的特化版本。图15-1对此进行了说明。

Figure 15-1

![](img/cb50af9c16179642c9b2f83307a76847_897_0.png)

#### 继承与“是一种”关系

当一个对象是另一个对象的特化版本时，它们之间存在“是一种”关系。例如，蚱蜢是一种昆虫。以下是“是一种”关系的其他一些示例。

- 贵宾犬是一种狗。
- 汽车是一种车辆。
- 树是一种植物。
- 矩形是一种形状。
- 足球运动员是一种运动员。

当类之间存在“是一种”关系时，这意味着特化类具有通用类的所有特征，加上使其特殊的其他特征。在面向对象编程中，继承用于在类之间创建“是一种”关系。

继承涉及基类和派生类。基类是通用类，派生类是特化类。派生类基于或源自基类。你可以将基类视为父类，将派生类视为子类。图15-2对此进行了说明。

Figure 15-2

![](img/cb50af9c16179642c9b2f83307a76847_897_1.png)

派生类继承基类的成员变量和成员函数，无需重写其中任何一个。此外，可以向派生类添加新的成员变量和函数，使其比基类更具特化性。

让我们看看如何使用继承的示例。大多数老师会为学生布置各种评分活动。评分活动可以获得数字分数，例如70、85、90等，以及字母等级，例如A、B、C、D或E。以下GradedActivity类旨在保存评分活动的数字分数和字母等级。当类存储数字分数时，它会自动确定字母等级。（这些文件存储在学生源代码文件夹 Chapter 15\ GradedActivity Version 1 中。）

#### GradedActivity.h（版本1）的内容

```
#ifndef GRADEDACTIVITY_H
#define GRADEDACTIVITY_H

// GradedActivity class declaration
class GradedActivity
{
private:
   double score; // To hold the numeric score
public:
   // Default constructor
   GradedActivity()
   { score = 0.0; }

   // Constructor
   GradedActivity(double s)
   { score = s; }

   // Mutator function
   void setScore(double s)
   { score = s; }

   // Accessor functions
   double getScore() const
   { return score; }

   char getLetterGrade() const;
};

#endif
```

#### GradedActivity.cpp（版本1）的内容

```
#include "GradedActivity.h"

//************************
// Member function GradedActivity::getLetterGrade *
//************************

char GradedActivity::getLetterGrade() const
{
   char letterGrade; // To hold the letter grade

   if (score > 89)
      letterGrade = 'A';
   else if (score > 79)
      letterGrade = 'B';
   else if (score > 69)
      letterGrade = 'C';
   else if (score > 59)
      letterGrade = 'D';
   else
      letterGrade = 'F';

   return letterGrade;
}
```

GradedActivity类有一个默认构造函数，用于将score成员变量初始化为0.0。第二个构造函数接受score的参数。setScore成员函数也接受score变量的参数，getLetterGrade成员函数返回与score值对应的字母等级。程序15-1演示了GradedActivity类。（该文件也存储在学生源代码文件夹 Chapter 15\\GradedActivity Version 1 中。）

#### 程序15-1

```
// This program demonstrates the GradedActivity class.
#include <iostream>
#include "GradedActivity.h"
using namespace std;

int main()
{
   double testScore; // To hold a test score

   // Create a GradedActivity object for the test.
   GradedActivity test;

   // Get a numeric test score from the user.
   cout << "Enter your numeric test score: ";
   cin >> testScore;

   // Store the numeric score in the test object.
   test.setScore(testScore);

   // Display the letter grade for the test.
   cout << "The grade for that test is "
        << test.getLetterGrade() << endl;

   return 0;
}
```

**带有示例输入的程序输出（以粗体显示）**
Enter your numeric test score: 89 [Enter]
The grade for that test is B

**带有不同示例输入的程序输出（以粗体显示）**
Enter your numeric test score: 75 [Enter]
The grade for that test is C

GradedActivity类代表了学生评分活动的一般特征。然而，存在多种不同类型的评分活动，例如小测验、期中考试、期末考试、实验报告、论文等。由于这些评分活动的数字分数可能以不同方式确定，我们可以创建派生类来处理每一种。例如，以下代码显示了FinalExam类，它派生自GradedActivity类。它具有考试题目数量（numQuestions）、每题分值（pointsEach）以及学生错题数量（numMissed）的成员变量。这些文件也存储在学生源代码文件夹 Chapter 15/GradedActivity Version 1 中。

#### FinalExam.h 的内容

```
#ifndef FINALEXAM_H
#define FINALEXAM_H
#include "GradedActivity.h"

class FinalExam : public GradedActivity
{
private:
   int numQuestions; // Number of questions
   double pointsEach; // Points for each question
   int numMissed; // Number of questions missed

public:
   // Default constructor
   FinalExam()
   {
      numQuestions = 0;
      pointsEach = 0.0;
      numMissed = 0;
   }

   // Constructor
   FinalExam(int questions, int missed)
   { set(questions, missed); }

   // Mutator function
   void set(int, int); // Defined in FinalExam.cpp

   // Accessor functions
   double getNumQuestions() const
   { return numQuestions; }

   double getPointsEach() const
   { return pointsEach; }

   int getNumMissed() const
   {
      return numMissed;
   }
};
#endif
```

#### FinalExam.cpp 的内容

```
#include "FinalExam.h"

//********************************************************************
// set function
// The parameters are the number of questions and the
// number of questions missed.
//********************************************************************

void FinalExam::set(int questions, int missed)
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

此代码中唯一的新表示法位于FinalExam.h文件的第5行，内容如下

```
class FinalExam : public GradedActivity
```

此行指示正在声明的类的名称及其派生的基类的名称。FinalExam是正在声明的类的名称，GradedActivity是其继承的基类的名称。

![](img/cb50af9c16179642c9b2f83307a76847_901_0.png)

如果我们想表达两个类之间的关系，可以说FinalExam是一种GradedActivity。

单词public位于FinalExam.h文件第5行基类名称之前，是基类访问说明符。它影响基类成员如何被派生类继承。当你创建派生类的对象时，你可以认为

