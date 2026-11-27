

```
// Mutator function
void setScore(double s)
{   score = s;   }

// Accessor functions
double getScore() const
{   return score;   }

char getLetterGrade() const;
}
#endif
```

现在我们将查看 FinalExam 类的一个修改版本，该类派生自 GradedActivity 类的此版本。此版本的 FinalExam 类有一个名为 adjustScore 的新成员函数。该函数直接访问 GradedActivity 类的 score 成员变量。如果 score 变量的内容的小数部分为 0.5 或更大，则该函数将 score 向上舍入到下一个整数。set 函数在计算出数值分数后调用 adjustScore 函数。（这些文件存储在学生源代码文件夹 Chapter 15/GradedActivity Version 2 中。）

## FinalExam.h (Version 2) 的内容

```
#ifndef FINAL_EXAM_H
#define FINAL_EXAM_H

#include "GradedActivity.h"

class FinalExam : public GradedActivity
{
private:
    int numQuestions;     // Number of questions
    double pointsEach;    // Points for each question
    int numMissed;        // Number of questions missed

public:
    // Default constructor
    FinalExam()
    {   numQuestions = 0;
        pointsEach = 0.0;
        numMissed = 0;   }

    // Constructor
    FinalExam(int questions, int missed)
    {   set(questions, missed);   }

    // Mutator functions
    void set(int, int);   // Defined in FinalExam.cpp
    void adjustScore();   // Defined in FinalExam.cpp

    // Accessor functions
    double getNumQuestions() const
    {   return numQuestions;   }

    double getPointsEach() const
    {   return pointsEach;   }

33 int getNumMissed() const
34 { return numMissed; }
35 };
36 #endif
```

## FinalExam.cpp (Version 2) 的内容

```
1 #include "FinalExam.h"
2
3 //********************************************************************
4 // set function
5 // The parameters are the number of questions and the
6 // number of questions missed.
7 //********************************************************************

9 void FinalExam::set(int questions, int missed)
10 {
11 double numericScore; // To hold the numeric score
12
13 // Set the number of questions and number missed.
14 numQuestions = questions;
15 numMissed = missed;
16
17 // Calculate the points for each question.
18 pointsEach = 100.0 / numQuestions;
19
20 // Calculate the numeric score for this exam.
21 numericScore = 100.0 - (missed * pointsEach);
22
23 // Call the inherited setScore function to set
24 // the numeric score.
25 setScore(numericScore);
26
27 // Call the adjustScore function to adjust
28 // the score.
29 adjustScore();
30 }
31
32 //********************************************************************
33 // Definition of Test::adjustScore. If score is within
34 // 0.5 points of the next whole point, it rounds the score up
35 // and recalculates the letter grade.
36 //********************************************************************

38 void FinalExam::adjustScore()
39 {
40 double fraction = score - static_cast<int>(score);
41
42 if (fraction >= 0.5)
43 {
44 // Adjust the score variable in the GradedActivity class.
45 score += (1.0 - fraction);
46 }
}
```

程序 15-3 演示了 GradedActivity 和 FinalExam 类的这些版本。（此文件也存储在学生源代码文件夹 Chapter 15\ GradedActivity Version 2 中。）

## 程序 15-3

```
// This program demonstrates a base class with a
// protected member.
#include <iostream>
#include <iomanip>
#include "FinalExam.h"
using namespace std;

int main()
{
   int questions; // Number of questions on the exam
   int missed; // Number of questions missed by the student

   // Get the number of questions on the final exam.
   cout << "How many questions are on the final exam? ";
   cin >> questions;

   // Get the number of questions the student missed.
   cout << "How many questions did the student miss? ";
   cin >> missed;

   // Define a FinalExam object and initialize it with
   // the values entered.
   FinalExam test(questions, missed);

   // Display the adjusted test results.
   cout << setprecision(2) << fixed;
   cout << "\nEach question counts "
   << test.getPointsEach() << " points.\n";
   cout << "The adjusted exam score is "
   << test.getScore() << endl;
   cout << "The exam grade is "
   << test.getLetterGrade() << endl;

   return 0;
}
```

## 程序输出（示例输入以粗体显示）

```
How many questions are on the final exam? 16 [Enter]
How many questions did the student miss? 5 [Enter]

Each question counts 6.25 points.
The adjusted exam score is 69.00
The exam grade is D
```

程序按预期运行。在示例运行中，学生错过了五道题，每道题价值 6.25 分。未调整的分数将是 68.75。分数已调整为 69。

## 关于基类访问说明的更多内容

FinalExam 类声明的第一行如下：

```
class FinalExam : public GradedActivity
```

此声明为基类提供公共访问说明。回顾我们之前的讨论，基类访问说明会影响继承的基类成员的访问方式。请注意不要将基类访问说明与成员访问说明混淆。成员访问说明决定类内定义的成员如何被访问。基类访问说明决定继承成员如何被访问。

当你创建派生类的对象时，它会继承基类的成员。派生类可以拥有自己的 private、protected 和 public 成员，但继承成员的访问说明是什么？这由基类访问说明决定。表 15-1 总结了基类访问说明如何影响基类成员的继承方式。

| 基类访问说明 | 基类成员在派生类中的表现 |
| :--- | :--- |
| private | 基类的 private 成员对派生类不可访问。基类的 protected 成员变为派生类的 private 成员。基类的 public 成员变为派生类的 private 成员。 |
| protected | 基类的 private 成员对派生类不可访问。基类的 protected 成员变为派生类的 protected 成员。基类的 public 成员变为派生类的 protected 成员。 |
| public | 基类的 private 成员对派生类不可访问。基类的 protected 成员变为派生类的 protected 成员。基类的 public 成员变为派生类的 public 成员。 |

如表 15-1 所示，类访问说明在确定基类成员在派生类中的表现方面提供了很大的灵活性。可以将基类的访问说明视为一个过滤器，基类成员在成为派生类的继承成员时必须通过此过滤器。图 15-3 对此进行了说明。

> 注意：如果在声明中省略了基类访问说明，则默认访问说明为 private。例如，在以下声明中，Grade 被声明为私有基类：
> 
> class Test : Grade

## 图 15-3

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_910_0.png)

## 检查点

- 15.4 private 成员和 protected 成员有什么区别？

- 15.5 成员访问说明和类访问说明有什么区别？

- 15.6 假设程序有以下类声明：

```
// Declaration of CheckPoint class.
class CheckPoint
{
   private:
      int a;
   protected:
      int b;
      int c;
   public:
      void setA(int x) { a = x; }
      void setB(int y) { b = y; }
      void setC(int z) { c = z; }
};
```

回答有关该类的以下问题：

- A) 假设另一个类 quiz 从 CheckPoint 类派生。以下是其声明的第一行：
- class quiz : private CheckPoint
- 指出 CheckPoint 类的每个成员是 private、protected、public 还是不可访问：
- a
- b
- c
- setA
- setB
- setC

