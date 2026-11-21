

可用于创建对象。你可以根据需要定义新的类类型；这就是 C++ 被称为可扩展编程语言的原因之一。
第 22 行使用变量 myGradeBook 后跟点运算符 (.) 调用成员函数 displayMessage。函数名 displayMessage 后跟一组空括号。此调用导致 displayMessage 函数执行其任务。在第 22 行开头，“myGradeBook.” 表示 main 应使用在第 21 行创建的 GradeBook 对象。第 12 行中的空括号表示成员函数 displayMessage 不需要额外数据来执行其任务，这就是为什么我们在第 22 行使用空括号调用此函数。（在第 3.3 节中，你将看到如何向函数传递数据。）当 displayMessage 完成其任务时，程序到达 main 的末尾（第 23 行）并终止。

## 类 GradeBook 的 UML 类图

回顾第 1.8 节，UML 是软件开发人员用于表示其面向对象系统的标准化图形语言。在 UML 中，每个类在 UML 类图中都建模为带有三个区间的矩形。图 3.2 展示了类 GradeBook 的类图（图 3.1）。顶部区间包含水平居中的类名，并使用粗体字体。中间区间包含类的属性，它们对应于 C++ 中的数据成员。此区间目前为空，因为类 GradeBook 尚未具有任何属性。（第 3.4 节介绍了带有属性的类 GradeBook 版本。）底部区间包含类的操作，它们对应于 C++ 中的成员函数。UML 通过列出操作名后跟一组括号来建模操作。类 GradeBook 只有一个成员函数 displayMessage，因此图 3.2 的底部区间列出了一个带有此名称的操作。成员函数 displayMessage 不需要额外信息来执行其任务，因此类图中 displayMessage 后面的括号为空，这与图 3.1 第 12 行中成员函数头部的括号相同。操作名前面的加号 (+) 表示 displayMessage 是 UML 中的公共操作（即 C++ 中的公共成员函数）。

![](img/0310f3cd20c160f0738f75124d000f05_105_0.png)

图 3.2 | UML 类图，指示类 GradeBook 具有公共 displayMessage 操作。

## 3.3 定义带参数的成员函数

在我们第 1.8 节中的汽车类比中，我们提到，踩下汽车的油门踏板会向汽车发送执行任务的消息——让汽车加速。但是汽车应该加速多快呢？如你所知，你踩下踏板越深，汽车加速就越快。因此，发送给汽车的消息既包括要执行的任务，也包括帮助汽车执行任务的附加信息。这种附加信息称为参数——参数的值帮助汽车确定加速多快。同样，成员函数可以要求一个或多个参数，这些参数表示执行其任务所需的附加数据。函数调用为函数的每个参数提供值——称为实参。例如，要向银行账户存款，假设 Account 类的 deposit 成员函数指定一个表示存款金额的参数。当调用 deposit 成员函数时，表示存款金额的实参值会被复制到成员函数的参数中。然后，成员函数将该金额添加到账户余额中。

## 定义和测试类 GradeBook

我们的下一个示例（图 3.3）重新定义了类 GradeBook（第 9–18 行），其中包含一个 displayMessage 成员函数（第 13–17 行），该函数将课程名称作为欢迎消息的一部分显示。displayMessage 的新版本需要一个参数（第 13 行中的 courseName），该参数表示要输出的课程名称。

```
// Fig. 3.3: fig03_03.cpp
// Define class GradeBook with a member function that takes a parameter,
// create a GradeBook object and call its displayMessage function.
#include <iostream>
#include <string> // program uses C++ standard string class
using namespace std; //

// GradeBook class definition
class GradeBook
{
public:
   // function that displays a welcome message to the GradeBook user
   void displayMessage( string courseName ) const
   {
      cout << "Welcome to the grade book for\n" << courseName << "!"
         << endl;
   } // end function displayMessage
}; // end class GradeBook

// function main begins program execution
int main()
{
   string nameOfCourse; // string of characters to store the course name
   GradeBook myGradeBook; // create a GradeBook object named myGradeBook

   // prompt for and input course name
   cout << "Please enter the course name:" << endl;
   getline( cin, nameOfCourse ); // read a course name with blanks
   cout << endl; // output a blank line

   // call myGradeBook's displayMessage function
   // and pass nameOfCourse as an argument
   myGradeBook.displayMessage( nameOfCourse );
} // end main
```

图 3.3 | 定义带有接受参数的成员函数的类 GradeBook，创建 GradeBook 对象并调用其 displayMessage 函数。（第 1 部分，共 2 部分）

Please enter the course name:
CS101 Introduction to C++ Programming
Welcome to the grade book for
CS101 Introduction to C++ Programming!

图 3.3 | 定义带有接受参数的成员函数的类 GradeBook，创建 GradeBook 对象并调用其 displayMessage 函数。（第 2 部分，共 2 部分）

在讨论类 GradeBook 的新功能之前，让我们看看新类在 main（第 21–34 行）中是如何使用的。第 23 行创建一个名为 nameOfCourse 的 string 类型变量，用于存储用户输入的课程名称。string 类型的变量表示一串字符，例如“CS101 Introduction to C++ Programming”。string 实际上是 C++ 标准库类 string 的一个对象。该类定义在头文件 <string> 中，名称 string（如同 cout）属于命名空间 std。为了使第 13 行和第 23 行能够编译，第 5 行包含 <string> 头文件。第 6 行中的 using 指令允许我们在第 23 行直接写 string，而不是 std::string。目前，你可以将 string 变量视作其他类型（如 int）的变量。你将在第 3.8 节和第 21 章中了解 string 的更多功能。

第 24 行创建一个名为 myGradeBook 的 GradeBook 类对象。第 27 行提示用户输入课程名称。第 28 行从用户处读取名称并将其赋给 nameOfCourse 变量，使用库函数 getline 执行输入。在解释这行代码之前，让我们解释为什么不能简单地写

```
cin >> nameOfCourse;
```

来获取课程名。

在我们的示例程序执行中，我们使用课程名“CS101 Introduction to C++ Programming”，它包含由空格分隔的多个单词。（回顾，我们使用粗体突出显示用户输入的数据。）使用流提取运算符读取字符串时，cin 会读取字符直到遇到第一个空白字符。因此，前面的语句只会读取“CS101”。课程名的其余部分将由后续输入操作读取。

在此示例中，我们希望用户输入完整的课程名并按 Enter 提交给程序，并且希望将完整的课程名存储在 string 变量 nameOfCourse 中。第 28 行中的函数调用 getline ( cin, nameOfCourse ) 从标准输入流对象 cin（即键盘）读取字符（包括输入中分隔单词的空格字符），直到遇到换行字符，将字符放入 string 变量 nameOfCourse 并丢弃换行字符。在输入数据时按 Enter，会在输入流中插入一个换行。程序必须包含 <string> 头文件才能使用属于命名空间 std 的函数 getline。

第 33 行调用 myGradeBook 的 displayMessage 成员函数。括号中的 nameOfCourse 变量是传递给成员函数 displayMessage 的实参，以便它能执行其任务。main 中变量 nameOfCourse 的值被复制到第 13 行中成员函数 displayMessage 的参数 courseName。当你执行此程序时，成员函数 displayMessage 会将你输入的课程名作为欢迎消息的一部分输出（在我们的示例执行中，为 CS101 Introduction to C++ Programming）。

