

![](img/bd41361c8cd4e736eeb035c1237fbe0f_936_0.png)

换言之，类 **SortedList** 包含一个 **Entry** 对象数组。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_936_1.png)

现在将客户端程序加入其中。它与这些类有什么关系？在我们的示例中，**main** 声明了三个类型为 **Entry** 的变量，然后将它们插入到一个类型为 **SortedList** 的变量中。通过这些，我们的客户端程序还包含类 **Name** 和 **TimeOfDay** 的对象。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_936_2.png)

从技术上讲，**main** 不是一个类，而是一个函数。然而，我们在 UML 图中为它画了一个方框，以显示其与交互类的关系。在其他一些面向对象编程语言中，例如 Java，main 或其等价物会定义在一个类中，因为在这些语言中类是组织代码的主要方式。由于 C++ 更贴近 C（C 不是面向对象的），C++ 中的代码可以组织为类和独立函数。有些程序员会争辩说，为了使 C++ 应用程序更纯粹地面向对象，main 应该只包含对类中方法的调用；因此，他们会从 UML 类图中省略 main。因为我们发现让 main 做更多的事情很有用，我们将其图示为如果它在一个单独的类中一样。

## 问题解决案例研究

### 重新审视考试成绩统计

**问题：** 你是政府课程的阅卷老师。老师要求你准备以下统计数据。（_不，这不是印刷错误！_ 我们将以完全不同的方式解决第 11 章中解决过的同一个问题。）然而，她更改了输入数据并添加了一些新的输出要求。输入文件中的每一行包含一个成绩（可能是整数或实数形式）和一个姓名。必须提供三个额外的输出：成绩最高的学生的姓名、高于平均分的学生的姓名、低于平均分的学生的姓名。

**输入：** 一个文件，其名称从键盘输入，包含测试成绩。

**输出：** 一个文件，其名称从键盘输入，显示以下适当标记的统计数据：成绩数量

- 平均成绩
- 最低成绩
- 最高成绩
- 高于平均分的成绩数量
- 低于平均分的成绩数量
- 成绩最高的学生姓名
- 高于平均分的学生姓名
- 低于平均分的学生姓名

**讨论：** 我们刚刚设计并实现了 List 类的几种变体。让我们用成绩列表的角度来思考当前问题。前五项任务保持不变，但让我们从列表操作的角度来看它们。我们需要对列表中的值求平均，找出列表中的最大值，找出列表中的最小值，统计高于平均分的值的数量，并统计低于平均分的值的数量。我们知道如何计算平均值：对成绩列表求和，然后除以成绩数量。我们在 Studio Design 程序中找到了数字文件中的最小值和最大值；相同的算法可以在这里使用。第三项任务涉及查看每个成绩，将其与平均值进行比较，并递增两个计数器中的一个。

如果我们只需要找出平均值以及最小和最大成绩，我们可以在读取数据值的同时进行处理。然而，打印高于和低于平均分的成绩数量的任务要求每个成绩被检查两次：一次用于计算平均值，再次用于将每个成绩与平均值进行比较。我们也可以在最初读取成绩时找出最小值和最大值。

实现此问题的被动方式是将学生/成绩列表传递给计算各种统计数据的函数。主动（面向对象）的看待问题的方式是将列表与操作绑定到一个类中。但结构会是什么样子呢？首先，我们需要一个将学生姓名和成绩结合起来的类。我们有一个 Name 类，但一个简单的字符串是否也可以呢？你要求一个示例数据文件。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_938_0.png)

成绩在前，接着是名和姓。因此，整个姓名可以作为单个字符串读取、存储和打印。成绩应该用整数还是实数表示？因为整数和实数值都可以作为 float 读取，我们可以将成绩表示为实数。我们应该使用哪个列表类来保存成绩？如果按成绩保持列表有序，我们就不必搜索最低成绩。因此，我们需要在表示学生的类中有一个 ComparedTo 函数。

那么，以下是类 Student 的规范：

```
class Student
// This class represents a student's name with a grade
{
public:
    Student(float initGrade, string initName);
    // Parameterized constructor
    // Post: Student object has been constructed with grade and name

    // Knowledge responsibilities
    string GetName() const;
    // Post: Returns the name from the Student object
    float GetGrade() const;
    // Post: Returns the grade from the Student object

    RelationType ComparedTo(Student otherStudent) const;
    // Post: Returns
    // BEFORE if Instance's grade is greater than otherStudent's
    // SAME if they are identical
    // AFTER if Instance's grade is less than otherStudent's

private:
    string name; // First and last name in string form
    float grade;
}
```

除了列表之外，我们还需要哪些其他数据成员？乍一看，我们似乎需要变量来保存平均值、最高成绩、最低成绩、低于平均分的数量和高于平均分的数量。然而，再仔细想想，我们意识到可以直接访问最低成绩，并且可以从成绩数量和低于平均分的数量计算出高于平均分的数量。这里我们假设，如果学生的成绩等于平均分，他或她将被计入高于平均分的组。与老师确认后，她证实我们的假设是正确的。

现在我们可以编写 StatisticsList 类的规范了：

```
#include "SortedList.h"
class StatisticsList
{
public:
    StatisticsList(ifstream& inFile);
    // Parameterized constructor
    // Pre:  InFile contains no more than 100 student records
    // Post: List of students has been created from file inFile
    //       Has calculated average, maxGrade, number below the average
    // Knowledge responsibilities
    float GetAverage();
    // Post: Returns average of the grades
    float GetMaxGrade();
    // Post: Returns maximum grade
    int GetAboveAverage();
    // Post: Returns the number of students whose grade was above the average
    int GetBelowAverage();
    // Post: Returns the number of students whose grade was below the average
    float GetMinGrade();
    // Post: Returns the minimum grade
    // Action responsibilities
    void StudentsMaxGrade(ofstream& outFile);
    // Post: Student(s) with the maximum grade output on file outFile
    void StudentsAbove(ofstream& outFile);
    // Post: Students whose grades were average or above output on outFile
    void StudentsBelow(ofstream& outFile);
    // Post: Students whose grades were below average output on outFile
private:
    float average;
    float maxGrade;
    int numBelow;
    SortedList list[100]; // List of grade/name pairs
}
```

所有计算在哪里进行？在构造函数中！操作绑定在类中。

- StatisticsList(In/Out:InFile)(仅构造函数)
- 获取学生
- WHILE 有更多学生
-     将学生插入成绩列表
-     设置 sum 为 sum 加上 student.GetGrade()
-     IF student.grade 大于 maxSoFar
-         设置 maxSoFar 为 student.GetGrade()

