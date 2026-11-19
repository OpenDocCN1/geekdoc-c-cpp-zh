

可以使用构造函数 `Course(string courseName, int capacity)` 创建 Course 对象，传入课程名称和允许的最大学生数。可以使用 `addStudent(string name)` 函数向课程添加学生，使用 `dropStudent(string name)` 函数从课程中删除学生，并使用 `getStudents()` 函数返回课程的所有学生。

假设类定义如清单 11.14 所示。清单 11.15 提供了一个测试类，用于创建两个课程并向其中添加学生。

### 清单 11.14 Course.h

```cpp
#ifndef COURSE_H
#define COURSE_H
#include <string>
using namespace std;

class Course
{
public:
    Course(const string& courseName, int capacity);
    ~Course();
    string getCourseName() const;
    void addStudent(const string& name);
    void dropStudent(const string& name);
    string* getStudents() const;
    int getNumberOfStudents() const;

private:
    string courseName;
    string* students;
    int numberOfStudents;
    int capacity;
};
#endif
```

### 清单 11.15 TestCourse.cpp

```cpp
#include <iostream>
#include "Course.h"
using namespace std;

int main()
{
    Course course1("Data Structures", 10);
    Course course2("Database Systems", 15);

    course1.addStudent("Peter Jones");
    course1.addStudent("Brian Smith");
    course1.addStudent("Anne Kennedy");

    course2.addStudent("Peter Jones");
    course2.addStudent("Steve Smith");

    cout << "Number of students in course1: " <<
         course1.getNumberOfStudents() << endl;
    string* students = course1.getStudents();
    for (int i = 0; i < course1.getNumberOfStudents(); i++)
        cout << students[i] << ", ";

    cout << "\nNumber of students in course2: " <<
         course2.getNumberOfStudents() << "\n";
    students = course2.getStudents();
    for (int i = 0; i < course2.getNumberOfStudents(); i++)
        cout << students[i] << " ";
    return 0;
}
```

```
Number of students in course1: 3
Peter Jones, Brian Smith, Anne Kennedy,
Number of students in course2: 2
Peter Jones, Steve Smith,
```

Course 类在清单 11.16 中实现。

### 清单 11.16 Course.cpp

```cpp
#include <iostream>
#include "Course.h"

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
```

Course 构造函数将 numberOfStudents 初始化为 0（第 7 行），设置新的课程名称（第 8 行），设置容量（第 9 行），并创建动态数组（第 10 行）。

Course 类使用数组来存储课程的学生。数组在构造 Course 对象时创建。数组大小是课程允许的最大学生数。因此，数组是使用 new string[capacity] 创建的。

当销毁 Course 对象时，会调用析构函数来正确销毁数组（第 15 行）。

addStudent 函数将学生添加到数组中（第 23 行）。该函数不检查类中的学生数量是否超过最大容量。在第 16 章中，你将学习如何修改此函数，以便在类中的学生数量超过最大容量时抛出异常，从而使程序更加健壮。

getStudents 函数（第 34–37 行）返回存储学生的数组的地址。

dropStudent 函数（第 29–32 行）从数组中删除一个学生。此函数的实现留作练习。

用户可以创建 Course 对象，并通过公共函数 addStudent、dropStudent、getNumberOfStudents 和 getStudents 对其进行操作。但是，用户不需要知道这些函数的实现方式。Course 类封装了内部实现。此示例使用数组来存储学生。你可以使用不同的数据结构来存储学生。只要公共函数的契约保持不变，使用 Course 的程序就不需要更改。

> **注意**
> 创建 Course 对象时，会创建一个字符串数组（第 10 行）。每个元素都有一个由 string 类的无参构造函数创建的默认字符串值。

> **警告**
> 如果类包含指向动态创建内存的指针数据字段，则应自定义析构函数。否则，程序可能会发生内存泄漏。

- 11.35 创建 Course 对象时，students 指针的值是什么？

- 11.36 为什么在 students 指针的析构函数实现中使用 delete [] students？

## 11.14 拷贝构造函数

每个类都有一个拷贝构造函数，用于复制对象。

每个类可以定义多个重载构造函数和一个析构函数。此外，每个类都有一个拷贝构造函数，可用于使用同一类中另一个对象的数据来创建对象。

拷贝构造函数的签名是

```
ClassName(const ClassName&)
```

例如，Circle 类的拷贝构造函数是

```
Circle(const Circle&)
```

