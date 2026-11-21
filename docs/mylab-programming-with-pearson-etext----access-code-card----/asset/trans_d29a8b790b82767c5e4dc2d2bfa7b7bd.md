

## 类 GradeBook 的更新 UML 类图

在函数定义中，若要指明函数需要数据来执行其任务，你需在函数名称后的括号中放入额外信息，即函数的 **参数列表**。参数列表可包含任意数量的参数，包括 *根本没有*（如图 3.1 第 12 行所示的空括号），以表示函数不需要任何实参。成员函数 **displayMessage** 的参数列表（图 3.3，第 13 行）声明该函数需要一个参数。每个参数指定一个 **类型** 和一个 **标识符**。类型 string 和标识符 courseName 表明成员函数 **displayMessage** 需要一个字符串来执行其任务。成员函数体使用参数 courseName 来访问在函数调用（main 中第 33 行）中传递给函数的值。第 15–16 行将参数 courseName 的值作为欢迎消息的一部分显示出来。参数变量的名称（第 13 行中的 courseName）可以与实参变量的名称（第 33 行中的 nameOfCourse）相同或不同——你将在第 6 章了解原因。

函数可以通过用逗号分隔每个参数来指定多个参数。函数调用中实参的数量和顺序 *必须与* 被调用成员函数头部的参数列表中的参数数量和顺序 *匹配*。此外，函数调用中的实参类型必须与函数头部中对应参数的类型一致。（如你在后续章节中将了解到，实参的类型及其对应参数的类型不必始终 *完全相同*，但必须“兼容”。）在我们的示例中，函数调用中的唯一字符串实参（即 nameOfCourse）*精确匹配* 成员函数定义中的唯一字符串参数（即 courseName）。

## 类 GradeBook 的更新 UML 类图

图 3.4 的 UML 类图建模了图 3.3 中的类 GradeBook。与图 3.1 中定义的类 GradeBook 类似，此 GradeBook 类包含 **public** 成员函数 **displayMessage**。然而，此版本的 **displayMessage** 具有一个 **参数**。UML 通过列出参数名称，后跟冒号和参数类型（置于操作名称后的括号内）来建模参数。UML 有其自身的数据类型，*与* C++ 的类似。UML 是 *与语言无关* 的——它用于多种不同的编程语言——因此其术语不完全与 C++ 匹配。例如，UML 类型 **String** 对应 C++ 类型 **string**。类 **GradeBook** 的成员函数 **displayMessage**（图 3.3，第 13–17 行）具有一个名为 **courseName** 的 **string** 参数，因此图 3.4 在操作名称 **displayMessage** 后的括号之间列出 **courseName : String**。此版本的 GradeBook 类仍然 *没有* 任何数据成员。

![](img/0310f3cd20c160f0738f75124d000f05_108_0.png)

**图 3.4** | 指示类 GradeBook 具有带 courseName 参数的公共 **displayMessage** 操作的 UML 类图，该参数的 UML 类型为 **String**。

## 3.4 数据成员、set 成员函数和 get 成员函数

在第 2 章中，我们在程序的 main 函数中声明了所有变量。在函数定义体中声明的变量称为 **局部变量**，只能从函数中声明它们的那一行开始，直到其所在块的右大括号（}）结束位置才能使用。局部变量必须在函数中使用之前 **先** 声明。无法访问声明局部变量的函数 **之外** 的局部变量。当函数终止时，其局部变量的值将丢失。（你将在第 6 章看到此规则的一个例外，届时我们将讨论 **静态局部变量**。）

一个类通常由一个或多个成员函数组成，用于操作属于类特定对象的属性。属性在类定义中表示为变量。此类变量称为 **数据成员**，在类定义 **内部** 声明，但在类的成员函数定义体 **外部**。类的每个对象在内存中维护其自身的属性。这些属性在对象的整个生命周期内存在。本节中的示例演示了一个 GradeBook 类，它包含 courseName 数据成员以表示特定 GradeBook 对象的课程名称。如果创建多个 GradeBook 对象，每个对象都将拥有自己的 courseName 数据成员，并且这些成员可以包含不同的值。

**带有数据成员以及 set 和 get 成员函数的 GradeBook 类** 在我们的下一个示例中，类 GradeBook（图 3.5）将课程名称作为 **数据成员** 维护，以便在程序执行期间可以 **使用** 或 **修改** 它。该类包含成员函数 **setCourseName**、**getCourseName** 和 **displayMessage**。成员函数 **setCourseName** 将课程名称存储在 GradeBook 数据成员中。成员函数 **getCourseName** 从该数据成员获取课程名称。成员函数 **displayMessage**——现在指定 **无参数**——仍然显示包含课程名称的欢迎消息。但是，如你将看到，该函数现在通过调用同一类中的另一个函数——**getCourseName** 来 **获取** 课程名称。

```cpp
// Fig. 3.5: fig03_05.cpp
// Define class GradeBook that contains a courseName data member
// with member functions to set and get its value.
// Create and manipulate a GradeBook object with these functions.
#include <iostream>
#include <string> // program uses C++ standard string class
using namespace std;

// GradeBook class definition
class GradeBook
{
public:
   // function that sets the course name
   void setCourseName( string name )
   {
      courseName = name; // store the course name in the object
   } // end function setCourseName

   // function that gets the course name
   string getCourseName() const
   {
      return courseName; // return the object's courseName
   } // end function getCourseName

   // function that displays a welcome message
   void displayMessage() const
   {
      // this statement calls getCourseName to get the
      // name of the course this GradeBook represents
      cout << "Welcome to the grade book for\n" << getCourseName()
         << "!" << endl;
   } // end function displayMessage

private:
   string courseName; // course name for this GradeBook
}; // end class GradeBook

// function main begins program execution
int main()
{
   string nameOfCourse; // string of characters to store the course name
   GradeBook myGradeBook; // create a GradeBook object named myGradeBook

   // display initial value of courseName
   cout << "Initial course name is: " << myGradeBook.getCourseName()
      << endl;

   // prompt for, input and set course name
   cout << "\nPlease enter the course name:" << endl;
   getline( cin, nameOfCourse ); // read a course name with blanks
   myGradeBook.setCourseName( nameOfCourse ); // set the course name

   cout << endl; // outputs a blank line
   myGradeBook.displayMessage(); // display message with new course name
} // end main
```

```
Initial course name is:
Please enter the course name:
CS101 Introduction to C++ Programming
Welcome to the grade book for
CS101 Introduction to C++ Programming!
```

**图 3.5** | 定义和测试带有数据成员以及 set 和 get 成员函数的类 GradeBook。（第 1 部分，共 2 部分。）

**图 3.5** | 定义和测试带有数据成员以及 set 和 get 成员函数的类 GradeBook。（第 2 部分，共 2 部分。）

典型的教师教授多门课程，每门课程都有自己的课程名称。第 34 行声明 courseName 是 string 类型的变量。由于该变量在类定义（第 10–35 行）中声明，但在类的成员函数定义体（第 14–17、20–23 和 26–32 行）之外，因此该变量是一个数据成员。每个实例

