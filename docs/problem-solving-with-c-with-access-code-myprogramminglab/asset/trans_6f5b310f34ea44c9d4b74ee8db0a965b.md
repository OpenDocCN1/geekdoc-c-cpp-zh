

```cpp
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

```cpp
class PartFilledArrayWMax : public PartFilledArray
{
    public:
        PartFilledArrayWMax(int array_size);
        PartFilledArrayWMax(const PartFilledArrayWMax& object);
        ~PartFilledArrayWMax();
        void operator = (const PartFilledArrayWMax& right_side);
        void add_value(double new_entry);
        double get_max();
    private:
        double max_value;
};
```

```cpp
PartFilledArrayWMax::PartFilledArrayWMax(int array_size)
: PartFilledArray(array_size)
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
        max_value = new_entry;
    a[number_used] = new_entry;
    number_used++;
}

double PartFilledArrayWMax::get_max()
{
    return max_value;
}
```

- 11. 输出将变为“折扣商品并不更便宜。”
- 12. 将没有成员可分配给派生类新增的成员。
- 13. 虽然将派生类对象赋值给基类变量是合法的，但这会丢弃派生类对象中不属于基类成员的部分。这种情况称为切片问题。
- 14. 如果基类函数带有 virtual 修饰符，则指针初始化时所指向对象的类型决定调用哪个成员函数。如果基类成员函数没有 virtual 修饰符，则指针的类型决定调用哪个成员函数。

## 编程项目

访问 www.myprogramminglab.com 在线完成许多编程项目，并获得即时反馈。

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_888_0.png)

- 1. 编写一个使用显示 15.4 中的类 SalariedEmployee 的程序。你的程序需要定义一个名为 Administrator 的类，该类派生自类 SalariedEmployee。你可以将基类中的 private 改为 protected：你需要提供以下附加数据和函数成员：一个类型为 string 的成员变量，包含管理员的职称（例如 Director 或 Vice President）。

  一个类型为 string 的成员变量，包含公司负责的领域（例如 Production、Accounting 或 Personnel）。

  一个类型为 string 的成员变量，包含该管理员的直接主管姓名。

  一个 protected 类型的 double 成员变量，用于保存管理员的年薪。如果你之前做了推荐的更改，可以使用现有的 salary 成员。

  一个名为 set_supervisor 的成员函数，用于更改主管姓名。

  一个用于从键盘读取管理员数据的成员函数。

  一个名为 print 的成员函数，用于将对象的数据输出到屏幕。

  重载成员函数 print_check()，并在支票上做适当标注。

- 2. 将临时员工、行政人员、正式员工及其他员工分类添加到显示 15.1、15.3 和 15.4 中的层次结构中。实现并测试此层次结构。测试所有成员函数。为测试程序添加一个带菜单的用户界面会是一个不错的点缀。

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_889_0.png)

- 3. 给出一个名为 Doctor 的类的定义，其对象是诊所医生的记录。该类将是显示 15.4 中给出的类 Salaried-Employee 的派生类。Doctor 记录包含医生的专科（例如“Pediatrician”、“Obstetrician”、“General Practitioner”等，因此使用类型 string）以及门诊就诊费（使用类型 double）。确保你的类具有合理的构造函数、访问器和修改器成员函数、重载的赋值运算符以及拷贝构造函数。编写一个驱动程序来测试所有函数。

- 4. 创建一个名为 Vehicle 的基类，包含制造商名称（类型 string）、发动机气缸数（类型 int）和车主（类型 Person，如下所示）。然后创建一个名为 Truck 的类，它派生自 Vehicle 并具有额外属性：吨位的载重能力（类型 double，因为可能包含小数部分）和磅位的拖曳能力（类型 int）。确保你的类具有合理的构造函数、访问器和修改器成员函数、重载的赋值运算符以及拷贝构造函数。编写一个测试所有成员函数的驱动程序。

类 Person 的定义如下。该类的实现是此编程项目的一部分。

```cpp
class Person
{
public:
    Person();
    Person(string the_name);
    Person(const Person& the_object);
    string get_name() const;
    Person& operator = (const Person& rt_side);
    friend istream& operator >>(istream& in_stream,
        Person& person_object);
    friend ostream& operator <<(ostream& out_stream,
        const Person& person_object);
private:
    string name;
};
```

- 5. 定义一个从编程项目 4 中给出的 Vehicle 类派生的 Car 类。定义一个从 Car 类派生的名为 SportsCar 的类。在选择成员变量和函数时发挥创意。编写一个驱动程序来测试 Car 和 SportsCar 类。（无意双关。）

- 6. 给出两个类 Patient 和 Billing 的定义，其对象是诊所的记录。Patient 将派生自编程项目 4 中给出的类 Person。Patient 记录包含患者姓名（从类 Person 继承）和一位主治医师，类型为编程项目 4 中定义的 Doctor。Billing 对象将包含一个 Patient 对象、一个 Doctor 对象以及一个类型为 double 的应付金额。确保你的类具有合理的构造函数、访问器和修改器成员函数、重载的赋值运算符以及拷贝构造函数。首先编写一个驱动程序来测试所有成员函数，然后编写一个测试程序，创建至少两个患者、至少两个医生和至少两个 Billing 记录，然后打印出 Billing 记录的总收入。

- 7. 考虑一个图形系统，该系统有各种图形的类——矩形、正方形、三角形、圆形等等。例如，矩形可能具有高度、宽度和中心点的数据成员，而正方形和圆形可能只有中心点以及边长或半径。在设计良好的系统中，这些都将派生自一个公共类 Figure。你需要实现这样的系统。

类 Figure 是基类。你应该只添加从 Figure 派生的 Rectangle 和 Triangle 类。每个类都有成员函数 erase 和 draw 的桩。这些成员函数中的每一个都会输出一条消息，说明调用了哪个函数以及调用对象属于哪个类。由于这些只是桩，它们不做更多

