

> WARNING 只有当类至少有一个虚方法（即类具有 vtable）时，typeid 运算符才能正确工作。typeid 运算符还会剥离其参数的引用和 const 限定符。

typeid 运算符的主要价值之一在于日志记录和调试目的。以下代码使用 typeid 进行日志记录。logObject() 函数将一个“可记录”对象作为参数。该设计使得任何可记录的对象都继承自 Loggable 类并支持名为 getLogMessage() 的方法。

```
class Loggable
{
    public:
        virtual ~Loggable() = default;
        virtual std::string getLogMessage() const = 0;
};

class Foo : public Loggable
{
    public:
        std::string getLogMessage() const override;
};

std::string Foo::getLogMessage() const
{
    return "Hello logger.";
}

void logObject(const Loggable& loggableObject)
{
    cout << typeid(loggableObject).name() << " : ";
    cout << loggableObject.getLogMessage() << endl;
}
```

logObject() 函数首先将对象的类名写入输出流，然后是其日志消息。这样，稍后阅读日志时，您可以看到哪个对象负责每一行写入内容。当使用 Foo 的实例调用 logObject() 函数时，Microsoft Visual C++ 2017 生成的输出如下：

```
class Foo: Hello logger.
```

如您所见，typeid 运算符返回的名称是“class Foo”。但是，此名称取决于您的编译器。例如，如果使用 GCC 编译相同的代码，输出如下：

```
3Foo: Hello logger.
```

> NOTE 如果您使用 typeid 用于日志记录和调试以外的目的，请考虑使用虚方法重新实现它。

### 非公有继承

在所有先前的示例中，父类始终使用 `public` 关键字列出。您可能想知道父类是否可以是 `private` 或 `protected`。事实上，可以，尽管两者都不如 `public` 常见。如果您未为父类指定任何访问说明符，那么对于 `class` 则是 `private` 继承，对于 `struct` 则是公有继承。

将与父类的关系声明为 `protected` 意味着基类的所有 `public` 方法和数据成员在派生类的上下文中都变为 `protected`。同样，指定 `private` 继承意味着基类的所有 `public` 和 `protected` 方法和数据成员在派生类中都变为 `private`。

有几个原因可能让您不想以这种方式统一降低父类的访问级别，但大多数原因都暗示层次结构设计存在缺陷。一些程序员滥用此语言特性，通常结合多重继承，来实现类的“组件”。他们不创建一个包含 engine 数据成员和 fuselage 数据成员的 `Airplane` 类，而是创建一个 `Airplane` 类，它是 `protected` engine 和 `protected` fuselage。这样一来，Airplane 在客户端代码看来不像引擎或机身（因为一切都是 `protected`），但它内部可以使用所有这些功能。

> NOTE 非公有继承很少见，我建议谨慎使用它，哪怕只是因为大多数程序员不熟悉它。

### 虚基类

本章前面，您学习过歧义基类，这是一种当多个父类各自拥有一个共同父类时出现的情况，如图 10-12 所示。我推荐的解决方案是确保共享父类本身没有任何功能。这样，其方法永远不会被调用，也就没有歧义问题。

C++ 还有一种机制，称为 `virtual base classes`（虚基类），用于在您希望共享父类具有自身功能时解决此问题。如果共享父类是虚基类，则不会有任何歧义。以下代码向 `Animal` 基类添加了一个 `sleep()` 方法，并修改了 `Dog` 和 `Bird` 类，使其作为虚基类继承自 `Animal`。如果没有 `virtual` 关键字，在 `DogBird` 对象上调用 `sleep()` 将是歧义的，并会生成编译器错误，因为 `DogBird` 将有两个 `Animal` 类的子对象，一个来自 `Dog`，一个来自 `Bird`。但是，当 `Animal` 被虚拟继承时，`DogBird` 只有一个 `Animal` 类的子对象，因此调用 `sleep()` 不会有歧义。

![](img/824a9160aaa61f71870f6e44ff1591b0_367_0.png)

