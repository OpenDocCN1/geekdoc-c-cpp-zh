
以下常量表示新员工的默认起薪，位于 Records 命名空间中。其他位于 Records 中的代码可以通过 `kDefaultStartingSalary` 访问此常量。在其他位置，必须使用 `Records::kDefaultStartingSalary` 引用它。

```cpp
const int kDefaultStartingSalary = 30000;
```

代码片段来自 EmployeeDB\Employee.h

![](img/54b594caaf7430c479dc1b5dd490a4e6_69_0.png)

声明了 Employee 类及其公共方法。`promote()` 和 `demote()` 方法都带有指定了默认值的整数参数。这样一来，其他代码可以省略整数参数，系统将自动使用默认值。

多个访问器提供了更改员工信息或查询员工当前信息的机制。

![](img/54b594caaf7430c479dc1b5dd490a4e6_69_1.png)

```cpp
class Employee
{
    public:
        Employee();
        void promote(int inRaiseAmount = 1000);
        void demote(int inDemeritAmount = 1000);
        void hire(); // Hires or rehires the employee
        void fire(); // Dismisses the employee
        void display() const; // Outputs employee info to console
        // Accessors and setters
        void setFirstName(std::string inFirstName);
        std::string getFirstName() const;
        void setLastName(std::string inLastName);
        std::string getLastName() const;
        void setEmployeeNumber(int inEmployeeNumber);
        int getEmployeeNumber() const;
        void setSalary(int inNewSalary);
        int getSalary() const;
        bool getIsHired() const;
```

代码片段来自 EmployeeDB\Employee.h

最后，数据成员被声明为 protected，以便代码的其他部分无法直接修改它们。访问器是修改或查询这些值的唯一公共方式。

![](img/54b594caaf7430c479dc1b5dd490a4e6_69_2.png)

```cpp
protected:
    std::string mFirstName;
    std::string mLastName;
    int mEmployeeNumber;
    int mSalary;
    bool mHired;
};
```

代码片段来自 EmployeeDB\Employee.h

## Employee.cpp

本节讨论 Employee 类方法的实现。Employee 构造函数为 Employee 的数据成员设置初始值。默认情况下，新员工没有姓名，员工编号为 -1，使用默认起薪，状态为未雇佣。

![](img/54b594caaf7430c479dc1b5dd490a4e6_70_0.png)

```cpp
#include <iostream>
#include "Employee.h"
using namespace std;
namespace Records
{
    Employee::Employee()
    : mFirstName("")
    , mLastName("")
    , mEmployeeNumber(-1)
    , mSalary(kDefaultStartingSalary)
    , mHired(false)
    {
    }
```

代码片段来自 EmployeeDB/Employee.cpp

promote() 和 demote() 方法只是使用新值调用 setSalary() 方法。请注意，整数参数的默认值不会出现在源文件中。它们只需要存在于头文件中。

![](img/54b594caaf7430c479dc1b5dd490a4e6_70_1.png)

```cpp
void Employee::promote(int inRaiseAmount)
{
    setSalary(getSalary() + inRaiseAmount);
}

void Employee::demote(int inDemeritAmount)
{
    setSalary(getSalary() - inDemeritAmount);
}
```

代码片段来自 EmployeeDB/Employee.cpp

hire() 和 fire() 方法只是适当地设置 mHired 数据成员。

![](img/54b594caaf7430c479dc1b5dd490a4e6_70_2.png)

```cpp
void Employee::hire()
{
    mHired = true;
}

void Employee::fire()
{
    mHired = false;
}
```

代码片段来自 EmployeeDB/Employee.cpp

display() 方法使用控制台输出流显示当前员工的信息。由于此代码是 `Employee` 类的一部分，它 *可以* 直接访问数据成员（例如 `mSalary`），而无需使用 `getSalary()` 访问器。但是，即使在类内部，当存在访问器时，使用访问器也被视为良好的编程风格。

```cpp
void Employee::display() const
{
    cout << "Employee: " << getLastName() << ", " << getFirstName() << endl;
    cout << "-------------------------------------" << endl;
    cout << (mHired ? "Current Employee" : "Former Employee") << endl;
    cout << "Employee Number: " << getEmployeeNumber() << endl;
    cout << "Salary: $" << getSalary() << endl;
    cout << endl;
}
```

