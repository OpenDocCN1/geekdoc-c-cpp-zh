
此页故意留空

## 第 15 章 继承、多态和虚函数

- 15.1 什么是继承？
- 15.2 受保护成员和类访问
- 15.3 基类和派生类中的构造函数和析构函数
- 15.4 重新定义基类函数
- 15.5 类层次结构
- 15.6 多态和虚成员函数
- 15.7 抽象基类和纯虚函数
- 15.8 多重继承

### 15.1 什么是继承？

**CONCEPT:** 继承允许新类基于现有类。新类继承其所基于的类的所有成员变量和函数（构造函数和析构函数除外）。

### 泛化与特化

在现实世界中，你可以找到许多对象，它们是其他更通用对象的特化版本。例如，“昆虫”这一术语描述了一种非常通用的生物，具有众多特征。因为蚱蜢和大黄蜂是昆虫，所以它们具有昆虫的所有通用特征。此外，它们还有自己特有的特征。例如，蚱蜢有跳跃能力，而大黄蜂有螫针。蚱蜢和大黄蜂是昆虫的特化版本。如图 15-1 所示。

### 图 15-1

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_897_0.png)

所有昆虫都有某些特征。

除了常见的昆虫特征外，大黄蜂还有自己独特的特征，例如能够螫人。

除了常见的昆虫特征外，蚱蜢还有自己独特的特征，例如跳跃能力。

### 继承与“是一种”关系

当一个对象是另一个对象的特化版本时，它们之间存在“是一种”关系。例如，蚱蜢是一种昆虫。以下是“是一种”关系的其他一些示例。

- 一只贵宾犬是一条狗。
- 一辆汽车是一种车辆。
- 一个轮胎是一个部件。
- 一个矩形是一个形状。
- 一名足球运动员是一名运动员。

当类之间存在“是一种”关系时，这意味着特化类具有通用类的所有特征，加上使其特殊的其他特征。在面向对象编程中，继承用于在类之间创建“是一种”关系。

继承涉及基类和派生类。基类是通用类，派生类是特化类。派生类基于或派生自基类。你可以把基类看作父类，把派生类看作子类。如图 15-2 所示。

### 图 15-2

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_897_1.png)

派生类继承基类的成员变量和成员函数，无需重写其中任何一个。此外，可以向派生类添加新的成员变量和函数，使其比基类更具特化性。

让我们看看如何使用继承的示例。大多数老师为学生布置各种评分活动。评分活动可以接收数字分数，例如 70、85、90 等等，以及字母等级，例如 A、B、C、D 或 F。以下 GradedActivity 类旨在保存评分活动的数字分数和字母等级。当类存储数字分数时，它会自动确定字母等级。（这些文件存储在学生源代码文件夹 Chapter 15\ GradedActivity Version 1 中。）

### GradedActivity.h 的内容（版本 1）

```
1 #ifndef GRADEDACTIVITY_H
2 #define GRADEDACTIVITY_H
3
4 // GradedActivity class declaration
5
6 class GradedActivity
7 {
8   private:
9     double score; // To hold the numeric score
10
11   public:
12     // Default constructor
13     GradedActivity()
14       { score = 0.0; }
15
16     // Constructor
17     GradedActivity(double s)
18       { score = s; }
19
20     // Mutator function
21     void setScore(double s)
22       { score = s; }
23
24     // Accessor functions
25     double getScore() const
26       { return score; }
27
28     char getLetterGrade() const;
29 };
30 #endif
```

### GradedActivity.cpp 的内容（版本 1）

```
1 #include "GradedActivity.h"
2
3 //********************************************************************
4 // Member function GradedActivity::getLetterGrade *
5 //********************************************************************
7 char GradedActivity::getLetterGrade() const
8 {
9    char letterGrade; // To hold the letter grade
10
11   if (score > 89)
12      letterGrade = 'A';
13   else if (score > 79)
14      letterGrade = 'B';
15   else if (score > 69)
16      letterGrade = 'C';
17   else if (score > 59)
18      letterGrade = 'D';
19   else
20      letterGrade = 'F';
21
22   return letterGrade;
23 }
```

GradedActivity 类有一个默认构造函数，用于将 score 成员变量初始化为 0.0。第二个构造函数接受 score 的参数。setScore 成员函数也接受 score 变量的参数，而 getLetterGrade 成员函数返回与 score 中的值对应的字母等级。程序 15-1 演示了 GradedActivity 类。（此文件也存储在学生源代码文件夹 Chapter 15\GradedActivity Version 1 中。）

### 程序 15-1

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

**带有示例输入的程序输出（示例输入以粗体显示）**
Enter your numeric test score: 89 [Enter]
The grade for that test is B

**带有不同示例输入的程序输出（示例输入以粗体显示）**
Enter your numeric test score: 75 [Enter]
The grade for that test is C

GradedActivity 类代表学生评分活动的通用特征。然而，存在多种不同类型的评分活动，例如小测验、期中考试、期末考试、实验报告、论文等等。由于这些评分活动的数字分数可能以不同方式确定，我们可以创建派生类来处理每一种。例如，以下代码显示了 FinalExam 类，它派生自 GradedActivity 类。它具有用于考试题目数量（numQuestions）、每道题的分值（pointsEach）以及学生答错的题目数量（numMissed）的成员变量。这些文件也存储在学生源代码文件夹 Chapter 15\GradedActivity Version 1 中。

### FinalExam.h 的内容

```
#ifndef FINAL_EXAM_H
#define FINAL_EXAM_H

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
{ numQuestions = 0;
pointsEach = 0.0;
numMissed = 0; }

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
{ return numMissed; }
}
#endif
```

### FinalExam.cpp 的内容

```
#include "FinalExam.h"

//********************************************************************
// set function
// The parameters are the number of questions and the
// number of questions missed.
//********************************************************************
void FinalExam::set(int questions, int missed)
{
   double numericScore;  // To hold the numeric score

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

此代码中唯一的新表示法位于 FinalExam.h 文件的第 5 行，内容如下

```
class FinalExam : public GradedActivity
```

此行指示正在声明的类的名称及其派生自的基类的名称。FinalExam 是正在声明的类的名称，GradedActivity 是其继承的基类的名称。

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_901_0.png)

如果我们想表达两个类之间的关系，可以说 FinalExam 是一种 GradedActivity。

单词 public，位于 FinalExam.h 文件第 5 行基类名称之前，是基类访问说明符。它影响派生类如何继承基类的成员。当你创建派生类的对象时，你可以把
