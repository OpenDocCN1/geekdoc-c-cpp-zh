

在实例化时作为参数提供给类。Pi 应该包含在一个常量私有成员中，该成员不能从圆外部访问。

## Lesson 10. Implementing Inheritance

## 第 10 课。实现继承

Object-oriented programming is based on four important concepts: encapsulation, abstraction, inheritance, and polymorphism. Inheritance is a powerful way to reuse attributes and is a stepping stone toward polymorphism.

面向对象编程基于四个重要概念：封装、抽象、继承和多态。继承是重用属性的一种强大方式，也是通向多态的垫脚石。

In this lesson, you find out about

本课你将了解

- Inheritance in the context of programming
- The C++ syntax of inheritance
- Public, private, and protected inheritance
- Multiple inheritance
- Problems caused by hiding base class methods and slicing

- 编程语境下的继承
- C++ 继承语法
- 公有、私有和保护继承
- 多重继承
- 隐藏基类方法和对象切片导致的问题

### Basics of Inheritance

### 继承基础

What Tom Smith inherits from his forefathers is first and foremost his family name that makes him a Smith. In addition, he inherits certain values that his parents have taught him and a skill at sculpting wood that has been the Smith family occupation for many generations. These attributes collectively identify Tom as a member of the Smith family tree.

汤姆·史密斯从祖先那里继承的，首先是他的姓氏，这使他成为一名史密斯。此外，他还继承了父母教给他的某些价值观，以及雕刻木材的技能——这已是史密斯家族许多代人的职业。这些属性共同将汤姆确认为史密斯家族树的一员。

In programming parlance, you are often faced with situations where components being managed have similar attributes, differing minutely in details or in behavior. One way to programmatically model this situation is by making every component a class, where each class implements all attributes and re-implements the common ones. Another solution is using inheritance to allow classes that are similar to derive from a base class that contains common attributes and implements common functionality. The derived classes overriding this base functionality implement behavior that makes each class unique; this is often the preferred way. Figure 10.1 illustrates inheritance in the world of object-oriented programming.

用编程术语来说，你经常会遇到这种情况：被管理的组件具有相似的属性，仅在细节或行为上略有不同。以编程方式建模这种情况的一种方法是将每个组件设为一个类，每个类实现所有属性并重新实现公共属性。另一种解决方案是使用继承，允许相似的类从包含公共属性并实现公共功能的基类派生。派生类重写此基础功能，实现使每个类独一无二的行为；这通常是首选方式。图 10.1 说明了面向对象编程世界中的继承。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_290_0.png)

Figure 10.1 Inheritance between classes.

图 10.1 类之间的继承。

### Inheritance and Derivation

### 继承与派生

Figure 10.1 shows a diagrammatic relationship between a base class and its derived classes. It might not be easy right now to visualize what a base class or a derived class could be. Try to understand that a derived class inherits from the base class and in that sense is a base class (just as Tom is a Smith).

图 10.1 展示了基类与其派生类之间的图示关系。目前可能不容易直观地理解基类或派生类是什么。试着理解：派生类从基类继承，在某种意义上它就是一个基类（正如汤姆是一名史密斯）。

### Note

### 注意

> The “is-a” relationship between a derived class and its base class is applicable only to public inheritance. This lesson starts with public inheritance to help you understand the concept of inheritance using the most frequent form of inheritance before moving on to private or protected inheritance.

> 派生类与其基类之间的“是一种”关系仅适用于公有继承。本课从公有继承开始，帮助你使用最常见的继承形式理解继承概念，然后再转向私有或保护继承。

To make understanding this concept easy, think of a base class Bird. Classes derived from Bird include the classes Crow, Parrot, and Kiwi. A Bird class would define the most basic attributes of a bird, such as “is feathered,” “has wings,” “lays eggs,” “can fly,” and so on. Derived classes such as Crow, Parrot, and Kiwi inherit these attributes to customize them. (For example, a Kiwi class that represents a flightless bird would contain no implementation of fly().) Table 10.1 demonstrates a few more examples of inheritance.

