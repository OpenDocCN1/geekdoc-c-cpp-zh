

## CHAPTER 4: DESIGNING FOR REUSE

面试官很少询问关于设计可重用代码的问题。这种遗漏很不幸，因为员工中有只能编写单一用途代码的程序员，对编程组织来说可能是有害的。偶尔，你会发现一家对代码重用很在行的公司，并在面试中询问此类问题。这样的问题是一个迹象，表明这可能是一家值得效力的好公司。

### Things to Remember

- 抽象原则
- 创建子系统和类层次结构
- 良好接口设计的一般规则，即接口仅包含`public`方法且不包含实现细节
- 何时使用模板以及何时使用继承

### Types of Questions

关于重用的问题几乎肯定会涉及你之前参与过的项目。例如，如果你曾在一家同时生产消费级和专业级视频编辑应用程序的公司工作，面试官可能会询问两个应用程序之间如何共享代码。即使没有明确询问代码重用，你也可能能够将其带入。在描述你过去的一些工作时，告诉面试官你编写的模块是否在其他项目中被使用过。即使在回答看似纯粹的编码问题时，也要确保考虑并提及涉及的接口。

## CHAPTER 5: CODING WITH STYLE

任何在职业世界中编码过的人都曾有过这样的同事：他们编码的样子就像是从麦片盒背面学习C++一样。没有人想和写乱码的人一起工作，因此面试官有时会试图评估候选人的风格技能。

### Things to Remember

- 风格很重要，即使在与风格无关的面试问题中也是如此。
- 写得好的代码不需要大量注释。
- 注释可以用来传递元信息。
- 分解原则
- 重构原则
- 命名技巧

### Types of Questions

风格问题可能有几种不同的形式。作者之一曾被要求在白板上编写一个相对复杂算法的代码。他一写出第一个变量名，面试官就打断了他，并告诉他通过了。这个问题不是关于算法的；这只是一个烟雾弹，用来看他给变量命名的能力如何。更常见的是，你可能会被要求提交你编写的代码，或发表你对风格的看法。

当潜在雇主要求你提交代码时，你需要小心。你可能无法合法提交为前雇主编写的代码。你还必须找到一段能展示你的技能且不需要太多背景知识的代码。例如，你不希望将你关于高速图像渲染的硕士论文提交给正在为数据库管理职位面试你的公司。

如果公司给你一个特定的程序来编写，这是一个绝佳的机会，可以展示你从本书中学到的内容。有多少其他候选人会在他们的程序中包含单元测试或大量注释？即使潜在雇主没有指定程序，你也应该考虑专门编写一个小程序来提交给公司。不要选择你已经写过的一些代码，而是从头开始，编写与工作相关且突出良好风格的代码。

此外，如果你有自己编写且可以发布的文档（即非专有的），请使用它来展示你的沟通能力；这会为你加分。你构建或维护过的网站，以及你提交到CodeGuru、CodeProject、SourceForge等地方的文章，都非常有用；这表明你不仅能写代码，还能向他人传达如何有效地使用该代码。当然，在你的名字后面附上一本书的标题也是一个很大的加分项。

## CHAPTERS 6 AND 7: CLASSES AND OBJECTS

关于类和对象，你可能被问到的问题类型没有界限。有些面试官对语法很执着，可能会向你抛出一些复杂的代码。其他人则较少关注实现，更感兴趣的是你的设计技能。

### Things to Remember

- 基本类定义语法
- 方法和数据成员的访问说明符
- this指针的使用
- 名称解析的工作原理，它首先按局部作用域解析名称，然后按类作用域（隐含this->）解析，最后按全局作用域解析
- 对象的创建和销毁，包括栈和堆上
- 编译器为你生成构造函数的情况
- 构造函数初始化器
- 拷贝构造函数和赋值运算符
- mutable关键字
- 方法重载和默认参数
- 友元类和友元函数
- 对象中动态分配内存的管理
- 静态方法和成员
- 内联方法，以及inline关键字只是编译器的提示，编译器可以忽略该提示
- 分离接口和实现类的关键思想，即接口应仅包含public方法，并且应尽可能稳定；它们不应包含任何数据成员或private/protected方法；因此，接口可以保持稳定，而实现可以在其下方自由更改。
- C++11初始化列表
- C++11类内成员初始化器
- C++11显式默认和删除的特殊成员函数

### Types of Questions

诸如“mutable关键字是什么意思？”之类的问题非常适合作为电话筛选问题。招聘人员可能有一份C++术语列表，并根据候选人答对的数量将其推进到下一阶段。你可能不知道所有被抛出的术语，但请记住，其他候选人面临着相同的问题，这是招聘人员可用的少数指标之一。

找Bug风格的问题在面试官和课程讲师中同样流行。你会看到一些无意义的代码，并被要求指出其缺陷。面试官努力寻找定量分析候选人的方法，而这是少数可行的方法之一。一般来说，你的方法应该是逐行阅读代码并表达你的担忧，大声头脑风暴。Bug的类型可以分为以下几类：

- 语法错误：这些很少见——面试官知道你可以使用编译器找到编译时错误。
- 内存问题：包括泄漏和双重删除等问题。
- “你不应该那样做”问题：此类别包括技术上正确但不推荐的事项。例如，不要使用C风格的字符数组，而应使用std::string。
- 风格错误：即使面试官不将其视为Bug，也要指出糟糕的注释或变量名。

下面是一个展示这些领域的找Bug问题：

```
class Buggy
{
    Buggy(int param);
    ~Buggy();
    double fjord(double inVal);
    int fjord(double inVal);
protected:
    void turtle(int i = 7, int j);
    int param;
    double* mGraphicDimension;
};
Buggy::Buggy(int param)
{
    param = param;
    mGraphicDimension = new double;
}
Buggy::~Buggy()
{
}
double Buggy::fjord(double inVal)
{
    return inVal * param;
}
int Buggy::fjord(double inVal)
{
    return fjord(fjord(inVal));
}
void Buggy::turtle(int i, int j)
{
    cout << "i is " << i << ", j is " << j << endl;
}
```

仔细查看代码，然后参考以下修正版本以获取答案：

```
#include <iostream>        // Streams are used in the implementation.
class Buggy
{
public:
    Buggy(int inParam);    // These should most likely be public.
    virtual ~Buggy();      // Recommended.
    Buggy(const Buggy& src); // Provide copy ctor and operator=
    Buggy& operator=(const Buggy& rhs); // when the class has dynamically
    // allocated memory.
    Buggy(Buggy& src);     // C++11: provide move ctor and operator=
    Buggy& operator=(Buggy& rhs); // when the class has dynamically
    // allocated memory to increase
    // performance. (See Chapter 9.)
    double fjord(double inVal); // int version won't compile. Overloaded
    // methods cannot differ only in return type.
protected:
    void turtle(int i, int j); // only last arguments can have defaults.
    int mParam;              // Data member naming
    double* mGraphicDimension;
```

