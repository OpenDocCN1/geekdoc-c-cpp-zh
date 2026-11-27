

## 聚合、组合与对象生命周期

因为许多人会"拥有"同一个国家，Person 与 Country 之间的 has-a 关系不应该通过在每个 Person 对象中嵌入 Country 类的实例来实现。因为许多人共享同一个居住国家，通过包含来实现 has-a 关系会导致不必要的数据重复并浪费内存。此外，如果国家名称更改，每当国家的任何数据发生变化时，都必须更新对象。使用指针来实现 has-a 关系可以避免这些问题。以下是 Person 类的一个版本，修改为包含指向居住国家的指针：

```cpp
class Person {
    string name;
    Date birthDate;
    Date deathDate;
    Country *pCountry; // Pointer to country of residence
public:
    Person(const string& name, int birthMonth, int birthDay, int birthYear,
           Country* pC);
    ~Person();
};
```

组合是一个用于描述聚合特殊情况的术语，在这些特殊情况下，被拥有对象的生命周期与其所有者的生命周期一致。组合的一个好例子是：当类 C 包含一个成员，该成员是另一个类 D 的对象时。D 的生命周期与 C 的生命周期绑定：D 对象被创建，并在包含它的 C 对象被销毁或超出作用域时被销毁。组合的另一个例子是：当类 C 包含指向 D 对象的指针，并且 D 对象由 C 的构造函数创建，由 C 的析构函数销毁时。

以下程序包含上述类的修改版本，旨在说明聚合、组合和对象生命周期。每个类都有一个构造函数来宣布其对象的创建，并有一个析构函数来宣布它们的销毁。Person 类有一个静态成员

```cpp
int Person::objectCount = 0;
```

该成员用于在创建 Person 对象时为其生成编号。这些编号充当一种通用个人身份识别号，类似于美国使用社会安全号码来识别人员。这些编号存储在 person 和 date 类的 int 字段中，并用于标识正在创建或销毁的对象。每个 dateOfBirth 对象都携带与包含它的 Person 对象相同的 personID 编号。

### 程序 11-17

```cpp
// This program illustrates aggregation, composition
// and object lifetimes.

#include <iostream>
using namespace std;

class Date
{
string month;
int day, year;
public:
Date(int m, int d, int y) // ID of person whose birthday this is.
{
month=m; day=d; year=y; int id;
cout<<"Person "<<id<<" created.\n";
}
~Date()
{
cout << "Person "<< id << " has been destroyed.\n";
}
};

class Country
{
string name;
public:
Country(string name) : name(name)
{
cout << "A Country object has been created.\n";
}
~Country()
{
cout << "A Country object has been destroyed.\n";
}
};

class Person
{
private:
string name;
Date dateOfBirth;
string pID; // Person identification number (PID)
Country *pCountry;
public:
Person(string name, string month, int day, int year, Country* pC)
:dateOfBirth(month, day, year),
pCountry(pC)
{
++count;
cout << "Person object "
<< "Person" << " has been created." << endl;
Person::uniquePersonID++;
}
~Person()
{
cout << "Person object "
<< "<unknown>" << " has been destructed." << endl;
}
static int uniquePersonID; // Used to generate PID
};

// Define the static class variable
int Person::uniquePersonID = 1;
int main()
{
// Create a Country object
Country usa("USA");
// Create two Person objects
Person* p1 = new Person("Peter Lee", "January", 1, 1995, usa);
Person* p2 = new Person("Mary Lee", "May", 15, 1992, usa);
Person p3("Tom Outafon", "May", 15, 1992, usa);
cout << "Now there are two people." << endl;

// Delete the first person
delete p1;
// Now there is only one...
// The second person will go out of scope when main returns
}
```

程序输出
一个出生日期对象已创建。
人员 1 的 Person 对象已创建。
Person 对象 1 已创建。
人员 2 的出生日期对象已创建。
Person 对象 2 已创建。
Person 对象 1 已销毁。
人员 1 的出生日期对象已销毁。
现在有两个人。
现在只剩下一个人。
人员 1 的出生日期对象已销毁。
Person 对象 1 已销毁。
只剩下一个人。
人员 2 的出生日期对象已销毁。
Person 对象 2 已销毁。
一个国家对象已销毁。

`DateOfBirth` 对象与包含它们的 `Person` 对象之间的关系是组合的一个示例。从程序输出可以看出，那些 `Date` 对象与拥有它们的 `Person` 对象同时创建，同时销毁。聚合的更一般形式由 `Person` 和 `Country` 之间的 `has-a` 关系体现。

通过查看 `point` 成员函数，您可以看到封闭类的成员函数如何访问所包含类的成员函数的示例。

## has-a 关系

当一个类包含第二个类的实例时，第一个类被认为与第二个类维持 `has-a` 关系。例如，`Acquaintance` 类以其 `dob` 成员的形式拥有一个 `Date` 类，而 `Date` 类以其 `month` 成员的形式拥有一个 `string` 对象。`has-a` 关系在面向对象系统设计期间对建模类和对象之间的关系非常重要。程序中类之间的另一个重要关系是 is-a 关系，我们将在讨论继承概念后在后续章节中讨论它。因此，对象组合实现了 has-a 关系，而，正如我们稍后将看到的，继承是实现 is-a 关系的一种方式。

## 11.10 继承

### 泛化与特化

在现实世界中，你可以找到许多对象，它们是其他更通用对象的特化版本。例如，“昆虫”一词描述了一种非常通用的生物类型，具有某些特征。蜜蜂、蚱蜢和大黄蜂是昆虫；它们具有昆虫的所有通用特征。此外，它们还有自己特有的特征。例如，蚱蜢具有跳跃能力，大黄蜂具有螫刺。蚱蜢和大黄蜂是昆虫的特化版本。图 11-5 说明了这一点。

图 11-5

![](img/c9f24889fd2f47832bbfd58a740f2229_1182_0.png)

除了常见的昆虫特征外，大黄蜂还有自己特有的特征，例如螫刺能力。

除了常见的昆虫特征外，蚱蜢还有自己特有的特征，例如跳跃能力。

### 继承与 is-a 关系

当一个对象是另一个对象的特化版本时，它们之间存在 is-a 关系。例如，蚱蜢是一种昆虫。以下是 is-a 关系的其他一些示例：

- 圆是一种形状。
- 移动设备是一种载具。
- 矩形是一种形状。

当对象之间存在 is-a 关系时，这意味着特化对象具有通用对象的所有特征，加上使其特殊的其他特征。在面向对象编程中，继承用于在类之间创建 is-a 关系。

继承涉及基类和派生类。基类是通用类，派生类是特化类。派生类基于或源自基类。您可以将基类视为父类，将派生类视为子类。图 11-6 说明了这一点。

![](img/c9f24889fd2f47832bbfd58a740f2229_1183_0.png)

派生类继承基类的成员变量和成员函数，无需重写其中任何一个。此外，可以向派生类添加新的成员变量和函数，使其比基类更加特化。

