

结构变量是分别显示的。这是必要的，因为结构变量的全部内容不能通过简单地将整个变量传递给 cout 来显示。例如，下面的语句无法工作。

```
cout << employee1 << employee2; // Error!
```

同样，虽然可以比较两个单独结构成员的内容，但不能对整个结构执行比较操作。例如，如果 employee1 和 employee2 都是 Payroll 结构变量，则此比较会导致错误。

```
if (employee1 == employee2) // Error!
```

另一方面，下面的比较是完全合法的。

```
if (employee1.hours == employee2.hours) // Legal
```

## 初始化结构

定义结构变量时，有两种初始化方式：使用初始化列表或使用构造函数。

初始化结构变量成员的最简单方法是使用初始化列表。初始化列表是用于初始化一组内存位置的值列表。列表中的项由逗号分隔，并用花括号括起来。例如，假设已声明以下结构：

```
struct Date
{
  int day,
      month,
      year;
};
```

现在可以通过在变量名后跟赋值运算符和初始化列表来定义和初始化 Date 变量，如下所示：

```
Date birthday = {23, 8, 1963};
```

该语句将 birthday 定义为日期结构变量。花括号内的值按顺序赋给其成员。因此，birthday 的数据成员已按图 7-7 所示初始化。

### 图 7-7

| birthday.day | 23 |
|---|---|
| birthday.month | 8 |
| birthday.year | 1963 |

也可以只初始化结构变量的部分成员。例如，如果我们知道要存储的生日是 8 月 23 日，但不知道年份，则可以这样定义和初始化变量：

```
Date birthday = {23, 8};
```

这里只初始化了 day 和 month 成员。year 成员未初始化。但是，如果让某个结构成员未初始化，则必须让其后的所有成员也都未初始化。C++ 在使用初始化列表时不提供跳过成员的方式。下面尝试跳过第二个成员初始化的语句是不合法的：

```
Date birthday = {23, , 1963}; // Illegal!
```

重要的是要注意，不能在结构声明中初始化结构成员，因为结构声明只是创建一个新数据类型。目前尚不存在此类型的变量。例如，下面的声明是不合法的：

```cpp
// Illegal structure declaration
struct
{
    int day = 25,
    month = 9,
    year = 1998;
};
```

因为结构声明只声明结构“长什么样”，成员变量直到通过定义该结构类型的变量来实例化结构时才在内存中创建。因此，没有地方存储初始值。

虽然初始化列表易于使用，但它有两个缺点：

- 1. 它不允许你让某些成员未初始化，同时仍然初始化其后的其他成员。
- 2. 如果结构包含任何对象（如字符串），则在许多编译器上它将无法工作。

在这些情况下，可以像初始化类变量一样初始化结构成员变量——即使用构造函数。与类构造函数一样，结构的构造函数必须是一个与结构同名且无返回类型的公共成员函数。但是，由于所有结构成员默认都是公共的，因此不必使用 public 关键字。下面是一个名为 Employee 的结构声明，它包含一个 2 参数构造函数，以便在不向构造函数传递任何参数的情况下创建 Employee 变量时提供默认值。

```cpp
struct Employee
{
    string name;        // Employee name
    int vacationDays;   // Vacation days

    Employee(string n = "", int d = 0) // Constructor
        : name(n),
          vacationDays(d)
    {
    }
};
```

## 嵌套结构

正如一个类的对象可以嵌套在另一个类中一样，一个结构的实例也可以嵌套在另一个结构中。例如，考虑以下结构声明：

```cpp
struct Costs
{
    double wholesale;
    double retail;
};

struct Item
{
    string partNum;
    string description;
    Costs pricing;
};
```

Costs 结构有两个 double 成员：wholesale 和 retail。Item 结构有三个成员。前两个 partNum 和 description 是 string 对象。第三个 price 是一个嵌套的 Costs 结构。假设变量 widget 被定义为 Item 结构：

```cpp
Item widget;
```

图 7-8 说明了其成员。

图 7-8

![](img/c9f24889fd2f47832bbfd58a740f2229_729_0.png)

它们的访问方式如下：

```cpp
widget.partNum = "123M";
widget.description = "long widget";
widget.pricing.wholesale = 4.50;
widget.pricing.retail = 200.00;
```

请注意，wholesale 和 retail 不是 Widget 的成员，pricing 才是。要访问 wholesale 和 retail，必须先访问 widget 的 pricing 成员，然后，因为它是 Costs 结构，才能访问其 wholesale 和 retail 成员。还要注意，与所有结构一样，使用的是结构成员左侧的名称，而不是结构名称。下面的语句是不合法的。

```cpp
cout << widget.retail;    // Wrong!
cout << widget.Cost.retail; // Wrong!
```

在决定是否使用嵌套结构时，请考虑各个成员之间的关系。结构将逻辑上属于同一组的项目捆绑在一起。通常，结构的成员是描述某个对象的属性。在我们的示例中，widget 结构描述了一个具有零件编号、描述以及批发价和零售价作为其属性的对象。当某些属性相关并构成对象属性的逻辑子组时，将它们捆绑在一起并使用嵌套结构是有意义的。请注意使用了使用嵌套结构的程序 7.15。

## 程序 7-15

```cpp
// This program demonstrates the use of a nested structure.
#include <iostream>
#include <string>
#include <iomanip>
using namespace std;

struct CostInfo
{
   double food, // Food costs
          medical, // Medical costs
          license, // License fee
          misc; // Miscellaneous costs
};

struct PetInfo
{
   string name; // Pet name
   int age; // Pet age
   string type; // Pet type
   CostInfo cost; // Pet info structure has a CostInfo structure
}; // Nested inside as one of its members

int main()
{
   PetInfo pet; // Default constructor
   cout << "Enter animal information:\n";
   cout << "Type: ";
   getline(cin, pet.type);
   pet.age = 0;
   pet.cost.food = pet.cost.medical = pet.cost.license = pet.cost.misc = 0.00;
}
```

```cpp
// set values
// define a structure variable called pet
PetInfo pet;

// assign values to the pet member variables.
// Notice that code does not assigned a value
// to pet.age because it is set by the constructor.
pet.name = "Sassy";
pet.type = "cat";
pet.breed = "Maine Coon";
pet.cost.food = 200.00;
pet.numOfPets = 1000;
pet.cost.medical = 300.00;

// display the total annual costs for the pet
cout << fixed << showpoint << setprecision(2);
cout << "Annual costs for my " << pet.age << "-year-old "
<< pet.type << " breed " << pet.breed << " are $"
<< pet.totalCost() << endl;

return 0;
}
```

我的 5 岁缅因猫的年度费用为 $657.00

## 检查点

7.26 编写一个名为 student 的结构声明，用于保存学生的以下数据：
ID (int)
入学年份 (int)
GPA (double)

然后编写定义语句，创建以下两个 student 变量，并使用初始化列表对其进行初始化：

变量 s1 应具有 ID 号 1234、入学年份 2008 和 GPA 3.41。

变量 s2 应具有 ID 号 5678 和入学年份 2010。GPA 成员应为

