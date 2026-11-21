

构造函数体。成员初始化列表用冒号 (:) 与参数列表分隔。成员初始化由数据成员的变量名后跟包含成员初始值的括号组成。在此示例中，courseName 使用参数 name 的值进行初始化。如果类包含多个数据成员，每个数据成员的初始化用逗号与下一个分隔。成员初始化列表在构造函数体执行之前执行。你可以在构造函数体中执行初始化，但你将在本书后面了解到，使用成员初始化器更高效，并且某些类型的数据成员必须以这种方式初始化。

请注意，构造函数（第 14 行）和 setCourseName 函数（第 21 行）都使用名为 name 的参数。你可以在不同函数中使用相同的参数名，因为参数局限于各自的函数——它们互不干扰。

## 测试类 GradeBook

图 3.7 中第 44–54 行定义了用于测试类 GradeBook 的 main 函数，并演示了如何使用构造函数初始化 GradeBook 对象。第 47 行创建并初始化 GradeBook 对象 gradeBook1。执行此行时，GradeBook 构造函数（第 14–18 行）使用参数 "CS101 Introduction to C++ Programming" 被调用，以初始化 gradeBook1 的课程名。第 48 行对 GradeBook 对象 gradeBook2 重复此过程，这次传递参数 "CS102 Data Structures in C++" 以初始化 gradeBook2 的课程名。第 51–52 行使用每个对象的 getCourseName 成员函数获取课程名，并表明它们在对象创建时确实已被初始化。输出确认每个 GradeBook 对象都维护其自身的数据成员 courseName。

## 为类提供默认构造函数的方式

任何不带参数的构造函数都称为默认构造函数。类可以通过多种方式之一获得默认构造函数：

- 1. 编译器会在每个没有用户定义构造函数的类中隐式创建一个默认构造函数。默认构造函数不会初始化类的数据成员，但会为每个是另一个类对象的数据成员调用默认构造函数。未初始化的变量包含未定义（“垃圾”）值。

- 2. 你显式定义一个不带参数的构造函数。这样的默认构造函数会为每个是另一个类对象的数据成员调用默认构造函数，并执行你指定的其他初始化。

- 3. 如果你定义了任何带参数的构造函数，C++ 不会为该类隐式创建默认构造函数。我们将在后面展示，C++11 允许你强制编译器创建默认构造函数，即使你已定义了非默认构造函数。

对于图 3.1、图 3.3 和图 3.5 中的每个 GradeBook 类版本，编译器都隐式定义了一个默认构造函数。

![](img/0310f3cd20c160f0738f75124d000f05_117_0.png)

> **软件工程观察 3.2**
> 数据成员可以在构造函数中初始化，也可以在对象创建后稍后设置其值。但是，在客户端代码调用对象的成员函数之前，确保对象已完全初始化是良好的软件工程实践。你不应依赖客户端代码来确保对象被正确初始化。

## 将构造函数添加到类 GradeBook 的 UML 类图中

图 3.8 的 UML 类图模拟了图 3.7 的 GradeBook 类，该类具有一个带 name 参数的构造函数，参数类型为 string（在 UML 中由类型 String 表示）。与操作一样，UML 在类图中类的第三个区间内模拟构造函数。为了将构造函数与类的操作区分开，UML 在构造函数名称之前将单词 "constructor" 放在双角引号 (« 和 ») 之间。按照惯例，你将类的构造函数列在第三个区间中的其他操作之前。

![](img/0310f3cd20c160f0738f75124d000f05_118_0.png)

**图 3.8** | 表示类 GradeBook 具有一个带 name 参数的构造函数的 UML 类图，参数类型为 UML 类型 String。

## 3.6 将类放在单独文件中以实现重用

创建类定义的好处之一是，当正确打包时，你的类可以被其他程序员重用。例如，你可以通过包含头文件 <string>（以及，正如你将看到的，能够链接到库的目标代码）在任何 C++ 程序中重用 C++ 标准库类型 string。

希望使用我们 GradeBook 类的程序员不能简单地将图 3.7 中的文件包含到另一个程序中。如你在第 2 章中所学，函数 main 开始每个程序的执行，每个程序必须恰好有一个 main 函数。如果其他程序员包含图 3.7 中的代码，他们会得到额外的“包袱”——我们的 main 函数——他们的程序将有两个 main 函数。尝试编译带有两个 main 函数的程序会产生错误。因此，将 main 与类定义放在同一文件中会阻止该类被其他程序重用。在本节中，我们演示如何通过将类 GradeBook 与 main 函数分离到另一个文件中来使其可重用。

