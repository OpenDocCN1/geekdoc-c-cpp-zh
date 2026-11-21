
courseNumber 后跟 courseTitle。成员函数 displayMessage 可以继续显示完整的课程标题 "CS101 Introduction to C++ Programming"。在同一个类的另一个成员函数中调用 set 函数的好处，将在我们在第 3.8 节讨论验证时变得更加清晰。

> **良好编程实践 3.1**
> 始终尝试通过访问和操作类的数据成员对应的 get 和 set 函数，来本地化对类数据成员更改的影响。

> **软件工程观察 3.1**
> 编写清晰且易于维护的程序。变化是常态而非例外。你应该预料到你的代码会被修改，而且可能经常被修改。

## 带有数据成员和 set 与 get 函数的 GradeBook UML 类图

图 3.6 包含了图 3.5 中类 GradeBook 版本的更新 UML 类图。该图将 GradeBook 的数据成员 courseName 建模为中间隔间中的属性。UML 通过列出属性名，后跟冒号和属性类型，将数据成员表示为属性。属性 courseName 的 UML 类型是 String，它对应于 C++ 中的 string。数据成员 courseName 在 C++ 中是 private 的，因此类图在相应属性名前列出一个减号 (-)。类 GradeBook 包含三个公共成员函数，因此类图在第三个隔间中列出三个操作。操作 setCourseName 有一个名为 name 的 String 参数。UML 通过在操作名后的括号中放置冒号和返回类型来指示操作的返回类型。类 GradeBook 的成员函数 getCourseName 在 C++ 中具有 string 返回类型，因此类图在 UML 中显示 String 返回类型。操作 setCourseName 和 displayMessage 不返回值（即，它们在 C++ 中返回 void），因此 UML 类图不在这些操作的括号后指定返回类型。

![](img/0310f3cd20c160f0738f75124d000f05_114_0.png)

图 3.6 | 带有私有 courseName 属性和公共操作 setCourseName、getCourseName 和 displayMessage 的类 GradeBook 的 UML 类图

## 3.5 使用构造函数初始化对象

如前所述，在创建类 GradeBook（图 3.5）的对象时，其数据成员 courseName 默认初始化为空字符串。如果你想在创建 GradeBook 对象时提供课程名称，该怎么办？你声明的每个类都可以提供一个或多个构造函数，可在创建对象时用于初始化该类的对象。构造函数是一种特殊的成员函数，必须与类同名定义，以便编译器能够将其与类的其他成员函数区分开来。构造函数与其他函数的一个重要区别在于，构造函数不能返回值，因此不能指定返回类型（甚至不能是 void）。通常，构造函数被声明为 public。在早期章节中，我们的类通常只有一个构造函数——在后续章节中，你将看到如何使用函数重载技术创建带有多个构造函数的类，我们将在第 6.18 节介绍该技术。

C++ 会为每个创建的对象自动调用构造函数，这有助于确保对象在程序中使用之前被正确初始化。构造函数调用在对象创建时发生。如果类没有显式包含构造函数，编译器将提供一个无参数的默认构造函数。例如，当图 3.5 的第 41 行创建一个 GradeBook 对象时，会调用默认构造函数。编译器提供的默认构造函数创建一个 GradeBook 对象，而不为对象的基本数据类型成员提供任何初始值。对于作为其他类对象的数据成员，默认构造函数会隐式调用每个数据成员的默认构造函数，以确保数据成员被正确初始化。这就是为什么字符串数据成员 courseName（在图 3.5 中）被初始化为空字符串的原因——类 string 的默认构造函数将字符串的值设置为空字符串。

在图 3.7 的示例中，我们在创建对象时为 GradeBook 对象指定课程名称（例如，第 47 行）。在这种情况下，参数 "CS101 Introduction to C++ Programming" 会被传递给 GradeBook 对象的构造函数（第 14–18 行），并用于初始化 courseName。图 3.7 定义了一个修改后的 GradeBook 类，包含一个带有 string 参数的构造函数，用于接收初始课程名称。

```
// Fig. 3.7: fig03_07.cpp
// Instantiating multiple objects of the GradeBook class and using
// the GradeBook constructor to specify the course name
// when each GradeBook object is created.
#include <iostream>
#include <string> // program uses C++ standard string class
using namespace std;

// GradeBook class definition
class GradeBook
{
public:
   // constructor initializes courseName with string supplied as argument
   explicit GradeBook( string name ) // member initializer to initialize courseName
   {                                // with the data member's constructor
      setCourseName( name ); // call set function to initialize courseName
   } // end GradeBook constructor

   // function to set the course name
   void setCourseName( string name )
   {
      courseName = name; // store the course name in the object
   } // end function setCourseName
```

图 3.7 | 实例化多个 GradeBook 类对象，并在创建每个 GradeBook 对象时使用 GradeBook 构造函数指定课程名称。（第 1 部分，共 2 部分。）

```
// function to get the course name
string getCourseName() const
{
   return courseName; // return object's courseName
} // end function getCourseName

// display a welcome message to the GradeBook user
void displayMessage() const
{
   // call getCourseName to get the courseName
   cout << "Welcome to the grade book for\n" << getCourseName()
      << "!" << endl;
} // end function displayMessage

private:
   string courseName; // course name for this GradeBook
}; // end class GradeBook

// function main begins program execution
int main()
{
   // create two GradeBook objects
   GradeBook gradeBook1( "CS101 Introduction to C++ Programming" );
   GradeBook gradeBook2( "CS102 Data Structures in C++" );

   // display initial value of courseName for each GradeBook
   cout << "gradeBook1 created for course: " << gradeBook1.getCourseName()
      << "\ngradeBook2 created for course: " << gradeBook2.getCourseName()
      << endl;
} // end main
```

```
gradeBook1 created for course: CS101 Introduction to C++ Programming
gradeBook2 created for course: CS102 Data Structures in C++
```

图 3.7 | 实例化多个 GradeBook 类对象，并在创建每个 GradeBook 对象时使用 GradeBook 构造函数指定课程名称。（第 2 部分，共 2 部分。）

## 定义构造函数

图 3.7 的第 14–18 行为类 GradeBook 定义了一个构造函数。构造函数与其类同名，即 GradeBook。构造函数在其参数列表中指定执行其任务所需的数据。当你创建一个新对象时，将此数据放在对象名后面的括号中（如我们在第 47–48 行所做的那样）。第 14 行表明，类 GradeBook 的构造函数具有一个名为 name 的 string 参数。我们将此构造函数声明为 explicit，因为它只接受一个参数——出于微妙的原因，这一点很重要，你将在第 10.13 节了解。目前，只需将所有单参数构造函数声明为 explicit。第 14 行未指定返回类型，因为构造函数不能返回值（甚至不能是 void）。此外，构造函数不能声明为 const（因为初始化对象会修改它）。

构造函数使用成员初始化器列表（第 15 行）以构造函数参数 name 的值来初始化 courseName 数据成员。成员初始化器出现在构造函数参数列表和开始构造函数体的左大括号之间 con-
