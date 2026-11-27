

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

**程序输出**
This is the Base class.
This is the Derived class.

在程序 15-7 中，声明了一个名为 BaseClass 的类，其中包含名为 showMessage 的成员函数。接着声明了一个名为 DerivedClass 的类，同样包含 showMessage 成员函数。正如它们的名称所暗示的，DerivedClass 派生自 BaseClass。在函数 main 中定义了两个对象 b 和 d。对象 b 是 BaseClass 对象，d 是 DerivedClass 对象。当使用 b 调用 showMessage 函数时，执行的是 BaseClass 版本。同样，当使用 d 调用 showMessage 时，使用的是 DerivedClass 版本。

## 15.5 类层次结构

**概念：** 基类也可以派生自另一个类。

有时，有必要建立一个类层次结构，其中一个类继承自第二个类，而第二个类又继承自第三个类，如图 15-4 所示。在某些情况下，类的继承会延续多层。

在图 15-4 中，ClassC 继承了 ClassB 的成员，包括 ClassB 从 ClassA 继承的成员。让我们看看这样一个继承链的示例。考虑以下 PassFailActivity 类，它继承自 GradedActivity 类。该类旨在确定通过的字母等级为 'P'，或不通过的等级为 'F'。（此文件存储在学生源代码文件夹 Chapter 15\PassFailActivity 中。）

### 图 15-4

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_923_0.png)

### PassFailActivity.h 的内容

```
1 #ifndef PASSFAILACTIVITY_H
2 #define PASSFAILACTIVITY_H
3
4 #include "GradedActivity.h"
5
6 class PassFailActivity : public GradedActivity
7 {
8 protected:
9 double minPassingScore; // Minimum passing score.
10 public:
11 // Default constructor
12 PassFailActivity() : GradedActivity()
13 { minPassingScore = 0.0; }
14
15 // Constructor
16 PassFailActivity(double mps) : GradedActivity()
17 { minPassingScore = mps; }
18
19 // Mutator
20 void setMinPassingScore(double mps)
21 { minPassingScore = mps; }
22
23 // Accessors
24 double getMinPassingScore() const
25 { return minPassingScore; }
26
27 char getLetterGrade() const;
28 };
29 #endif
```

PassFailActivity 类具有一个名为 minPassingScore 的私有成员变量。该变量保存活动的最低及格分数。默认构造函数（第 11 至 12 行）将 minPassingScore 设置为 0.0。重载构造函数（第 15 至 16 行）接受一个 double 参数，即活动的最低及格分数。该值存储在 minPassingScore 变量中。getLetterGrade 成员函数在以下 PassFailActivity.cpp 文件中定义。（此文件也存储在学生源代码文件夹 Chapter 15\PassFailActivity 中。）

### PassFailActivity.cpp 的内容

```
1 #include "PassFailActivity.h"
2
3 //**************
4 // Member function PassFailActivity::getLetterGrade *
5 // This function returns 'P' if the score is passing, *
6 // otherwise it returns 'F'. *
7 //**************
8
9 char PassFailActivity::getLetterGrade() const
10 {
11   char letterGrade;
12
13   if (score >= minPassingScore)
14     letterGrade = 'P';
15   else
16     letterGrade = 'F';
17
18   return letterGrade;
19 }
```

这个 getLetterGrade 成员函数重新定义了 GradedActivity 类的 getLetterGrade 成员函数。此版本的函数在数值分数大于或等于 minPassingScore 时返回等级 'P'。否则，函数返回等级 'F'。

PassFailActivity 类代表了学生通过或不通过活动的一般特征。然而，可能有多种类型的通过或不通过活动。假设我们需要一个更专门的类，例如一个根据通过或不通过考试确定学生等级的类。以下 PassFailExam 类是一个示例。该类派生自 PassFailActivity 类。它继承 PassFailActivity 的所有成员，包括 PassFailActivity 从 GradedActivity 继承的成员。PassFailExam 类计算考试中每个问题的分值，以及学生的数值分数。（这些文件存储在学生源代码文件夹 Chapter 15\PassFailActivity 中。）

### PassFailExam.h 的内容

```
1 #ifndef PASSFAILEXAM_H
2 #define PASSFAILEXAM_H
3
4 #include "PassFailActivity.h"
5
6 class PassFailExam : public PassFailActivity
7 {
private:
   int numQuestions;          // Number of questions
   double pointsEach;         // Points for each question
   int numMissed;             // Number of questions missed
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
   void set(int, int);        // Defined in PassFailExam.cpp
   // Accessor functions
   double getNumQuestions() const
   { return numQuestions; }
   double getPointsEach() const
   { return pointsEach; }
   int getNumMissed() const
   { return numMissed; }
};
#endif
```

### PassFailExam.cpp 的内容

```
#include "PassFailExam.h"

//***************************************************************
// set function                                                *
// The parameters are the number of questions and the          *
// number of questions missed.                                 *
//***************************************************************
void PassFailExam::set(int questions, int missed)
{
   double numericScore;        // To hold the numeric score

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

PassFailExam 类继承 PassFailActivity 类的所有成员，包括 PassFailActivity 从 GradedActivity 继承的成员。因为使用了公有基类访问说明符，PassFailActivity 的所有受保护成员都成为 PassFailExam 的受保护成员，PassFailActivity 的所有公有成员都成为 PassFailExam 的公有成员。表 15-2 列出了 PassFailExam 类的所有成员变量，表 15-3 列出了所有成员函数。这些包括从基类继承的成员。

| PassFailExam 类的成员变量 | 访问权限 | 是否继承？ |
| :--- | :--- | :--- |
| numQuestions | protected | 否 |
| pointsEach | protected | 否 |
| numMissed | protected | 否 |
| minPassingScore | protected | 是，来自 PassFailActivity |
| score | protected | 是，来自 PassFailActivity（由其从 GradedActivity 继承） |

| PassFailExam 类的成员函数 | 访问权限 | 是否继承？ |
| :--- | :--- | :--- |
| set | public | 否 |
| getNumQuestions | public | 否 |
| getPointsEach | public | 否 |
| getNumMissed | public | 否 |
| setMinPassingScore | public | 是，来自 PassFailActivity |
| getMinPassingScore | public | 是，来自 PassFailActivity |
| getLetterGrade | public | 是，来自 PassFailActivity |
| setScore | public | 是，来自 PassFailActivity（由其从 GradedActivity 继承） |
| getScore | public | 是，来自 PassFailActivity（由其从 GradedActivity 继承） |

程序 15-8 演示了 PassFailExam 类。此文件也存储在学生源代码文件夹 Chapter 15\PassFailActivity 中。

