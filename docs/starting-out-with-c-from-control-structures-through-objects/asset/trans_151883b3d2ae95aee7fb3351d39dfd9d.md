

## GradedActivity.h (版本 3) 的内容

```
1 #ifndef GRADEDACTIVITY_H
2 #define GRADEDACTIVITY_H
3
4 // GradedActivity class declaration
5
6 class GradedActivity
7 {
8 protected:
9 double score; // To hold the numeric score
10 public:
11 // Default constructor
12 GradedActivity()
13 { score = 0.0; }
14
15 // Constructor
16 GradedActivity(double s)
17 { score = s; }
18
19 // Mutator function
20 void setScore(double s)
21 { score = s; }
22
23 // Accessor functions
24 double getScore() const
25 { return score; }
26
27 virtual char getLetterGrade() const;
28 };
29 #endif
```

我们对这个类所做的唯一更改是在第 27 行将 getLetterGrade 声明为 virtual。这告诉编译器不要在编译时将对 getLetterGrade 的调用与函数绑定。相反，对该函数的调用将在运行时动态绑定到函数。

当基类中的成员函数被声明为 virtual 时，派生类中出现的该函数的任何重新定义版本都会自动成为 virtual。因此，没有必要将 PassFailActivity 类中的 getLetterGrade 函数声明为 virtual。不过，出于文档目的，在 PassFailActivity 类中将该函数声明为 virtual 仍然是个好主意。PassFailActivity 类的新版本如下所示。该文件存储在学生源代码文件夹 Chapter 15\GradedActivity Version 3 中。PassFailActivity.cpp 文件未更改，因此不再显示。

## PassFailActivity.h 的内容

```
1 #ifndef PASSFAILACTIVITY_H
2 #define PASSFAILACTIVITY_H
3 #include "GradedActivity.h"
4
5 class PassFailActivity : public GradedActivity
{
    protected:
        double minPassingScore; // Minimum passing score
    public:
        // Default constructor
        PassFailActivity() : GradedActivity()
        {
            minPassingScore = 0.0;
        }

        // Constructor
        PassFailActivity(double mps) : GradedActivity()
        {
            minPassingScore = mps;
        }

        // Mutator
        void setMinPassingScore(double mps)
        {
            minPassingScore = mps;
        }

        // Accessors
        double getMinPassingScore() const
        {
            return minPassingScore;
        }

        virtual char getLetterGrade() const;
};
#endif
```

我们对这个类所做的唯一更改是在第 26 行将 getLetterGrade 声明为 virtual。程序 15-11 与程序 15-10 相同，只是它使用了 GradedActivity 和 PassFailActivity 类的修正版本。该文件也存储在学生源代码文件夹 Chapter 15\GradedActivity Version 3 中。

## 程序 15-11

```
#include <iostream>
#include <iomanip>
#include "PassFailActivity.h"
using namespace std;

// Function prototype
void displayGrade(const GradedActivity &);

int main()
{
    // Create a PassFailActivity object. Minimum passing
    // score is 70.
    PassFailActivity test(70);

    // Set the score to 72.
    test.setScore(72);

    // Display the object's grade data. The letter grade
    // should be 'P'. What will be displayed?
    displayGrade(test);

    return 0;
}
```

## 程序 15-11（续）

```
23 //**********************************************************************
24 // The displayGrade function displays a GradedActivity object's *
25 // numeric score and letter grade. *
26 //**********************************************************************
27
28 void displayGrade(const GradedActivity &activity)
29 {
30     cout << setprecision(1) << fixed;
31     cout << " The activity's numeric score is "
32         << activity.getScore() << endl;
33     cout << " The activity's letter grade is "
34         << activity.getLetterGrade() << endl;
35 }
```

## 程序输出

The activity's numeric score is 72.0
The activity's letter grade is P

既然 getLetterGrade 函数已被声明为 virtual，程序现在可以正常工作了。这种行为被称为多态性。多态性一词的意思是能够采取多种形式。程序 15-12 通过将 GradedActivity 和 PassFailExam 类的对象传递给 displayGrade 函数来演示多态性。该文件存储在学生源代码文件夹 Chapter 15\GradedActivity Version 3 中。