为了方便理解这个概念，请考虑一个基类 Bird。从 Bird 派生的类包括 Crow、Parrot 和 Kiwi。Bird 类将定义鸟类的最基本属性，例如“有羽毛”、“有翅膀”、“下蛋”、“会飞”等等。Crow、Parrot 和 Kiwi 等派生类继承这些属性以对其进行定制。（例如，代表不会飞的鸟类的 Kiwi 类将不包含 fly() 的实现。）表 10.1 展示了更多继承示例。

### Table 10.1 Examples of Public Inheritance Taken from Daily Life

### 表 10.1 取自日常生活的公有继承示例

| Base Class | Examples of Derived Classes |
| :--- | :--- |
| Fish | Goldfish, Carp, Tuna (Tuna is a Fish) |
| Mammal | Human, Elephant, Lion, Platypus (Platypus is a Mammal) |
| Bird | Crow, Parrot, Ostrich, Kiwi, Platypus (Platypus is a Bird, too!) |
| Shape | Circle, Polygon (Polygon is a Shape) |
| Polygon | Triangle, Octagon (Octagon is a Polygon, which in turn is a Shape) |

| 基类 | 派生类示例 |
| :--- | :--- |
| 鱼 | 金鱼、鲤鱼、金枪鱼（金枪鱼是一种鱼） |
| 哺乳动物 | 人类、大象、狮子、鸭嘴兽（鸭嘴兽是一种哺乳动物） |
| 鸟 | 乌鸦、鹦鹉、鸵鸟、奇异鸟、鸭嘴兽（鸭嘴兽也是一种鸟！） |
| 形状 | 圆形、多边形（多边形是一种形状） |
| 多边形 | 三角形、八边形（八边形是一种多边形，而多边形又是一种形状） |

These examples show that when you put on your object-oriented programming glasses, you see examples of inheritance in many objects around you. Fish is a base class for a Tuna because a tuna, like a carp, is a fish. The Fish class presents all fish-like characteristics such as being cold-blooded. However, a tuna differs from carp in the way it looks and swims, as well as in the fact that it is a saltwater fish. Thus, Tuna and Carp inherit common characteristics from a common base class Fish, but they specialize the base class attributes to distinguish themselves from each other. This is illustrated in Figure 10.2.

这些示例表明，当你戴上面向对象编程的“眼镜”时，你会在周围许多对象中看到继承的示例。鱼是金枪鱼的基类，因为金枪鱼像鲤鱼一样是一种鱼。鱼类呈现所有类似鱼的特征，例如变温动物。然而，金枪鱼在外观和游泳方式上与鲤鱼不同，而且它是一种海水鱼。因此，金枪鱼和鲤鱼从共同的基类鱼继承共同特征，但它们对基类属性进行专门化处理，以彼此区分。图 10.2 说明了这一点。

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_292_0.png)

Figure 10.2 Hierarchical relationship between Tuna, Carp, and Fish.

图 10.2 金枪鱼、鲤鱼和鱼之间的层次关系。

A platypus can swim, but it is a special animal with mammalian characteristics such as feeding its young with milk, avian (bird-like) characteristics such as laying eggs, and reptilian characteristics such as being venomous. Thus, you can imagine a class Platypus inheriting from two base classes, Mammal and Bird, to inherit mammalian and avian features. This form of inheritance is called multiple inheritance, and it is discussed later in this lesson.

鸭嘴兽会游泳，但它是一种特殊的动物，具有哺乳动物特征（如哺乳）、鸟类（鸟类般）特征（如下蛋）和爬行动物特征（如有毒）。因此，你可以想象一个类 Platypus 从两个基类 Mammal 和 Bird 继承，以继承哺乳动物和鸟类特征。这种继承形式称为多重继承，将在本课后面讨论。

### C++ Syntax of Derivation

### C++ 派生语法

