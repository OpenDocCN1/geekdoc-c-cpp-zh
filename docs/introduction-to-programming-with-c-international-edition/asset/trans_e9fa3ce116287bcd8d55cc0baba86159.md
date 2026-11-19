

- 1. [] 运算符能否定义为非成员函数？
- 2. 如果函数 + 定义如下：Rational operator+(const Rational& r1, const Rational& r2) const，有什么问题？
- 3. 如果从 RationalWithOperators.h 和 RationalWithOperators.cpp 中都移除了构造函数 Rational(int numerator)，TestRationalWithOperators.cpp 第 44 行会出现编译错误吗？错误是什么？
- 4. Rational 类中的 gcd 函数能否定义为常量函数？

## 14.13 重载 = 运算符

你需要重载 = 运算符来为对象执行自定义复制操作。

默认情况下，= 运算符执行从一个对象到另一个对象的成员复制。例如，以下代码将 r2 复制到 r1。

```
Rational r1(1, 2);
Rational r2(4, 5);
r1 = r2;
cout << "r1 is " << r1 << endl;
cout << "r2 is " << r2 << endl;
```

因此，输出是

```
r1 is 4/5
r2 is 4/5
```

= 运算符的行为与默认复制构造函数相同。它执行浅拷贝，这意味着如果数据字段是指向某个对象的指针，则复制的是指针的地址而不是其内容。在第 11.15 节“自定义复制构造函数”中，你学习了如何自定义复制构造函数以执行深拷贝。但是，自定义复制构造函数不会更改赋值运算符的默认行为。=。例如，清单 11.19 CourseWithCustomCopyConstructor.h 中定义的 Course 类具有一个名为 students 的指针数据字段，该字段指向字符串对象数组。如果使用赋值运算符将 course1 赋值给 course2 运行以下代码，如清单 14.10 第 9 行所示，你会发现 course1 和 course2 都有相同的 students 数组。

### 清单 14.10 DefaultAssignmentDemo.cpp

```
#include <iostream>
#include "CourseWithCustomCopyConstructor.h" // See Listing 11.19
using namespace std;
int main()
{
Course course1("Java Programming", 10);
Course course2("C++ Programming", 14);
course2 = course1;
course1.addStudent("Peter Pan"); // Add a student to course1
course2.addStudent("Lisa Ma"); // Add a student to course2
13 cout << "students in course1: " <<
14 course1.getStudents()[0] << endl;
15
16 cout << "students in course2: " <<
17 course2.getStudents()[0] << endl;
18
19 return 0;
20 }
```

![](img/a3e51f581794c1a71fc8822a36605679_576_0.png)

要更改默认赋值运算符 = 的工作方式，你需要重载 = 运算符，如清单 14.11 第 17 行所示。

### 清单 14.11 CourseWithEqualsOperatorOverloaded.h

```
1 #ifndef COURSE_H
2 #define COURSE_H
3 #include <string>
4 using namespace std;
5
6 class Course
7 {
8 public:
9 Course(const string& courseName, int capacity);
10 ~Course(); // Destructor
11 Course(const Course& course); // Copy constructor
12 string getCourseName() const;
13 void addStudent(const string& name);
14 void dropStudent(const string& name);
15 string* getStudents() const;
16 int getNumberOfStudents() const;
17 const Course& operator=(const Course& course);
18
19 private:
20 string courseName;
21 string* students;
22 int numberOfStudents;
23 int capacity;
24 };
25
26 #endif
```

在清单 14.11 中，我们定义

```
const Course& operator=(const Course& course);
```

返回类型为什么是 Course 而不是 void？C++ 允许带有多重赋值的表达式，例如：

```
course1 = course2 = course3;
```

在这条语句中，course3 被复制到 course2，然后返回 course2，接着 course2 被复制到 course1。因此，= 运算符必须具有有效的返回值类型。

头文件的实现如清单 14.12 所示。

### 清单 14.12 CourseWithEqualsOperatorOverloaded.cpp

