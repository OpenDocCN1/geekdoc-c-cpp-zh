

## 陷阱 混淆全局命名空间和未命名命名空间

不要混淆全局命名空间与未命名命名空间。如果你没有将名称定义放在命名空间分组中，那么它就在全局命名空间中。要将名称定义放在未命名命名空间中，你必须将其放在一个以下面形式开始且不带名称的命名空间分组中：

```
namespace
{
}
```

全局命名空间中的名称和未命名命名空间中的名称都可以在不加限定符的情况下访问。然而，全局命名空间中的名称具有全局作用域（所有程序文件），而未命名命名空间中的名称局限于一个编译单元。

在编写代码时，全局命名空间与未命名命名空间之间的这种混淆并不常见，因为人们倾向于认为全局命名空间中的名称“不在任何命名空间中”，尽管这在技术上并不正确。然而，在讨论代码时，这种混淆很容易产生。

## 自测练习

- 12. 如果将显示 12.8 中的程序中的 `using` 指令
  `using namespace dtimesavitch;`
  替换为以下 `using` 声明，程序的行为会有任何不同吗？
  `using dtimesavitch::DigitalTime;`

- 13. 以下程序产生的输出是什么？
  ```
  #include <iostream>
  using namespace std;
  namespace sally
  {
      void message();
  }
  namespace
  {
      void message();
  }
  int main( )
  {
      message( );
  }
  ```

  ```
  using sally::message;
  message( );
  }
  message( );
  return 0;
  }
  namespace sally
  {
  void message( )
  {
  cout << "Hello from Sally.\n";
  }
  }
  namespace
  {
  void message( )
  {
  cout << "Hello from unnamed.\n";
  }
  }
  ```

- 14. 在显示 12.7 中，未命名命名空间有两个分组：一个用于辅助函数声明，一个用于辅助函数定义。我们可以消除辅助函数声明的分组吗？如果可以，该如何做？

## 章节总结

- 在 C++ 中，抽象数据类型（ADT）被实现为所有成员变量均为私有，且操作实现为公共成员函数和非成员函数以及重载运算符的类。
- 你可以将 ADT 定义为一个类，并将类的定义及其成员函数的实现放在单独的文件中。然后，你可以将 ADT 类与任何使用它的程序分别编译，并且可以在任意数量的不同程序中使用同一个 ADT 类。
- 命名空间是名称定义的集合，例如类定义和变量声明。
- 使用命名空间中的名称有三种方法：通过 `using` 指令使命名空间中的所有名称可用，通过针对单个名称的 `using` 声明使该名称可用，或者使用命名空间名称和作用域解析运算符来限定名称。
- 你通过将定义放在该命名空间的命名空间分组中，将其放入命名空间。
- 未命名命名空间可用于将名称定义局限于一个编译单元。

## 自测练习答案

- 1. 部分 (a)、(b) 和 (c) 放在接口文件中；部分 (d) 到 (h) 放在实现文件中。（任何类型的 ADT 操作定义都放在实现文件中。）部分 (i)（即你程序的主体部分）放在应用程序文件中。

- 2. 接口文件的名称以 .h 结尾。

- 3. 只需要编译实现文件。接口文件不需要编译。

- 4. 只需要重新编译实现文件。但是，你仍然需要重新链接这些文件。

- 5. 你需要从显示 12.1 所示的接口文件中删除私有成员变量 hour 和 minute，并用成员变量 minutes（带 s）替换它们。你不需要对接口文件做任何其他更改。在实现文件中，你需要更改所有构造函数和其他成员函数的定义，以及重载运算符的定义，使其适用于这种新的记录时间方式。（在这种情况下，你不需要更改任何辅助函数 read_hour、read_minute 或 digit_to_int，但对于其他类甚至该类的其他重新实现，情况可能并非如此。）例如，重载运算符 >> 的定义可以更改为以下内容：

