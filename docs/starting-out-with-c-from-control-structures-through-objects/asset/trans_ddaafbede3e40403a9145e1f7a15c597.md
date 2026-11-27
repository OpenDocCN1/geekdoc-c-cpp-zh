

```cpp
// Mutator function
void setScore(double s)
{
    score = s;
}
// Accessor functions
double getScore() const
{
    return score;
}
char getLetterGrade() const;
};
#endif
```

现在我们将查看 FinalExam 类的修改版本，该类派生自此版本的 GradedActivity 类。此版本的 FinalExam 类有一个名为 adjustScore 的新成员函数。该函数直接访问 GradedActivity 类的 score 成员变量。如果 score 变量的内容具有 0.5 或更大的小数部分，则该函数将 score 向上舍入到下一个整数。set 函数在计算数值分数后调用 adjustScore 函数。（这些文件存储在学生源代码文件夹 Chapter 15\GradedActivity Version 2 中。）

## FinalExam.h (Version 2) 的内容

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
    {
        numQuestions = 0;
        pointsEach = 0.0;
        numMissed = 0;
    }
    // Constructor
    FinalExam(int questions, int missed)
    {
        setQuestions(questions, missed);
    }
    // Mutator functions
    void set(int, int); // Defined in FinalExam.cpp
    void adjustScore(); // Defined in FinalExam.cpp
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
    }
};
#endif
```

## FinalExam.cpp (Version 2) 的内容

```
#include "FinalExam.h"

//******************************************************************
// set function
// The parameters are the number of questions and the
// number of questions missed.
//******************************************************************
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

    // Call the adjustScore function to adjust
    // the score.
    adjustScore();
}

/******************************************************************
// Definition of Test::adjustScore. If score is within
// 0.5 points of the next whole point, it rounds the score up
// and recalculates the letter grade.
//******************************************************************
void FinalExam::adjustScore()
{
    double fraction = score - static_cast<int>(score);

    if (fraction >= 0.5)
    {
        // Adjust the score variable in the GradedActivity class.
        score += (1.0 - fraction);
    }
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

How many questions are on the final exam? 16 [Enter]
How many questions did the student miss? 5 [Enter]

Each question counts 6.25 points.
The adjusted exam score is 69.00
The exam grade is B

该程序按预期运行。在示例运行中，学生错过了五道题，每道题价值 6.25 分。未调整的分数将是 68.75。分数已调整为 69。

## 关于基类访问说明的更多信息

Exam 类声明的第一行读取：

```
class FinalExam : public GradedActivity
```

此声明为基类提供公共访问说明。回顾我们之前的讨论，基类访问说明影响继承的基类成员的访问方式。要小心不要将基类访问说明与成员访问说明混淆。成员说明确定类中定义的成员的访问方式。基类访问说明确定继承成员的访问方式。

当您创建派生类的对象时，它将继承基类的成员。派生类可以有自己的私有、受保护和公共成员，但继承成员的访问说明是什么？这由基类访问说明决定。表 15-1 总结了基类访问说明如何影响基类成员的继承方式。

| 基类访问说明 | 基类成员在派生类中显示的方式 |
| :--- | :--- |
| private | 基类的私有成员对派生类不可访问。基类的受保护成员成为派生类的私有成员。基类的公共成员成为派生类的私有成员。 |
| protected | 基类的私有成员对派生类不可访问。基类的受保护成员成为派生类的受保护成员。基类的公共成员成为派生类的受保护成员。 |
| public | 基类的私有成员对派生类不可访问。基类的受保护成员成为派生类的受保护成员。基类的公共成员成为派生类的公共成员。 |

如您从表 15-1 中所见，类访问说明为您提供了很大的灵活性，以确定基类成员将如何在派生类中显示。将基类的访问说明视为基类成员在成为派生类的继承成员时必须通过的过滤器。图 15-3 对此进行了说明。

注意：如果在声明中省略基类访问说明，则默认访问说明为 private。例如，在以下声明中，Grade 被声明为私有基类：

```
class Test : Grade
```

## 图 15-3

![](img/cb50af9c16179642c9b2f83307a76847_910_0.png)

## 检查点

- 15.4 私有成员和受保护成员有什么区别？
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
        void setA(int x) { a = x; }
     public:
        void setB(int y) { b = y; }
        void setC(int z) { c = z; }
  };
  ```

  回答有关该类的以下问题：

  - A) 假设另一个类 Quiz 派生自 CheckPoint 类。以下是其声明的第一行：

    ```
    class Quiz : private CheckPoint
    ```

    指示 CheckPoint 类的每个成员是私有、受保护、公共还是不可访问：

    - a
    - b
    - c
    - setA
    - setB
    - setC

