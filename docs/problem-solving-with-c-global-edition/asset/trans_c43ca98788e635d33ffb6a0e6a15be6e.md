

并通过指针调用成员函数，讨论决定实际调用哪个函数的因素——是基类成员函数还是派生类函数。

## 章节摘要

- 继承通过从另一个类派生并向派生类添加特性，为代码复用提供了一种工具。

- 派生类对象继承基类的所有成员，并可以添加新成员。

- 后期绑定意味着决定哪个版本的成员函数合适是在运行时做出的。虚函数是 C++ 实现后期绑定的手段。多态性、后期绑定和虚函数实际上都是同一个主题。

- 基类中的受保护成员对公有派生类的成员函数直接可用。

## 自测练习答案

- 1. 可以。你可以将派生类对象作为基类类型的参数传入。HourlyEmployee 是 Employee。SalariedEmployee 是 Employee。

```cpp
class SmartBut : public Smart
{
public:
    SmartBut( );
    SmartBut(int new_a, int new_b, bool new_crazy);
    bool isCrazy( ) const;
private:
    bool crazy;
};
```

- 3. 这是合法的，因为 a 和 b 在基类 Smart 中被标记为 protected，因此可以在派生类中通过名称访问。如果 a 和 b 而是被标记为 private，那么这将是非法的。

- 4. 函数 get_name 的声明未在 SalariedEmployee 的定义中给出，因为它在类 SalariedEmployee 中未被重新定义。它从基类 Employee 中原样继承。

```cpp
#include <iostream>
#include "salariedemployee.h"
using namespace std;
namespace employeessavitch
{
    class TitledEmployee : public SalariedEmployee
    {
    public:
        TitledEmployee();
        TitledEmployee(string the_name, string the_title, string the_ssn, double the_salary);
        string get_title() const;
        void set_title(string the_title);
        void set_name(string the_name);
    private:
        string title;
    };
}//employeeessavitch
```

- 6. 
```cpp
namespace employeeessavitch
{
    TitledEmployee::TitledEmployee()
        : SalariedEmployee(), title("No title yet")
    {
        //deliberately empty
    }
   
    TitledEmployee::TitledEmployee(string the_name,
                                   string the_title,
                                   string the_ssn, double the_salary)
        :SalariedEmployee(the_name,the_ssn,the_salary),
         title(the_title)
    {
        //deliberately empty
    }
   
    void TitledEmployee::set_name(string the_name)
    {
        Employee::set_name(title + the_name);
    }
}//employeeessavitch
```

- 7. 不。如果你没有为派生类定义重载的赋值运算符或拷贝构造函数，那么将为派生类定义默认赋值运算符和默认拷贝构造函数。但是，如果类涉及指针、动态数组或其他动态数据，那么默认赋值运算符和默认拷贝构造函数几乎可以肯定不会按你期望的方式工作。

- 8. 构造函数按以下顺序调用：先 Parent，然后 Child，最后 Grandchild。析构函数按逆序调用：先 Grandchild，然后 Child，最后 Parent。

- 9. //uses iostream and cstdlib:
```cpp
void PartFilledArray::add_value(double new_entry)
{
  if (number_used == max_number)
  {
    cout << "Adding to a full array.\n";
    exit(1);
  }
  else
  {
    a[number_used] = new_entry;
    number_used++;
  }
}
```

```cpp
PartFilledArray::PartFilledArray
  (const PartFilledArray& object)
  : max_number(object.max_number),
    number_used(object.number_used)
{
  a = new double[max_number];
  for (int i = 0; i < number_used; i++)
    a[i] = object.a[i];
}
```

```cpp
void PartFilledArray::operator =
  (const PartFilledArray& right_side)
{
  if (right_side.max_number > max_number)
  {
    delete [] a;
    max_number = right_side.max_number;
    a = new double[max_number];
  }
  number_used = right_side.number_used;
  for (int i = 0; i < number_used; i++)
    a[i] = right_side.a[i];
}
```

```cpp
PartFilledArray::~PartFilledArray()
{
  delete [] a;
}
```

- 10. 
```cpp
class PartFilledArrayWMax : public PartFilledArray
{
  public:
    PartFilledArrayWMax(int array_size);
    PartFilledArrayWMax(const PartFilledArrayWMax& object);
    ~PartFilledArrayWMax();
    void operator= (const PartFilledArrayWMax& right_side);
    void add_value(double new_entry);
    double get_max();
  private:
    double max_value;
};
```

