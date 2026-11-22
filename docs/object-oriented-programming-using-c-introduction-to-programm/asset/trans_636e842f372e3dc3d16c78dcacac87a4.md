

```cpp
void CollegeCourse::displayCourseData()
{
    cout << department << courseNum <<
        " accommodates " << seats <<
        " students" << endl;
}
```

- 6. 启动一个 main() 函数，声明一个 CollegeCourse 对象并提示用户输入值。注意第二个提示如何利用用户已输入的数据，使提示更加个性化。

```cpp
int main()
{
    CollegeCourse myMondayClass;
    string dept;
    int num;
    int students;
    cout << "Enter the department that hosts the class," <<
        endl;
    cout << "for example 'CIS' >> ";
    cin >> dept;
    cout << "Enter the course number, for example, for " <<
        dept << "101, enter 101 >> ";
    cin >> num;
    cout << "Enter the number of students that are allowed" <<
        endl;
    cout << "to enroll in " << dept << num << " >> ";
    cin >> students;
}
```

- 7. 添加代码，将用户输入的值分配给声明的 CollegeCourse 对象，然后显示结果。用 return 语句和右花括号结束 main() 函数。

```cpp
myMondayClass.setDepartmentAndCourse(dept, num);
myMondayClass.setSeats(students);
myMondayClass.displayCourseData();
    return 0;
}
```

- 8. 将文件另存为 CollegeCourse.cpp。编译并运行程序。输出应如图 7-27 所示。

![](img/931ae0131a3043a96531f0f62c6ccd8c_339_0.png)

图 7-27 CollegeCourse 应用程序的输出

## 使用 static 字段

在以下步骤中，你将使用一个私有静态类变量来跟踪已初始化的对象数量。你将使用一个公共静态函数来显示私有静态变量。

- 1. 在 C++ 编辑器中打开一个新文件。键入必要的 #include 和 using 语句，并开始一个包含你编写的商务信件信息的类。为简单起见，此类仅包含三个私有字段：收件人的称呼和姓氏，以及已发送信件的数量。（实际类中可能还包括收件人的邮寄地址数据。）

```cpp
#include <iostream>
#include <string>
using namespace std;
class Letter
{
   private:
      string title;
      string recipient;
      static int count;
```

- 2. 在类的公共部分包含三个函数——一个用于设置收件人数据，一个用于显示信件问候语，一个用于显示已发送信件的数量。displayCount() 函数是静态的，因为它将在没有对象的情况下用于显示静态字段。

```cpp
public:
   void setRecipient(string, string);
   void displayGreeting();
   static void displayCount();
};
```

- 3. 将 Letter 计数初始化为零。此语句放在类定义体之外。

```cpp
int Letter::count = 0;
```

- 4. 编写 setRecipient() 函数。此函数是 Letter 类的成员，因此你在函数标题中使用类名和作用域解析运算符。该函数使用传入的参数值设置 Letter 收件人的称呼和姓名。由于名称参数的标识符与类中的字段相同，因此使用 this 指针来引用对象的字段。setRecipient() 函数还将已发送信件的计数加 1。

```cpp
void Letter::setRecipient(string title, string name)
{
   this->title = title;
   recipient = name;
   ++count;
}
```

- 5. 编写 displayGreeting() 函数，显示包含称呼、姓名和逗号的完整信件称呼，例如 "Dear Mr. Johnson."。

```cpp
void Letter::displayGreeting()
{
    cout << "Dear " << title << ". " <<
           recipient << "," << endl;
}
```

- 6. displayCount() 函数显示已创建的 Letter 对象数量。

```cpp
void Letter::displayCount()
{
    cout << "Current count is " << count << endl << endl;
}
```

- 7. 接下来，开始一个 main() 函数，声明一个 Letter 对象以及两个字符串，用户可以在其中输入称呼和姓名。还要原型化一个 displayLetter() 函数，你将向其传递一个 Letter 收件人。

```cpp
int main()
{
    Letter aLetter;
    string title;
    string name;
    void displayLetter(Letter);
```

