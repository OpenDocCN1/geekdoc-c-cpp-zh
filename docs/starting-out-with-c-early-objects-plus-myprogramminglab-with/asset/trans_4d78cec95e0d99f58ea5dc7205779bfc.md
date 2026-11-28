

class Date
{
   string month;
   int day, year;
public:
   Date( string m, int d, int y )
   {
      month = m;
      day = d;
      year = y;
   } // end Date constructor
}; // end class Date

class Person
{
   string name;
   Date dateOfBirth;
public:
   Person( string name, string month, int day, int year )
   {
      // Pass month, day and year to the
      // dateOfBirth constructor
      this->name = name;
   } // end Person constructor
}; // end class Person

Person 构造函数接收 month、day 和 year 参数，需要将其传递给其 dateOfBirth 成员的 Date 构造函数。C++ 提供了一种特殊的表示法，称为成员初始化列表，它允许类的构造函数将参数传递给成员对象的构造函数。成员初始化列表是用逗号分隔的成员对象构造函数调用列表。它以冒号开头，放置在包含类构造函数的头部之后、函数体之前：

class Person
{
   string name;
   Date dateOfBirth;
public:
   Person( string name, string month, int day, int year ):
      dateOfBirth( month, day, year ) // Member initialization list
   {
      this->name = name;
   } // end Person constructor
}; // end class Person

注意构造函数头部末尾的冒号，并注意在调用所包含 Date 对象的构造函数时，使用的是对象的名称（dateOfBirth）而不是对象的类（Date）。这允许在同一个初始化列表中调用同一类中不同对象的构造函数。

虽然成员初始化列表通常用于调用成员对象的构造函数，但也可以用于初始化任何类型的成员变量。因此，Person 和 Date 类可以编写如下：

class Date
{
   string month;
   int day, year;
public:
Date(string m, int d, int y):
    month(m), day(d), year(y) // Member Initialization list
    {}
};

class Person
{
    string name;
    Date dateOfBirth;
public:
    Person(string name, string month, int day, int year):
        name(name),
        dateOfBirth(month, day, year)
        {}
};

请注意，Date 和 Person 构造函数的函数体现在为空。这是因为通常在那里执行的向成员变量赋值操作，现在由初始化列表完成。许多程序员更倾向于使用成员初始化列表，而不是在构造函数体内进行赋值，因为这在某些情况下允许编译器生成更高效的代码。使用成员初始化列表时，良好的编程习惯是按类中声明的相同顺序在初始化列表中列出成员。

最后，请注意 Person 构造函数初始化列表中出现的 name(name)。编译器能够确定第一个 name 指的是成员变量，而第二个 name 指的是参数。

## 通过指针的聚合

现在假设，除了出生日期之外，每个人还有一个居住国家。一个国家有一个名称，可能还有许多其他属性：

class Country
{
    string name;
    // Additional fields
};

因为许多人将“拥有”同一个国家，所以 Person 和 Country 之间的 has-a 关系不应该通过在每个 Person 对象中嵌入 Country 类的实例来实现。因为许多人共享同一个居住国家，通过包含来实现 has-a 关系会导致不必要的数据重复并浪费内存。此外，每当国家的任何数据发生变化时，都需要更新许多 Person 对象。使用指针来实现 has-a 关系可以避免这些问题。以下是 Person 类的一个修改版本，其中包含指向居住国家的指针：

class Person
{
    string name;
    Date dateOfBirth;
    Country *pCountry; // Pointer to country of residence
public:
 Person(string name, string month, int day, int year, Country *pc):
 dateOfBirth(month, day, year), name(name), pCountry(pc)
 {
 }
 };

## 聚合、组合和对象生命周期

组合是一个用于描述聚合特殊情况的术语，在这种情况下，被拥有对象的生命周期与其所有者的生命周期一致。组合的一个好例子是，当类 C 包含一个是另一个类 D 的对象的成员时。被包含的对象 D 在创建 C 对象的同时创建，并在包含的 C 对象被销毁或超出作用域时被销毁。组合的另一个例子是，当类 C 包含指向 D 对象的指针，并且 D 对象由 C 构造函数创建、由 C 析构函数销毁时。

