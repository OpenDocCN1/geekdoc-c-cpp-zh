

我们希望告诉编译器，每当我们编写

```
ptr->mfun()
```

时，编译器都应选择派生类中 mfun() 的更专门版本。我们可以在 C++ 中通过将基类中的 mfun() 声明为 _虚函数_ 来实现这一点。虚函数在 C++ 中用于支持多态行为。因此，为了为类 B 及其所有派生类中的 mfun() 实现多态行为，我们必须按如下方式修改 B 的定义：

```
class B
{
public:
    virtual void mfun()
    {
        cout << "Base class version";
    }
};
```

虚函数特性是被继承的：也就是说，如果派生类的一个成员函数重写了基类中的虚函数，那么该成员函数本身也自动成为虚函数。因此，在 B 中将 mfun 声明为虚函数，使得 mfun 在 D 及所有从 D 派生的类中都成为虚函数。

虽然这不是必须的，但许多程序员会用关键字 virtual 标记所有虚函数，以便更容易识别它们。这是良好做法，因此，D 的定义应编写如下：

```
class D : public B
{
public:
    virtual void mfun()
    {
        cout << "Derived class version";
    }
};
```

以下程序是对程序 15-2 的修改。其中，Person 类的 getName 函数已被声明为虚函数。它包含了 inheritance5.h 文件，该文件只是将 inheritance4.h 文件中 Person 类的 getName 函数改为虚函数后的版本。

### Program 15-3

### Inheritance5.h 文件内容

```
1 #include <string>
2 using namespace std;
3
4 enum Discipline { ARCHEOLOGY, BIOLOGY, COMPUTER_SCIENCE };
5 enum Classification { FRESHMAN, SOPHOMORE, JUNIOR, SENIOR };
6
7 // The Person class is modified to make getName
// a virtual function
class Person{
protected:
string name;
public:
Person() { setName(""); }
Person(string pName) { setName(pName); }
void setName(string pName) { name = pName; }

// Virtual function
virtual string getName() const { return name; }
};

class Student:public Person
{
private:
Discipline major;
Person *advisor;
public:
Student(string sname, Discipline d, Person *adv)
: Person(sname)
{
major = d;
advisor = adv;
}
void setMajor(Discipline d) { major = d; }
Discipline getMajor() const { return major; }
void setAdvisor(Person *p) { advisor = p; }
Person *getAdvisor() const { return advisor; }
};

class Faculty:public Person
{
private:
Discipline department;
public:
Faculty(string fname, Discipline d) : Person(fname)
{
department = d;
}
void setDepartment(Discipline d) { department = d; }
Discipline getDepartment( ) const { return department; }
};

class TFaculty : public Faculty
{
private:
string title;
public:
TFaculty(string fname, Discipline d, string title)
: Faculty(fname, d)
{
setTitle(title);
}

void setTitle(string title) { this->title = title; }

// Virtual function
virtual string getName() const
{
return title + " " + Person::getName();
}
};
```

### 主程序 pr15-03.cpp 的内容

```
1 // This demonstrates the polymorphic behavior
2 // of classes with virtual functions.
3 #include "inheritance5.h"
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9 // Create an array of Person objects
10 const int NUM_PEOPLE = 5;
11 Person *arr[NUM_PEOPLE] =
12 {
13 new TFaculty("Indiana Jones", ARCHEOLOGY, "Dr."),
14 new Student("Thomas Cruise", COMPUTER_SCIENCE, NULL),
15 new Faculty("James Stock", BIOLOGY),
16 new TFaculty("Sharon Rock", BIOLOGY, "Professor"),
17 new TFaculty("Nicole Eweman", ARCHEOLOGY, "Dr.")
18 };
19 // Print the names of the Person objects
20 for (int k = 0; k < NUM_PEOPLE; k++)
21 {
22 cout << arr[k]->getName() << endl;
23 }
24 return 0;
25 }
```

### 程序输出

Dr. Indiana Jones
Thomas Cruise
James Stock
Professor Sharon Rock
Dr. Nicole Eweman

## 动态绑定和静态绑定