```
istream& operator>>(istream& ins, DigitalTime& the_object)
{
    int input_hour, input_minute;
    read_hour(ins, input_hour);
    read_minute(ins, input_minute);
    the_object.minutes = input_minute + (60 * input_hour);
    return ins;
}
```

对于使用该类的程序，你无需更改任何应用程序文件。但是，由于接口文件（以及实现文件）已更改，你需要重新编译任何应用程序文件，当然还需要重新编译实现文件。

- 6. 简短的回答是，ADT 只是你遵循将接口与实现分离的良好编程实践所定义的一个类。此外，当我们将一个类描述为 ADT 时，我们将非成员基本操作（如重载运算符）视为 ADT 的一部分，尽管它们从技术上讲并不是 C++ 类的一部分。

- 7. 不。如果你将 big_greeting 替换为 greeting，那么你将在全局命名空间中拥有名称 greeting 的定义。程序中有部分区域，命名空间 savitch1 中的所有名称定义和全局命名空间中的所有名称定义同时可用。在这些程序部分中，将会有两个不同的

```
void greeting();
```

定义。

- 8. 是的，额外的定义不会造成任何问题。这是因为重载始终是允许的。例如，当命名空间 savitch1 和全局命名空间都可用时，函数名 greeting 将被重载。自测练习 7 中的问题是，有时会有两个参数列表相同的函数名 greeting 的定义。

- 9. 是的，一个命名空间可以有任意数量的分组。例如，以下是显示 12.5 中出现的命名空间 savitch1 的两个分组：

```
namespace savitch1
{
    void greeting();
}
namespace savitch1
{
    void greeting()
    {
        cout << "Hello from namespace savitch1.\n";
    }
}
```

```
void wow(speed::speed s1, indy500::speed s2);
```

```
void input(std::istream& ins);
void output(std::ostream& outs) const;
```

- 12. 程序的行为将完全相同。

- 13. 来自未命名的问候。来自 Sally 的问候。来自未命名的问候。

- 14. 是的，你可以消除辅助函数声明的分组，只要包含辅助函数定义的分组出现在辅助函数被使用之前。例如，你可以删除带有辅助函数声明的命名空间，并将包含辅助函数定义的分组移动到命名空间 dtimesavitch 的命名空间分组之前。

## 编程项目

访问 www.myprogramminglab.com 在线完成许多编程项目并获得即时反馈。

- 1. 将以下成员函数添加到在显示 12.1 和 12.2 中定义的 ADT 类 DigitalTime：

```cpp
void DigitalTime::interval_since(const DigitalTime& a_previous_time,
                                 int& hours_in_interval, int& minutes_in_interval) const
```

此函数计算两个 DigitalTime 类型值之间的时间间隔。一个 DigitalTime 类型的值是调用成员函数 interval_since 的对象，另一个 DigitalTime 类型的值作为第一个参数给出。例如，考虑以下代码：

```cpp
DigitalTime current(5, 45), previous(2, 30);
int hours, minutes;
current.interval_since(previous, hours, minutes);
cout << "The time interval between " << previous
     << " and " << current << endl
     << " is " << hours << " hours and "
     << minutes << " minutes." << n;
```

在使用你修订版的 DigitalTime ADT 的程序中，此代码应产生以下输出：

```
The time interval between 2:30 and 5:45
is 3 hours and 15 minutes.
```

允许第一个参数给出的时间晚于调用对象的时间。在这种情况下，作为第一个参数给出的时间被假设为前一天。你还应该编写一个程序来测试这个修订版的 ADT 类。

- 2. 详细完成自测练习 5。写出完整的 ADT 类，包括接口文件和实现文件。还要编写一个程序来测试你的 ADT 类。

- 3. 重做第 11 章的编程项目 1，但这次将 Money ADT 类分别定义在接口和实现的单独文件中，以便实现可以与任何应用程序分别编译。

- 4. 重做第 11 章的编程项目 2，但这次将 Pairs ADT 类分别定义在接口和实现的单独文件中，以便实现可以与任何应用程序分别编译。