```cpp
PartFilledArrayWMax::PartFilledArrayWMax(int array_size)
{
    //Body intentionally empty.
    //Max_value uninitialized, since there
    //is no suitable default value.
}
```

```cpp
/*
Note that the following does not work, because it calls the
default constructor for PartFilledArray, but PartFilledArray
has no default constructor:
PartFilledArrayWMax::PartFilledArrayWMax(int array_size)
: max_number(array_size), number_used(0)
{
    a = new double[max_number];
}
*/
```

```cpp
PartFilledArrayWMax::PartFilledArrayWMax
(const PartFilledArrayWMax& object)
: PartFilledArray(object)
{
    if (object.number_used > 0)
    {
        max_value = a[0];
        for (int i = 1; i < number_used; i++)
        if (a[i] > max_value)
        max_value = a[i];
    }//else leave max_value uninitialized
}
```

```cpp
//This is equivalent to the default destructor supplied
//by C++, and so this definition can be omitted.
//But, if you omit it, you must also omit the destructor
//declaration from the class definition.
PartFilledArrayWMax::~PartFilledArrayWMax()
{
    //Intentionally empty.
}
```

```cpp
void PartFilledArrayWMax::operator =
(const PartFilledArrayWMax& right_side)
{
    PartFilledArray::operator =(right_side);
    max_value = right_side.max_value;
}
```

```cpp
//Uses iostream and cstdlib:
void PartFilledArrayWMax::add_value(double new_entry)
{
    if (number_used == max_number)
    {
        cout << "Adding to a full array.\n";
        exit(1);
    }
    if ((number_used == 0) || (new_entry > max_value))
    {
        max_value = new_entry;
        a[number_used] = new_entry;
    }
    number_used++;
}

double PartFilledArrayWMax::get_max()
{
    return max_value;
}
```

- 11. 输出将变为“折扣商品并不更便宜。”

- 12. 将没有成员可用于赋值给派生类新增的成员。

- 13. 尽管将派生类对象赋值给基类变量是合法的，但这会丢弃派生类对象中不属于基类成员的部分。这种情况称为切片问题。

- 14. 如果基类函数带有 virtual 修饰符，那么指针初始化时所指向的对象的类型决定调用哪个成员函数。如果基类成员函数没有 virtual 修饰符，那么指针的类型决定调用哪个成员函数。

## 实践程序

实践程序通常可以通过一个直接应用本章所介绍编程原则的短程序来解决。

- 1. 编写一个使用 Display 15.5 中类 SalariedEmployee 的程序。你的程序需要定义一个名为 Administrator 的类，该类派生自类 SalariedEmployee。你可以将基类中的 private 改为 protected。你需要提供以下附加数据和函数成员：

  - 一个类型为 string 的成员变量，包含管理员的职称（例如 Director 或 Vice President）。

  - 一个类型为 string 的成员变量，包含公司负责的领域（例如 Production、Accounting 或 Personnel）。

  - 一个类型为 string 的成员变量，包含该管理员直接主管的姓名。

  - 一个 protected 的类型为 double 的成员变量，用于保存管理员的年薪。如果你之前做了推荐的更改，可以使用现有的 salary 成员。

  - 一个名为 set_supervisor 的成员函数，用于更改主管姓名。

  - 一个从键盘读取管理员数据的成员函数。

  - 一个名为 print 的成员函数，用于将对象的数据输出到屏幕。

  - 成员函数 print_check() 的重载，在支票上做适当的标注。

- 2. 创建一个类 Animal，包含私有成员变量：颜色、繁殖类型和喂养类型。Animal 应该通过文本输出动物行走和发声的方式来行走和发声。向层次结构中添加鸟类和哺乳动物。测试所有成员函数。

- 3. 下面列出了使用继承的两个类的定义、其实现代码以及一个 main 函数。将代码放入带有必要 include 语句和预处理器语句的适当文件中，以便程序编译和运行。它应输出“Circle has radius 2 and area 12.5664”。

```cpp
class Shape
{
public:
    Shape();
    Shape(string name);
    string getName();
    void setName(string newName);
    virtual double getArea() = 0;

private:
    string name;
};

Shape::Shape()
{
    name = "";
}

Shape::Shape(string name)
{
    this->name = name;
```

![](img/c90b04008604404dac5baf37159858ca_913_0.png)