```
#include <iostream>
#include "CourseWithEqualsOperatorOverloaded.h"
using namespace std;

Course::Course(const string& courseName, int capacity)
{
 numberOfStudents = 0;
 this->courseName = courseName;
 this->capacity = capacity;
 students = new string[capacity];
}

Course::~Course()
{
 delete [] students;
}

string Course::getCourseName() const
{
 return courseName;
}

void Course::addStudent(const string& name)
{
 if (numberOfStudents >= capacity)
 {
 cout << "The maximum size of array exceeded" << endl;
 cout << "Program terminates now" << endl;
 exit(0);
 }

 students[numberOfStudents] = name;
 numberOfStudents++;
}

void Course::dropStudent(const string& name)
{
 // Left as an exercise
}

string* Course::getStudents() const
{
 return students;
}

int Course::getNumberOfStudents() const
{
 return numberOfStudents;
}

Course::Course(const Course& course) // Copy constructor
{
 courseName = course.courseName;
 numberOfStudents = course.numberOfStudents;
 capacity = course.capacity;
 students = new string[capacity];
}

const Course& Course::operator=(const Course& course)
{
 courseName = course.courseName;
 numberOfStudents = course.numberOfStudents;
 capacity = course.capacity;
 students = new string[capacity];

 return *this;
}
```

第 66 行使用 *this 返回调用对象。请注意，this 是指向调用对象的指针，因此 *this 指的是调用对象。

### 清单 14.13 CustomAssignmentDemo.cpp

```
1 #include <iostream>
2 #include "CourseWithEqualsOperatorOverloaded.h"
3 using namespace std;
4
5 int main()
6 {
7 Course course1("Java Programming", 10);
8 Course course2("C++ Programming", 14);
9
10 course2 = course1;
11 course1.addStudent("Peter Pan"); // Add a student to course1
12 course2.addStudent("Lisa Ma"); // Add a student to course2
13
14 cout << "students in course1: " <<
15 course1.getStudents()[0] << endl;
16 cout << "students in course2: " <<
17 course2.getStudents()[0] << endl;
18
19 return 0;
20 }
```

![](img/a3e51f581794c1a71fc8822a36605679_578_0.png)

> **注意** 复制构造函数、= 赋值运算符和析构函数被称为“三法则”或“大三法则”。如果没有显式定义，编译器会自动创建这三者。如果类中的某个数据字段是指向动态生成数组或对象的指针，则应自定义它们。如果必须自定义其中之一，则也应自定义另外两个。

### 14.26 在什么情况下应该重载 = 运算符？

## 关键术语

- 友元类 557
- 友元函数 558
- 左值 553
- 左值运算符 553
- 右值 553
- 按引用返回 553
- 三法则 574

## 章节摘要

- 1. C++ 允许你重载运算符以简化对象的操作。
- 2. 你可以重载几乎所有运算符，除了 ?:、.、.* 和 ::。
- 3. 你不能通过重载来更改运算符优先级和结合性。
- 4. 如果需要，你可以重载下标运算符 [] 来访问对象的内容。
- 5. C++ 函数可以返回引用，它是返回变量的别名。
- 6. 增量赋值运算符（+=、-=、*=、/=）、下标运算符 []、前置 ++ 和前置 -- 运算符是左值运算符。重载这些运算符的函数应返回引用。
- 7. 友元关键字可用于授予可信函数和类访问类私有成员的权限。
- 8. 运算符 []、++、-- 和 () 应作为成员函数重载。
- 9. 运算符 << 和 >> 应作为非成员友元函数重载。
- 10. 算术运算符（+、-、*、/）和比较运算符（>、>=、==、!=、<、<=）应作为非成员函数实现。
- 11. 如果定义了适当的函数和构造函数，C++ 可以自动执行某些类型转换。
- 12. 默认情况下，= 运算符使用成员浅拷贝。要为 = 运算符执行深拷贝，你需要重载 = 运算符。

## 测验

在 www.cs.armstrong.edu/liang/cpp3e/quiz.html 在线回答本章测验。

## 编程练习

### 第 14.2 节

- **14.1** (_使用 Rational 类_) 编写一个程序，使用 Rational 类计算以下求和级数：

\(\frac{1}{2} + \frac{2}{3} + \frac{3}{4} + \dots + \frac{98}{99} + \frac{99}{100}\)

- *14.2* (_演示封装的好处_) 使用新的内部表示重写第 14.2 节中的 Rational 类。按如下声明一个包含两个整数的数组：

```
int r[2];
```

使用 r[0] 表示分子，r[1] 表示分母。Rational 类中函数的签名未更改，因此客户端

