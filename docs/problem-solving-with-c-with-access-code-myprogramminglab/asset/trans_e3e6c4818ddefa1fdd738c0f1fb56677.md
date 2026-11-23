

## 自我测试练习

- 11. 下面我们重新定义了显示10.3中的类DayOfYear，使其现在具有一个名为input的额外成员函数。请为成员函数input编写一个适当的定义。

```
class DayOfYear
{
public:
   void input();
   void output();
   int month;
   int day;
};
```

- 12. 给出以下类定义，请为成员函数set编写一个适当的定义：

```
class Temperature
{
public:
   void set(double new_degrees, char new_scale);
   //Sets the member variables to the values given as
   //arguments.
   double degrees;
   char scale; //'F' for Fahrenheit or 'C' for Celsius.
};
```

- 13. 仔细区分点运算符和作用域解析运算符::的含义和用法。

## 公有成员和私有成员

像double这样的预定义类型并不是作为C++类实现的，但编写你的C++编译器的人确实设计了一种在你的计算机中表示double类型值的方法。有多种不同的方法可以实现double类型。事实上，不同版本的C++对double类型的实现略有不同，但如果你将C++程序从一台计算机移到另一台采用不同double类型实现的计算机上，你的程序仍然应该能正确运行。类是你定义的类型，你定义的类型应该表现得和预定义类型一样好。你可以构建自己的类类型定义库，并像使用预定义类型一样使用你的类型。例如，你可以将每个类定义放在单独的文件中，并将其复制到任何使用该类型的程序中。

有时这个理想并未完全实现，但在理想世界中它应该实现，并且至少对于简单的程序，即使在我们生活的不完美世界中，它也已经实现了。

你的类定义应该以与预定义类型一样强的方式，将使用类的规则与类实现的细节分开。如果你更改了类的实现（例如，通过更改成员函数定义中的一些细节以使函数调用运行得更快），那么你不应该需要更改程序的任何其他部分。为了实现这个理想，我们需要描述类定义的另一个特性。

回顾显示10.3中给出的类型DayOfYear的定义。类型DayOfYear旨在保存表示诸如生日和节假日等日期的值。我们选择将这些日期表示为两个整数，一个表示月份，一个表示月份中的日期。我们以后可能决定将月份的表示从一个int类型的变量更改为三个char类型的变量。在这个更改后的版本中，这三个字符将是月份名称的缩写。例如，三个char值’J’、’a’和’n’将表示月份January。但是，无论你是使用一个int类型的成员变量来记录月份，还是使用三个char类型的成员变量，这都是一个实现细节，使用类型DayOfYear的程序员无需关心。当然，如果你更改类DayOfYear表示月份的方式，那么你必须更改成员函数output的实现——但这应该是你需要更改的全部内容。你不应该需要更改使用你的类DayOfYear定义的程序的任何其他部分。不幸的是，显示10.3中的程序不符合这个理想。例如，如果你将名为month的一个成员变量替换为三个char类型的成员变量，那么将不再存在名为month的成员变量，因此你必须更改程序中执行输入的那些部分，并且还要更改if-else语句。

使用理想的类定义，你应该能够更改类实现的细节，而在任何使用该类的程序中，你唯一需要更改的东西就是成员函数的定义。为了实现这个理想，你必须拥有足够的成员函数，以便你永远不需要直接访问成员变量，而只能通过成员函数访问它们。然后，如果你更改了成员变量，你只需要更改成员函数的定义以匹配你对成员变量的更改，而你的程序中不需要更改其他任何内容。在显示10.4中，我们重新定义了类DayOfYear，使其拥有足够的成员函数来完成我们希望程序做的一切，因此程序不需要直接引用任何成员变量。如果你仔细查看显示10.4中的程序，你会发现成员变量名month和day仅在成员函数的定义中使用。在成员函数定义之外的任何地方，都没有引用today.month、today.day、bach_birthday.month或bach_birthday.day。

显示10.4中的程序具有一个新特性，旨在确保任何使用类DayOfYear的程序员都永远不会