How would you inherit the class Carp from the class Fish, or, in general, a class Derived from a class Base? C++ syntax for doing this would be the following:

如何从类 Fish 继承类 Carp，或者更一般地，从类 Base 继承类 Derived？为此的 C++ 语法如下：

```
class Base
{
    // ... base class members
};

class Derived: access-specifier Base
{
    // ... derived class members
};
```

access-specifier can be public (most frequently used), where a “derived class is a base class” relationship; private; or protected, for a “derived class has a base class” relationship.

access-specifier 可以是 public（最常用），表示“派生类是一种基类”的关系；private；或者 protected，表示“派生类拥有一个基类”的关系。

An inheritance hierarchical representation for a class Carp that derives from the class Fish would be

类 Carp 从类 Fish 派生的继承层次表示如下：

```
class Fish // base class
{
    // ... Fish's members
};

class Carp:public Fish // derived class
{
    // ... Carp's members
};
```

A compile-worthy declaration of a class Carp and a class Tuna that derive from the class Fish is provided in Listing 10.1.

清单 10.1 提供了从类 Fish 派生的类 Carp 和类 Tuna 的可编译声明。

### A Note About Terminology

### 关于术语的说明

When reading about inheritance, you will come across terms such as inherits from and derives from, which essentially mean the same thing.

阅读有关继承的内容时，你会遇到 inherits from 和 derives from 等术语，它们基本上意思相同。

Similarly, the base class is also called the superclass. A class that derives from the base class, also known as a derived class, can be called a subclass.

同样，基类也称为超类。从基类派生的类（也称为派生类）可以称为子类。

### Input

### 输入

### Listing 10.1 A Simple Inheritance Hierarchy Demonstrated Using the Piscean World

