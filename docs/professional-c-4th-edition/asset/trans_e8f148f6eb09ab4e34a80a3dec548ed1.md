
但请记住，其他候选人面临着同样的问题，而且这是招聘人员可用的少数指标之一。

找Bug风格的问题在面试官和课程讲师中同样流行。你会看到一些混乱的代码，并被要求指出其缺陷。面试官努力寻找量化分析候选人的方法，而这是少数可行的方法之一。一般来说，你的方法应该是逐行阅读代码，并说出你的担忧，大声进行头脑风暴。Bug的类型可以分为以下几类：

- 语法错误：这种情况很少见；面试官知道你可以使用编译器查找编译时错误。
- 内存问题：包括泄漏和双重删除等问题。
- “你不会这么做”的问题：此类别包括技术上正确但不推荐的事项。例如，你不会使用C风格的字符数组；你会改用std::string。
- 风格错误：即使面试官不将其视为Bug，也要指出糟糕的注释或变量名。

这是一个演示这些领域各个方面的找Bug问题：

```
class Buggy
{
    Buggy(int param);
    ~Buggy();
    double fjord(double val);
    int fjord(double val);
protected:
    void turtle(int i = 7, int j);
    int param;
    double *mGraphicDimension;
};

Buggy::Buggy(int param)
{
    param = param;
    mGraphicDimension = new double;
}

Buggy::~Buggy()
{
}

double Buggy::fjord(double val)
{
    return val * param;
}

int Buggy::fjord(double val)
{
    return (int)fjord(val);
}

void Buggy::turtle(int i, int j)
{
    cout << "i is " << i << ", j is " << j << endl;
}
```

仔细查看代码，然后参考以下修正版本以获取答案：

```cpp
#include <iostream>       // Streams are used in the implementation.
#include <memory>         // For std::unique_ptr.
class Buggy
{
public:
    Buggy(int param);     // These should most likely be public.
    // Recommended to make destructors virtual. Also, explicitly
    // default it, because this class doesn't need to do anything
    // in it.
    virtual ~Buggy() = default;
    // Disallow copy construction and copy assignment operator.
    Buggy(const Buggy& src) = delete;
    Buggy& operator=(const Buggy& rhs) = delete;
    // Explicitly default move constructor and move assignment op.
    Buggy(Buggy&& src) noexcept = default;
    Buggy& operator=(Buggy&& rhs) noexcept = default;
    // int version won't compile. Overloaded
    // methods cannot differ only in return type.
    double fjord(double val);
private:
    void turtle(int i, int j);  // Use private by default.
    int mParam;               // Only last parameters can have defaults.
    std::unique_ptr<double> mGraphicDimension; // Data member naming.
};                          // Use smart pointers!
Buggy::Buggy(int param)     // Prefer using ctor initializer
    : mParam(param)
    , mGraphicDimension(new double)
{
}
double Buggy::fjord(double val)
{
    return val * mParam;      // Changed data member name.
}
void Buggy::turtle(int i, int j)
{
    std::cout << "i is " << i << ", j is " << j << std::endl; // Namespaces.
}
```

你应该解释为什么永远不应该使用表示所有权的原始指针，而应该使用智能指针。你还应该解释为什么要显式默认移动构造函数和移动赋值运算符，以及为什么选择删除拷贝构造函数和拷贝赋值运算符。解释如果你确实需要实现拷贝构造函数和拷贝赋值运算符，这对类会产生什么影响。

## 第10章：发现继承技术

关于继承的问题通常与关于类的问题采取相同的形式。面试官还可能要求你实现一个类层次结构，以表明你已经足够熟练使用C++，可以在不查阅书籍的情况下编写派生类。

### 需要记住的事项

- 派生类的语法
- 从派生类角度看private和protected的区别
- 方法重写和virtual
- 重载与重写的区别
- 析构函数应为virtual的原因
- 链式构造函数
- 向上转型和向下转型的方方面面
- 多态性原则
- 纯虚方法和抽象基类
- 多重继承
- 运行时类型信息（RTTI）
- 继承的构造函数
- 类上的final关键字
- 方法上的override和final关键字

### 问题类型

继承问题中的许多陷阱都与把细节处理好有关。编写基类时，不要忘记将方法设为virtual。如果将所有方法都标记为virtual，请准备好为这一决定辩护。你应该能够解释virtual的含义及其工作原理。另外，不要忘记在派生类定义中在父类名称前加上public关键字（例如，class Derived : public Base）。在面试中不太可能要求你执行非公有继承。

更具挑战性的继承问题涉及基类与派生类之间的关系。请确保你了解不同访问级别的工作方式，以及`private`和`protected`之间的区别。提醒自己注意称为*切片*的现象，即某些类型的强制转换会导致类丢失其派生类信息。

## 第11章：C++的怪癖、奇特之处和零碎知识

许多面试官倾向于关注更晦涩的案例，因为这样经验丰富的C++程序员可以证明他们已经攻克了C++中不寻常的部分。有时面试官难以想出有趣的问题，最终会提出他们能想到的最晦涩的问题。

### 需要记住的事项

- 引用在声明时必须绑定到变量，且绑定无法更改
- 按引用传递相对于按值传递的优势
- `const`的多种用途
- `static`的多种用途
- C++中的不同类型的强制转换
- 类型别名和`typedef`的工作原理
- 属性背后的一般概念
- 你可以定义自己的用户定义字面量，但无需涉及语法细节

### 问题类型

要求候选人定义`const`和`static`是一个经典的C++面试问题。这两个关键字提供了一个滑动量表，面试官可以用它来评估答案。例如，合格的候选人会谈论`static`方法和`static`数据成员。优秀的候选人会给出`static`方法和`static`数据成员的良好示例。出色的候选人还会了解`static`链接和函数中的`static`变量。

本章描述的边缘情况也会出现在找Bug类型的问题中。要警惕引用的误用。例如，想象一个包含引用作为数据成员的类：

```cpp
class Gwenyth {
    private:
        int& mCaversham;
};
```

因为mCaversham是一个引用，它需要在类构造时绑定到一个变量。为此，你需要使用构造函数初始化列表。该类可以将要引用的变量作为构造函数的参数：

```cpp
class Gwenyth
{
    public:
        Gwenyth(int i);
    private:
        int& mCaversham;
};

Gwenyth::Gwenyth(int& i) : mCaversham(i)
{
}
```

## 第12章和第22章：使用模板编写泛型代码，以及高级模板

作为C++中最晦涩难懂的部分之一，模板是面试官区分C++新手和专业人士的好方法。虽然大多数面试官会原谅你不记得一些高级模板语法，但你应该在面试前掌握基础知识。

### 需要记住的事项

- 如何使用类模板或函数模板
- 如何编写基本的类模板或函数模板
- 模板参数推导，包括构造函数
- 别名模板及其优于typedef的原因
- 可变参数模板的概念
- 元编程背后的思想
- 类型特征及其用途

### 问题类型

许多面试问题从一个简单的问题开始，逐渐增加复杂性。通常，面试官准备好添加无限的复杂性，他们只是想看你能做到什么程度。例如，面试官可能会先要求你创建一个提供对固定数量int进行顺序访问的类。接下来，该类需要增长以容纳任意大小的数组。然后，它将需要任意数据类型，这时模板就派上用场了。从那里开始，面试官可以将问题引向多个方向，要求你使用运算符重载来提供类似数组的语法，或者继续沿着模板路径，要求你提供默认类型。
