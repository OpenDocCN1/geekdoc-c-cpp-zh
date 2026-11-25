

## 工作坊

过去一小时你学习了面向对象分析与设计。现在你可以回答几个问题，做几个练习，以巩固所学内容。

## 测验

- 1. 当你确定最终用户希望一个尚未开发的程序做什么时，这叫什么？
  - A. 预编码
  - B. 需求收集
  - C. 分析

- 2. API代表什么？
  - A. 自动化编程输入
  - B. 应用程序编程接口
  - C. 主动程序拦截

- 3. 哪个函数名重载了插入运算符？
  - A. operator<<
  - B. operator>>
  - C. 它不能被重载。

## 答案

- 1. B. 在开始编码之前需要做很多工作：需求收集（最终用户想要什么？）、分析（满足这些需求需要什么？）和设计（我们将如何满足这些需求？）。

- 2. B. API是用于使用某项服务的文档和函数集合。你不需要知道代码是如何工作的，只需要知道如何使用它。实现细节对你是隐藏的。

- 3. A. 插入运算符 << 将数据插入输出流。

## 活动

- 1. 在清单22.1的SimpleEvent程序中，向每个析构函数添加一条std::cout消息，以了解析构函数何时被调用。

- 2. 创建一个棋子类层次结构，为每种可能的移动类型设置基类，为每种棋子类型设置派生类。

要查看这些活动的解答，请访问本书网站 http://cplusplus.cadenhead.org。

## 创建模板

### 本小时你将学到：

- 模板是什么以及如何使用它们
- 为什么模板是宏的更好替代方案
- 如何创建类模板

### 什么是模板？

在第19小时“在链表中存储信息”中，你学习了如何创建链表。你的链表是封装的：列表只知道其头指针；头指针将其工作委托给内部指针，依此类推。

链表的一个问题是，它只知道如何处理其创建时所针对的特定数据类型。如果你想向链表中放入其他任何东西，都无法做到。例如，你无法创建Car对象的链表，或Cat对象的链表，或任何其他与原始列表中对象类型不同的对象。

解决此问题的旧方法是为每种新数据类型创建对象的新版本。更面向对象的方法是创建一个List基类，并从中派生出CarList和CatsList类。然后你可以将LinkedList类的大部分内容剪切粘贴到新的CatsList声明中。然而，下周当你想要创建Car对象列表时，你必须创建一个新类并重复大部分相同的代码。

这两种方法都不是令人满意的解决方案。随着时间的推移，List类及其派生类将需要扩展。确保所有更改都传播到所有相关类将变成一场噩梦。

模板是C++中相对较新的一个特性，为这个问题提供了解决方案。此外，与老式宏不同，模板是语言的集成部分，并且是类型安全且非常灵活的。

模板使你能够创建一个通用类，并将类型作为参数传递给模板，以构建参数化类型的特定实例。

### 模板的实例

模板使你能够教会编译器如何创建任何类型事物的列表，而不是创建一组特定于类型的列表。PartsList是零件列表；CatList是猫列表。它们之间唯一的区别是列表中事物的类型。使用模板时，列表中事物的类型成为类定义的一个参数。

从类创建对象或从模板创建特定类型的行为称为实例化，单个类称为模板的实例。

### 模板定义

你使用template关键字声明一个参数化的List对象（列表模板），如下面的代码所示：

```
template <class T> // declare the template and the parameter
class List // the class being parameterized
{
public:
List(); // full class declaration here
};
```

template关键字用于每个模板类的声明和定义的开头。模板的参数跟在template关键字之后；它们是每个实例中都会变化的项目。例如，在此代码片段所示的列表模板中，存储在列表中的对象类型将发生变化。一个实例可能存储Integer对象列表，另一个存储Animals列表。

在此示例中，使用了关键字class，后跟标识符T。关键字class表示此参数是一个类型。标识符T在模板定义的其余部分中用于引用参数化类型。此类的一个实例将在T出现的所有地方替换为int，另一个将替换为Cat。

要声明参数化列表类的int和Cat实例，你将编写以下内容：

```
List<int> intList;
List<Cat> catList;
```

对象intList是整数列表类型；对象catList是Cat对象列表。现在你可以在通常使用类型的任何地方使用类型List<int>——作为函数的返回值、作为函数的参数，依此类推。

ParamList程序（清单23.1）对List对象进行参数化。这是构建模板的绝佳技术：先让你的对象在单一类型上工作，如我们在第19小时所做的那样。然后通过参数化，将你的对象推广以处理任何类型。

### 清单23.1 ParamList.cpp的完整文本

```
1: // Demonstrates an object-oriented approach to parameterized
2: // linked lists. The list delegates to the node.
3: // The node is an abstract Object type. Three types of
4: // nodes are used, head nodes, tail nodes and internal
5: // nodes. Only the internal nodes Hold Object.
6: //
7: // The Object class is created to serve as an object to
8: // hold in the linked list.
9: //
10: //************************************************************
11: #include <iostream>
12:
13: enum { kIsSmaller, kIsLarger, kIsSame};
14:
15: // Object class to put into the linked list
16: // Any class in this linked list must support two member
17: // functions: show (displays the value) and
18: // compare (returns relative position)
19: class Data
20: {
21: public:
22: Data(int newVal):value(newVal) {}
23: ~Data()
24: {
25: std::cout << "Deleting Data object with value: ";
26: std::cout << value << "\n";
27: }
28: int compare(const Data&);
29: void show() { std::cout << value << "\n"; }
30: private:
31: int value;
32: };
33:
34: // compare is used to decide where in the list
35: // a particular object belongs.
36: int Data::compare(const Data& otherObject)
37: {
38: if (value < otherObject.value)
39:     return kIsSmaller;
40:     if (value > otherObject.value)
41:         return kIsLarger;
42:     else
43:         return kIsSame;
44: }
45:
46: // Another class to put into the linked list
47: // Again, every class in this linked
48: // list must support two member functions:
49: //   compare() and display()
50: // compare() returns relative position
51: class Cat
52: {
53: public:
54:     Cat(int newAge): age(newAge) {}
55:     ~Cat() {
56:         std::cout << "Deleting ";
57:         std::cout << age << " year old Cat.\n";
58:     }
59:
60:     int compare(const Cat&);
61:     void show();
62:
63:     void show() {
64:         std::cout << "This cat is ";
65:         std::cout << age << " years old\n";
66:     }
67:
68: private:
69:     int age;
70: };
71:
72: // compare is used to decide where in the list
73: // a particular object belongs.
74: int Cat::compare(const Cat& otherCat)
75: {
76:     if (age < otherCat.age)
77:         return kIsSmaller;
78:     if (age > otherCat.age)
79:         return kIsLarger;
80:     else
81:         return kIsSame;
82: }
83:
84: // ADT representing the node object in the list
85: // Every derived class must override insert and show
86: template <class T>
87: class Node
88: {
89: public:
90:     Node() {}
91:     virtual ~Node() {}
92:     virtual Node* insert(T* object) = 0;
93:     virtual void Show() = 0;
94: private:
95: };
96: template <class T>
97: class InternalNode: public Node<T>
98: {
