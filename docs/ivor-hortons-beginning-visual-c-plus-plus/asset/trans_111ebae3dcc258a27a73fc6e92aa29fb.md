

values->AddBefore(node, 19.9);
values->AddAfter(values->Find(30.0, 30.1);

// Sum the contents of the linked list again
sumd = 0.0;
for each(double v in values)
  sumd += v;

Console::WriteLine(L"Total after adding values = {0}", sumd);

// Using Dictionary<K,V>
Console::WriteLine(L"Creating a Dictionary<K,V> of name/number pairs:");
Dictionary<Name^, Name^>^ phonebook =
  gcnew Dictionary<Name^, PhoneNumber^>;
// Add name/number pairs to dictionary
Name^ name = gcnew Name("Jim", "Jones");
PhoneNumber^ number = gcnew PhoneNumber(914, 316, 2233);
phonebook->Add(name, number);
phonebook->Add(gcnew Name("Fred", "Fong"), gcnew PhoneNumber(123,234,3456));
phonebook->Add(gcnew Name("Janet", "Smith"), gcnew PhoneNumber(515,224,6864));
// List all numbers
Console::WriteLine(L"List all the numbers:");
for each(PhoneNumber^ number in phonebook->Values)
  Console::WriteLine(number);
// List names and numbers
Console::WriteLine(L"Access the keys to list all name/number pairs:");
for each(Name^ name in phonebook->Keys)
  Console::WriteLine(L"{0} : {1}", name, phonebook[name]);

return 0;
}
```

The output from this example should be as follows:

```
Creating a List<int> of integers:
Total = 1000000

Creating a LinkedList<double> of double values:
Total = 1248750
Total after adding values = 1248800