### 头文件

本章前面的每个示例都包含一个单一的 .cpp 文件（也称为源代码文件），其中包含 GradeBook 类定义和 main 函数。在构建面向对象的 C++ 程序时，通常将可重用的源代码（例如类）定义在一个按惯例具有 .h 文件扩展名的文件中——即头文件。程序使用 #include 预处理指令来包含头文件，并利用可重用的软件组件，例如 C++ 标准库中提供的类型 string 和用户定义的类型（如类 GradeBook）。

我们的下一个示例将图 3.7 中的代码分离到两个文件中——GradeBook.h（图 3.9）和 fig03_10.cpp（图 3.10）。查看图 3.9 中的头文件时，请注意它仅包含 GradeBook 类定义（第 7–38 行）以及类所依赖的头文件。使用类 GradeBook 的 main 函数定义在源代码文件 fig03_10.cpp（图 3.10）的第 8–10 行中。为了帮助你为本书后面和行业中将遇到的更大程序做好准备，我们经常使用包含函数 main 的单独源代码文件来测试我们的类（这称为驱动程序）。你很快就会学习带有 main 的源代码文件如何使用头文件中找到的类定义来创建类的对象。

```cpp
// Fig. 3.9: GradeBook.h
// GradeBook class definition in a separate file from main.

#include <iostream>
#include <string> // class GradeBook uses C++ standard string class

// GradeBook class definition
class GradeBook
{
public:
   // constructor initializes courseName with string supplied as argument
   explicit GradeBook( std::string name )
   : courseName( name ) // member initializer to initialize courseName
   {
   } // end body

   // empty GradeBook constructor

   // function to set the course name
   void setCourseName( std::string name )
   {
      courseName = name; // store the course name in the object
   } // end function setCourseName

   // function to get the course name
   std::string getCourseName() const
   {
      return courseName; // return object's courseName
   } // end function getCourseName

   // display a welcome message to the GradeBook user
   void displayMessage() const
   {
      // call getCourseName to get the courseName
      std::cout << "Welcome to the grade book for\n" << getCourseName()
         << "!" << std::endl;
   } // end function displayMessage

private:
   std::string courseName; // course name for this GradeBook
}; // end class GradeBook
```

**图 3.9** | 与 main 分离的文件中的 GradeBook 类定义。

```cpp
// Fig. 3.10: fig03_10.cpp
// Including class GradeBook from file GradeBook.h for use in main.
#include <iostream>
#include "GradeBook.h" // include definition of class GradeBook
using namespace std;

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

**图 3.10** | 从文件 GradeBook.h 包含类 GradeBook 以供 main 使用。

### 在头文件中对标准库组件使用 std::

在整个头文件（图 3.9）中，我们在引用 string（第 11、18、24 和 37 行）、cout（第 33 行）和 endl（第 34 行）时使用 std::。出于我们将在后面章节中解释的微妙原因，头文件绝不应包含 using 指令或 using 声明（第 2.7 节）。

### 包含包含用户定义类的头文件

像 GradeBook.h（图 3.9）这样的头文件不能用作完整程序，因为它不包含 main 函数。要测试类 GradeBook（在图 3.9 中定义），你必须编写一个包含 main 函数的单独源代码文件（例如图 3.10），该文件实例化并使用类的对象。

编译器不知道 GradeBook 是什么，因为它是用户定义的类型。事实上，编译器甚至不知道 C++ 标准库中的类。为了帮助它理解如何使用类，我们必须显式地向编译器提供类的定义——这就是为什么，例如，要使用类型 string，程序必须包含 <string> 头文件。这使编译器能够确定必须为每个 string 对象保留的内存量，并确保程序正确调用 string 的成员函数。

要在图 3.10 的第 11–12 行中创建 GradeBook 对象 gradeBook1 和 gradeBook2，编译器必须知道 GradeBook 对象的大小。虽然对象在概念上包含数据成员和成员函数，但 C++ 对象实际上只包含数据。编译器只创建类成员函数的一份副本，并在类的所有对象之间共享该副本。当然，每个对象都需要自己的数据成员，因为它们的内容在对象之间可能不同（例如，两个不同的 BankAccount 对象具有两个不同的余额）。但是，成员函数代码不可修改，因此可以在类的所有对象之间共享。因此，对象的大小取决于