当编译器选择在调用函数名时应执行的代码时，据说它对该函数名进行了 _绑定_。换句话说，编译器在调用函数时将函数名绑定到函数定义。

静态绑定发生在编译时，并将名称绑定到固定的函数定义，然后在每次调用该名称时执行。例如，在上一节的程序 15-2 中，编译器使用静态绑定将以下语句中的 getName 绑定到 Person 类中 getName 的定义：

```
for (int k = 0; k < NUM_PEOPLE; k++)
{
    cout << arr[k]->getName() << endl;
}
```

在静态绑定中，编译器使用编译时可用的类型信息。如果代码正在处理继承层次结构中不同类的对象，那么编译器可用的唯一类型信息将是用于访问所有对象的基类指针类型。因此，静态绑定将始终使用成员函数的基类版本。

相比之下，动态绑定发生在运行时。动态绑定只有在编译器能够在运行时确定子类对象所属的确切类时才有效。然后编译器使用此运行时类型信息来调用在该类中定义的函数版本。为了使动态绑定成为可能，编译器会在带有虚函数的类的每个对象中存储运行时类型信息。动态绑定始终使用对象实际类中的成员函数版本，无论用于访问对象的指针所属的类是什么。

有关动态绑定和运行时类型信息的更多信息，可以在图书配套网站的附录 K 中找到。

## 15.3 抽象基类和纯虚函数

概念：抽象类和纯虚函数可用于定义必须由派生类实现的接口。

为继承层次结构定义一个基类通常很方便，该基类定义一个必须在每个派生类中实现的成员函数，但基类本身无法实现它，因为合理实现所需的细节只能在派生类中找到。如果是这种情况，C++ 语言允许程序员将函数声明为纯虚函数，即类不提供实现的成员函数。在 C++ 中声明纯虚函数的方式是在类声明中将表达式 = 0 放在函数体原本应有的位置。例如，如果成员函数 void draw() 被声明为纯虚函数，那么它在类中的声明如下：

```
void draw() = 0;
```

纯虚函数有时也称为抽象函数，至少包含一个纯虚函数的类称为抽象类。C++ 编译器不允许实例化抽象类。抽象类只能被子类化：即，你只能将它们用作派生其他类的基类。

从抽象类派生的类继承基类中的所有函数，除非它重写所继承的所有抽象函数，否则它本身也是抽象类。抽象类的有用之处在于它们定义了一个接口，所有从它派生的类的对象都必须支持该接口。

可以将抽象类视为除了属于某个子类的实例之外没有实例的类。现实生活中有许多抽象类的例子。例如，在动物界中，所有动物的类“Animal”是一个抽象类。有些动物实例实际上不属于任何子类。有些动物是狗、鸡或狐狸，但没有动物仅仅是“动物”。

考虑一个图形系统，它由一组必须在屏幕上特定位置绘制的形状组成。每个形状对象都会有一些成员变量来跟踪其位置，以及一个在正确位置绘制形状的成员函数。系统支持的不同形状可能包括矩形、六边形等。因为矩形是一种形状，六边形也是一种形状，所以设计一个 Shape 类，并让 Rectangle 和 Hexagon 都成为从 Shape 派生的类是合理的。Shape 类将有一个名为 setPosition 的成员函数用于设置形状位置，以及一个名为 draw 的成员函数用于绘制形状。但是，因为 Shape 是抽象类（不存在仅仅是“形状”的形状，它必须是矩形、六边形、三角形或其他），绘制特定形状的逻辑必须委托给适当的子类。因此 draw() 函数不能在 Shape 类中有实现，必须被设为纯虚函数。

程序 15-4 展示了一个带有两个派生类（Rectangle 和 Hexagon）的 Shape 类。该类声明了一个由其两个子类实现的纯虚函数 draw()。main 函数使用指针数组维护一个 Shape 对象集合。

### Program 15-4

```
// This program demonstrates abstract base
// classes and pure virtual functions.
#include <iostream>
using namespace std;

class Shape
{
protected:
    int posX, posY;
public:
    virtual void draw() const = 0;
    void setPosition(int pX, int pY)
    {
        posX = pX;
        posY = pY;
    }
};

class Rectangle : public Shape
{