- 8. 接下来，声明一个名为 more 的循环控制变量。该变量初始化为 'y'。只要 more 的值不是 'n'，循环就会继续。在循环结束时，用户为 more 提供一个新值，也许输入 'n' 以停止循环执行。在循环内，提示用户输入称呼和姓名，然后使用这些值设置 Letter 的值。在显示已创建信件数量之前，以及在询问用户是否应创建更多信件之前，将 Letter 传递给 displayLetter() 函数。displayCount() 函数不用于对象（虽然可以）；相反，它在没有对象的情况下使用，之所以可以这样做是因为它是静态的。为 while 循环包含右花括号，并为 main() 函数包含 return 语句和右花括号。

```cpp
char more = 'y';
while(more != 'n')
{
    cout << "Enter title for recipient, " <<
           "for example 'Mr' or 'Ms' >> ";
    cin >> title;
    cout << "Enter last name of recipient >> ";
    cin >> name;
    aLetter.setRecipient(title, name);
    displayLetter(aLetter);
    Letter::displayCount();
    cout << "Do you want to send another - y or n? ";
    cin >> more;
}
return 0;
}
```

- 9. 最后，编写 displayLetter() 函数。此函数不是 Letter 类的成员；它是由 main() 调用的函数。包含收件人数据的 Letter 被传递给此函数，在其中创建一封商务信件。该函数使用 Letter 类的一部分 displayGreeting() 函数显示问候语，然后显示信件正文。

```cpp
void displayLetter(Letter letter)
{
    letter.displayGreeting();
    cout << "Thank you for your recent order. We look" <<
    endl << "forward to serving you again soon." <<
    endl << "Sincerely," <<
    endl << "ABC Company" <<
    endl << endl;
}
```

- 10. 将程序另存为 Letter.cpp，并编译和运行程序。典型运行如图 7-28 所示。注意传递给 displayLetter() 函数的每封信都有唯一的问候语。还要注意，随着每个新 Letter 的创建，静态计数会继续增加；之所以可能，是因为所有 Letter 对象共享同一个 count 字段。

![](img/931ae0131a3043a96531f0f62c6ccd8c_342_0.png)

图 7-28 Letter 应用程序的典型执行

## 理解 static 和非 static 字段的存储方式

当你创建包含非静态数据字段的对象时，这些字段存储在相邻内存位置中。然而，静态字段不属于任何单个对象；它们属于整个类。因此，任何静态数据字段不与任何单个对象一起存储是合理的。在接下来的步骤中，你将通过向 Letter 类添加一个函数来亲自验证这一点，该函数显示对象字段的内存位置。

- 1. 如果 Letter.cpp 文件尚未打开，请在文本编辑器中打开它。

- 2. 在 Letter 类的公共部分，添加一个将显示对象字段内存位置的函数声明：
  `void showMemoryLocations();`

- 3. 在 displayCount() 函数下方、main() 函数上方，添加 showMemoryLocations() 函数的实现。该函数使用地址运算符 (&) 显示 Letter 对象中每个字段的内存地址。

```cpp
void Letter::showMemoryLocations()
{
    cout << "Memory addresses:" << endl;
    cout << "title: " << &title << endl;
    cout << "recipient: " << &recipient << endl;
    cout << "count " << &count << endl;
}
```

- 4. 在 main() 函数内的 while 循环中，在调用 displayCount() 函数之后，按如下方式添加对 showMemoryLocations() 函数的调用：
  `aLetter.showMemoryLocations();`

- 5. 将修改后的文件另存为 Letter2.cpp，然后编译并执行程序。图 7-29 显示了典型执行的开始。用户输入称呼和姓名后，会显示信件和计数。显示字段内存地址的函数将执行。从输出中，你可以看到 title 和 recipient 字段的内存地址彼此非常接近，但静态 count 字段位于非常不同的内存位置。对象的字段相邻存储是合理的；静态字段不与任何单个对象一起存储也是合理的。

