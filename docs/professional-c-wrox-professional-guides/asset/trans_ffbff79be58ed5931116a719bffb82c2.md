

作为参数。设计的目的是，任何可记录的对象都继承自 Loggable 类并支持名为 getLogMessage() 的方法。这样一来，Loggable 就是一个混入类。

```
#include <typeinfo>
void logObject(Loggable& inLoggableObject)
{
    logfile << typeid(inLoggableObject).name() << " : ";
    logfile << inLoggableObject.getLogMessage() << " end!";
}
```

logObject() 函数首先将对象的类名写入文件，然后是其日志消息。这样一来，以后读取日志时，您可以看到文件中每一行是由哪个对象负责的。

> 如果您使用 typedef 不是为了记录和调试目的，请考虑使用虚方法重新实现它。

## 非公有继承

在之前的所有示例中，父类始终使用 public 关键字列出。您可能会想知道父类是否可以是 private 或 protected。事实上可以，但两者都不如 public 常见。

将与父类的关系声明为 protected 意味着超类中的所有 public 和 protected 方法及数据成员在子类上下文中都变为 protected。同样，指定 private 访问意味着超类中的所有 public、protected 和 private 方法及数据成员在子类中都变为 private。

以这种方式统一降低父类访问级别有几个理由，但大多数理由都暗示层次结构设计存在缺陷。一些程序员滥用此语言特性，通常结合多重继承，来实现类的“组件”。与其创建一个包含 engine 数据成员和 fuselage 数据成员的 Airplane 类，不如创建一个 Airplane 类，它是 protected engine 和 protected fuselage。这样一来，Airplane 对客户端代码来说不像引擎或机身（因为一切都是 protected），但它内部可以使用所有这些功能。

> 非公有继承很少见，我们建议谨慎使用，哪怕只是因为大多数程序员不熟悉它。

## 虚基类

本章前面，您学习过歧义基类，这是一种当多个父类共享同一个父类时出现的情况，如图 8-12 所示。我们推荐的解决方案是确保共享父类本身没有任何功能。这样，其方法永远不会被调用，也就不会出现歧义问题。

C++ 还有一种机制可以解决这个问题，以防您确实希望共享父类拥有自己的功能。如果共享父类是虚基类，则不会出现任何歧义。以下代码向 Animal 基类添加了 sleep() 方法，并修改 Dog 和 Bird 类，使其将 Animal 作为虚基类继承。如果没有 virtual 关键字，在 DogBird 对象上调用 sleep() 将是歧义的，并会生成编译器错误，因为 DogBird 会有两个 Animal 类的子对象，一个来自 Dog，一个来自 Bird。但是，当 Animal 被虚拟继承时，DogBird 只有一个 Animal 类的子对象，因此调用 sleep() 不会有歧义。

![](img/54b594caaf7430c479dc1b5dd490a4e6_296_0.png)

图 8-12

```
class Animal
{
    public:
        virtual void eat() = 0;
        virtual void sleep() { cout << "zzzzz..." << endl; }
};
class Dog : public virtual Animal
{
    public:
        virtual void bark() { cout << "Woof!" << endl; }
        virtual void eat() { cout << "The dog has eaten." << endl; }
};
class Bird : public virtual Animal
{
    public:
        virtual void chirp() { cout << "Chirp!" << endl; }
        virtual void eat() { cout << "The bird has eaten." << endl; }
};
class DogBird : public Dog, public Bird
{
    public:
        virtual void eat() { Dog::eat(); }
};
int main()
{
    DogBird myConfusedAnimal;
    myConfusedAnimal.sleep(); // Not ambiguous because Animal is virtual
    return 0;
}
```

> 虚基类是避免类层次结构中歧义的好方法。唯一的缺点是许多 C++ 程序员不熟悉这一概念。

## 摘要

本章介绍了关于继承的众多细节。您了解了它的许多应用，包括代码复用和多态。您还了解了它的许多滥用，包括设计不良的多重继承方案。在此过程中，您发现了一些需要特别注意的情况。

继承是一个强大的语言特性，需要一些时间来适应。在您学习了本章的示例并自行实验后，我们希望继承能成为您面向对象设计的首选工具。

## 理解 C++ 的怪癖和奇特之处

## 本章内容

- 引用的不同用例是什么
- 关键字混淆
- 如何使用 typedef 和类型别名
- 什么是作用域解析
- 本书其他地方未涉及的新 C++11 功能的详细信息

C++ 语言的许多部分都有棘手的语法或古怪的语义。作为 C++ 程序员，您会逐渐习惯大部分这种独特的行为；它开始感觉很自然。然而，C++ 的某些方面是持续困惑的根源。要么书籍从未充分解释它们，要么您忘记了它们的工作原理并不断查找，或者两者兼而有之。本章通过对 C++ 中一些最令人恼火的怪癖和奇特之处提供清晰解释，来弥补这一差距。

本书各章中涵盖了许多语言特性。本章试图不重复那些主题，仅限于本书其他地方未详细介绍的主题。与其他章节有一些重复，但材料以不同的顺序“切片”，以便为您提供新的视角。

本章的主题包括引用、const、constexpr、static、extern、typedefs、类型别名、转换、作用域解析、统一初始化、替代函数语法、空指针常量、尖括号、初始化列表、显式转换运算符、属性、用户定义字面量、头文件、可变长度参数列表和预处理器宏。

虽然此列表看起来可能是各种主题的大杂烩，但它是精心挑选的语言中一些最令人困惑但常用的方面以及新 C++11 功能的集合。

## 引用

专业的 C++ 代码（包括本书中的大部分代码）广泛使用引用。退一步思考引用究竟是什么以及它们如何表现是很有帮助的。

C++ 中的引用是另一个变量的别名。对引用的所有修改都会更改其所引用变量的值。您可以将引用视为隐式指针，省去了获取变量地址和解引用指针的麻烦。或者，您可以将引用视为原始变量的另一个名称。您可以创建独立的引用变量，在类中使用引用数据成员，将引用作为函数和方法的参数，并从函数和方法返回引用。

### 引用变量

引用变量必须在创建时立即初始化，如下所示：

```
int x = 3;
int& xRef = x;
```

Code snippet from References/ReferenceVariables.cpp

此赋值之后，xRef 就是 x 的另一个名称。任何对 xRef 的使用都使用 x 的当前值。对 xRef 的任何赋值都会更改 x 的值。例如，以下代码通过 xRef 将 x 设置为 10：

```
xRef = 10;
```

Code snippet from References/ReferenceVariables.cpp

您不能在类外声明未初始化的引用变量：

```
int& emptyRef; // DOES NOT COMPILE!
```

Code snippet from References/ReferenceVariables.cpp

> 创建引用时必须始终对其进行初始化。通常，引用在声明时创建，但引用数据成员需要在包含类的构造函数初始化器中初始化。

您不能创建指向无名值（例如整数字面量）的引用，除非该引用指向 const 值。在以下示例中，unnamedRef1 无法编译，因为它是一个