## 程序 15-12

```
1 #include <iostream>
2 #include <iomanip>
3 #include "PassFailExam.h"
4 using namespace std;
5
6 // Function prototype
7 void displayGrade(const GradedActivity &);
8
9 int main()
10 {
11     // Create a GradedActivity object. The score is 88.
12     GradedActivity test(88.0);
13
14     // Create a PassFailExam object. There are 100 questions,
15     // the student missed 25 of them, and the minimum passing
16     // score is 70.
17     PassFailExam test2(100, 25, 70.0);
18
19     // Display the grade data for both objects.
20     cout << " Test 1:\n";
21     displayGrade(test1); // GradedActivity object
22     cout << "\nTest 2:\n";
23 displayGrade(test2); // PassFailExam object
24 return 0;
25 }
26
27 //*************************************************************
28 // The displayGrade function displays a GradedActivity object's *
29 // numeric and letter grade. *
30 //*************************************************************
31
32 void displayGrade(const GradedActivity &activity)
33 {
34 cout << setprecision(1) << fixed;
35 cout << "The activity's numeric score is "
36 << activity.getScore() << endl;
37 cout << "The activity's letter grade is "
38 << activity.getLetterGrade() << endl;
39 }
```

## 程序输出

Test 1:
The activity's numeric score is 88.0
The activity's letter grade is B

Test 2:
The activity's numeric score is 75.0
The activity's letter grade is P

## 多态性需要引用或指针

程序 15-11 和 15-12 中的 displayGrade 函数使用 GradedActivity 引用变量作为其参数。当我们调用该函数时，是通过引用传递对象。然而，当对象按值传递时，多态行为是不可能的。例如，假设 displayGrade 函数像下面这样编写：

```
// Polymorphic behavior is not possible with this function.
void displayGrade(const GradedActivity activity)
{
cout << setprecision(1) << fixed;
cout << "The activity's numeric score is "
<< activity.getScore() << endl;
cout << "The activity's letter grade is "
<< activity.getLetterGrade() << endl;
}
```

在这个版本的函数中，activity 参数是一个对象变量，而不是引用变量。假设我们使用以下代码调用这个版本的函数：

```
// Create a GradedActivity object. The score is 88.
GradedActivity test1(88.0);

// Create a PassFailExam object. There are 100 questions,
// the student missed 25 of them, and the minimum passing
// score is 70.
PassFailExam test2(100, 25, 70.0);

// Display the grade data for both objects.
cout << "Test 1:\n";
displayGrade(test1); // Pass the GradedActivity object
cout << "\nTest 2:\n";
displayGrade(&test2); // Pass the PassFailExam object
```

这段代码将产生以下输出：

Test 1:
The activity's numeric score is 88.0
The activity's letter grade is B

Test 2:
The activity's numeric score is 75.0
The activity's letter grade is C

尽管 getLetterGrade 函数被声明为 virtual，静态绑定仍然会发生，因为 activity 既不是引用变量也不是指针。

或者，我们本可以在 displayGrade 函数中使用 GradedActivity 指针，如程序 15-13 所示。该文件也存储在学生源代码文件夹 Chapter 15\GradedActivity Version 3 中。

```
#include <iostream>
#include <iomanip>
#include "PassFailExam.h"
using namespace std;

// Function prototype
void displayGrade(const GradedActivity *);

int main()
{
 // Create a GradedActivity object. The score is 88.
 GradedActivity test1(88.0);

 // Create a PassFailExam object. There are 100 questions,
 // the student missed 25 of them, and the minimum passing
 // score is 70.
 PassFailExam test2(100, 25, 70.0);

 // Display the grade data for both objects.
 cout << "Test 1:\n";
 displayGrade(&test1); // Address of the GradedActivity object
 cout << "\nTest 2:\n";
 displayGrade(&test2); // Address of the PassFailExam object
 return 0;
}

//***************************************************************
// The displayGrade function displays a GradedActivity object's *
// numeric score and letter grade. This version of the function *
// uses a GradedActivity pointer as its parameter. *
//***************************************************************
