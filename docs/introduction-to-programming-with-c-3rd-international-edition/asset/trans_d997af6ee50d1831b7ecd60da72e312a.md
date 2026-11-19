

```cpp
BMI(const string& newName, int newAge,
     double newWeight, double newHeight);
BMI(const string& newName, double newWeight, double newHeight);
double getBMI() const;
string getStatus() const;
string getName() const;
int getAge() const;
double getWeight() const;
double getHeight() const;

private:
string name;
int age;
double weight;
double height;
};

#endif
```

> Tip 字符串参数 newName 使用语法 string& newName 定义为按引用传递。这通过防止编译器对传入函数的对象进行副本来提高性能。此外，引用被定义为 const 以防止 newName 被意外修改。你应始终按引用传递对象参数。如果对象在函数中不改变，请将其定义为 const 引用参数。

> Tip 如果成员函数不更改数据字段，请将其定义为 const 函数。BMI 类中的所有成员函数都是 const 函数。

假设 BMI 类已实现。清单 10.12 是使用该类的测试程序。

## 清单 10.12 UseBMIClass.cpp

```cpp
#include <iostream>
#include "BMI.h"
using namespace std;

int main()
{
  BMI bmi1("John Doe", 18, 145, 70);

  cout << "The BMI for " << bmi1.getName() << " is "
      << bmi1.getBMI() << " " << bmi1.getStatus() << endl;

  BMI bmi2("Susan King", 215, 70);

  cout << "The BMI for " << bmi2.getName() << " is "
      << bmi2.getBMI() << " " << bmi2.getStatus() << endl;

  return 0;
}
```

```
The BMI for John Doe is 20.8051 Normal
The BMI for Susan King is 30.849 Obese
```

第 7 行为 John Doe 创建对象 bmi1，第 11 行为 Susan King 创建对象 bmi2。你可以使用实例函数 getName()、getBMI() 和 getStatus() 来返回 BMI 对象中的 BMI 信息。BMI 类可以按清单 10.13 实现。

## 清单 10.13 BMI.cpp

```cpp
#include <iostream>
#include "BMI.h"
using namespace std;

BMI::BMI(const string& newName, int newAge,
double newWeight, double newHeight) // constructor
{
    name = newName;
    age = newAge;
    weight = newWeight;
    height = newHeight;
}

BMI::BMI(const string& newName, double newWeight,
double newHeight) // constructor
{
    name = newName;
    age = 20;
    weight = newWeight;
    height = newHeight;
}

double BMI::getBMI() const // getBMI
{
    const double KILOGRAMS_PER_POUND = 0.45359237;
    const double METERS_PER_INCH = 0.0254;
    double bmi = weight * KILOGRAMS_PER_POUND /
        (height * METERS_PER_INCH) * (height * METERS_PER_INCH);
    return bmi;
}

string BMI::getStatus() const // getStatus
{
    double bmi = getBMI();
    if (bmi < 18.5)
        return "Underweight";
    else if (bmi < 25)
        return "Normal";
    else if (bmi < 30)
        return "Overweight";
    else
        return "Obese";
}

string BMI::getName() const
{
    return name;
}

int BMI::getAge() const
{
    return age;
}
```

```cpp
double BMI::getWeight() const
{
    return weight;
}

double BMI::getHeight() const
{
    return height;
}
```

使用体重和身高计算 BMI 的数学公式在第 3.7 节“案例研究：计算身体质量指数”中给出。实例函数 getBMI() 返回 BMI。由于体重和身高是对象中的实例数据字段，getBMI() 函数可以使用这些属性来计算对象的 BMI。实例函数 getStatus() 返回一个解释 BMI 的字符串。该解释也在第 3.7 节中给出。

本示例展示了使用面向对象范式而非过程式范式的优势。过程式范式专注于设计函数。面向对象范式将数据和函数耦合到对象中。使用面向对象范式进行软件设计专注于对象及对对象的操作。面向对象方法结合了过程式范式的强大功能，并增加了一维，将数据与操作集成到对象中。

在过程式编程中，数据和对数据的操作是分离的，这种方法要求将数据发送给函数。面向对象编程将数据及其相关操作放在一个称为对象的单一实体中；这种方法解决了过程式编程固有的许多问题。面向对象编程方法以一种镜像现实世界的方式组织程序，在现实世界中，所有对象都关联着属性和活动。使用对象可以提高软件的可重用性，并使程序更易于开发和维护。

## 过程式与面向对象范式

## 10.21 以下代码的输出是什么？

```cpp
#include <iostream>
#include <string>
#include "BMI.h"
using namespace std;

int main()
{
    string name("John Doe");
    BMI bmi(name, 18, 145, 70);
    name[0] = 'P';

    cout << "name from bmi.getName() is " << bmi.getName() <<
        endl;
    cout << "name is " << name << endl;

    return 0;
}
```

## 10.22 在以下代码中，main 函数中 a.s 和 b.k 的输出将是什么？

```cpp
#include <iostream>
#include <string>
using namespace std;

class A
{
public:
    A()
    {
        s = "John";
    }
} string s;

class B
{
public:
    B()
    {
        k = 4;
    };
} int k;

int main()
{
    A a;
    cout << a.s << endl;
    B b;
    cout << b.k << endl;

    return 0;
}
```

## 10.23 以下代码有什么问题？

```cpp
#include <iostream>
#include <string>
using namespace std;

class A
{
public:
    A() { };
    string s("abc");
};

int main()
{
    A a;
    cout << a.s << endl;

    return 0;
}
```

## 10.24 以下代码有什么问题？

```cpp
#include <iostream>
#include <string>
using namespace std;
class A
{
public:
    A() {};
private:
    string s;
};
int main()
{
    A a;
    cout << a.s << endl;
    return 0;
}
```

## 10.8 对象组合

*一个对象可以包含另一个对象。两者之间的关系称为组合。*

在清单 10.11 中，你定义了包含 string 数据字段的 BMI 类。BMI 与 string 之间的关系是组合。

### 聚合（has-a）关系

组合实际上是聚合关系的一种特例。聚合建模 has-a 关系，并表示两个对象之间的所有权关系。拥有者对象称为聚合对象，其类称为聚合类。主体对象称为被聚合对象，其类称为被聚合类。

### 组合

一个对象可能由多个其他聚合对象拥有。如果一个对象由聚合对象独占拥有，则该对象与其聚合对象之间的关系称为组合。例如，学生拥有姓名是 Student 类与 Name 类之间的组合关系，而学生拥有地址是 Student 类与 Address 类之间的聚合关系，因为地址可能由多个学生共享。在 UML 中，实心菱形附加到聚合类（例如 Student）上，以表示其与被聚合类（例如 Name）之间的组合关系；空心菱形附加到聚合类（例如 Student）上，以表示其与被聚合类（例如 Address）之间的聚合关系，如图 10.12 所示。

![](img/ee1edca5e149dc7b6a059a942086b278_422_0.png)

图 10.12 学生拥有姓名和地址。

### 重数

参与关系的每个类都可以指定重数。重数可以是一个数字或区间，用于指定有多少个该类的对象参与关系。字符 * 表示无限数量的对象，区间 m .. n 表示对象数量应在 m 和 n 之间（包含 m 和 n）。在图 10.12 中，每个学生只有一个地址，每个地址最多可由三个学生共享。每个学生有一个姓名，姓名对每个学生都是唯一的。

