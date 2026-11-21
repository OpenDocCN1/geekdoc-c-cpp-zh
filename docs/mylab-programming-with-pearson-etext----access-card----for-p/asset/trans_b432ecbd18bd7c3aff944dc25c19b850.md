

TitledEmployee 有一个名为 title 的额外成员变量，类型为 string。它还有两个额外的成员函数：get_title，不带参数并返回一个 string；以及 set_title，它是一个 void 函数，接受一个类型为 string 的参数。它还重新定义了成员函数 set_name。你不需要给出任何实现，只需给出类定义。但是，请给出所有需要的 #include 指令和所有 using namespace 指令。将类 TitledEmployee 放在命名空间 employeesavitch 中。

- 6. 给出你作为自测练习 5 答案中为类 TitledEmployee 提供的构造函数定义。另外，给出成员函数 set_name 的重新定义。函数 set_title 应该将头衔插入到名称中。不必担心 #include 指令或命名空间细节。

## 15.2 继承细节

> 魔鬼藏在细节中。
> 俗语

本节介绍了关于继承的一些更微妙的细节。大多数主题仅与使用动态数组或指针及其他动态数据的类相关。

### 不被继承的函数

一般来说，如果 Derived 是基类为 Base 的派生类，那么类 Base 中所有“普通”函数都是类 Derived 的继承成员。但是，有一些特殊函数，在所有实际目的中都不被继承。我们已经看到，从实际角度来看，构造函数不被继承，私有成员函数也不被继承。析构函数也实际上不被继承。

在拷贝构造函数的情况下，它不被继承，但如果你在派生类（或任何类）中不定义拷贝构造函数，C++ 会自动为你生成一个拷贝构造函数。但是，这个默认拷贝构造函数只是复制成员变量的内容，对于成员变量中包含指针或动态数据的类无法正确工作。因此，如果你的类成员变量涉及指针、动态数组或其他动态数据，那么你应该为该类定义一个拷贝构造函数。这无论该类是否为派生类都适用。

赋值运算符 = 也不被继承。如果基类 Base 定义了赋值运算符，但派生类 Derived 没有定义赋值运算符，那么类 Derived 将有一个赋值运算符，但它将是 C++ 创建的默认赋值运算符（当你不定义 = 时）；它与基类 Base 中定义的基类赋值运算符无关。

构造函数、析构函数和赋值运算符不被继承是很自然的。为了正确执行它们的任务，它们需要基类不具备的信息。为了正确执行它们的功能，它们需要知道派生类中引入的新成员变量。

### 派生类中的赋值运算符和拷贝构造函数

重载的赋值运算符和构造函数不被继承。但是，它们可以，并且在几乎所有情况下都必须，用于派生类中重载赋值运算符和拷贝构造函数的定义。

在派生类中重载赋值运算符时，你通常使用来自基类的重载赋值运算符。我们将介绍编写此类代码的轮廓。为了帮助理解代码轮廓，请记住，重载的赋值运算符必须定义为类的成员函数。

如果 Derived 是从 Base 派生的类，那么类 Derived 的重载赋值运算符定义通常会以类似以下的内容开始：

```
Derived& Derived::operator = (const Derived& right_side)
{
    Base::operator = (right_side);
}
```

定义函数体中的第一行代码是对基类重载赋值运算符的调用。这负责处理继承的成员变量及其数据。然后，重载赋值运算符的定义将继续设置在类 Derived 的定义中引入的新成员变量。

在派生类中定义拷贝构造函数时也存在类似情况。如果 Derived 是从 Base 派生的类，那么类 Derived 的拷贝构造函数定义通常会使用类 Base 的拷贝构造函数来设置继承的成员变量及其数据。代码通常会以类似以下的内容开始：

```
Derived::Derived(const Derived& object)
    : Base(object), <probably more initializations>
{
```

调用基类拷贝构造函数 Base(object) 会设置正在创建的派生类对象的继承成员变量。请注意，由于 object 的类型是 Derived，它也是 Base 类型；因此，object 是类 Base 拷贝构造函数的合法参数。

当然，除非你为基类拥有一个正常工作的赋值运算符和一个正常工作的拷贝构造函数，否则这些技术不起作用。这意味着基类定义必须包含一个拷贝构造函数，并且要么默认自动创建的赋值运算符必须对基类正确工作，要么基类必须有一个合适的重载赋值运算符定义。

### 派生类中的析构函数

如果基类有一个正常工作的析构函数，那么在从基类派生的类中定义一个正常工作的析构函数相对容易。当派生类的析构函数被调用时，它会自动调用基类的析构函数，因此不需要显式编写对基类析构函数的调用；这总是自动发生。因此，派生类析构函数只需担心对派生类中添加的成员变量（以及它们指向的任何数据）使用 delete。调用继承成员变量上的 delete 是基类析构函数的工作。

如果类 B 从类 A 派生，类 C 从类 B 派生，那么当类 C 的对象超出作用域时，首先调用类 C 的析构函数，然后调用类 B 的析构函数，最后调用类 A 的析构函数。请注意，析构函数被调用的顺序与构造函数被调用的顺序相反。

### 自测练习

- 7. 你知道重载的赋值运算符和拷贝构造函数不被继承。这是否意味着，如果你不为派生类定义重载的赋值运算符或拷贝构造函数，那么该派生类将没有赋值运算符和拷贝构造函数？

- 8. 假设 Child 是从类 Parent 派生的类，Grandchild 是从类 Child 派生的类。本题涉及三个类 Parent、Child 和 Grandchild 的构造函数和析构函数。当调用类 Grandchild 的构造函数时，会调用哪些构造函数，顺序如何？当调用类 Grandchild 的析构函数时，会调用哪些析构函数，顺序如何？

- 9. 为以下类给出成员函数 add_value、拷贝构造函数、重载的赋值运算符和析构函数的定义。这个类旨在作为一个部分填充数组的类。成员变量 number_used 包含当前已填充的数组位置数量。给出了另一个构造函数定义以帮助你入门。

```
#include <iostream>
#include <cstdlib>
using namespace std;
class PartFilledArray
{
public:
    PartFilledArray(int array_size);
    PartFilledArray(const PartFilledArray& object);
    ~PartFilledArray();
    void operator=(const PartFilledArray& right_side);
    void add_value(double new_entry);
    //There would probably be more member functions
    //but they are irrelevant to this exercise.
protected:
    double *a;
    int max_number;
    int number_used;
};
PartFilledArray::PartFilledArray(int array_size)
    : max_number(array_size), number_used(0)
{
    a = new double[max_number];
}
```

（许多权威人士会说成员变量应该是 private 而不是 protected。我们倾向于同意。但是，使用 protected 可以作为更好的练习作业，你应该有使用 protected 变量的经验，因为有些程序员确实使用它们。）

- 10. 定义一个名为 PartFilledArrayMax 的类，它是类 PartFilledArray 的派生类。类 PartFilledArrayMax 有一个名为 max_value 的额外成员变量，用于存储数组中存储的最大值。定义一个名为 get_max 的成员访问器函数，返回数组中存储的最大值。重新定义成员函数 add_value 并定义两个构造函数，其中一个带有 int 参数，用于数组中的最大条目数。还要定义一个拷贝构造函数、一个重载的赋值运算符和一个析构函数。（一个实际类会有更多成员函数，但这些对于练习来说足够了。）

## 15.3 多态性

> 所有经验都是一座拱门，用于在此基础上建造。
> 亨利·亚当斯，《亨利·亚当斯的教育》

多态性是指将多个含义关联到一个函数名称的能力。如今，多态性是指将多个含义关联到单个函数的一种非常特定的方式

