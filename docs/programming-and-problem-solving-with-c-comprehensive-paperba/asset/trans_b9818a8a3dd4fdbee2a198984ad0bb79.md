

### QUICK CHECK

13.5.1 用于保持对象列表排序的值是什么？（第 695 页）

13.5.2 我们可以使用什么值来保持 Entry 对象的排序列表？（第 695 页）

## 13.6 关于 UML 图的更多内容

在第 12 章中，我们介绍了显示类之间关系的 UML 图。很明显，Entry 对象的排序列表相当复杂。让我们来看看类之间是如何相互关联的。

类 Entry 通过组合包含 Name 类和 TimeOfDay 类的对象。

![](img/072322c3be4443731901ac3fb2a79d1a_726_0.png)

同样，类 SortedList 包含一个 Entry 对象数组。

![](img/072322c3be4443731901ac3fb2a79d1a_726_1.png)

现在将客户端程序加入其中。它与这些类有什么关系？在我们的示例中，main 声明了三个 Entry 类型的变量，然后将它们插入到一个 SortedList 类型的变量中。通过这些，我们的客户端程序也包含 Name 类和 TimeOfDay 类的对象。

![](img/072322c3be4443731901ac3fb2a79d1a_727_0.png)

从技术上讲，main 不是一个类，而是一个函数。然而，我们在 UML 图中为它画了一个框，以显示它与交互类之间的关系。在其他一些面向对象编程语言中，例如 Java，main 或其等价物会定义在类中，因为类是这些语言中组织代码的主要方式。由于 C++ 与 C 更为接近，而 C 不是面向对象的，C++ 中的代码可以组织为类和独立函数。有些程序员会争辩说，为了使 C++ 应用程序更纯粹地面向对象，main 应该只包含对类中方法的调用；因此，他们会从 UML 类图中省略 main。因为我们发现让 main 做更多的事情很有用，我们将其图示为如果它在一个单独的类中一样。

## 问题解决案例研究

### 重新审视考试统计计算

问题：你是政府课程的评分员。老师要求你准备以下统计数据。（不，这不是印刷错误！我们将以完全不同的方式解决第 11 章中解决过的同一个问题。）然而，她更改了输入数据并添加了一些新的输出要求。输入文件中的每一行包含一个成绩（可能是整数或实数形式）和一个姓名。必须提供三个额外的输出：获得最高成绩的学生姓名、高于平均分的学生姓名，以及低于平均分的学生姓名。

输入：从键盘输入文件名的文件，包含考试成绩。

- 输出：从键盘输入文件名的文件，显示以下正确标记的统计数据：
  - 成绩数量
  - 平均成绩
  - 最低成绩
  - 最高成绩
  - 高于平均分的成绩数量
  - 低于平均分的成绩数量
  - 获得最高成绩的学生姓名
  - 高于平均分的学生姓名
  - 低于平均分的学生姓名

## 讨论：

我们刚刚设计并实现了列表类的几种变体。让我们用成绩列表的角度来思考当前问题。前五项任务保持不变，但让我们从列表操作的角度来看它们。我们需要计算列表中值的平均值，找到列表中的最大值，找到列表中的最小值，计算高于平均值的值的数量，并计算低于平均值的值的数量。我们知道如何计算平均值：将成绩列表求和，然后除以成绩数量。我们在 Studio Design 程序中找到了数字文件中的最小值和最大值；相同的算法可以在这里使用。第三项任务涉及查看每个成绩，将其与平均值进行比较，并递增两个计数器中的一个。

如果我们只需要找到平均值以及最小值和最大值，我们可以在读取数据值的同时进行处理。然而，打印高于和低于平均值的成绩数量的任务要求每个成绩被检查两次：一次用于计算平均值，再次用于将每个成绩与平均值进行比较。我们也可以在最初读取成绩时找到最小值和最大值。

实现此问题的被动方式是将学生/成绩列表传递给计算各种统计数据的函数。主动（面向对象）的方式是将列表与操作一起封装到一个类中。但结构会是什么样子呢？首先，我们需要一个将学生姓名和成绩结合在一起的类。我们有一个 Name 类，但简单的字符串是否也可以？你要求一个示例数据文件。

![](img/072322c3be4443731901ac3fb2a79d1a_728_0.png)

成绩在前，接着是名和姓。因此，整个姓名可以作为单个字符串读取、存储和打印。成绩应该用整数还是实数表示？因为整数和实数都可以作为浮点数读取，我们可以将成绩表示为实数。我们应该使用哪个列表类来保存成绩？如果按成绩保持列表排序，我们就不必搜索最低成绩。因此，我们需要在表示学生的类中有一个 ComparedTo 函数。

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
    // BEFORE if instance's grade is greater than otherStudent's
    // SAME if they are identical
    // AFTER if instance's grade is less than otherStudent's

private:
    string name; // First and last name in string form
    float grade;
};
```

除了列表之外，我们还需要哪些其他数据成员？乍一看，我们似乎需要变量来保存平均值、最高成绩、最低成绩、低于平均值的数量和高于平均值的数量。然而，再仔细想想，我们意识到可以直接访问最低成绩，可以从成绩数量和低于平均值的数量直接计算平均值，并可以从成绩数量和低于平均值的数量计算高于平均值的数量。这里我们假设，如果学生的成绩等于平均分，他或她将被计入高于平均值的组。与老师确认后，她证实我们的假设是正确的。

现在我们可以编写 StatisticsList 类的规范了：

```
#include "SortedList.h"

class StatisticsList
{
public:
    StatisticsList(ifstream& inFile);
    // Parameterized constructor
    // Pre: inFile contains no more than 100 student records
    // Post: List of students has been created from file inFile
    // Has calculated average, maxGrade, number below the average
};
```

```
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

所有计算在哪里进行？在构造函数中！操作在类内绑定。

### StatisticsList(in/out: inFile) (仅构造函数)

- 获取学生
- WHILE 还有更多学生
  - 将学生插入成绩列表
  - 将 sum 设置为 sum 加上 student.GetGrade()
  - IF student.grade 大于 maxSoFar
    - 将 maxSoFar 设置为 student.GetGrade()
  - 获取学生
- 将 average 设置为 sum / list.GetLength()
- WHILE (list.GetNextItem().GetGrade() < average)
  - 递增 numBelow

### 获取学生(in/out: inFile)

返回值：Student
inFile >> student.grade >> student.getline
GetStudent 应该在构造函数内以内联方式编写。