以下程序包含上述类的修改版本，旨在说明聚合、组合和对象生命周期。每个类都有一个构造函数来宣布其对象的创建，并有一个析构函数来宣布其销毁。Person 类有一个静态成员

int Person::uniquePersonID;

用于在创建 Person 对象时生成分配给它们的数字。这些数字充当一种通用个人身份识别号，类似于美国使用社会安全号码来识别人员。这些数字存储在 Person 和 Date 类的 personID 字段中，并用于标识正在创建或销毁的对象。每个 dateOfBirth 对象都携带与包含它的 Person 对象相同的 personID 编号。

## 程序 11-17

```
1 // This program illustrates aggregation, composition
2 // and object lifetimes.
3 #include <iostream>
4 #include <string>
5 using namespace std;
6
7 class Date
8 {
9 string month;
10 int day, year;
11 int personID; // ID of person whose birthday this is
12 public:
13 Date(string m, int d, int y, int id):
14 month(m), day(d), year(y), personID(id)
15 {
16 cout << "Date-Of-Birth object for person "
17 << personID << " has been created.\n";
18 }
19 ~Date()
```

## 程序 11-17（续）

```
20 {
21 cout << "Date-Of-Birth object for person "
22 << personID << " has been destroyed.\n";
23 }
24 };
25
26 class Country
27 {
28 string name;
29 public:
30 Country(string name) : name(name)
31 {
32 cout << "A Country object has been created.\n";
33 }
34 ~Country()
35 {
36 cout << "A Country object has been destroyed.\n";
37 }
38 };
39
40 class Person
41 {
42 string name;
43 Date dateOfBirth;
44 int personID; // Person identification number (PID)
45 Country *pCountry;
46 public:
47 Person(string name, string month, int day, int year, Country *pC):
48 name(name),
49 dateOfBirth(month, day, year),
50 personID(Person::uniquePersonID),
51 pCountry(pC)
52 {
53 cout << "Person object "
54 << personID << " has been created.\n";
55 Person::uniquePersonID ++;
56 }
57 ~Person()
58 {
59 cout << "Person object "
60 << personID << " has been destroyed.\n";
61 }
62 };
63 static int uniquePersonID; // Used to generate PIDs

66 // Define the static class variable
67 int Person::uniquePersonID = 1;
68
69 int main()
70 { // Create a Country object
```

```
71 Country usa("USA");
72 // Create a Person object
73 Person *p = new Person("Peter Lee", "January", 1, 1985, &usa);
74 // Create another person object
75 Person pl("Eva Gustafson", "May", 15, 1992, &usa);
76 cout << "Now there are two people.\n";
77 // Delete the first person
78 delete p;
79 cout << "Now there is only one.\n";
80 // The second person will go out of scope when main returns
81 return 0;
82 }
```

```
Program Output
A Country object has been created.
Date-Of-Birth object for person 1 has been created.
Person object 1 has been created.
Date-Of-Birth object for person 2 has been created.
Person object 2 has been created.
Now there are two people.
Person object 1 has been destroyed.
Date-Of-Birth object for person 1 has been destroyed.
Now there is only one.
Person object 2 has been destroyed.
Date-Of-Birth object for person 2 has been destroyed.
A Country object has been destroyed.
```

dateOfBirth 对象与包含它们的 Person 对象之间的关系是组合的一个示例。从程序输出可以看出，这些 Date 对象与拥有它们的 Person 对象同时创建，同时销毁。聚合的更一般形式由 Person 和 Country 之间的 has-a 关系体现。

通过查看 print 成员函数，您可以看到包含类的成员函数如何访问所包含类的成员函数的示例。

## Has-A 关系

当一个类包含第二个类的实例时，第一个类被认为与第二个类维持 has-a 关系。例如，Acquaintance 类以其 dob 成员的形式拥有 Date 类，而 Date 类以其 month 成员的形式拥有 string 对象。has-a 关系在面向对象系统设计期间对建模类和对象之间的关系非常重要。程序中类之间的另一个重要关系是 is-a 关系，我们将在讨论继承概念后在后面的部分中讨论它。因此，对象组合实现了 has-a 关系，而，正如我们稍后将看到的，继承是实现 is-a 关系的一种方式。