代码片段来自 EmployeeDB/Employee.cpp

多个访问器和设置器用于获取和设置值。尽管这些方法看起来很简单，但拥有简单的访问器和设置器，总比将数据成员设为公共要好。将来，您可能希望在 `setSalary()` 方法中执行边界检查，例如。

```cpp
// Accessors and setters
void Employee::setFirstName(string inFirstName)
{
    mFirstName = inFirstName;
}
string Employee::getFirstName() const
{
    return mFirstName;
}
// ... other accessors and setters omitted for brevity
}
```

代码片段来自 EmployeeDB/Employee.cpp

## EmployeeTest.cpp

在编写单独的类时，将其隔离进行测试通常很有用。以下代码包含一个 `main()` 函数，用于使用 `Employee` 类执行一些简单操作。一旦您确信 `Employee` 类可以正常工作，就应该删除或注释掉此文件，以免尝试使用多个 `main()` 函数编译代码。

```cpp
#include <iostream>
#include "Employee.h"
using namespace std;
using namespace Records;
int main()
{
    cout << "Testing the Employee class." << endl;
```

```cpp
Employee emp;
emp.setFirstName("Marni");
emp.setLastName("Kleper");
emp.setEmployeeNumber(71);
emp.setSalary(50000);
emp.promote();
emp.setHireDate(50);
emp.hire();
emp.display();
return 0;
}
```

代码片段来自 EmployeeDB/EmployeeTest.cpp

## The Database Class

Database 类使用标准库中的 std::vector 类来存储 Employee 对象。

### Database.h

因为数据库会负责自动为新员工分配员工编号，所以一个常量定义了编号的起始位置。

![](img/54b594caaf7430c479dc1b5dd490a4e6_72_0.png)

```cpp
#include <iostream>
#include <vector>
#include "Employee.h"
namespace Records
{
const int kFirstEmployeeNumber = 1000;
}
```

代码片段来自 EmployeeDB/Database.h

数据库提供了一种简便的方法来添加新员工，只需提供名和姓。为方便起见，此方法将返回对新员工的引用。外部代码也可以通过调用 getEmployee() 方法获取员工引用。声明了此方法的两个版本。一个版本允许按员工编号检索。另一个版本需要名和姓。

![](img/54b594caaf7430c479dc1b5dd490a4e6_72_1.png)

```cpp
class Database
{
public:
    Database();
    ~Database();
    Employee& addEmployee(std::string inFirstName,
                          std::string inLastName);
    Employee& getEmployee(int inEmployeeNumber);
    Employee& getEmployee(std::string inFirstName,
                          std::string inLastName);
```

代码片段来自 EmployeeDB/Database.h

因为数据库是所有员工记录的中央存储库，所以它具有输出所有员工、当前受雇员工以及不再受雇员工的方法。

```cpp
void displayAll() const;
void displayCurrent() const;
void displayFormer() const;
```

代码片段来自 EmployeeDB/Database.h

mEmployees 包含 Employee 对象。mNextEmployeeNumber 数据成员跟踪将分配给新员工的员工编号。

```cpp
protected:
    std::vector<Employee*> mEmployees;
    int mNextEmployeeNumber;
};
```

代码片段来自 EmployeeDB/Database.h

### Database.cpp

Database 构造函数负责将下一个员工编号成员初始化为其起始值。

```cpp
#include <iostream>
#include <stdexcept>
#include "Database.h"
using namespace std;
namespace Records {
Database::Database()
{
    mNextEmployeeNumber = kFirstEmployeeNumber;
}
Database::~Database()
{
}
```

代码片段来自 EmployeeDB/Database.cpp

addEmployee() 方法创建一个新的 Employee 对象，填充其信息并将其添加到向量中。请注意，mNextEmployeeNumber 数据成员在使用后递增，以便下一个员工将获得一个新编号。

```cpp
Employee& Database::addEmployee(string inFirstName, string inLastName)
{
    Employee theEmployee;
    theEmployee.setFirstName(inFirstName);
```