```
class Animal
{
public:
    virtual void eat() = 0;
    virtual void sleep() { cout << "zzzzz...." << endl; }
};

class Dog : public virtual Animal
{
public:
    virtual void bark() { cout << "Woof!" << endl; }
    virtual void eat() override { cout << "The dog ate." << endl; }
};

class Bird : public virtual Animal
{
public:
    virtual void chirp() { cout << "Chirp!" << endl; }
    virtual void eat() override { cout << "The bird ate." << endl; }
};

class DogBird : public Dog, public Bird
{
public:
    virtual void eat() override { Dog::eat(); }
};

int main()
{
    DogBird myConfusedAnimal;
    myConfusedAnimal.sleep(); // Not ambiguous because of virtual base class
    return 0;
}
```

> NOTE 虚基类是避免类层次结构中歧义的好方法。唯一的缺点是许多 C++ 程序员不熟悉这一概念。

### 摘要

本章介绍了关于继承的众多细节。您了解了其许多应用，包括代码复用和多态。您还了解了其许多滥用，包括设计不良的多重继承方案。在此过程中，您发现了一些需要特别注意的情况。

继承是一个强大的语言特性，需要一些时间来适应。在您使用本章中的示例并自行实验之后，我希望继承将成为您面向对象设计的首选工具。

## C++ 的怪癖、奇特之处和零碎知识

### 本章内容

- 引用的不同用例
- 关键字混淆
- 如何使用类型别名和 `typedefs`
- 可以使用的不同强制转换
- 什么是作用域解析
- 可以使用 C++ 属性做什么
- 如何定义自己的用户定义字面量
- 可用的标准用户定义字面量
- C 风格的可变长度参数列表和预处理器宏

### 本章 WROX.COM 下载

请注意，本章的所有代码示例均可在本书网站 www.wrox.com/go/proc++4e 的“下载代码”选项卡中，作为本章代码下载的一部分获得。

C++ 语言的许多部分都有棘手的语法或古怪的语义。作为 C++ 程序员，您会习惯这种古怪的行为中的大部分；它开始感觉很自然。但是，C++ 的某些方面是持续困惑的根源。要么书籍从未充分解释它们，要么您忘记了它们的工作原理并不断查找，或者两者皆是。

本章通过对 C++ 最令人烦恼的怪癖和奇特之处提供清晰解释，来弥补这一差距。

本书各章中涵盖了许多语言特性。本章试图不重复那些主题，仅限于书中其他地方未详细介绍的主题。与其他章节有一些重复，但材料以不同的方式“切分”，以便为您提供新的视角。

本章的主题包括引用、const、constexpr、static、extern、类型别名、typedefs、强制转换、作用域解析、属性、用户定义字面量、头文件、可变长度参数列表和预处理器宏。虽然此列表看起来可能是各种主题的杂糅，但它是精心挑选的语言特性和令人困惑方面的集合。

### 引用

专业的 C++ 代码，包括本书中的大部分代码，广泛使用引用。退后一步思考引用究竟是什么以及它们如何行为是有帮助的。

C++ 中的引用是另一个变量的别名。对引用的所有修改都会更改其所引用变量的值。您可以将引用视为隐式指针，省去了获取变量地址和解引用指针的麻烦。或者，您可以将引用视为原始变量的另一个名称。您可以创建独立的引用变量，在类中使用引用数据成员，接受引用作为函数和方法的参数，并从函数和方法返回引用。

### 引用变量

引用变量必须在创建时立即初始化，如下所示：

```
int x = 3;
int& xRef = x;
```

此赋值之后，xRef 就是 x 的另一个名称。任何对 xRef 的使用都使用 x 的当前值。对 xRef 的任何赋值都会更改 x 的值。例如，以下代码通过 xRef 将 x 设置为 10：

```
xRef = 10;
```

您不能在类外声明未初始化的引用变量：

```
int& emptyRef; // DOES NOT COMPILE!
```

> WARNING 您必须在创建引用时始终对其进行初始化。通常，引用在声明时创建，但引用数据成员需要在包含类的构造函数初始化器中初始化。

您不能创建指向无名值（例如整数字面量）的引用，除非该引用指向 const 值。在以下示例中，unnamedRef1 无法编译，因为它是一个