Creating a Dictionary<K,V> of name/number pairs:
List all the numbers:
914 316 2233
123 234 3456
515 224 6864
Access the keys to list all name/number pairs:
Jim Jones : 914 316 2233
Fred Fong : 123 234 3456
Janet Smith : 515 224 6864
```

## 它是如何工作的

请注意 System::Collections::Generic 命名空间的 using namespace 指令；当您想要使用泛型集合类而无需指定完全限定的类名时，这至关重要。

main() 中的第一个代码块使用了上一节的代码中的 List<> 集合。它创建一个类，将整数存储在列表中，然后在其中存储 1000 个值。对列表内容求和的循环使用默认索引属性来检索值。这也可以写成 for each 循环。请记住——默认索引属性只能访问列表中已有的项目。您可以使用默认索引属性更改现有项目的值，但不能通过这种方式添加新项目。要在列表末尾添加项目，请使用 Add() 函数；您也可以使用 Insert() 函数在给定索引位置插入项目。

main() 中的下一个代码块演示了使用 LinkedList<> 集合存储 double 类型的值。double 类型的值使用 AddLast() 函数在 for each 循环中添加到链表末尾。值在 for each 循环中被检索并求和。请注意，链表中没有用于访问项目的默认索引属性。代码还展示了如何使用 Find()、AddBefore() 和 AddAfter() 函数在链表的特定位置添加新元素。

main() 中的最后一个代码块展示了使用 Dictionary<> 集合存储电话号码，以姓名为键。Name 和 PhoneNumber 类实现了继承的 ToString() 函数的重写，以便 Console::WriteLine() 函数能够输出这些类型对象的合适表示形式。三个姓名/号码对被添加到电话簿字典中。然后代码通过使用 for each 循环遍历 phonebook 的 Values 属性返回的集合对象中包含的值，列出字典中的号码。最后一个循环遍历 Keys 属性返回的集合中的姓名，并使用 phonebook 的默认索引属性来访问值。这里不需要 try 块，因为您确定 Keys 集合中的所有键都存在于字典中——如果不存在，那么 Dictionary<> 泛型类的实现就存在严重问题！

## 练习

您可以从 www.wrox.com 下载本书示例的源代码以及以下练习的解答。

### 1. 以下代码有什么问题？

```
class CBadClass
{
private:
    int len;
    char * p;
public:
    CBadClass(const char* str): p(str), len(strlen(p)) {}
    CBadClass() {}
};
```

### 2. 假设您有如下所示的 CBird 类，并希望将其用作派生鸟类层次结构的基类：

```
class CBird
{
protected:
    int wingSpan;
    int eggsSize;
    int airSpeed;
    int altitude;
public:
    virtual void fly() { altitude = 100; }
};
```

通过从 CBird 派生来创建 CHawk 是否合理？COstrich 呢？请说明理由。派生一个能够同时处理这两种鸟类的鸟类层次结构。

### 3. 给定以下类，

```
class CBase
{
protected:
    int m_anInt;
public:
    CBase(int n): m_anInt(n) { cout << "Base constructor\n"; }
    virtual void Print() const = 0;
};
```

CBase 是什么类型的类，为什么？从 CBase 派生一个类，在构造时设置其继承的整数值 m_anInt，并在请求时打印它。编写一个测试程序来验证您的类是否正确。

### 4. 二叉树是由节点组成的结构，每个节点包含指向“左”节点的指针、指向“右”节点的指针以及一个数据项，如图 9-6 所示。

![](img/285328c3dc38864544b261ce1963585c_681_0.png)

图 9-6
有序二叉树

树从根节点开始，这是访问树中节点的起点。节点中的一个或两个指针可以为 null。图 9-6 显示了一棵有序二叉树，这是一种组织方式，使得每个节点的值始终大于或等于左节点的值，且小于或等于右节点的值。

定义一个原生 C++ 类来定义存储整数值的有序二叉树。您还需要定义一个 Node 类，但它可以是 BinaryTree 类的内部类。编写一个程序来测试您的 BinaryTree 类的操作，方法是将任意整数序列存储在其中，然后按升序检索并输出它们。

提示：不要害怕使用递归。

- 5. 将练习 4 作为 CLR 程序实现。如果您未能完成练习 4，请查看下载中的解答，并将其作为完成本练习的指南。

- 6. 为任何实现 IComparable 接口类的类型定义一个泛型 BinaryTree 类，并通过使用泛型类的实例先存储和检索若干随机整数，然后存储和检索以下数组的元素来演示其操作：

```
array<String>^ words = {L"Success", L"is", L"the", L"ability", L"to",
L"go", L"from", L"failure", L"one", L"failure", L"to",
L"another", L"with", L"no", L"loss", L"of",
L"enthusiasm"};
```

将从二叉树中检索到的值写入命令行。

## 本章所学内容

| 主题 | 概念 |
| :--- | :--- |
| 类的继承成员 | 派生类继承基类的所有成员，但构造函数、析构函数和重载的赋值运算符除外。 |
| 类继承成员的可访问性 | 在基类中声明为 private 的成员在任何派生类中都不可访问。要获得 private 关键字的效果，但允许在派生类中访问，应使用 protected 关键字代替 private。 |
| 基类的访问说明符 | 可以使用 public、private 或 protected 关键字为派生类指定基类。如果未指定，默认为 private。根据为基类指定的关键字，继承成员的访问级别可能会被修改。 |
| 派生类中的构造函数 | 如果编写派生类构造函数，必须安排基类的数据成员以及派生类的数据成员得到正确初始化。 |
| 虚函数 | 基类中的函数可以声明为 virtual。这允许在执行时根据函数调用所作对象的类型，选择派生类中出现的该函数的其他定义。 |
| 虚析构函数 | 应将包含虚函数的原生 C++ 基类中的析构函数声明为 virtual。这可确保为动态创建的派生类对象正确选择析构函数。 |
| 友元类 | 原生 C++ 类可以被指定为另一个类的友元。在这种情况下，友元类的所有函数成员都可以访问另一个类的所有成员。如果类 A 是类 B 的友元，则类 B 不是类 A 的友元，除非它已被声明为如此。 |
| 纯虚函数 | 原生 C++ 基类中的虚函数可以通过在函数声明末尾放置 = 0 来指定为纯虚函数。然后该类成为抽象类，无法创建对象。在任何派生类中，所有纯虚函数都必须定义；如果不定义，它也会成为抽象类。 |
| C++/CLI 中的派生类 | C++/CLI 引用类可以从另一个引用类派生。值类不能是派生类。 |
| 接口类 | 接口类声明一组公共函数，这些函数表示可由引用类或值类实现的特定功能。接口类可以包含公共函数、事件和属性。接口还可以定义静态数据成员、函数、事件和属性，这些会在实现接口的类中被继承。 |