### 显示10.4 带有私有成员的类（第1部分，共2部分）

```
//Program to demonstrate the class DayOfYear.
#include <iostream>
using namespace std;  // This is an improved version
class DayOfYear       // of the class DayOfYear that
{                     // we gave in Display 10.3.
public:
   void input();
   void output();
   void set(int new_month, int new_day);
   //Precondition: new_month and new_day form a possible date.
   //Postcondition: The date is reset according to the arguments.
   int get_month();
   //Returns the month, 1 for January, 2 for February, etc.
   int get_day();
   //Returns the day of the month.
private:
   void check_date(); // Private member function
   int month;
   int day;            // Private member variables
};
int main()
{
   DayOfYear today, bach_birthday;
   cout << "Enter today's date:\n";
   today.input();
   cout << "Today's date is ";
   today.output();
   bach_birthday.set(3, 21);
   cout << "J. S. Bach's birthday is ";
   bach_birthday.output();
   if (today.get_month() == bach_birthday.get_month() &&
       today.get_day() == bach_birthday.get_day())
       cout << "Happy Birthday Johann Sebastian!\n";
   else
       cout << "Happy Unbirthday Johann Sebastian!\n";
   return 0;
}
//Uses iostream:
void DayOfYear::input()
{
   cout << "Enter the month as a number: ";
```

### 显示10.4 带有私有成员的类（第2部分，共2部分）

```
cin >> month;
cout << "Enter the day of the month: ";
cin >> day;
check_date();
}

void DayOfYear::output()
<The rest of the definition of DayOfYear::output is
given in Display 10.3.>

void DayOfYear::set(int new_month, int new_day)
{
month = new_month;
day = new_day;
check_date();
}

void DayOfYear::check_date()
{
if ((month < 1) || (month > 12) || (day < 1) || (day > 31))
{
cout << "Illegal date. Aborting program.\n";
exit(1);
}
}

int DayOfYear::get_month()
{
return month;
}

int DayOfYear::get_day()
{

```

直接引用其任何成员变量。请注意类DayOfYear定义中包含关键字private的那一行。此行之后列出的所有成员变量名都是私有成员，这意味着它们不能在程序中直接访问，除非在成员函数定义内。

如果你尝试在程序的主体部分或在不是该特定类的成员函数的某个函数的定义中访问这些成员变量之一，编译器将给出错误消息。如果你在成员变量和成员函数列表中插入关键字private和冒号，那么标签private:之后的所有成员都将是私有成员。标签private:之后的变量将是私有成员变量，其后的函数将是私有成员函数。

显示10.4中定义的类DayOfYear的所有成员变量都是私有成员。私有成员变量可以在任何成员函数的定义中使用，但不能在其他地方使用。例如，使用这个更改后的类DayOfYear定义，程序主体部分不再允许以下两个赋值：

```
DayOfYear today; //This line is OK.
today.month = 12; //ILLEGAL
today.day = 25; //ILLEGAL
```

对这些私有变量的任何引用都是非法的（成员函数定义除外）。由于这个新定义使month和day成为私有成员变量，因此在任何将today声明为DayOfYear类型的程序的主体部分，以下内容也是非法的：

```
cout << today.month; //ILLEGAL
cout << today.day; //ILLEGAL
if (today.month == 1) //ILLEGAL
    cout << "January";
```

一旦你将成员变量设为私有成员变量，那么除了使用成员函数之一之外，就没有其他方法可以更改其值（或以任何其他方式引用该成员变量）。这是一个严格的限制，但通常是一个明智的限制。程序员发现，如果将所有成员变量都设为私有，通常会使他们的代码更易于理解和更新。

可能看起来显示10.4中的程序并不真正禁止直接访问私有成员变量，因为可以使用成员函数DayOfYear::set来更改它们，并可以使用成员函数DayOfYear::get_month和DayOfYear::get_day来发现它们的值。虽然这对于显示10.4中的程序几乎是正确的，但如果我们更改了表示日期中月份和/或日期的实现方式，情况可能就不尽然了。例如，假设我们将类DayOfYear的类型定义更改为以下内容：