如果没有显式定义，则每个类都会隐式提供一个默认拷贝构造函数。默认拷贝构造函数只是将一个对象中的每个数据字段复制到另一个对象的对应字段中。清单 11.17 演示了这一点。

### 清单 11.17 CopyConstructorDemo.cpp

```cpp
#include <iostream>
#include "CircleWithDestructor.h" // Defined in Listing 11.11
using namespace std;

int main()
{
   Circle circle1(5);
   Circle circle2(circle1); // Use copy constructor

   cout << "After creating circle2 from circle1: " << endl;
   cout << "\tcircle1.getRadius() returns "
        << circle1.getRadius() << endl;
   cout << "\tcircle2.getRadius() returns "
        << circle2.getRadius() << endl;

   circle1.setRadius(10.5);
   circle2.setRadius(20.5);

   cout << "After modifying circle1 and circle2: " << endl;
   cout << "\tcircle1.getRadius() returns "
        << circle1.getRadius() << endl;
   cout << "\tcircle2.getRadius() returns "
        << circle2.getRadius() << endl;

   return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_467_0.png)

程序创建两个 `Circle` 对象：`circle1` 和 `circle2`（第 7–8 行）。`circle2` 是通过复制 `circle1` 的数据使用拷贝构造函数创建的。

然后程序修改 `circle1` 和 `circle2` 中的半径（第 16–17 行），并在第 20–23 行显示它们的新半径。

请注意，成员逐个赋值运算符和拷贝构造函数在将值从一个对象赋给另一个对象方面是相似的。区别在于，使用拷贝构造函数会创建新对象。使用赋值运算符不会创建新对象。

用于复制对象的默认拷贝构造函数或赋值运算符执行的是 _浅拷贝_，而不是 _深拷贝_，这意味着如果字段是指向某个对象的指针，则复制的是指针的地址而不是其内容。清单 11.18 演示了这一点。

### 清单 11.18 ShallowCopyDemo.cpp

```cpp
#include <iostream>
#include "Course.h" // Defined in Listing 11.14
using namespace std;

int main()
{
    Course course1("C++", 10);
    Course course2(course1);
    course1.addStudent("Peter Pan"); // Add a student to course1
    course2.addStudent("Lisa Ma"); // Add a student to course2
    cout << "students in course1: " << endl;
    cout << course1.getStudents()[0] << " " << endl;
    cout << "students in course2: " << endl;
    cout << course2.getStudents()[0] << " " << endl;
    return 0;
}
```

course1 中的学生：Lisa Ma
course2 中的学生：Lisa Ma

Course 类在清单 11.14 中定义。程序创建 Course 对象 course1（第 7 行），并使用拷贝构造函数创建另一个 Course 对象 course2（第 8 行）。course2 是 course1 的副本。Course 类有四个数据字段：courseName、numberOfStudents、capacity 和 students。students 字段是指针类型。当将 course1 复制到 course2（第 8 行）时，所有数据字段都会复制到 course2。由于 students 是指针，其值在 course2 中被复制。现在 course1 和 course2 中的 students 都指向同一个数组对象，如图 11.16 所示。

![](img/a3e51f581794c1a71fc8822a36605679_468_0.png)

图 11.16 将 course1 复制到 course2 后，course1 和 course2 的 students 数据字段指向同一个数组。

第 10 行将学生 "Peter Pan" 添加到 course1，即将 "Peter Pan" 设置为数组的第一个元素。第 11 行将学生 "Lisa Ma" 添加到 course2（第 11 行），即将 "Lisa Ma" 设置为数组的第一个元素。由于 course1 和 course2 使用同一个数组来存储学生姓名，这实际上将数组第一个元素中的 "Peter Pan" 替换为 "Lisa Ma"。因此，course1 和 course2 中的学生都是 "Lisa Ma"（第 13–16 行）。

程序终止时，course1 和 course2 会被销毁。会调用 course1 和 course2 的析构函数来从堆中删除数组（清单 11.16 中的第 10 行）。由于 course1 和 course2 的 students 指针都指向同一个数组，该数组将被删除两次。这将导致运行时错误。

为了避免所有这些问题，你应该执行深拷贝，使 course1 和 course2 拥有独立的数组来存储学生姓名。

- 11.37 每个类都有拷贝构造函数吗？拷贝构造函数如何命名？可以重载吗？可以重新定义拷贝构造函数吗？如何调用一个？

