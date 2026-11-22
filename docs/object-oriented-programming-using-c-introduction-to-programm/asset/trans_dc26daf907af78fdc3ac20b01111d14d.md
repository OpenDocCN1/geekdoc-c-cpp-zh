

```cpp
// Version that returns an int
int Inventory::operator==(const Inventory& item)
{
    int truth = 0;
    if(stockNum == item.stockNum)
        truth = 1;
    return truth;
}

// Alternate version that returns a bool
bool Inventory::operator==(const Inventory& item)
{
    bool truth = false;
    if(stockNum == item.stockNum)
        truth = true;
    return truth;
}
```

图 9-28 Inventory 类可用的重载 operator==() 函数

> **提示** 与往常一样，任何单个 C++ 问题都有多种解决方案。operator==() 函数可以以下列两种方式之一以简写形式编写：
>
> ```cpp
> int Inventory::operator==(const Inventory& item)
> {
>     return(stockNum == item.stockNum);
> }
> 
> bool Inventory::operator==(const Inventory& item)
> {
>     return(stockNum == item.stockNum);
> }
> ```

## 两个真相和一个谎言：重载 -- 运算符

- 1. operator--() 函数通常返回表示 0 或 1 的整数值，或表示 true 或 false 的布尔变量。
- 2. operator--() 函数是友元函数。
- 3. operator--() 函数可以设计为比较每个类字段或仅比较其中一些字段。

## 重载 = 运算符

与 +、-、++、-- 以及所有其他运算符一样，赋值运算符 (=) 可以重载以用于自定义类。与其他运算符不同，如果你不定义 = 运算符，C++ 会为你提供一个定义。在本章前面的示例中（参见图 9-16），你了解到，当你为 Sale 类正确重载 + 运算符时，可以创建四个 Sale 对象并使用以下语句：

```
total = aShirt + aTie + pants;
```

赋值运算符（等号）正确地将对象赋给 total Sale 对象；被赋值的对象是链式加法运算中所有对象之和的临时对象。同样，如果你写 aShirt = aTie;，你将 aTie 的所有字段的所有值赋给 aShirt 对象，而无需编写函数来重载 - 运算符。通常，如果你打算使用 = 运算符将 = 运算符右侧对象的每个字段的值赋给 = 运算符左侧对象的每个对应字段，那么你不需要编写重载的 = 运算符。

如果你希望 = 运算符执行除为每个成员赋值之外的其他操作，那么你必须创建自定义 operator=() 函数。此外，如果类包含指针数据字段，则应该创建自定义函数。

如果类包含指针，并且你从该类创建两个对象并将一个对象赋给另一个，那么这两个对象将包含指向同一内存的指针。这种重叠可能不会造成问题，除非其中一个对象被删除或超出作用域。当为第一个对象调用析构函数时，该对象指向的内存将被释放。现在第二个对象包含指向已释放内存的指针，即不再分配给应用程序中任何内容的内存。

考虑一个持有教室数据的类，如图 9-29 所示。这个 Classroom 类具有保存班级中学生人数和年级的数据字段。该类还包含一个用于学生姓名的字符串指针。student 字段声明为指针，因为 Classroom 中可能容纳任意数量的学生。与使用指针不同，Classroom 类可以设计为持有一个字符串数组来容纳学生姓名。但是，类创建者必须任意决定数组元素的数量。例如，如果选择 20，那么拥有 21 名或更多学生的 Classroom 将无法容纳，但拥有 19 名或更少学生的 Classroom 将包含一些浪费的内存。相反，Classroom 类的设计是提示用户输入班级中的学生人数，并在第一个带阴影的语句中分配刚好足够容纳所需学生名字的内存。当你声明任何数据字段时，你会为该字段分配内存——也就是说，你为其分配存储空间并为该位置指定一个名称。大多数内存分配是在编译程序时完成的。当你在程序执行期间（与程序编译时相对）稍后分配内存时，你会动态分配内存。当你动态分配内存时，你会使用指针变量，以便可以将新内存块的起始地址赋给它。

```cpp
class Classroom
{
    private:
        string* student;
        int numStudents;
        int gradeLevel;
    public:
        Classroom();
        ~Classroom();
        void display();
};
Classroom::Classroom()
{
    int x;
    cout << "What grade level is this class? ";
    cin >> gradeLevel;
    cout << "How many students in this class? ";
    cin >> numStudents;
    student = new string[numStudents];
    for (x = 0; x < numStudents; ++x)
    {
        cout << "Please enter the student's name ";
        cin >> student[x];
    }
}
Classroom::~Classroom()
{
    delete [] student;
}
void Classroom::display()
{
    int x;
    cout << "Grade " << gradeLevel <<
        " class list:" << endl;
    for (x = 0; x < numStudents; ++x)
        cout << student[x] << endl;
}
```

在图 9-29 的 Classroom 类中，除了为学生名字分配内存外，你还必须为学生姓氏、地址、电话号码等分配内存。示例仅使用名字以保持示例简短。

图 9-29 Classroom 类

在 C++ 中，你使用 new 运算符来动态分配内存。在图 9-29 中 Classroom 类的构造函数中，系统会提示用户输入年级和 Classroom 中的学生人数。然后使用 numStudents 值分配与学生数量相同数量的字符串。new 运算符保留请求的内存量，并将起始地址存储在名为 student 的指针变量中。

> 30 使用 new 运算符分配内存时，也可能没有足够的新内存可用；也许你的应用程序中的其他元素已经耗尽了计算机资源。你将在学习第 12 章中的 C++ 异常处理时了解如何处理此问题。
>
> 30 请记住，析构函数名称始终以波浪号 (~) 开头。

当你声明变量和对象并为它们自动分配内存时，当你的变量和对象超出作用域时，该内存会自动释放。每当你使用 new 运算符动态分配内存时，该内存不会自动释放。因此，当使用该内存的对象超出作用域时，释放保留的内存是一种良好的做法。因为当对象超出作用域时会调用类的析构函数，所以使用析构函数来释放内存是一种良好的做法。如果不这样做，你将占用本可由其他应用程序使用的计算机资源。因为 student 指针引用的是使用 new 运算符分配的一段内存，所以图 9-29 中显示的 Classroom 析构函数使用 delete 运算符来释放先前分配的内存。

图 9-30 显示了一个声明两个 Classroom 对象的程序。这个示例程序使用非传统的块结构来说明潜在的错误情况。程序实例化一个名为 oneClass 的 Classroom，然后在一个新块中实例化另一个名为 anotherClass 的 Classroom。这两个类可以如图 9-31 中示例运行所示构建，其中 oneClass 是为有两名学生的三年级教室创建的，而 anotherClass 是为有两名学生的四年级教室创建的。当在带阴影的语句中使用内置 = 运算符时，anotherClass 的每个字段都会被复制到 oneClass；两个 Classroom 对象都包含指向同一学生列表的 student 指针变量。赋值后第一次调用 display() 函数确认复制成功。

```cpp
int main()
{
    Classroom oneClass;
    Classroom anotherClass;
    cout << endl <<
    "The original classroom before assignment: " <<
    endl;
    oneClass.display();
    cout << endl << "The second classroom ";
    anotherClass.display();
    oneClass = anotherClass;
    cout << endl <<
    "The original classroom after assignment: " <<
    endl;
    oneClass.display();
    cout << endl <<
    "After the second class has gone out of scope: " <<
    endl;
    oneClass.display();
    return 0;
}
```