### 清单 10.1 使用鱼类世界演示的简单继承层次

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5: public:
6: bool isFreshWaterFish;
7:
8: void Swim()
9: {
10: if (isFreshWaterFish)
11: cout << "Swims in lake" << endl;
12: else
13: cout << "Swims in sea" << endl;
14: }
15: };
16:
17: class Tuna: public Fish
18: {
19: public:
20: Tuna()
21: {
22: isFreshWaterFish = false;
23: }
24: };
25:
26: class Carp: public Fish
27: {
28: public:
29: Carp()
30: {
31: isFreshWaterFish = true;
32: }
33: };
34:
35: int main()
36: {
37: Carp myLunch;
38: Tuna myDinner;
39:
40: cout << "About my food:" << endl;
41:
42: cout << "Lunch: ";
43: myLunch.Swim();
44:
45: cout << "Dinner: ";
46: myDinner.Swim();
47:
48: return 0;
49: }
```

### Output

### 输出

About my food:
Lunch: Swims in lake
Dinner: Swims in sea

关于我的食物：
午餐：在湖中游泳
晚餐：在海中游泳

### Analysis

### 分析

Note Lines 37 and 38 in `main()`, which create instances of the classes `Carp` and `Tuna`, respectively, called `myLunch` and `myDinner`. Lines 43 and 46 are where you ask your lunch and dinner to swim by invoking the method `Swim()`. Now, look at the class definitions of `Tuna` in Lines 17 through 24 and `Carp` in Lines 26 through 33. As you can see, these classes are compact, with their constructors setting the Boolean flag in the base class `Fish::isFreshWaterFish` to the appropriate values. This flag is later used in the function `Fish::Swim()`. Neither of the two derived classes seems to define the method `Swim()` that you have managed to successfully invoke in `main()`. This is because `Swim()` is a public member of the base class `Fish` that the other classes inherit from, as defined in Lines 8 through 14. This public inheritance in Lines 17 and 26 automatically exposes the base class's public members, including the method `Swim()`, through instances of the derived classes `Carp` and `Tuna`, which you invoke in `main()`.

请注意 `main()` 中的第 37 行和第 38 行，它们分别创建了类 `Carp` 和类 `Tuna` 的实例，名为 `myLunch` 和 `myDinner`。第 43 行和第 46 行是你通过调用方法 `Swim()` 让你的午餐和晚餐游泳的地方。现在，请查看第 17 至 24 行中类 `Tuna` 的类定义以及第 26 至 33 行中类 `Carp` 的类定义。如你所见，这些类很紧凑，它们的构造函数将基类 `Fish::isFreshWaterFish` 中的布尔标志设置为适当的值。该标志稍后在函数 `Fish::Swim()` 中使用。这两个派生类似乎都没有定义你在 `main()` 中成功调用的方法 `Swim()`。这是因为 `Swim()` 是基类 `Fish` 的公共成员，其他类从中继承，如第 8 至 14 行所定义。第 17 行和第 26 行中的公有继承会自动通过派生类 `Carp` 和 `Tuna` 的实例暴露基类的公共成员（包括方法 `Swim()`），你在 `main()` 中调用它们。

### The Access Specifier Keyword `protected`

### 访问说明符关键字 `protected`

In Listing 10.1, the class `Fish` has a public attribute `isFreshWaterFish` that is set by the derived classes `Tuna` and `Carp` to customize (or *specialize*) the behavior of `Fish` and adapt it to saltwater and freshwater, respectively. However, Listing 10.1 exhibits a serious flaw: If you want, even `main()` could tamper with the Boolean flag `Fish::isFreshWaterFish`, which is public and hence open for manipulation from outside the class `Fish`:

在清单 10.1 中，类 `Fish` 有一个公共属性 `isFreshWaterFish`，由派生类 `Tuna` 和 `Carp` 设置，以定制（或*专门化*）`Fish` 的行为，并分别使其适应海水和淡水。然而，清单 10.1 存在一个严重缺陷：如果你愿意，甚至 `main()` 也可以篡改布尔标志 `Fish::isFreshWaterFish`，它是公共的，因此可以从类 `Fish` 外部进行操纵：

```
myDinner.isFreshWaterFish = true; // but Tuna isn't a fresh water fish!
```

Apparently, you need a mechanism that allows derived class members to modify chosen attributes of the base class while denying access to these attributes to everyone else. This means that you want the Boolean flag `isFreshWaterFish` in the class `Fish` to be accessible to the classes `Tuna` and `Carp` but not accessible to `main()`, which instantiates the classes `Tuna` or `Carp`. This is where the keyword `protected` helps you.

显然，你需要一种机制，允许派生类成员修改基类的选定属性，同时拒绝其他人访问这些属性。这意味着你希望类 `Fish` 中的布尔标志 `isFreshWaterFish` 对类 `Tuna` 和 `Carp` 可访问，但对实例化类 `Tuna` 或 `Carp` 的 `main()` 不可访问。关键字 `protected` 正是为此提供帮助。

### Note

### 注意

> protected, like public and private, is also an access specifier. When you declare a class attribute or function as protected, you are effectively making it accessible to classes that derive from (and friends) from it and simultaneously making it inaccessible to everyone else outside the class, including main().

> protected 与 public 和 private 一样，也是一种访问说明符。当你将类属性或函数声明为 protected 时，你实际上使其对从中派生的类（及其友元）可访问，同时使其对类外部的其他所有人（包括 main()）不可访问。

`protected` is the access specifier you should use if you want a certain attribute in a base class to be accessible to classes that derive from this base class, as demonstrated in Listing 10.2.

如果你希望基类中的某个属性对从该基类派生的类可访问，则应使用 `protected` 作为访问说明符，如清单 10.2 所示。

### Input

### 输入

### Listing 10.2 A Better `Fish` Class, Using the `protected` Keyword to Expose Its Member Attribute Only to the Derived Classes

### 清单 10.2 更好的 `Fish` 类，使用 `protected` 关键字仅将其成员属性暴露给派生类

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5:   protected:
6:     bool isFreshWaterFish; // accessible only to derived classes
7:
8:   public:
9:     void Swim()
10:    {
11:      if (isFreshWaterFish)
```

